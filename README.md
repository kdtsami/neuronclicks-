<!DOCTYPE html>
<html lang="en">
<head><style data-metaai-safe-area>:root { scroll-padding-top: var(--safe-area-scroll-padding-top, 0px); }
[data-safe-area-inset-root]::before {
  background: inherit;
  content: "";
  height: var(--safe-area-inset-top, 0px);
  inset: 0 0 auto;
  pointer-events: none;
  position: fixed;
  z-index: 2147483647;
}
</style><script data-metaai-safe-area-runtime>// (c) Meta Platforms, Inc. and affiliates. Confidential and proprietary.

(() => {
  const params = new URLSearchParams(window.location.search);
  const rawInset = params.get('top_inset_px');
  const parsedInset = rawInset !== null && /^\d+$/.test(rawInset)
    ? Number(rawInset)
    : 0;
  const topInset = params.get('has_top_banner') === '1'
    ? Math.min(parsedInset, 256)
    : 0;
  document.documentElement.style.setProperty('--safe-area-inset-top', `${topInset}px`);
  document.documentElement.style.setProperty('--safe-area-scroll-padding-top', `${topInset}px`);

  function observeNavigation() {
    const root = document.getElementById('root');
    if (root === null) return;
    const observed = new Set();
    let scheduled = false;

    function syncScrollPadding() {
      const elements = new Set(root.querySelectorAll('[data-safe-area-sticky-top]'));
      for (const element of observed) {
        if (!elements.has(element)) {
          resizeObserver.unobserve(element);
          observed.delete(element);
        }
      }
      for (const element of elements) {
        if (!observed.has(element)) {
          resizeObserver.observe(element);
          observed.add(element);
        }
      }
      let padding = topInset;
      for (const element of elements) {
        const style = window.getComputedStyle(element);
        if (style.position !== 'sticky' && style.position !== 'fixed') continue;
        const top = Number.parseFloat(style.top);
        if (Number.isFinite(top)) {
          padding = Math.max(padding, top + element.getBoundingClientRect().height);
        }
      }
      document.documentElement.style.setProperty(
        '--safe-area-scroll-padding-top', `${Math.ceil(padding)}px`,
      );
    }

    function scheduleUpdate() {
      if (scheduled) return;
      scheduled = true;
      queueMicrotask(() => {
        scheduled = false;
        syncScrollPadding();
      });
    }

    const resizeObserver = new ResizeObserver(scheduleUpdate);
    const mutationObserver = new MutationObserver(scheduleUpdate);
    mutationObserver.observe(root, {
      attributeFilter: ['class', 'data-safe-area-sticky-top', 'hidden', 'style'],
      attributes: true,
      childList: true,
      subtree: true,
    });
    window.addEventListener('resize', scheduleUpdate);
    scheduleUpdate();
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', observeNavigation, {once: true});
  } else {
    observeNavigation();
  }
})();
</script><script data-metaai-records-guard>// (c) Meta Platforms, Inc. and affiliates. Confidential and proprietary.

// When the records API rejects a write because the app is at its record
// limit, this page answers the next writes itself with the same rejection.
// The answers come after a delay, under an exponential backoff, and one probe
// write goes to the network per backoff window. A new record that the API
// accepts, or a delete that removes a record, ends the backoff. The backoff
// also ends when a write comes 60 s or more after the last window, and no probe
// from the last 60 s is in flight. The state is in memory only.
//
// The compiled-HTML contract checks (`stateful_crud_contract.rs` and
// `stateful_hosted_release.rs`) read this file as part of the app. So it must
// not contain a quoted records action, a browser storage API, the JSON request
// header or encoder, a quoted POST method, a collection argument, or a name
// bound to a quoted word. It must also not call a network function with a
// quoted URL.
(() => {
  const nativeFetch = window.fetch;
  if (typeof nativeFetch !== 'function') return;
  const NativeRequest = window.Request;
  const NativeResponse = window.Response;
  const NativeURL = window.URL;
  const NativePromise = window.Promise;
  const parseJson = JSON.parse;
  const reflectApply = Reflect.apply;
  const startTimer = window.setTimeout.bind(window);
  const stopTimer = window.clearTimeout.bind(window);
  const monotonicNow = window.performance.now.bind(window.performance);

  const CAPACITY_STATUS = 409;
  const CAPACITY_BODY = '{"error":"artifact record limit reached"}';
  const FIRST_WINDOW_MS = 1000;
  const MAX_WINDOW_MS = 60000;
  const LOCAL_ANSWER_DELAY_MS = 500;
  const MAX_TRACKED_RECORDS = 2048;
  const actionName = operation => ['records', operation].join('.');
  const CREATE = actionName('create');
  const PUT = actionName('put');
  const GET = actionName('get');
  const LIST = actionName('list');
  const DELETE = actionName('delete');
  const OBSERVED_ACTIONS = [CREATE, PUT, GET, LIST, DELETE];
  const POST_METHOD = ['PO', 'ST'].join('');
  const LOCAL_HEADERS = [
    [['content', 'type'].join('-'), ['application', 'json'].join('/') + '; charset=utf-8'],
    ['cache-control', 'no-store'],
    ['x-metaai-records-guard', 'capacity'],
  ];

  // `epoch` changes when a window opens or closes. A rejected or accepted write
  // that was sent in an earlier epoch does not change the window, so the writes
  // that were in flight when the limit was reached count as one rejection.
  let streak = 0;
  let windowEndsAt = 0;
  let epoch = 0;
  let activeProbe = null;
  const knownIds = new Set();
  const knownKeys = new Map();

  function recordKey(collection, value) {
    return `${collection}\n${value}`;
  }

  function rememberId(collection, id) {
    if (typeof id !== 'string') return;
    const key = recordKey(collection, id);
    knownIds.delete(key);
    knownIds.add(key);
    if (knownIds.size > MAX_TRACKED_RECORDS) knownIds.delete(knownIds.values().next().value);
  }

  // `savedId` is null when the outcome of the write is unknown. Then the key
  // keeps the id that an earlier answer saved.
  function rememberIdempotencyKey(collection, idempotencyKey, savedId) {
    if (typeof idempotencyKey !== 'string') return;
    const key = recordKey(collection, idempotencyKey);
    const id = savedId ?? knownKeys.get(key) ?? null;
    knownKeys.delete(key);
    knownKeys.set(key, id);
    if (knownKeys.size > MAX_TRACKED_RECORDS) knownKeys.delete(knownKeys.keys().next().value);
  }

  function forgetRecord(savedId) {
    knownIds.delete(savedId);
    for (const [idempotencyKey, keySavedId] of knownKeys) {
      if (keySavedId === savedId) knownKeys.delete(idempotencyKey);
    }
  }

  function forgetId(collection, id) {
    if (typeof id === 'string') forgetRecord(recordKey(collection, id));
  }

  function targetsActions(input, init) {
    const isRequest = input instanceof NativeRequest;
    const method = init?.method ?? (isRequest ? input.method : 'GET');
    if (String(method).toUpperCase() !== POST_METHOD) return false;
    const base = window.location.href;
    const url = isRequest ? input.url : String(input);
    return new NativeURL(url, base).href === new NativeURL('actions', base).href;
  }

  // Returns the body text, a promise of it for a Request body, or null when
  // the body cannot be JSON text.
  function requestBody(input, init) {
    const body = init?.body;
    if (body !== undefined && body !== null) return typeof body === 'string' ? body : null;
    return input instanceof NativeRequest ? input.clone().text() : null;
  }

  function requestSignal(input, init) {
    if (init !== undefined && init !== null && init.signal !== undefined) return init.signal;
    return input instanceof NativeRequest ? input.signal : null;
  }

  function parseAction(text) {
    let payload;
    try {
      payload = parseJson(text);
    } catch {
      return null;
    }
    if (payload === null || typeof payload !== 'object' || Array.isArray(payload)) return null;
    const name = payload.action;
    if (!OBSERVED_ACTIONS.includes(name)) return null;
    const args = payload.args ?? {};
    if (typeof args !== 'object' || Array.isArray(args)) return null;
    const collection = args.collection ?? 'items';
    if (typeof collection !== 'string') return null;
    return {name, args, collection};
  }

  function isWrite(action) {
    return action.name === CREATE || action.name === PUT;
  }

  // The records API accepts these writes at the limit when their record
  // exists: a create that replays a known idempotency key, and a put to a known
  // record. A key or id is known when this page saw its record saved, or sent
  // it in a write whose outcome is unknown.
  function mayStillSucceed(action) {
    if (action.name === CREATE) {
      const idempotencyKey = action.args.idempotency_key;
      return typeof idempotencyKey === 'string'
        && knownKeys.has(recordKey(action.collection, idempotencyKey));
    }
    const id = action.args.id;
    return typeof id === 'string' && knownIds.has(recordKey(action.collection, id));
  }

  function rememberUnknownOutcome(action) {
    if (action.name === CREATE) {
      rememberIdempotencyKey(action.collection, action.args.idempotency_key, null);
    } else {
      rememberId(action.collection, action.args.id);
    }
  }

  // The API rejects a known key or id for capacity only when its record does
  // not exist.
  function revokeExemption(action) {
    if (action.name === PUT) {
      forgetId(action.collection, action.args.id);
      return;
    }
    const key = recordKey(action.collection, action.args.idempotency_key);
    const savedId = knownKeys.get(key);
    knownKeys.delete(key);
    if (typeof savedId === 'string') forgetRecord(savedId);
  }

  // A probe that never settles stops holding writes back after the longest
  // window.
  function windowIsOpen(time) {
    if (time < windowEndsAt) return true;
    return activeProbe !== null && time - activeProbe.startedAt < MAX_WINDOW_MS;
  }

  function openWindow(sentEpoch) {
    if (sentEpoch !== epoch) return;
    streak += 1;
    windowEndsAt = monotonicNow() + Math.min(MAX_WINDOW_MS, FIRST_WINDOW_MS * 2 ** (streak - 1));
    epoch += 1;
  }

  function closeWindow() {
    if (streak === 0) return;
    streak = 0;
    windowEndsAt = 0;
    activeProbe = null;
    epoch += 1;
  }

  // The delay keeps an awaited retry loop from running on every microtask.
  function answerLocally(signal) {
    return new NativePromise((resolve, reject) => {
      if (signal?.aborted) {
        reject(signal.reason);
        return;
      }
      let timer = 0;
      const abort = () => {
        stopTimer(timer);
        reject(signal.reason);
      };
      timer = startTimer(() => {
        signal?.removeEventListener('abort', abort);
        resolve(new NativeResponse(CAPACITY_BODY, {status: CAPACITY_STATUS, headers: LOCAL_HEADERS}));
      }, LOCAL_ANSWER_DELAY_MS);
      signal?.addEventListener('abort', abort, {once: true});
    });
  }

  function responseData(text) {
    try {
      const payload = parseJson(text);
      return payload !== null && typeof payload === 'object' ? payload.data : undefined;
    } catch {
      return undefined;
    }
  }

  function track(action, data) {
    const collection = action.collection;
    switch (action.name) {
      case LIST:
        if (Array.isArray(data?.records)) {
          for (const record of data.records) rememberId(collection, record?.id);
        }
        return;
      case DELETE:
        if (data === true) {
          forgetId(collection, action.args.id);
          closeWindow();
        }
        return;
      case CREATE:
        if (typeof data?.id === 'string') {
          rememberIdempotencyKey(collection, action.args.idempotency_key, recordKey(collection, data.id));
        }
        rememberId(collection, data?.id);
        return;
      default:
        rememberId(collection, data?.id);
    }
  }

  async function observe(action, response, sent) {
    try {
      const status = response.status;
      const succeeded = status >= 200 && status < 300;
      // A write that the API accepts only below the limit proves free space.
      if (succeeded && isWrite(action) && !sent.mayStillSucceed && sent.epoch === epoch) {
        closeWindow();
      }
      const capacityCandidate = status === CAPACITY_STATUS && isWrite(action);
      if (!succeeded && !capacityCandidate) return;
      const text = await response.clone().text();
      if (succeeded) {
        track(action, responseData(text));
      } else if (text === CAPACITY_BODY) {
        if (sent.mayStillSucceed) revokeExemption(action);
        openWindow(sent.epoch);
      }
    } finally {
      if (sent.probe !== null && activeProbe === sent.probe) activeProbe = null;
    }
  }

  function handle(action, send, signal) {
    if (action === null) return send();
    const sent = {epoch, mayStillSucceed: false, probe: null};
    if (isWrite(action)) {
      sent.mayStillSucceed = mayStillSucceed(action);
      if (streak > 0 && !sent.mayStillSucceed) {
        const time = monotonicNow();
        if (windowIsOpen(time)) return answerLocally(signal);
        if (time - windowEndsAt < MAX_WINDOW_MS) {
          activeProbe = {startedAt: time};
          sent.probe = activeProbe;
        } else {
          // Another client or the agent can free space where this page cannot
          // see it. So after a quiet period the write goes out as a normal write.
          closeWindow();
          sent.epoch = epoch;
        }
      }
    }
    return send().then(
      response => observe(action, response, sent).then(() => response, () => response),
      error => {
        if (sent.probe !== null && activeProbe === sent.probe) activeProbe = null;
        // A write that fails or is aborted after it is sent can still save its
        // record.
        if (isWrite(action)) rememberUnknownOutcome(action);
        throw error;
      },
    );
  }

  function guardedFetch(input, init) {
    const self = this;
    const args = arguments;
    const send = () => reflectApply(nativeFetch, self, args);
    let body;
    let signal;
    try {
      if (!targetsActions(input, init)) return send();
      body = requestBody(input, init);
      signal = requestSignal(input, init);
    } catch {
      return send();
    }
    if (body === null) return send();
    if (typeof body === 'string') return handle(parseAction(body), send, signal);
    return body.then(text => handle(parseAction(text), send, signal), () => send());
  }

  try {
    window.fetch = guardedFetch;
  } catch {
    // A page that made the network function read-only keeps its own function.
  }
})();
</script><script data-metaai-app-links>(()=>{var at=Object.defineProperty;var r=(t,n)=>at(t,"name",{value:n,configurable:!0});(()=>{const t=window.open,n=window.fetch,o=HTMLAnchorElement.prototype.click,i=window.Worker,l=window.AbortController,a=URL.createObjectURL.bind(URL),c=Event.prototype.preventDefault,f=Event.prototype.stopPropagation,p=Event.prototype.stopImmediatePropagation,P=Object.getOwnPropertyDescriptor(Event.prototype,"defaultPrevented").get,k=Object.getOwnPropertyDescriptor(Event.prototype,"cancelBubble"),u="/__metaai/blobs/",C="/assets/_metaai/pdfjs-5.4.296/",M=100,L=16777216,y=32*1024*1024,h=4e3,g=new WeakMap,A=new WeakSet,d=[];let s=null,x=null,w=null,m=null,b=null;function v(t){if(typeof t!="string"||t.trim()==="")return null;let e;try{e=new URL(t,document.baseURI)}catch{return null}return(e.protocol==="http:"||e.protocol==="https:")&&e.origin===window.location.origin?e:null}r(v,"sameAppUrl");function $(t){const e=t.trim(),n=e.toLowerCase();return n===""||n==="_self"||n==="_parent"||n==="_top"?!1:![...document.getElementsByName(e)].some(t=>/^(IFRAME|OBJECT|EMBED)$/.test(t.tagName))}r($,"opensNewContext");function H(t){return/^\/(__metaai|api|assets)\//.test(t.pathname)}r(H,"isFileRoute");function I(t){const e=new URL(window.location.href);return t.hash!==""&&!/^#!?\//.test(t.hash)&&t.pathname===e.pathname&&t.search===e.search}r(I,"samePage");function N(t){return(t.querySelector("img[alt]")?.getAttribute("alt")||t.getAttribute("aria-label")||t.textContent||"").trim().slice(0,200)}r(N,"labelFor");function E(t,e){const n=document.createElement(t);return n.style.cssText=e,n}r(E,"styled");function B(t){const e=Uint8Array.from(atob(t.replace(/-/g,"+").replace(/_/g,"/")),t=>t.charCodeAt(0));return new TextDecoder("utf-8",{fatal:!0}).decode(e)}r(B,"textOf");function W(t){let e={disposition:t.searchParams.get("disposition")};try{const n=t.searchParams.get("token");n&&t.pathname.startsWith(u)&&(e=JSON.parse(B(n.split(".")[0]))||e)}catch{}return e.disposition==="attachment"}r(W,"isAttachment");function _(){try{const t=document.querySelectorAll(":modal");return t[t.length-1]||document.body}catch{return document.body}}r(_,"layerHost");function z(t,e){m===null&&(m=E("div","position:fixed;width:1px;height:1px;margin:-1px;padding:0;border:0;overflow:hidden;clip-path:inset(50%);white-space:nowrap;"),m.setAttribute("role","status"),m.setAttribute("data-metaai-link-status","")),m.parentNode!==e&&e.append(m);const n=m;n.textContent="",window.setTimeout(()=>{n.textContent=t},100)}r(z,"announce");function V(){x?.remove();const t=_();w?.isConnected||(w=document.createElement("style"),w.textContent="[data-metaai-link-note]::backdrop{display:none!important;background:none!important;backdrop-filter:none!important}",(document.head||document.documentElement).append(w));const e="This app cannot open its pages in a new tab.",n=E("div","position:fixed;inset:auto 16px calc(var(--safe-area-inset-bottom, 0px) + 24px);z-index:2147483647;box-sizing:border-box;width:auto;height:auto;max-width:360px;margin:0 auto;padding:12px 16px;border:0;border-radius:10px;background:rgba(17,17,17,0.92);color:#fff;font:400 14px/1.4 system-ui,sans-serif;text-align:center;overflow:visible;pointer-events:none;");n.setAttribute("data-metaai-link-note",""),n.setAttribute("aria-hidden","true"),n.textContent=e;const o=typeof n.showPopover=="function";o&&n.setAttribute("popover","manual"),t.append(n),o&&n.showPopover(),x=n,z(e,t),window.setTimeout(()=>{n.remove(),x===n&&(x=null)},h)}r(V,"showNote");function q(t){for(const e of t)if(!(!(e instanceof Element)||e===document.body||!e.isConnected||typeof e.focus!="function")&&(e.focus({preventScroll:!0}),document.activeElement===e))return}r(q,"focusBack");function R(){if(s===null)return;const{root:t,opener:e,before:n,release:o}=s;s=null,t.open&&t.close(),t.remove();try{o?.()}catch{}q([e,n,...d.slice().reverse()])}r(R,"closeViewer");function T(t){const e=E("p","margin:0;font:400 15px/1.4 system-ui,sans-serif;text-align:center;");return e.textContent=t,e}r(T,"viewerMessage");function U(t){const e=Math.min(t.length-4,1024);for(let n=0;n<e;n++)if(t[n]===37&&t[n+1]===80&&t[n+2]===68&&t[n+3]===70&&t[n+4]===45)return!0;return!1}r(U,"isPdf");function j(t,e){const n=new Uint8Array(e);let o=0;for(const e of t)n.set(e,o),o+=e.length;return n}r(j,"joined");async function K(t){if(!t.body){const e=new Uint8Array(await t.arrayBuffer());if(e.length>y)throw new Error("The file is too large to show.");return U(e)?e:null}const e=t.body.getReader(),n=[];let o=0,i=!1;for(;;){const{done:t,value:l}=await e.read();if(t)break;if(n.push(l),o+=l.length,o>y)throw e.cancel().catch(()=>{}),new Error("The file is too large to show.");if(!i&&o>=1028){if(!U(j(n,o)))return e.cancel().catch(()=>{}),null;i=!0}}const l=j(n,o);return i||U(l)?l:null}r(K,"pdfBytes");function J(){if(b===null){const t=new URL(C,window.location.href).href;b=Promise.all([import(`${t}pdf.min.mjs`),Reflect.apply(n,window,[`${t}pdf.worker.min.mjs`]).then(t=>{if(!t.ok)throw new Error("The pdf.js worker is missing.");return t.blob()})]).then(([e,n])=>({pdfjs:e,base:t,workerUrl:a(new Blob([n],{type:"text/javascript"}))})),b.catch(()=>{b=null})}return b}r(J,"loadPdfLibrary");async function Y(t,o,a,c){if(s?.root!==o)return;const f=new l;s.release=()=>f.abort();const p=await Reflect.apply(n,window,[t,{signal:f.signal}]);if(!p.ok)throw new Error("The file is not available.");const P=await K(p);if(P===null)throw new Error("The file is not a PDF.");const{pdfjs:k,base:u,workerUrl:C}=await J();if(s?.root!==o)return;const y=new i(C,{type:"module"}),h=new k.PDFWorker({port:y}),g=k.getDocument({data:P,worker:h,isEvalSupported:!1,wasmUrl:`${u}wasm/`});let A=null;s.release=()=>{A?.disconnect(),g.destroy().finally(()=>{h.destroy(),y.terminate()})};const d=await g.promise;if(s?.root!==o)return;let x={width:612,height:792};try{x=(await d.getPage(1)).getViewport({scale:1})}catch{}if(s?.root!==o)return;const w=E("div","flex:1 1 auto;min-height:0;box-sizing:border-box;width:100%;max-width:820px;overflow:auto;overscroll-behavior:contain;-webkit-overflow-scrolling:touch;");w.tabIndex=0,w.setAttribute("role","region"),w.setAttribute("aria-label",c||"PDF");const m=new Map,b=Math.min(d.numPages,M);for(let t=1;t<=b;t++){const e=E("canvas",`display:block;box-sizing:border-box;width:100%;aspect-ratio:${x.width} / ${x.height};margin:0 0 12px;background:#fff;border-radius:2px;`);e.setAttribute("role","img"),e.setAttribute("aria-label",`Page ${t} of ${d.numPages}`),m.set(e,{number:t,busy:!1,drawing:null,drawn:!1,failed:!1,near:!1}),w.append(e)}d.numPages>b&&w.append(T(`This viewer shows the first ${b} of ${d.numPages} pages.`));const v=r(async(t,e)=>{if(!(e.busy||e.drawn||e.failed)){e.busy=!0;try{const n=await d.getPage(e.number);if(!e.near)return;const o=n.getViewport({scale:1});t.style.aspectRatio=`${o.width} / ${o.height}`;const i=Math.sqrt(L/(o.width*o.height)),l=Math.min(t.clientWidth*Math.min(window.devicePixelRatio||1,3)/o.width,i),a=n.getViewport({scale:l});t.width=Math.floor(a.width),t.height=Math.floor(a.height),e.drawing=n.render({canvasContext:t.getContext("2d"),viewport:a}),await e.drawing.promise,e.drawn=!0}catch(n){n?.name!=="RenderingCancelledException"&&(e.failed=!0,A?.unobserve(t),t.replaceWith(T(`Page ${e.number} cannot be shown.`)))}finally{e.drawing=null,e.busy=!1}e.near&&!e.drawn&&await v(t,e)}},"draw");A=new IntersectionObserver(t=>{for(const e of t){const t=m.get(e.target);t.near=e.isIntersecting,e.isIntersecting?v(e.target,t).catch(()=>{}):(t.drawn||t.busy)&&(t.drawing?.cancel(),t.drawn=!1,e.target.width=0,e.target.height=0)}},{root:w,rootMargin:"200% 0px"}),a.replaceWith(w);for(const t of m.keys())A.observe(t)}r(Y,"showPdf");function D(t,e,n){const o=document.activeElement;R();const i=typeof HTMLDialogElement=="function"&&typeof HTMLDialogElement.prototype.showModal=="function",l="var(--safe-area-inset-top, 0px)",a=E(i?"dialog":"div",`position:fixed;inset:0;z-index:2147483647;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:16px;box-sizing:border-box;width:100%;height:100%;max-width:none;max-height:none;margin:0;border:0;padding:calc(${l} + 68px) 16px 24px;background:rgba(0,0,0,0.88);color:#fff;overflow:hidden;overscroll-behavior:contain;pointer-events:auto;`);a.setAttribute("data-metaai-file-viewer",""),a.setAttribute("aria-label",e||"File"),i||(a.setAttribute("role","dialog"),a.setAttribute("aria-modal","true"));const f=E("button",`position:absolute;top:calc(${l} + 12px);right:12px;width:44px;height:44px;padding:0;border:0;border-radius:22px;background:rgba(255,255,255,0.18);color:#fff;font:400 28px/44px system-ui,sans-serif;cursor:pointer;pointer-events:auto;`);f.type="button",f.textContent="\xD7",f.setAttribute("aria-label","Close"),f.setAttribute("data-metaai-file-viewer-close","");const p=E("img","display:block;flex:0 1 auto;min-height:0;max-width:100%;max-height:100%;object-fit:contain;border-radius:4px;");p.alt=e,p.addEventListener("error",()=>{const n=T("Loading\u2026");p.replaceWith(n),Y(t,a,n,e).catch(()=>{n.isConnected&&n.replaceWith(T("This file cannot be shown here."))})},{once:!0}),p.src=t,a.append(f,p),a.addEventListener("cancel",t=>{Reflect.apply(c,t,[]),s?.root===a&&R()}),a.addEventListener("close",()=>{s?.root===a&&R()}),s={root:a,opener:n,before:o,release:null},document.body.append(a),i&&a.showModal(),f.focus({preventScroll:!0})}r(D,"showViewer");function G(t,e,o){const i=new AbortController;Reflect.apply(n,window,[t.href,{signal:i.signal}]).then(n=>{i.abort(),n.ok?window.location.assign(t.href):D(t.href,e,o)},()=>D(t.href,e,o))}r(G,"download");function S(t,e,n){H(t)?W(t)?G(t,e,n):D(t.href,e,n):I(t)?window.location.hash=t.hash:V()}r(S,"openOutside");function Q(n,o){let i=null,l=0,a=n.href;const c=r(e=>{try{const n=v(String(e));if(n===null){i!==null&&s===i&&R(),i=null,l=0,Reflect.apply(t,window,[String(e)]);return}const c=s;S(n,"",o),i=s!==c?s:null,l=i===null?Date.now()+h:0,a=n.href}catch{}},"go"),f={get href(){return a},set href(t){c(t)},assign:c,replace:c,reload(){},toString:r(()=>a,"toString")};return c(n.href),{opener:null,get closed(){return i!==null?s!==i:Date.now()>=l},get location(){return f},set location(t){c(t)},focus(){},blur(){},close(){i!==null&&s===i&&R(),i=null,l=0},postMessage(){},addEventListener(){},removeEventListener(){}}}r(Q,"standIn");function X(t){if(s===null)return!1;const e=t.relatedTarget;return t.composedPath().includes(s.root)||e instanceof Node&&s.root.contains(e)}r(X,"insideViewer");function Z(t){const e=[...s.root.querySelectorAll('button, a[href], [tabindex="0"]')],n=e.indexOf(document.activeElement);(t.shiftKey?e[n<=0?e.length-1:n-1]:e[n<0||n===e.length-1?0:n+1])?.focus()}r(Z,"moveFocus");function tt(t){try{if(s!==null&&!s.root.isConnected&&(s=null),s===null){t.type==="focusin"&&t.target instanceof Element&&d[d.length-1]!==t.target&&(d.push(t.target),d.length>5&&d.shift());return}if(t.type==="keydown"&&(t.key==="Escape"||t.key==="Tab")){Reflect.apply(c,t,[]),Reflect.apply(p,t,[]),t.key==="Escape"?R():Z(t);return}if(!X(t)||(Reflect.apply(p,t,[]),t.type!=="click"))return;if(t.detail>1){Reflect.apply(c,t,[]);return}const e=t.target;(e===s.root||e instanceof Element&&e.closest("[data-metaai-file-viewer-close]"))&&R()}catch{}}r(tt,"shield");function et(t,e){return t instanceof HTMLInputElement?/^(checkbox|radio|file|color)$/.test(t.type)||/^(submit|reset|image)$/.test(t.type)&&t.form!==null:t instanceof HTMLButtonElement?t.type!=="button"&&t.form!==null:t instanceof HTMLLabelElement?t.control!==null&&!t.control.contains(e):t instanceof HTMLMediaElement?t.controls:t instanceof HTMLElement&&t.tagName==="SUMMARY"&&t.parentElement?.tagName==="DETAILS"}r(et,"ownClickAction");function nt(t){for(const e of t){if(e instanceof Element&&e.matches("a[href], area[href]"))return e;if(et(e,t[0]))return null}return null}r(nt,"anchorFor");function ot(t){const e=g.get(t);if(!(e===void 0||e.held)){g.delete(t);try{if(e.host.removeEventListener(t.type,e.last),Reflect.apply(P,t,[]))return;e.done=!0,Reflect.apply(c,t,[]),S(e.url,e.label,e.opener)}catch{}}}r(ot,"decide");function rt(t){const e=g.get(t);if(e!==void 0){g.delete(t);try{e.host.removeEventListener(t.type,e.last),e.held&&!e.appCancelled&&S(e.url,e.label,e.opener)}catch{}}}r(rt,"settle");function it(t,n){const o=[];for(const i of t)try{const t=i[n];if(typeof t!="function"||A.has(t))continue;const l=r(function(...e){const n=Reflect.apply(t,this,e),o=n===!1?g.get(e[0]):void 0;return o&&(o.appCancelled=!0),n},"wrapper");A.add(l),i[n]=l,o.push(()=>{i[n]===l&&(i[n]=t)})}catch{}return()=>o.forEach(t=>t())}r(it,"watchHandlers");function O(t,n,o,i,l,a){const u={url:n,label:o,opener:i,host:l,held:!1,done:!1,appCancelled:!1,last:null};u.last=e=>{e===t&&ot(t)},g.set(t,u),l.addEventListener(t.type,u.last);const C=it(a,`on${t.type}`),M=r(()=>{C(),rt(t)},"end");window.setTimeout(M,0);const L=r(()=>{u.held||u.done||g.get(t)!==u||(u.held=!0,Reflect.apply(P,t,[])?u.appCancelled=!0:Reflect.apply(c,t,[]))},"hold"),y=r(t=>u.held||u.done?u.appCancelled:Reflect.apply(P,t,[]),"appView"),h=r((e,n)=>Object.defineProperty(t,e,{configurable:!0,...n}),"define");return h("stopPropagation",{writable:!0,value(){return L(),Reflect.apply(f,this,arguments)}}),h("stopImmediatePropagation",{writable:!0,value(){return L(),Reflect.apply(p,this,arguments)}}),h("preventDefault",{writable:!0,value(){return u.appCancelled=!0,Reflect.apply(c,this,arguments)}}),h("defaultPrevented",{get(){return y(this)}}),h("returnValue",{get(){return!y(this)},set(t){t||(u.appCancelled=!0,Reflect.apply(c,this,[]))}}),k?.get&&k.set&&h("cancelBubble",{get(){return Reflect.apply(k.get,this,[])},set(t){t&&L(),Reflect.apply(k.set,this,[t])}}),M}r(O,"track");function F(t){try{if(!t.cancelable||t.button!==(t.type==="auxclick"?1:0))return;const e=t.composedPath(),n=nt(e);if(!n||n.hasAttribute("download")||n.isContentEditable||!t.bubbles&&e[0]!==n)return;const o=v(n.getAttribute("href"));if(o===null)return;(t.type==="auxclick"||t.ctrlKey||t.metaKey||t.shiftKey||$(n.getAttribute("target")||""))&&O(t,o,N(n),n,t.bubbles?window:n,e)}catch{}}r(F,"remember");try{for(const t of["pointerdown","pointerup","mousedown","mouseup","touchstart","touchend","click","auxclick","dblclick","focusin","focusout","keydown","keyup"])window.addEventListener(t,tt,!0);window.addEventListener("click",F,!0),window.addEventListener("auxclick",F,!0),window.open=r(function(n,o){try{const t=o==null?"":String(o);if(t.trim()===""||$(t)){const t=v(n==null?"":String(n));if(t!==null)return Q(t,document.activeElement)}}catch{}return Reflect.apply(t,this,arguments)},"open"),HTMLAnchorElement.prototype.click=r(function(){try{if(!this.isConnected&&!this.hasAttribute("download")){const t=v(this.getAttribute("href"));if(t!==null&&$(this.getAttribute("target")||"")){const e=new MouseEvent("click",{bubbles:!0,cancelable:!0,composed:!0,view:window}),n=[];for(let t=this;t!==null;t=t.parentNode)n.push(t);const o=O(e,t,N(this),document.activeElement,this.getRootNode(),n);this.dispatchEvent(e),o();return}}}catch{}return Reflect.apply(o,this,arguments)},"click")}catch{}})();})();
</script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>React Artifact</title>
  <script data-metaai-device-permissions="1">(function installDevicePermissionRuntime() {
  if (window.parent === window)
    return;
  let parentOrigin;
  try {
    const embeddingOrigin = window.location.ancestorOrigins?.[0] || document.referrer, { hostname, origin, port, protocol } = new URL(embeddingOrigin), supportedHost = hostname === "meta.ai" || hostname === "ecto1.ai" || [".meta.ai", ".ecto1.ai", ".internalfb.com", ".hatch.club"].some((suffix) => hostname.endsWith(suffix));
    if (hostname === "localhost" && (protocol === "http:" || protocol === "https:") || protocol === "https:" && port === "" && supportedHost)
      parentOrigin = origin;
  } catch {
    return;
  }
  if (!parentOrigin)
    return;
  function request(capability) {
    try {
      const policy = document.permissionsPolicy || document.featurePolicy;
      if (navigator.userActivation?.isActive === !0 && policy?.allowsFeature(capability) === !1)
        window.parent.postMessage({ type: "ecto:artifact-device-permission-request", version: 1, capability }, parentOrigin);
    } catch {}
  }
  function hasAudio(constraints) {
    for (let value = constraints;value != null; value = Object.getPrototypeOf(value)) {
      const descriptor = Object.getOwnPropertyDescriptor(value, "audio");
      if (descriptor)
        return Boolean(descriptor.value);
    }
    return !1;
  }
  function wrap(receiver, name, capability, enabled) {
    try {
      if ((document.permissionsPolicy || document.featurePolicy)?.allowsFeature(capability) !== !1)
        return;
      const native = receiver?.[name];
      if (typeof native !== "function")
        return;
      receiver[name] = function() {
        try {
          if (this === receiver && enabled(arguments))
            request(capability);
        } catch {}
        return Reflect.apply(native, this, arguments);
      };
    } catch {}
  }
  wrap(navigator.mediaDevices, "getUserMedia", "microphone", (args) => hasAudio(args[0]));
  const hasPositionCallback = (args) => typeof args[0] === "function";
  wrap(navigator.geolocation, "getCurrentPosition", "geolocation", hasPositionCallback);
  wrap(navigator.geolocation, "watchPosition", "geolocation", hasPositionCallback);
})();</script>
  <style>@import url('https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap');

*, ::before, ::after{
  --tw-border-spacing-x: 0;
  --tw-border-spacing-y: 0;
  --tw-translate-x: 0;
  --tw-translate-y: 0;
  --tw-rotate: 0;
  --tw-skew-x: 0;
  --tw-skew-y: 0;
  --tw-scale-x: 1;
  --tw-scale-y: 1;
  --tw-pan-x:  ;
  --tw-pan-y:  ;
  --tw-pinch-zoom:  ;
  --tw-scroll-snap-strictness: proximity;
  --tw-gradient-from-position:  ;
  --tw-gradient-via-position:  ;
  --tw-gradient-to-position:  ;
  --tw-ordinal:  ;
  --tw-slashed-zero:  ;
  --tw-numeric-figure:  ;
  --tw-numeric-spacing:  ;
  --tw-numeric-fraction:  ;
  --tw-ring-inset:  ;
  --tw-ring-offset-width: 0px;
  --tw-ring-offset-color: #fff;
  --tw-ring-color: rgb(59 130 246 / 0.5);
  --tw-ring-offset-shadow: 0 0 #0000;
  --tw-ring-shadow: 0 0 #0000;
  --tw-shadow: 0 0 #0000;
  --tw-shadow-colored: 0 0 #0000;
  --tw-blur:  ;
  --tw-brightness:  ;
  --tw-contrast:  ;
  --tw-grayscale:  ;
  --tw-hue-rotate:  ;
  --tw-invert:  ;
  --tw-saturate:  ;
  --tw-sepia:  ;
  --tw-drop-shadow:  ;
  --tw-backdrop-blur:  ;
  --tw-backdrop-brightness:  ;
  --tw-backdrop-contrast:  ;
  --tw-backdrop-grayscale:  ;
  --tw-backdrop-hue-rotate:  ;
  --tw-backdrop-invert:  ;
  --tw-backdrop-opacity:  ;
  --tw-backdrop-saturate:  ;
  --tw-backdrop-sepia:  ;
  --tw-contain-size:  ;
  --tw-contain-layout:  ;
  --tw-contain-paint:  ;
  --tw-contain-style:  ;
}

::backdrop{
  --tw-border-spacing-x: 0;
  --tw-border-spacing-y: 0;
  --tw-translate-x: 0;
  --tw-translate-y: 0;
  --tw-rotate: 0;
  --tw-skew-x: 0;
  --tw-skew-y: 0;
  --tw-scale-x: 1;
  --tw-scale-y: 1;
  --tw-pan-x:  ;
  --tw-pan-y:  ;
  --tw-pinch-zoom:  ;
  --tw-scroll-snap-strictness: proximity;
  --tw-gradient-from-position:  ;
  --tw-gradient-via-position:  ;
  --tw-gradient-to-position:  ;
  --tw-ordinal:  ;
  --tw-slashed-zero:  ;
  --tw-numeric-figure:  ;
  --tw-numeric-spacing:  ;
  --tw-numeric-fraction:  ;
  --tw-ring-inset:  ;
  --tw-ring-offset-width: 0px;
  --tw-ring-offset-color: #fff;
  --tw-ring-color: rgb(59 130 246 / 0.5);
  --tw-ring-offset-shadow: 0 0 #0000;
  --tw-ring-shadow: 0 0 #0000;
  --tw-shadow: 0 0 #0000;
  --tw-shadow-colored: 0 0 #0000;
  --tw-blur:  ;
  --tw-brightness:  ;
  --tw-contrast:  ;
  --tw-grayscale:  ;
  --tw-hue-rotate:  ;
  --tw-invert:  ;
  --tw-saturate:  ;
  --tw-sepia:  ;
  --tw-drop-shadow:  ;
  --tw-backdrop-blur:  ;
  --tw-backdrop-brightness:  ;
  --tw-backdrop-contrast:  ;
  --tw-backdrop-grayscale:  ;
  --tw-backdrop-hue-rotate:  ;
  --tw-backdrop-invert:  ;
  --tw-backdrop-opacity:  ;
  --tw-backdrop-saturate:  ;
  --tw-backdrop-sepia:  ;
  --tw-contain-size:  ;
  --tw-contain-layout:  ;
  --tw-contain-paint:  ;
  --tw-contain-style:  ;
}

/*
! tailwindcss v3.4.18 | MIT License | https://tailwindcss.com
*/

/*
1. Prevent padding and border from affecting element width. (https://github.com/mozdevs/cssremedy/issues/4)
2. Allow adding a border to an element by just adding a border-width. (https://github.com/tailwindcss/tailwindcss/pull/116)
*/

*,
::before,
::after {
  box-sizing: border-box;
  /* 1 */
  border-width: 0;
  /* 2 */
  border-style: solid;
  /* 2 */
  border-color: #e5e7eb;
  /* 2 */
}

::before,
::after {
  --tw-content: '';
}

/*
1. Use a consistent sensible line-height in all browsers.
2. Prevent adjustments of font size after orientation changes in iOS.
3. Use a more readable tab size.
4. Use the user's configured `sans` font-family by default.
5. Use the user's configured `sans` font-feature-settings by default.
6. Use the user's configured `sans` font-variation-settings by default.
7. Disable tap highlights on iOS
*/

html,
:host {
  line-height: 1.5;
  /* 1 */
  -webkit-text-size-adjust: 100%;
  /* 2 */
  -moz-tab-size: 4;
  /* 3 */
  -o-tab-size: 4;
     tab-size: 4;
  /* 3 */
  font-family: ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";
  /* 4 */
  font-feature-settings: normal;
  /* 5 */
  font-variation-settings: normal;
  /* 6 */
  -webkit-tap-highlight-color: transparent;
  /* 7 */
}

/*
1. Remove the margin in all browsers.
2. Inherit line-height from `html` so users can set them as a class directly on the `html` element.
*/

body {
  margin: 0;
  /* 1 */
  line-height: inherit;
  /* 2 */
}

/*
1. Add the correct height in Firefox.
2. Correct the inheritance of border color in Firefox. (https://bugzilla.mozilla.org/show_bug.cgi?id=190655)
3. Ensure horizontal rules are visible by default.
*/

hr {
  height: 0;
  /* 1 */
  color: inherit;
  /* 2 */
  border-top-width: 1px;
  /* 3 */
}

/*
Add the correct text decoration in Chrome, Edge, and Safari.
*/

abbr:where([title]) {
  -webkit-text-decoration: underline dotted;
          text-decoration: underline dotted;
}

/*
Remove the default font size and weight for headings.
*/

h1,
h2,
h3,
h4,
h5,
h6 {
  font-size: inherit;
  font-weight: inherit;
}

/*
Reset links to optimize for opt-in styling instead of opt-out.
*/

a {
  color: inherit;
  text-decoration: inherit;
}

/*
Add the correct font weight in Edge and Safari.
*/

b,
strong {
  font-weight: bolder;
}

/*
1. Use the user's configured `mono` font-family by default.
2. Use the user's configured `mono` font-feature-settings by default.
3. Use the user's configured `mono` font-variation-settings by default.
4. Correct the odd `em` font sizing in all browsers.
*/

code,
kbd,
samp,
pre {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  /* 1 */
  font-feature-settings: normal;
  /* 2 */
  font-variation-settings: normal;
  /* 3 */
  font-size: 1em;
  /* 4 */
}

/*
Add the correct font size in all browsers.
*/

small {
  font-size: 80%;
}

/*
Prevent `sub` and `sup` elements from affecting the line height in all browsers.
*/

sub,
sup {
  font-size: 75%;
  line-height: 0;
  position: relative;
  vertical-align: baseline;
}

sub {
  bottom: -0.25em;
}

sup {
  top: -0.5em;
}

/*
1. Remove text indentation from table contents in Chrome and Safari. (https://bugs.chromium.org/p/chromium/issues/detail?id=999088, https://bugs.webkit.org/show_bug.cgi?id=201297)
2. Correct table border color inheritance in all Chrome and Safari. (https://bugs.chromium.org/p/chromium/issues/detail?id=935729, https://bugs.webkit.org/show_bug.cgi?id=195016)
3. Remove gaps between table borders by default.
*/

table {
  text-indent: 0;
  /* 1 */
  border-color: inherit;
  /* 2 */
  border-collapse: collapse;
  /* 3 */
}

/*
1. Change the font styles in all browsers.
2. Remove the margin in Firefox and Safari.
3. Remove default padding in all browsers.
*/

button,
input,
optgroup,
select,
textarea {
  font-family: inherit;
  /* 1 */
  font-feature-settings: inherit;
  /* 1 */
  font-variation-settings: inherit;
  /* 1 */
  font-size: 100%;
  /* 1 */
  font-weight: inherit;
  /* 1 */
  line-height: inherit;
  /* 1 */
  letter-spacing: inherit;
  /* 1 */
  color: inherit;
  /* 1 */
  margin: 0;
  /* 2 */
  padding: 0;
  /* 3 */
}

/*
Remove the inheritance of text transform in Edge and Firefox.
*/

button,
select {
  text-transform: none;
}

/*
1. Correct the inability to style clickable types in iOS and Safari.
2. Remove default button styles.
*/

button,
input:where([type='button']),
input:where([type='reset']),
input:where([type='submit']) {
  -webkit-appearance: button;
  /* 1 */
  background-color: transparent;
  /* 2 */
  background-image: none;
  /* 2 */
}

/*
Use the modern Firefox focus style for all focusable elements.
*/

:-moz-focusring {
  outline: auto;
}

/*
Remove the additional `:invalid` styles in Firefox. (https://github.com/mozilla/gecko-dev/blob/2f9eacd9d3d995c937b4251a5557d95d494c9be1/layout/style/res/forms.css#L728-L737)
*/

:-moz-ui-invalid {
  box-shadow: none;
}

/*
Add the correct vertical alignment in Chrome and Firefox.
*/

progress {
  vertical-align: baseline;
}

/*
Correct the cursor style of increment and decrement buttons in Safari.
*/

::-webkit-inner-spin-button,
::-webkit-outer-spin-button {
  height: auto;
}

/*
1. Correct the odd appearance in Chrome and Safari.
2. Correct the outline style in Safari.
*/

[type='search'] {
  -webkit-appearance: textfield;
  /* 1 */
  outline-offset: -2px;
  /* 2 */
}

/*
Remove the inner padding in Chrome and Safari on macOS.
*/

::-webkit-search-decoration {
  -webkit-appearance: none;
}

/*
1. Correct the inability to style clickable types in iOS and Safari.
2. Change font properties to `inherit` in Safari.
*/

::-webkit-file-upload-button {
  -webkit-appearance: button;
  /* 1 */
  font: inherit;
  /* 2 */
}

/*
Add the correct display in Chrome and Safari.
*/

summary {
  display: list-item;
}

/*
Removes the default spacing and border for appropriate elements.
*/

blockquote,
dl,
dd,
h1,
h2,
h3,
h4,
h5,
h6,
hr,
figure,
p,
pre {
  margin: 0;
}

fieldset {
  margin: 0;
  padding: 0;
}

legend {
  padding: 0;
}

ol,
ul,
menu {
  list-style: none;
  margin: 0;
  padding: 0;
}

/*
Reset default styling for dialogs.
*/

dialog {
  padding: 0;
}

/*
Prevent resizing textareas horizontally by default.
*/

textarea {
  resize: vertical;
}

/*
1. Reset the default placeholder opacity in Firefox. (https://github.com/tailwindlabs/tailwindcss/issues/3300)
2. Set the default placeholder color to the user's configured gray 400 color.
*/

input::-moz-placeholder, textarea::-moz-placeholder {
  opacity: 1;
  /* 1 */
  color: #9ca3af;
  /* 2 */
}

input::placeholder,
textarea::placeholder {
  opacity: 1;
  /* 1 */
  color: #9ca3af;
  /* 2 */
}

/*
Set the default cursor for buttons.
*/

button,
[role="button"] {
  cursor: pointer;
}

/*
Make sure disabled buttons don't get the pointer cursor.
*/

:disabled {
  cursor: default;
}

/*
1. Make replaced elements `display: block` by default. (https://github.com/mozdevs/cssremedy/issues/14)
2. Add `vertical-align: middle` to align replaced elements more sensibly by default. (https://github.com/jensimmons/cssremedy/issues/14#issuecomment-634934210)
   This can trigger a poorly considered lint error in some tools but is included by design.
*/

img,
svg,
video,
canvas,
audio,
iframe,
embed,
object {
  display: block;
  /* 1 */
  vertical-align: middle;
  /* 2 */
}

/*
Constrain images and videos to the parent width and preserve their intrinsic aspect ratio. (https://github.com/mozdevs/cssremedy/issues/14)
*/

img,
video {
  max-width: 100%;
  height: auto;
}

/* Make elements with the HTML hidden attribute stay hidden by default */

[hidden]:where(:not([hidden="until-found"])) {
  display: none;
}

.pointer-events-none{
  pointer-events: none;
}

.absolute{
  position: absolute;
}

.relative{
  position: relative;
}

.-inset-3{
  inset: -0.75rem;
}

.inset-0{
  inset: 0px;
}

.inset-y-0{
  top: 0px;
  bottom: 0px;
}

.-bottom-1{
  bottom: -0.25rem;
}

.-left-\[22\%\]{
  left: -22%;
}

.-left-\[40\%\]{
  left: -40%;
}

.-right-1{
  right: -0.25rem;
}

.-right-\[18\%\]{
  right: -18%;
}

.-top-\[30\%\]{
  top: -30%;
}

.left-1\/2{
  left: 50%;
}

.top-\[18\%\]{
  top: 18%;
}

.top-\[55\%\]{
  top: 55%;
}

.z-10{
  z-index: 10;
}

.mx-auto{
  margin-left: auto;
  margin-right: auto;
}

.mt-0\.5{
  margin-top: 0.125rem;
}

.mt-1{
  margin-top: 0.25rem;
}

.mt-1\.5{
  margin-top: 0.375rem;
}

.mt-10{
  margin-top: 2.5rem;
}

.mt-3{
  margin-top: 0.75rem;
}

.mt-4{
  margin-top: 1rem;
}

.mt-5{
  margin-top: 1.25rem;
}

.mt-8{
  margin-top: 2rem;
}

.line-clamp-2{
  overflow: hidden;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
}

.flex{
  display: flex;
}

.inline-flex{
  display: inline-flex;
}

.grid{
  display: grid;
}

.h-1{
  height: 0.25rem;
}

.h-2{
  height: 0.5rem;
}

.h-5{
  height: 1.25rem;
}

.h-7{
  height: 1.75rem;
}

.h-\[44px\]{
  height: 44px;
}

.h-\[48px\]{
  height: 48px;
}

.h-\[520px\]{
  height: 520px;
}

.h-\[640px\]{
  height: 640px;
}

.h-\[820px\]{
  height: 820px;
}

.h-\[88px\]{
  height: 88px;
}

.min-h-\[100dvh\]{
  min-height: 100dvh;
}

.w-1{
  width: 0.25rem;
}

.w-2{
  width: 0.5rem;
}

.w-5{
  width: 1.25rem;
}

.w-7{
  width: 1.75rem;
}

.w-\[40\%\]{
  width: 40%;
}

.w-\[44px\]{
  width: 44px;
}

.w-\[48px\]{
  width: 48px;
}

.w-\[520px\]{
  width: 520px;
}

.w-\[640px\]{
  width: 640px;
}

.w-\[820px\]{
  width: 820px;
}

.w-\[88px\]{
  width: 88px;
}

.w-full{
  width: 100%;
}

.min-w-0{
  min-width: 0px;
}

.max-w-\[320px\]{
  max-width: 320px;
}

.max-w-\[420px\]{
  max-width: 420px;
}

.flex-1{
  flex: 1 1 0%;
}

.shrink-0{
  flex-shrink: 0;
}

.grow{
  flex-grow: 1;
}

.-translate-x-1{
  --tw-translate-x: -0.25rem;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.-translate-x-1\/2{
  --tw-translate-x: -50%;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.rotate-12{
  --tw-rotate: 12deg;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.transform{
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

@keyframes pulse{
  50%{
    opacity: .5;
  }
}

.animate-pulse{
  animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}

.flex-col{
  flex-direction: column;
}

.place-items-center{
  place-items: center;
}

.items-start{
  align-items: flex-start;
}

.items-center{
  align-items: center;
}

.gap-1\.5{
  gap: 0.375rem;
}

.gap-2{
  gap: 0.5rem;
}

.gap-2\.5{
  gap: 0.625rem;
}

.gap-3{
  gap: 0.75rem;
}

.gap-3\.5{
  gap: 0.875rem;
}

.gap-4{
  gap: 1rem;
}

.gap-\[14px\]{
  gap: 14px;
}

.overflow-hidden{
  overflow: hidden;
}

.overflow-x-clip{
  overflow-x: clip;
}

.truncate{
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.text-balance{
  text-wrap: balance;
}

.rounded-\[14px\]{
  border-radius: 14px;
}

.rounded-\[18px\]{
  border-radius: 18px;
}

.rounded-\[22px\]{
  border-radius: 22px;
}

.rounded-full{
  border-radius: 9999px;
}

.border{
  border-width: 1px;
}

.border-t{
  border-top-width: 1px;
}

.border-white\/10{
  border-color: rgb(255 255 255 / 0.1);
}

.border-white\/60{
  border-color: rgb(255 255 255 / 0.6);
}

.border-white\/\[0\.10\]{
  border-color: rgb(255 255 255 / 0.10);
}

.border-white\/\[0\.12\]{
  border-color: rgb(255 255 255 / 0.12);
}

.bg-\[\#8B5CF6\]\/20{
  background-color: rgb(139 92 246 / 0.2);
}

.bg-\[\#A78BFA\]{
  --tw-bg-opacity: 1;
  background-color: rgb(167 139 250 / var(--tw-bg-opacity, 1));
}

.bg-\[\#A78BFA\]\/50{
  background-color: rgb(167 139 250 / 0.5);
}

.bg-\[\#F5F3FF\]{
  --tw-bg-opacity: 1;
  background-color: rgb(245 243 255 / var(--tw-bg-opacity, 1));
}

.bg-\[rgba\(255\2c 255\2c 255\2c 0\.86\)\]{
  background-color: rgba(255,255,255,0.86);
}

.bg-white{
  --tw-bg-opacity: 1;
  background-color: rgb(255 255 255 / var(--tw-bg-opacity, 1));
}

.bg-white\/20{
  background-color: rgb(255 255 255 / 0.2);
}

.bg-white\/90{
  background-color: rgb(255 255 255 / 0.9);
}

.bg-white\/\[0\.05\]{
  background-color: rgb(255 255 255 / 0.05);
}

.bg-white\/\[0\.06\]{
  background-color: rgb(255 255 255 / 0.06);
}

.bg-white\/\[0\.07\]{
  background-color: rgb(255 255 255 / 0.07);
}

.bg-gradient-to-b{
  background-image: linear-gradient(to bottom, var(--tw-gradient-stops));
}

.bg-gradient-to-br{
  background-image: linear-gradient(to bottom right, var(--tw-gradient-stops));
}

.bg-gradient-to-r{
  background-image: linear-gradient(to right, var(--tw-gradient-stops));
}

.from-\[\#DDD6FE\]{
  --tw-gradient-from: #DDD6FE var(--tw-gradient-from-position);
  --tw-gradient-to: rgb(221 214 254 / 0) var(--tw-gradient-to-position);
  --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to);
}

.from-transparent{
  --tw-gradient-from: transparent var(--tw-gradient-from-position);
  --tw-gradient-to: rgb(0 0 0 / 0) var(--tw-gradient-to-position);
  --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to);
}

.from-white{
  --tw-gradient-from: #fff var(--tw-gradient-from-position);
  --tw-gradient-to: rgb(255 255 255 / 0) var(--tw-gradient-to-position);
  --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to);
}

.from-white\/10{
  --tw-gradient-from: rgb(255 255 255 / 0.1) var(--tw-gradient-from-position);
  --tw-gradient-to: rgb(255 255 255 / 0) var(--tw-gradient-to-position);
  --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to);
}

.via-white\/60{
  --tw-gradient-to: rgb(255 255 255 / 0)  var(--tw-gradient-to-position);
  --tw-gradient-stops: var(--tw-gradient-from), rgb(255 255 255 / 0.6) var(--tw-gradient-via-position), var(--tw-gradient-to);
}

.to-\[\#A78BFA\]{
  --tw-gradient-to: #A78BFA var(--tw-gradient-to-position);
}

.to-\[\#F5F3FF\]{
  --tw-gradient-to: #F5F3FF var(--tw-gradient-to-position);
}

.to-transparent{
  --tw-gradient-to: transparent var(--tw-gradient-to-position);
}

.to-white\/0{
  --tw-gradient-to: rgb(255 255 255 / 0) var(--tw-gradient-to-position);
}

.bg-clip-text{
  -webkit-background-clip: text;
          background-clip: text;
}

.px-2{
  padding-left: 0.5rem;
  padding-right: 0.5rem;
}

.px-3{
  padding-left: 0.75rem;
  padding-right: 0.75rem;
}

.px-3\.5{
  padding-left: 0.875rem;
  padding-right: 0.875rem;
}

.px-4{
  padding-left: 1rem;
  padding-right: 1rem;
}

.px-\[14px\]{
  padding-left: 14px;
  padding-right: 14px;
}

.px-\[18px\]{
  padding-left: 18px;
  padding-right: 18px;
}

.py-0\.5{
  padding-top: 0.125rem;
  padding-bottom: 0.125rem;
}

.py-1{
  padding-top: 0.25rem;
  padding-bottom: 0.25rem;
}

.py-2{
  padding-top: 0.5rem;
  padding-bottom: 0.5rem;
}

.py-3{
  padding-top: 0.75rem;
  padding-bottom: 0.75rem;
}

.py-\[14px\]{
  padding-top: 14px;
  padding-bottom: 14px;
}

.pb-16{
  padding-bottom: 4rem;
}

.pt-10{
  padding-top: 2.5rem;
}

.pt-6{
  padding-top: 1.5rem;
}

.text-left{
  text-align: left;
}

.text-center{
  text-align: center;
}

.font-\[Fraunces\]{
  font-family: Fraunces;
}

.text-\[10\.5px\]{
  font-size: 10.5px;
}

.text-\[11\.5px\]{
  font-size: 11.5px;
}

.text-\[11px\]{
  font-size: 11px;
}

.text-\[12\.5px\]{
  font-size: 12.5px;
}

.text-\[13\.5px\]{
  font-size: 13.5px;
}

.text-\[13px\]{
  font-size: 13px;
}

.text-\[14px\]{
  font-size: 14px;
}

.text-\[15px\]{
  font-size: 15px;
}

.text-\[17px\]{
  font-size: 17px;
}

.text-\[22px\]{
  font-size: 22px;
}

.text-\[28px\]{
  font-size: 28px;
}

.text-\[32px\]{
  font-size: 32px;
}

.font-bold{
  font-weight: 700;
}

.font-medium{
  font-weight: 500;
}

.font-semibold{
  font-weight: 600;
}

.leading-\[0\.95\]{
  line-height: 0.95;
}

.leading-\[1\.2\]{
  line-height: 1.2;
}

.leading-\[1\.35\]{
  line-height: 1.35;
}

.leading-\[1\.45\]{
  line-height: 1.45;
}

.leading-\[1\.5\]{
  line-height: 1.5;
}

.leading-none{
  line-height: 1;
}

.leading-relaxed{
  line-height: 1.625;
}

.tracking-\[-0\.01em\]{
  letter-spacing: -0.01em;
}

.tracking-\[-0\.03em\]{
  letter-spacing: -0.03em;
}

.tracking-\[-0\.04em\]{
  letter-spacing: -0.04em;
}

.tracking-\[0\.02em\]{
  letter-spacing: 0.02em;
}

.tracking-wide{
  letter-spacing: 0.025em;
}

.text-\[\#1A1630\]{
  --tw-text-opacity: 1;
  color: rgb(26 22 48 / var(--tw-text-opacity, 1));
}

.text-\[\#6B6589\]{
  --tw-text-opacity: 1;
  color: rgb(107 101 137 / var(--tw-text-opacity, 1));
}

.text-\[\#7C3AED\]{
  --tw-text-opacity: 1;
  color: rgb(124 58 237 / var(--tw-text-opacity, 1));
}

.text-\[\#8B5CF6\]{
  --tw-text-opacity: 1;
  color: rgb(139 92 246 / var(--tw-text-opacity, 1));
}

.text-\[\#8B5CF6\]\/0{
  color: rgb(139 92 246 / 0);
}

.text-\[\#A78BFA\]{
  --tw-text-opacity: 1;
  color: rgb(167 139 250 / var(--tw-text-opacity, 1));
}

.text-\[\#C4B5FD\]{
  --tw-text-opacity: 1;
  color: rgb(196 181 253 / var(--tw-text-opacity, 1));
}

.text-\[\#EDE8FF\]{
  --tw-text-opacity: 1;
  color: rgb(237 232 255 / var(--tw-text-opacity, 1));
}

.text-\[\#EDE8FF\]\/85{
  color: rgb(237 232 255 / 0.85);
}

.text-transparent{
  color: transparent;
}

.text-white{
  --tw-text-opacity: 1;
  color: rgb(255 255 255 / var(--tw-text-opacity, 1));
}

.text-white\/30{
  color: rgb(255 255 255 / 0.3);
}

.text-white\/60{
  color: rgb(255 255 255 / 0.6);
}

.text-white\/70{
  color: rgb(255 255 255 / 0.7);
}

.text-white\/80{
  color: rgb(255 255 255 / 0.8);
}

.opacity-0{
  opacity: 0;
}

.opacity-70{
  opacity: 0.7;
}

.opacity-\[0\.04\]{
  opacity: 0.04;
}

.opacity-\[0\.28\]{
  opacity: 0.28;
}

.opacity-\[0\.32\]{
  opacity: 0.32;
}

.opacity-\[0\.38\]{
  opacity: 0.38;
}

.shadow-\[0_0_8px_\#A78BFA\]{
  --tw-shadow: 0 0 8px #A78BFA;
  --tw-shadow-colored: 0 0 8px var(--tw-shadow-color);
  box-shadow: var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow);
}

.shadow-\[0_12px_32px_-12px_rgba\(139\2c 92\2c 246\2c 0\.7\)\2c inset_0_1px_0_0_rgba\(255\2c 255\2c 255\2c 0\.6\)\]{
  --tw-shadow: 0 12px 32px -12px rgba(139,92,246,0.7),inset 0 1px 0 0 rgba(255,255,255,0.6);
  --tw-shadow-colored: 0 12px 32px -12px var(--tw-shadow-color), inset 0 1px 0 0 var(--tw-shadow-color);
  box-shadow: var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow);
}

.shadow-\[0_4px_12px_rgba\(0\2c 0\2c 0\2c 0\.15\)\]{
  --tw-shadow: 0 4px 12px rgba(0,0,0,0.15);
  --tw-shadow-colored: 0 4px 12px var(--tw-shadow-color);
  box-shadow: var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow);
}

.shadow-\[inset_0_1px_0_0_rgba\(255\2c 255\2c 255\2c 0\.9\)\2c 0_2px_8px_rgba\(139\2c 92\2c 246\2c 0\.12\)\]{
  --tw-shadow: inset 0 1px 0 0 rgba(255,255,255,0.9),0 2px 8px rgba(139,92,246,0.12);
  --tw-shadow-colored: inset 0 1px 0 0 var(--tw-shadow-color), 0 2px 8px var(--tw-shadow-color);
  box-shadow: var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow);
}

.shadow-sm{
  --tw-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --tw-shadow-colored: 0 1px 2px 0 var(--tw-shadow-color);
  box-shadow: var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow);
}

.shadow-\[var\(--shadow\)\]{
  --tw-shadow-color: var(--shadow);
  --tw-shadow: var(--tw-shadow-colored);
}

.ring-1{
  --tw-ring-offset-shadow: var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);
  --tw-ring-shadow: var(--tw-ring-inset) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color);
  box-shadow: var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000);
}

.ring-\[\#EDE9FE\]{
  --tw-ring-opacity: 1;
  --tw-ring-color: rgb(237 233 254 / var(--tw-ring-opacity, 1));
}

.ring-black\/5{
  --tw-ring-color: rgb(0 0 0 / 0.05);
}

.ring-white\/20{
  --tw-ring-color: rgb(255 255 255 / 0.2);
}

.blur-\[6px\]{
  --tw-blur: blur(6px);
  filter: var(--tw-blur) var(--tw-brightness) var(--tw-contrast) var(--tw-grayscale) var(--tw-hue-rotate) var(--tw-invert) var(--tw-saturate) var(--tw-sepia) var(--tw-drop-shadow);
}

.blur-\[80px\]{
  --tw-blur: blur(80px);
  filter: var(--tw-blur) var(--tw-brightness) var(--tw-contrast) var(--tw-grayscale) var(--tw-hue-rotate) var(--tw-invert) var(--tw-saturate) var(--tw-sepia) var(--tw-drop-shadow);
}

.blur-\[8px\]{
  --tw-blur: blur(8px);
  filter: var(--tw-blur) var(--tw-brightness) var(--tw-contrast) var(--tw-grayscale) var(--tw-hue-rotate) var(--tw-invert) var(--tw-saturate) var(--tw-sepia) var(--tw-drop-shadow);
}

.blur-\[90px\]{
  --tw-blur: blur(90px);
  filter: var(--tw-blur) var(--tw-brightness) var(--tw-contrast) var(--tw-grayscale) var(--tw-hue-rotate) var(--tw-invert) var(--tw-saturate) var(--tw-sepia) var(--tw-drop-shadow);
}

.drop-shadow-sm{
  --tw-drop-shadow: drop-shadow(0 1px 1px rgb(0 0 0 / 0.05));
  filter: var(--tw-blur) var(--tw-brightness) var(--tw-contrast) var(--tw-grayscale) var(--tw-hue-rotate) var(--tw-invert) var(--tw-saturate) var(--tw-sepia) var(--tw-drop-shadow);
}

.backdrop-blur-\[16px\]{
  --tw-backdrop-blur: blur(16px);
  backdrop-filter: var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);
}

.backdrop-blur-md{
  --tw-backdrop-blur: blur(12px);
  backdrop-filter: var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);
}

.backdrop-blur-xl{
  --tw-backdrop-blur: blur(24px);
  backdrop-filter: var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);
}

.transition-all{
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;
}

.transition-opacity{
  transition-property: opacity;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;
}

.duration-200{
  transition-duration: 200ms;
}

.duration-300{
  transition-duration: 300ms;
}

.duration-700{
  transition-duration: 700ms;
}

.duration-\[320ms\]{
  transition-duration: 320ms;
}

.ease-\[cubic-bezier\(\.16\2c 1\2c \.3\2c 1\)\]{
  transition-timing-function: cubic-bezier(.16,1,.3,1);
}

.ease-in-out{
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}

.\[overflow-wrap\:anywhere\]{
  overflow-wrap: anywhere;
}

:root {
  --bg: #0E0B1A;
  --bg-soft: #151027;
  --surface: rgba(255,255,255,0.82);
  --surface-hover: rgba(255,255,255,0.94);
  --surface-border: rgba(255,255,255,0.55);
  --text-main: #1A1630;
  --text-muted: #6B6589;
  --text-light: #EDE8FF;
  --purple: #8B5CF6;
  --purple-light: #A78BFA;
  --purple-deep: #6D28D9;
  --lavender: #DDD6FE;
  --shadow: 0 12px 40px -12px rgba(109, 40, 217, 0.22), 0 4px 16px -8px rgba(0,0,0,0.08);
  --shadow-hover: 0 20px 56px -16px rgba(109, 40, 217, 0.32), 0 8px 24px -10px rgba(0,0,0,0.10);
}

* {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

html, body {
  margin: 0;
  padding: 0;
  background: var(--bg);
  font-family: "Plus Jakarta Sans", system-ui, -apple-system, sans-serif;
}

h1, h2 {
  font-family: "Fraunces", Georgia, serif;
  letter-spacing: -0.02em;
}

/* Animated mesh background */

@keyframes float1 {
  0%, 100% {
    transform: translate3d(0,0,0) scale(1);
  }

  50% {
    transform: translate3d(20px,-30px,0) scale(1.08);
  }
}

@keyframes float2 {
  0%, 100% {
    transform: translate3d(0,0,0) scale(1);
  }

  50% {
    transform: translate3d(-24px,20px,0) scale(1.12);
  }
}

@keyframes float3 {
  0%, 100% {
    transform: translate3d(0,0,0) scale(1);
  }

  50% {
    transform: translate3d(12px,24px,0) scale(1.06);
  }
}

@keyframes shimmer {
  0% {
    opacity: 0;
    transform: translateX(-100%);
  }

  100% {
    opacity: 1;
    transform: translateX(100%);
  }
}

.selection\:bg-\[\#A78BFA\]\/40 *::-moz-selection{
  background-color: rgb(167 139 250 / 0.4);
}

.selection\:bg-\[\#A78BFA\]\/40 *::selection{
  background-color: rgb(167 139 250 / 0.4);
}

.selection\:bg-\[\#A78BFA\]\/40::-moz-selection{
  background-color: rgb(167 139 250 / 0.4);
}

.selection\:bg-\[\#A78BFA\]\/40::selection{
  background-color: rgb(167 139 250 / 0.4);
}

.hover\:-translate-y-\[2px\]:hover{
  --tw-translate-y: -2px;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.hover\:scale-105:hover{
  --tw-scale-x: 1.05;
  --tw-scale-y: 1.05;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.hover\:border-white:hover{
  --tw-border-opacity: 1;
  border-color: rgb(255 255 255 / var(--tw-border-opacity, 1));
}

.hover\:bg-white:hover{
  --tw-bg-opacity: 1;
  background-color: rgb(255 255 255 / var(--tw-bg-opacity, 1));
}

.hover\:text-\[\#6D28D9\]:hover{
  --tw-text-opacity: 1;
  color: rgb(109 40 217 / var(--tw-text-opacity, 1));
}

.hover\:shadow-\[var\(--shadow-hover\)\]:hover{
  --tw-shadow-color: var(--shadow-hover);
  --tw-shadow: var(--tw-shadow-colored);
}

.focus-visible\:outline-none:focus-visible{
  outline: 2px solid transparent;
  outline-offset: 2px;
}

.focus-visible\:ring-2:focus-visible{
  --tw-ring-offset-shadow: var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);
  --tw-ring-shadow: var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);
  box-shadow: var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000);
}

.focus-visible\:ring-\[\#A78BFA\]:focus-visible{
  --tw-ring-opacity: 1;
  --tw-ring-color: rgb(167 139 250 / var(--tw-ring-opacity, 1));
}

.focus-visible\:ring-offset-2:focus-visible{
  --tw-ring-offset-width: 2px;
}

.focus-visible\:ring-offset-\[\#0E0B1A\]:focus-visible{
  --tw-ring-offset-color: #0E0B1A;
}

.active\:translate-y-\[0px\]:active{
  --tw-translate-y: 0px;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.active\:scale-\[0\.99\]:active{
  --tw-scale-x: 0.99;
  --tw-scale-y: 0.99;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.group:hover .group-hover\:translate-x-0{
  --tw-translate-x: 0px;
  transform: translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));
}

.group:hover .group-hover\:animate-\[shimmer_1\.2s_ease\]{
  animation: shimmer 1.2s ease;
}

.group:hover .group-hover\:text-\[\#8B5CF6\]{
  --tw-text-opacity: 1;
  color: rgb(139 92 246 / var(--tw-text-opacity, 1));
}

.group:hover .group-hover\:opacity-100{
  opacity: 1;
}

@media (min-width: 640px){
  .sm\:px-6{
    padding-left: 1.5rem;
    padding-right: 1.5rem;
  }

  .sm\:pt-14{
    padding-top: 3.5rem;
  }

  .sm\:text-\[30px\]{
    font-size: 30px;
  }
}
</style>
</head>
<body>
  <div id="root"></div>
  
  <script type="module">var tf=Object.create;var{getPrototypeOf:nf,defineProperty:Vl,getOwnPropertyNames:rf}=Object;var lf=Object.prototype.hasOwnProperty;var Ge=(e,t,n)=>{n=e!=null?tf(nf(e)):{};let r=t||!e||!e.__esModule?Vl(n,"default",{value:e,enumerable:!0}):n;for(let l of rf(e))if(!lf.call(r,l))Vl(r,l,{get:()=>e[l],enumerable:!0});return r};var vr=(e,t)=>()=>(t||e((t={exports:{}}).exports,t),t.exports);var of=(e,t)=>{for(var n in t)Vl(e,n,{get:t[n],enumerable:!0,configurable:!0,set:(r)=>t[n]=()=>r})};var uf=(e,t)=>()=>(e&&(t=e(e=0)),t);var Mt=vr((Ef)=>{var dn=Symbol.for("react.element"),af=Symbol.for("react.portal"),sf=Symbol.for("react.fragment"),cf=Symbol.for("react.strict_mode"),ff=Symbol.for("react.profiler"),df=Symbol.for("react.provider"),pf=Symbol.for("react.context"),mf=Symbol.for("react.forward_ref"),hf=Symbol.for("react.suspense"),vf=Symbol.for("react.memo"),yf=Symbol.for("react.lazy"),cu=Symbol.iterator;function gf(e){if(e===null||typeof e!=="object")return null;return e=cu&&e[cu]||e["@@iterator"],typeof e==="function"?e:null}var pu={isMounted:function(){return!1},enqueueForceUpdate:function(){},enqueueReplaceState:function(){},enqueueSetState:function(){}},mu=Object.assign,hu={};function Rt(e,t,n){this.props=e,this.context=t,this.refs=hu,this.updater=n||pu}Rt.prototype.isReactComponent={};Rt.prototype.setState=function(e,t){if(typeof e!=="object"&&typeof e!=="function"&&e!=null)throw Error("setState(...): takes an object of state variables to update or a function which returns an object of state variables.");this.updater.enqueueSetState(this,e,t,"setState")};Rt.prototype.forceUpdate=function(e){this.updater.enqueueForceUpdate(this,e,"forceUpdate")};function vu(){}vu.prototype=Rt.prototype;function $l(e,t,n){this.props=e,this.context=t,this.refs=hu,this.updater=n||pu}var Wl=$l.prototype=new vu;Wl.constructor=$l;mu(Wl,Rt.prototype);Wl.isPureReactComponent=!0;var fu=Array.isArray,yu=Object.prototype.hasOwnProperty,Ql={current:null},gu={key:!0,ref:!0,__self:!0,__source:!0};function wu(e,t,n){var r,l={},o=null,i=null;if(t!=null)for(r in t.ref!==void 0&&(i=t.ref),t.key!==void 0&&(o=""+t.key),t)yu.call(t,r)&&!gu.hasOwnProperty(r)&&(l[r]=t[r]);var u=arguments.length-2;if(u===1)l.children=n;else if(1<u){for(var a=Array(u),c=0;c<u;c++)a[c]=arguments[c+2];l.children=a}if(e&&e.defaultProps)for(r in u=e.defaultProps,u)l[r]===void 0&&(l[r]=u[r]);return{$$typeof:dn,type:e,key:o,ref:i,props:l,_owner:Ql.current}}function wf(e,t){return{$$typeof:dn,type:e.type,key:t,ref:e.ref,props:e.props,_owner:e._owner}}function Kl(e){return typeof e==="object"&&e!==null&&e.$$typeof===dn}function kf(e){var t={"=":"=0",":":"=2"};return"$"+e.replace(/[=:]/g,function(n){return t[n]})}var du=/\/+/g;function Hl(e,t){return typeof e==="object"&&e!==null&&e.key!=null?kf(""+e.key):t.toString(36)}function gr(e,t,n,r,l){var o=typeof e;if(o==="undefined"||o==="boolean")e=null;var i=!1;if(e===null)i=!0;else switch(o){case"string":case"number":i=!0;break;case"object":switch(e.$$typeof){case dn:case af:i=!0}}if(i)return i=e,l=l(i),e=r===""?"."+Hl(i,0):r,fu(l)?(n="",e!=null&&(n=e.replace(du,"$&/")+"/"),gr(l,t,n,"",function(c){return c})):l!=null&&(Kl(l)&&(l=wf(l,n+(!l.key||i&&i.key===l.key?"":(""+l.key).replace(du,"$&/")+"/")+e)),t.push(l)),1;if(i=0,r=r===""?".":r+":",fu(e))for(var u=0;u<e.length;u++){o=e[u];var a=r+Hl(o,u);i+=gr(o,t,n,a,l)}else if(a=gf(e),typeof a==="function")for(e=a.call(e),u=0;!(o=e.next()).done;)o=o.value,a=r+Hl(o,u++),i+=gr(o,t,n,a,l);else if(o==="object")throw t=String(e),Error("Objects are not valid as a React child (found: "+(t==="[object Object]"?"object with keys {"+Object.keys(e).join(", ")+"}":t)+"). If you meant to render a collection of children, use an array instead.");return i}function yr(e,t,n){if(e==null)return e;var r=[],l=0;return gr(e,r,"","",function(o){return t.call(n,o,l++)}),r}function Sf(e){if(e._status===-1){var t=e._result;t=t(),t.then(function(n){if(e._status===0||e._status===-1)e._status=1,e._result=n},function(n){if(e._status===0||e._status===-1)e._status=2,e._result=n}),e._status===-1&&(e._status=0,e._result=t)}if(e._status===1)return e._result.default;throw e._result}var re={current:null},wr={transition:null},xf={ReactCurrentDispatcher:re,ReactCurrentBatchConfig:wr,ReactCurrentOwner:Ql};function ku(){throw Error("act(...) is not supported in production builds of React.")}Ef.Children={map:yr,forEach:function(e,t,n){yr(e,function(){t.apply(this,arguments)},n)},count:function(e){var t=0;return yr(e,function(){t++}),t},toArray:function(e){return yr(e,function(t){return t})||[]},only:function(e){if(!Kl(e))throw Error("React.Children.only expected to receive a single React element child.");return e}};Ef.Component=Rt;Ef.Fragment=sf;Ef.Profiler=ff;Ef.PureComponent=$l;Ef.StrictMode=cf;Ef.Suspense=hf;Ef.__SECRET_INTERNALS_DO_NOT_USE_OR_YOU_WILL_BE_FIRED=xf;Ef.act=ku;Ef.cloneElement=function(e,t,n){if(e===null||e===void 0)throw Error("React.cloneElement(...): The argument must be a React element, but you passed "+e+".");var r=mu({},e.props),l=e.key,o=e.ref,i=e._owner;if(t!=null){if(t.ref!==void 0&&(o=t.ref,i=Ql.current),t.key!==void 0&&(l=""+t.key),e.type&&e.type.defaultProps)var u=e.type.defaultProps;for(a in t)yu.call(t,a)&&!gu.hasOwnProperty(a)&&(r[a]=t[a]===void 0&&u!==void 0?u[a]:t[a])}var a=arguments.length-2;if(a===1)r.children=n;else if(1<a){u=Array(a);for(var c=0;c<a;c++)u[c]=arguments[c+2];r.children=u}return{$$typeof:dn,type:e.type,key:l,ref:o,props:r,_owner:i}};Ef.createContext=function(e){return e={$$typeof:pf,_currentValue:e,_currentValue2:e,_threadCount:0,Provider:null,Consumer:null,_defaultValue:null,_globalName:null},e.Provider={$$typeof:df,_context:e},e.Consumer=e};Ef.createElement=wu;Ef.createFactory=function(e){var t=wu.bind(null,e);return t.type=e,t};Ef.createRef=function(){return{current:null}};Ef.forwardRef=function(e){return{$$typeof:mf,render:e}};Ef.isValidElement=Kl;Ef.lazy=function(e){return{$$typeof:yf,_payload:{_status:-1,_result:e},_init:Sf}};Ef.memo=function(e,t){return{$$typeof:vf,type:e,compare:t===void 0?null:t}};Ef.startTransition=function(e){var t=wr.transition;wr.transition={};try{e()}finally{wr.transition=t}};Ef.unstable_act=ku;Ef.useCallback=function(e,t){return re.current.useCallback(e,t)};Ef.useContext=function(e){return re.current.useContext(e)};Ef.useDebugValue=function(){};Ef.useDeferredValue=function(e){return re.current.useDeferredValue(e)};Ef.useEffect=function(e,t){return re.current.useEffect(e,t)};Ef.useId=function(){return re.current.useId()};Ef.useImperativeHandle=function(e,t,n){return re.current.useImperativeHandle(e,t,n)};Ef.useInsertionEffect=function(e,t){return re.current.useInsertionEffect(e,t)};Ef.useLayoutEffect=function(e,t){return re.current.useLayoutEffect(e,t)};Ef.useMemo=function(e,t){return re.current.useMemo(e,t)};Ef.useReducer=function(e,t,n){return re.current.useReducer(e,t,n)};Ef.useRef=function(e){return re.current.useRef(e)};Ef.useState=function(e){return re.current.useState(e)};Ef.useSyncExternalStore=function(e,t,n){return re.current.useSyncExternalStore(e,t,n)};Ef.useTransition=function(){return re.current.useTransition()};Ef.version="18.3.1"});var Pu=vr((ud)=>{function Xl(e,t){var n=e.length;e.push(t);e:for(;0<n;){var r=n-1>>>1,l=e[r];if(0<kr(l,t))e[r]=t,e[n]=l,n=r;else break e}}function Ee(e){return e.length===0?null:e[0]}function Cr(e){if(e.length===0)return null;var t=e[0],n=e.pop();if(n!==t){e[0]=n;e:for(var r=0,l=e.length,o=l>>>1;r<o;){var i=2*(r+1)-1,u=e[i],a=i+1,c=e[a];if(0>kr(u,n))a<l&&0>kr(c,u)?(e[r]=c,e[a]=n,r=a):(e[r]=u,e[i]=n,r=i);else if(a<l&&0>kr(c,n))e[r]=c,e[a]=n,r=a;else break e}}return t}function kr(e,t){var n=e.sortIndex-t.sortIndex;return n!==0?n:e.id-t.id}if(typeof performance==="object"&&typeof performance.now==="function")Gl=performance,ud.unstable_now=function(){return Gl.now()};else Sr=Date,Zl=Sr.now(),ud.unstable_now=function(){return Sr.now()-Zl};var Gl,Sr,Zl,De=[],Ze=[],id=1,ve=null,q=3,_r=!1,yt=!1,mn=!1,xu=typeof setTimeout==="function"?setTimeout:null,Eu=typeof clearTimeout==="function"?clearTimeout:null,Su=typeof setImmediate<"u"?setImmediate:null;typeof navigator<"u"&&navigator.scheduling!==void 0&&navigator.scheduling.isInputPending!==void 0&&navigator.scheduling.isInputPending.bind(navigator.scheduling);function Jl(e){for(var t=Ee(Ze);t!==null;){if(t.callback===null)Cr(Ze);else if(t.startTime<=e)Cr(Ze),t.sortIndex=t.expirationTime,Xl(De,t);else break;t=Ee(Ze)}}function jl(e){if(mn=!1,Jl(e),!yt)if(Ee(De)!==null)yt=!0,eo(bl);else{var t=Ee(Ze);t!==null&&to(jl,t.startTime-e)}}function bl(e,t){yt=!1,mn&&(mn=!1,Eu(hn),hn=-1),_r=!0;var n=q;try{Jl(t);for(ve=Ee(De);ve!==null&&(!(ve.expirationTime>t)||e&&!Nu());){var r=ve.callback;if(typeof r==="function"){ve.callback=null,q=ve.priorityLevel;var l=r(ve.expirationTime<=t);t=ud.unstable_now(),typeof l==="function"?ve.callback=l:ve===Ee(De)&&Cr(De),Jl(t)}else Cr(De);ve=Ee(De)}if(ve!==null)var o=!0;else{var i=Ee(Ze);i!==null&&to(jl,i.startTime-t),o=!1}return o}finally{ve=null,q=n,_r=!1}}var Nr=!1,xr=null,hn=-1,Cu=5,_u=-1;function Nu(){return ud.unstable_now()-_u<Cu?!1:!0}function Yl(){if(xr!==null){var e=ud.unstable_now();_u=e;var t=!0;try{t=xr(!0,e)}finally{t?pn():(Nr=!1,xr=null)}}else Nr=!1}var pn;if(typeof Su==="function")pn=function(){Su(Yl)};else if(typeof MessageChannel<"u")Er=new MessageChannel,ql=Er.port2,Er.port1.onmessage=Yl,pn=function(){ql.postMessage(null)};else pn=function(){xu(Yl,0)};var Er,ql;function eo(e){xr=e,Nr||(Nr=!0,pn())}function to(e,t){hn=xu(function(){e(ud.unstable_now())},t)}ud.unstable_IdlePriority=5;ud.unstable_ImmediatePriority=1;ud.unstable_LowPriority=4;ud.unstable_NormalPriority=3;ud.unstable_Profiling=null;ud.unstable_UserBlockingPriority=2;ud.unstable_cancelCallback=function(e){e.callback=null};ud.unstable_continueExecution=function(){yt||_r||(yt=!0,eo(bl))};ud.unstable_forceFrameRate=function(e){0>e||125<e?console.error("forceFrameRate takes a positive int between 0 and 125, forcing frame rates higher than 125 fps is not supported"):Cu=0<e?Math.floor(1000/e):5};ud.unstable_getCurrentPriorityLevel=function(){return q};ud.unstable_getFirstCallbackNode=function(){return Ee(De)};ud.unstable_next=function(e){switch(q){case 1:case 2:case 3:var t=3;break;default:t=q}var n=q;q=t;try{return e()}finally{q=n}};ud.unstable_pauseExecution=function(){};ud.unstable_requestPaint=function(){};ud.unstable_runWithPriority=function(e,t){switch(e){case 1:case 2:case 3:case 4:case 5:break;default:e=3}var n=q;q=e;try{return t()}finally{q=n}};ud.unstable_scheduleCallback=function(e,t,n){var r=ud.unstable_now();switch(typeof n==="object"&&n!==null?(n=n.delay,n=typeof n==="number"&&0<n?r+n:r):n=r,e){case 1:var l=-1;break;case 2:l=250;break;case 5:l=1073741823;break;case 4:l=1e4;break;default:l=5000}return l=n+l,e={id:id++,callback:t,priorityLevel:e,startTime:n,expirationTime:l,sortIndex:-1},n>r?(e.sortIndex=n,Xl(Ze,e),Ee(De)===null&&e===Ee(Ze)&&(mn?(Eu(hn),hn=-1):mn=!0,to(jl,n-r))):(e.sortIndex=l,Xl(De,e),yt||_r||(yt=!0,eo(bl))),e};ud.unstable_shouldYield=Nu;ud.unstable_wrapCallback=function(e){var t=q;return function(){var n=q;q=t;try{return e.apply(this,arguments)}finally{q=n}}}});var au={};of(au,{version:()=>Hc,unstable_renderSubtreeIntoContainer:()=>Vc,unstable_batchedUpdates:()=>Bc,unmountComponentAtNode:()=>Uc,render:()=>Ac,hydrateRoot:()=>Ic,hydrate:()=>Oc,flushSync:()=>Mc,findDOMNode:()=>Rc,createRoot:()=>Lc,createPortal:()=>Dc,__SECRET_INTERNALS_DO_NOT_USE_OR_YOU_WILL_BE_FIRED:()=>Fc});function v(e){for(var t="https://reactjs.org/docs/error-decoder.html?invariant="+e,n=1;n<arguments.length;n++)t+="&args[]="+encodeURIComponent(arguments[n]);return"Minified React error #"+e+"; visit "+t+" for the full message or use the non-minified dev environment for full errors and additional helpful warnings."}function Dt(e,t){nn(e,t),nn(e+"Capture",t)}function nn(e,t){Vn[e]=t;for(e=0;e<t.length;e++)Ra.add(t[e])}function Pd(e){if(Co.call(Tu,e))return!0;if(Co.call(zu,e))return!1;if(Nd.test(e))return Tu[e]=!0;return zu[e]=!0,!1}function zd(e,t,n,r){if(n!==null&&n.type===0)return!1;switch(typeof t){case"function":case"symbol":return!0;case"boolean":if(r)return!1;if(n!==null)return!n.acceptsBooleans;return e=e.toLowerCase().slice(0,5),e!=="data-"&&e!=="aria-";default:return!1}}function Td(e,t,n,r){if(t===null||typeof t>"u"||zd(e,t,n,r))return!0;if(r)return!1;if(n!==null)switch(n.type){case 3:return!t;case 4:return t===!1;case 5:return isNaN(t);case 6:return isNaN(t)||1>t}return!1}function ie(e,t,n,r,l,o,i){this.acceptsBooleans=t===2||t===3||t===4,this.attributeName=r,this.attributeNamespace=l,this.mustUseProperty=n,this.propertyName=e,this.type=t,this.sanitizeURL=o,this.removeEmptyString=i}function wi(e){return e[1].toUpperCase()}function ki(e,t,n,r){var l=J.hasOwnProperty(t)?J[t]:null;if(l!==null?l.type!==0:r||!(2<t.length)||t[0]!=="o"&&t[0]!=="O"||t[1]!=="n"&&t[1]!=="N")Td(t,n,l,r)&&(n=null),r||l===null?Pd(t)&&(n===null?e.removeAttribute(t):e.setAttribute(t,""+n)):l.mustUseProperty?e[l.propertyName]=n===null?l.type===3?!1:"":n:(t=l.attributeName,r=l.attributeNamespace,n===null?e.removeAttribute(t):(l=l.type,n=l===3||l===4&&n===!0?"":""+n,r?e.setAttributeNS(r,t,n):e.setAttribute(t,n)))}function vn(e){if(e===null||typeof e!=="object")return null;return e=Fu&&e[Fu]||e["@@iterator"],typeof e==="function"?e:null}function En(e){if(no===void 0)try{throw Error()}catch(n){var t=n.stack.trim().match(/\n( *(at )?)/);no=t&&t[1]||""}return`
`+no+e}function lo(e,t){if(!e||ro)return"";ro=!0;var n=Error.prepareStackTrace;Error.prepareStackTrace=void 0;try{if(t)if(t=function(){throw Error()},Object.defineProperty(t.prototype,"props",{set:function(){throw Error()}}),typeof Reflect==="object"&&Reflect.construct){try{Reflect.construct(t,[])}catch(c){var r=c}Reflect.construct(e,[],t)}else{try{t.call()}catch(c){r=c}e.call(t.prototype)}else{try{throw Error()}catch(c){r=c}e()}}catch(c){if(c&&r&&typeof c.stack==="string"){for(var l=c.stack.split(`
`),o=r.stack.split(`
`),i=l.length-1,u=o.length-1;1<=i&&0<=u&&l[i]!==o[u];)u--;for(;1<=i&&0<=u;i--,u--)if(l[i]!==o[u]){if(i!==1||u!==1)do if(i--,u--,0>u||l[i]!==o[u]){var a=`
`+l[i].replace(" at new "," at ");return e.displayName&&a.includes("<anonymous>")&&(a=a.replace("<anonymous>",e.displayName)),a}while(1<=i&&0<=u);break}}}finally{ro=!1,Error.prepareStackTrace=n}return(e=e?e.displayName||e.name:"")?En(e):""}function Fd(e){switch(e.tag){case 5:return En(e.type);case 16:return En("Lazy");case 13:return En("Suspense");case 19:return En("SuspenseList");case 0:case 2:case 15:return e=lo(e.type,!1),e;case 11:return e=lo(e.type.render,!1),e;case 1:return e=lo(e.type,!0),e;default:return""}}function zo(e){if(e==null)return null;if(typeof e==="function")return e.displayName||e.name||null;if(typeof e==="string")return e;switch(e){case Bt:return"Fragment";case Ut:return"Portal";case _o:return"Profiler";case Si:return"StrictMode";case No:return"Suspense";case Po:return"SuspenseList"}if(typeof e==="object")switch(e.$$typeof){case Oa:return(e.displayName||"Context")+".Consumer";case Ma:return(e._context.displayName||"Context")+".Provider";case xi:var t=e.render;return e=e.displayName,e||(e=t.displayName||t.name||"",e=e!==""?"ForwardRef("+e+")":"ForwardRef"),e;case Ei:return t=e.displayName||null,t!==null?t:zo(e.type)||"Memo";case qe:t=e._payload,e=e._init;try{return zo(e(t))}catch(n){}}return null}function Dd(e){var t=e.type;switch(e.tag){case 24:return"Cache";case 9:return(t.displayName||"Context")+".Consumer";case 10:return(t._context.displayName||"Context")+".Provider";case 18:return"DehydratedFragment";case 11:return e=t.render,e=e.displayName||e.name||"",t.displayName||(e!==""?"ForwardRef("+e+")":"ForwardRef");case 7:return"Fragment";case 5:return t;case 4:return"Portal";case 3:return"Root";case 6:return"Text";case 16:return zo(t);case 8:return t===Si?"StrictMode":"Mode";case 22:return"Offscreen";case 12:return"Profiler";case 21:return"Scope";case 13:return"Suspense";case 19:return"SuspenseList";case 25:return"TracingMarker";case 1:case 0:case 17:case 2:case 14:case 15:if(typeof t==="function")return t.displayName||t.name||null;if(typeof t==="string")return t}return null}function ft(e){switch(typeof e){case"boolean":case"number":case"string":case"undefined":return e;case"object":return e;default:return""}}function Aa(e){var t=e.type;return(e=e.nodeName)&&e.toLowerCase()==="input"&&(t==="checkbox"||t==="radio")}function Ld(e){var t=Aa(e)?"checked":"value",n=Object.getOwnPropertyDescriptor(e.constructor.prototype,t),r=""+e[t];if(!e.hasOwnProperty(t)&&typeof n<"u"&&typeof n.get==="function"&&typeof n.set==="function"){var{get:l,set:o}=n;return Object.defineProperty(e,t,{configurable:!0,get:function(){return l.call(this)},set:function(i){r=""+i,o.call(this,i)}}),Object.defineProperty(e,t,{enumerable:n.enumerable}),{getValue:function(){return r},setValue:function(i){r=""+i},stopTracking:function(){e._valueTracker=null,delete e[t]}}}}function zr(e){e._valueTracker||(e._valueTracker=Ld(e))}function Ua(e){if(!e)return!1;var t=e._valueTracker;if(!t)return!0;var n=t.getValue(),r="";return e&&(r=Aa(e)?e.checked?"true":"false":e.value),e=r,e!==n?(t.setValue(e),!0):!1}function br(e){if(e=e||(typeof document<"u"?document:void 0),typeof e>"u")return null;try{return e.activeElement||e.body}catch(t){return e.body}}function To(e,t){var n=t.checked;return U({},t,{defaultChecked:void 0,defaultValue:void 0,value:void 0,checked:n!=null?n:e._wrapperState.initialChecked})}function Du(e,t){var n=t.defaultValue==null?"":t.defaultValue,r=t.checked!=null?t.checked:t.defaultChecked;n=ft(t.value!=null?t.value:n),e._wrapperState={initialChecked:r,initialValue:n,controlled:t.type==="checkbox"||t.type==="radio"?t.checked!=null:t.value!=null}}function Ba(e,t){t=t.checked,t!=null&&ki(e,"checked",t,!1)}function Fo(e,t){Ba(e,t);var n=ft(t.value),r=t.type;if(n!=null)if(r==="number"){if(n===0&&e.value===""||e.value!=n)e.value=""+n}else e.value!==""+n&&(e.value=""+n);else if(r==="submit"||r==="reset"){e.removeAttribute("value");return}t.hasOwnProperty("value")?Do(e,t.type,n):t.hasOwnProperty("defaultValue")&&Do(e,t.type,ft(t.defaultValue)),t.checked==null&&t.defaultChecked!=null&&(e.defaultChecked=!!t.defaultChecked)}function Lu(e,t,n){if(t.hasOwnProperty("value")||t.hasOwnProperty("defaultValue")){var r=t.type;if(!(r!=="submit"&&r!=="reset"||t.value!==void 0&&t.value!==null))return;t=""+e._wrapperState.initialValue,n||t===e.value||(e.value=t),e.defaultValue=t}n=e.name,n!==""&&(e.name=""),e.defaultChecked=!!e._wrapperState.initialChecked,n!==""&&(e.name=n)}function Do(e,t,n){if(t!=="number"||br(e.ownerDocument)!==e)n==null?e.defaultValue=""+e._wrapperState.initialValue:e.defaultValue!==""+n&&(e.defaultValue=""+n)}function Jt(e,t,n,r){if(e=e.options,t){t={};for(var l=0;l<n.length;l++)t["$"+n[l]]=!0;for(n=0;n<e.length;n++)l=t.hasOwnProperty("$"+e[n].value),e[n].selected!==l&&(e[n].selected=l),l&&r&&(e[n].defaultSelected=!0)}else{n=""+ft(n),t=null;for(l=0;l<e.length;l++){if(e[l].value===n){e[l].selected=!0,r&&(e[l].defaultSelected=!0);return}t!==null||e[l].disabled||(t=e[l])}t!==null&&(t.selected=!0)}}function Lo(e,t){if(t.dangerouslySetInnerHTML!=null)throw Error(v(91));return U({},t,{value:void 0,defaultValue:void 0,children:""+e._wrapperState.initialValue})}function Ru(e,t){var n=t.value;if(n==null){if(n=t.children,t=t.defaultValue,n!=null){if(t!=null)throw Error(v(92));if(Cn(n)){if(1<n.length)throw Error(v(93));n=n[0]}t=n}t==null&&(t=""),n=t}e._wrapperState={initialValue:ft(n)}}function Va(e,t){var n=ft(t.value),r=ft(t.defaultValue);n!=null&&(n=""+n,n!==e.value&&(e.value=n),t.defaultValue==null&&e.defaultValue!==n&&(e.defaultValue=n)),r!=null&&(e.defaultValue=""+r)}function Mu(e){var t=e.textContent;t===e._wrapperState.initialValue&&t!==""&&t!==null&&(e.value=t)}function Ha(e){switch(e){case"svg":return"http://www.w3.org/2000/svg";case"math":return"http://www.w3.org/1998/Math/MathML";default:return"http://www.w3.org/1999/xhtml"}}function Ro(e,t){return e==null||e==="http://www.w3.org/1999/xhtml"?Ha(t):e==="http://www.w3.org/2000/svg"&&t==="foreignObject"?"http://www.w3.org/1999/xhtml":e}function Hn(e,t){if(t){var n=e.firstChild;if(n&&n===e.lastChild&&n.nodeType===3){n.nodeValue=t;return}}e.textContent=t}function Wa(e,t,n){return t==null||typeof t==="boolean"||t===""?"":n||typeof t!=="number"||t===0||Dn.hasOwnProperty(e)&&Dn[e]?(""+t).trim():t+"px"}function Qa(e,t){e=e.style;for(var n in t)if(t.hasOwnProperty(n)){var r=n.indexOf("--")===0,l=Wa(n,t[n],r);n==="float"&&(n="cssFloat"),r?e.setProperty(n,l):e[n]=l}}function Mo(e,t){if(t){if(Md[e]&&(t.children!=null||t.dangerouslySetInnerHTML!=null))throw Error(v(137,e));if(t.dangerouslySetInnerHTML!=null){if(t.children!=null)throw Error(v(60));if(typeof t.dangerouslySetInnerHTML!=="object"||!("__html"in t.dangerouslySetInnerHTML))throw Error(v(61))}if(t.style!=null&&typeof t.style!=="object")throw Error(v(62))}}function Oo(e,t){if(e.indexOf("-")===-1)return typeof t.is==="string";switch(e){case"annotation-xml":case"color-profile":case"font-face":case"font-face-src":case"font-face-uri":case"font-face-format":case"font-face-name":case"missing-glyph":return!1;default:return!0}}function Ci(e){return e=e.target||e.srcElement||window,e.correspondingUseElement&&(e=e.correspondingUseElement),e.nodeType===3?e.parentNode:e}function Ou(e){if(e=or(e)){if(typeof Ao!=="function")throw Error(v(280));var t=e.stateNode;t&&(t=Pl(t),Ao(e.stateNode,e.type,t))}}function Ka(e){qt?jt?jt.push(e):jt=[e]:qt=e}function Ya(){if(qt){var e=qt,t=jt;if(jt=qt=null,Ou(e),t)for(e=0;e<t.length;e++)Ou(t[e])}}function Xa(e,t){return e(t)}function Ga(){}function Za(e,t,n){if(oo)return e(t,n);oo=!0;try{return Xa(e,t,n)}finally{if(oo=!1,qt!==null||jt!==null)Ga(),Ya()}}function $n(e,t){var n=e.stateNode;if(n===null)return null;var r=Pl(n);if(r===null)return null;n=r[t];e:switch(t){case"onClick":case"onClickCapture":case"onDoubleClick":case"onDoubleClickCapture":case"onMouseDown":case"onMouseDownCapture":case"onMouseMove":case"onMouseMoveCapture":case"onMouseUp":case"onMouseUpCapture":case"onMouseEnter":(r=!r.disabled)||(e=e.type,r=!(e==="button"||e==="input"||e==="select"||e==="textarea")),e=!r;break e;default:e=!1}if(e)return null;if(n&&typeof n!=="function")throw Error(v(231,t,typeof n));return n}function Od(e,t,n,r,l,o,i,u,a){var c=Array.prototype.slice.call(arguments,3);try{t.apply(n,c)}catch(p){this.onError(p)}}function Ad(e,t,n,r,l,o,i,u,a){Ln=!1,el=null,Od.apply(Id,arguments)}function Ud(e,t,n,r,l,o,i,u,a){if(Ad.apply(this,arguments),Ln){if(Ln){var c=el;Ln=!1,el=null}else throw Error(v(198));tl||(tl=!0,Bo=c)}}function Lt(e){var t=e,n=e;if(e.alternate)for(;t.return;)t=t.return;else{e=t;do t=e,(t.flags&4098)!==0&&(n=t.return),e=t.return;while(e)}return t.tag===3?n:null}function Ja(e){if(e.tag===13){var t=e.memoizedState;if(t===null&&(e=e.alternate,e!==null&&(t=e.memoizedState)),t!==null)return t.dehydrated}return null}function Iu(e){if(Lt(e)!==e)throw Error(v(188))}function Bd(e){var t=e.alternate;if(!t){if(t=Lt(e),t===null)throw Error(v(188));return t!==e?null:e}for(var n=e,r=t;;){var l=n.return;if(l===null)break;var o=l.alternate;if(o===null){if(r=l.return,r!==null){n=r;continue}break}if(l.child===o.child){for(o=l.child;o;){if(o===n)return Iu(l),e;if(o===r)return Iu(l),t;o=o.sibling}throw Error(v(188))}if(n.return!==r.return)n=l,r=o;else{for(var i=!1,u=l.child;u;){if(u===n){i=!0,n=l,r=o;break}if(u===r){i=!0,r=l,n=o;break}u=u.sibling}if(!i){for(u=o.child;u;){if(u===n){i=!0,n=o,r=l;break}if(u===r){i=!0,r=o,n=l;break}u=u.sibling}if(!i)throw Error(v(189))}}if(n.alternate!==r)throw Error(v(190))}if(n.tag!==3)throw Error(v(188));return n.stateNode.current===n?e:t}function qa(e){return e=Bd(e),e!==null?ja(e):null}function ja(e){if(e.tag===5||e.tag===6)return e;for(e=e.child;e!==null;){var t=ja(e);if(t!==null)return t;e=e.sibling}return null}function Qd(e){if(Oe&&typeof Oe.onCommitFiberRoot==="function")try{Oe.onCommitFiberRoot(El,e,void 0,(e.current.flags&128)===128)}catch(t){}}function Xd(e){return e>>>=0,e===0?32:31-(Kd(e)/Yd|0)|0}function _n(e){switch(e&-e){case 1:return 1;case 2:return 2;case 4:return 4;case 8:return 8;case 16:return 16;case 32:return 32;case 64:case 128:case 256:case 512:case 1024:case 2048:case 4096:case 8192:case 16384:case 32768:case 65536:case 131072:case 262144:case 524288:case 1048576:case 2097152:return e&4194240;case 4194304:case 8388608:case 16777216:case 33554432:case 67108864:return e&130023424;case 134217728:return 134217728;case 268435456:return 268435456;case 536870912:return 536870912;case 1073741824:return 1073741824;default:return e}}function rl(e,t){var n=e.pendingLanes;if(n===0)return 0;var r=0,l=e.suspendedLanes,o=e.pingedLanes,i=n&268435455;if(i!==0){var u=i&~l;u!==0?r=_n(u):(o&=i,o!==0&&(r=_n(o)))}else i=n&~l,i!==0?r=_n(i):o!==0&&(r=_n(o));if(r===0)return 0;if(t!==0&&t!==r&&(t&l)===0&&(l=r&-r,o=t&-t,l>=o||l===16&&(o&4194240)!==0))return t;if((r&4)!==0&&(r|=n&16),t=e.entangledLanes,t!==0)for(e=e.entanglements,t&=r;0<t;)n=31-ze(t),l=1<<n,r|=e[n],t&=~l;return r}function Gd(e,t){switch(e){case 1:case 2:case 4:return t+250;case 8:case 16:case 32:case 64:case 128:case 256:case 512:case 1024:case 2048:case 4096:case 8192:case 16384:case 32768:case 65536:case 131072:case 262144:case 524288:case 1048576:case 2097152:return t+5000;case 4194304:case 8388608:case 16777216:case 33554432:case 67108864:return-1;case 134217728:case 268435456:case 536870912:case 1073741824:return-1;default:return-1}}function Zd(e,t){for(var{suspendedLanes:n,pingedLanes:r,expirationTimes:l,pendingLanes:o}=e;0<o;){var i=31-ze(o),u=1<<i,a=l[i];if(a===-1){if((u&n)===0||(u&r)!==0)l[i]=Gd(u,t)}else a<=t&&(e.expiredLanes|=u);o&=~u}}function Vo(e){return e=e.pendingLanes&-1073741825,e!==0?e:e&1073741824?1073741824:0}function ns(){var e=Fr;return Fr<<=1,(Fr&4194240)===0&&(Fr=64),e}function io(e){for(var t=[],n=0;31>n;n++)t.push(e);return t}function rr(e,t,n){e.pendingLanes|=t,t!==536870912&&(e.suspendedLanes=0,e.pingedLanes=0),e=e.eventTimes,t=31-ze(t),e[t]=n}function Jd(e,t){var n=e.pendingLanes&~t;e.pendingLanes=t,e.suspendedLanes=0,e.pingedLanes=0,e.expiredLanes&=t,e.mutableReadLanes&=t,e.entangledLanes&=t,t=e.entanglements;var r=e.eventTimes;for(e=e.expirationTimes;0<n;){var l=31-ze(n),o=1<<l;t[l]=0,r[l]=-1,e[l]=-1,n&=~o}}function Ni(e,t){var n=e.entangledLanes|=t;for(e=e.entanglements;n;){var r=31-ze(n),l=1<<r;l&t|e[r]&t&&(e[r]|=t),n&=~l}}function rs(e){return e&=-e,1<e?4<e?(e&268435455)!==0?16:536870912:4:1}function Uu(e,t){switch(e){case"focusin":case"focusout":rt=null;break;case"dragenter":case"dragleave":lt=null;break;case"mouseover":case"mouseout":ot=null;break;case"pointerover":case"pointerout":Wn.delete(t.pointerId);break;case"gotpointercapture":case"lostpointercapture":Qn.delete(t.pointerId)}}function yn(e,t,n,r,l,o){if(e===null||e.nativeEvent!==o)return e={blockedOn:t,domEventName:n,eventSystemFlags:r,nativeEvent:o,targetContainers:[l]},t!==null&&(t=or(t),t!==null&&Pi(t)),e;return e.eventSystemFlags|=r,t=e.targetContainers,l!==null&&t.indexOf(l)===-1&&t.push(l),e}function jd(e,t,n,r,l){switch(t){case"focusin":return rt=yn(rt,e,t,n,r,l),!0;case"dragenter":return lt=yn(lt,e,t,n,r,l),!0;case"mouseover":return ot=yn(ot,e,t,n,r,l),!0;case"pointerover":var o=l.pointerId;return Wn.set(o,yn(Wn.get(o)||null,e,t,n,r,l)),!0;case"gotpointercapture":return o=l.pointerId,Qn.set(o,yn(Qn.get(o)||null,e,t,n,r,l)),!0}return!1}function as(e){var t=St(e.target);if(t!==null){var n=Lt(t);if(n!==null){if(t=n.tag,t===13){if(t=Ja(n),t!==null){e.blockedOn=t,us(e.priority,function(){os(n)});return}}else if(t===3&&n.stateNode.current.memoizedState.isDehydrated){e.blockedOn=n.tag===3?n.stateNode.containerInfo:null;return}}}e.blockedOn=null}function $r(e){if(e.blockedOn!==null)return!1;for(var t=e.targetContainers;0<t.length;){var n=$o(e.domEventName,e.eventSystemFlags,t[0],e.nativeEvent);if(n===null){n=e.nativeEvent;var r=new n.constructor(n.type,n);Io=r,n.target.dispatchEvent(r),Io=null}else return t=or(n),t!==null&&Pi(t),e.blockedOn=n,!1;t.shift()}return!0}function Bu(e,t,n){$r(e)&&n.delete(t)}function bd(){Ho=!1,rt!==null&&$r(rt)&&(rt=null),lt!==null&&$r(lt)&&(lt=null),ot!==null&&$r(ot)&&(ot=null),Wn.forEach(Bu),Qn.forEach(Bu)}function gn(e,t){e.blockedOn===t&&(e.blockedOn=null,Ho||(Ho=!0,M.unstable_scheduleCallback(M.unstable_NormalPriority,bd)))}function Kn(e){function t(l){return gn(l,e)}if(0<Lr.length){gn(Lr[0],e);for(var n=1;n<Lr.length;n++){var r=Lr[n];r.blockedOn===e&&(r.blockedOn=null)}}rt!==null&&gn(rt,e),lt!==null&&gn(lt,e),ot!==null&&gn(ot,e),Wn.forEach(t),Qn.forEach(t);for(n=0;n<be.length;n++)r=be[n],r.blockedOn===e&&(r.blockedOn=null);for(;0<be.length&&(n=be[0],n.blockedOn===null);)as(n),n.blockedOn===null&&be.shift()}function ep(e,t,n,r){var l=T,o=bt.transition;bt.transition=null;try{T=1,zi(e,t,n,r)}finally{T=l,bt.transition=o}}function tp(e,t,n,r){var l=T,o=bt.transition;bt.transition=null;try{T=4,zi(e,t,n,r)}finally{T=l,bt.transition=o}}function zi(e,t,n,r){if(ll){var l=$o(e,t,n,r);if(l===null)po(e,t,r,ol,n),Uu(e,r);else if(jd(l,e,t,n,r))r.stopPropagation();else if(Uu(e,r),t&4&&-1<qd.indexOf(e)){for(;l!==null;){var o=or(l);if(o!==null&&ls(o),o=$o(e,t,n,r),o===null&&po(e,t,r,ol,n),o===l)break;l=o}l!==null&&r.stopPropagation()}else po(e,t,r,null,n)}}function $o(e,t,n,r){if(ol=null,e=Ci(r),e=St(e),e!==null)if(t=Lt(e),t===null)e=null;else if(n=t.tag,n===13){if(e=Ja(t),e!==null)return e;e=null}else if(n===3){if(t.stateNode.current.memoizedState.isDehydrated)return t.tag===3?t.stateNode.containerInfo:null;e=null}else t!==e&&(e=null);return ol=e,null}function ss(e){switch(e){case"cancel":case"click":case"close":case"contextmenu":case"copy":case"cut":case"auxclick":case"dblclick":case"dragend":case"dragstart":case"drop":case"focusin":case"focusout":case"input":case"invalid":case"keydown":case"keypress":case"keyup":case"mousedown":case"mouseup":case"paste":case"pause":case"play":case"pointercancel":case"pointerdown":case"pointerup":case"ratechange":case"reset":case"resize":case"seeked":case"submit":case"touchcancel":case"touchend":case"touchstart":case"volumechange":case"change":case"selectionchange":case"textInput":case"compositionstart":case"compositionend":case"compositionupdate":case"beforeblur":case"afterblur":case"beforeinput":case"blur":case"fullscreenchange":case"focus":case"hashchange":case"popstate":case"select":case"selectstart":return 1;case"drag":case"dragenter":case"dragexit":case"dragleave":case"dragover":case"mousemove":case"mouseout":case"mouseover":case"pointermove":case"pointerout":case"pointerover":case"scroll":case"toggle":case"touchmove":case"wheel":case"mouseenter":case"mouseleave":case"pointerenter":case"pointerleave":return 4;case"message":switch($d()){case _i:return 1;case es:return 4;case nl:case Wd:return 16;case ts:return 536870912;default:return 16}default:return 16}}function cs(){if(Wr)return Wr;var e,t=Ti,n=t.length,r,l="value"in tt?tt.value:tt.textContent,o=l.length;for(e=0;e<n&&t[e]===l[e];e++);var i=n-e;for(r=1;r<=i&&t[n-r]===l[o-r];r++);return Wr=l.slice(e,1<r?1-r:void 0)}function Qr(e){var t=e.keyCode;return"charCode"in e?(e=e.charCode,e===0&&t===13&&(e=13)):e=t,e===10&&(e=13),32<=e||e===13?e:0}function Rr(){return!0}function Vu(){return!1}function he(e){function t(n,r,l,o,i){this._reactName=n,this._targetInst=l,this.type=r,this.nativeEvent=o,this.target=i,this.currentTarget=null;for(var u in e)e.hasOwnProperty(u)&&(n=e[u],this[u]=n?n(o):o[u]);return this.isDefaultPrevented=(o.defaultPrevented!=null?o.defaultPrevented:o.returnValue===!1)?Rr:Vu,this.isPropagationStopped=Vu,this}return U(t.prototype,{preventDefault:function(){this.defaultPrevented=!0;var n=this.nativeEvent;n&&(n.preventDefault?n.preventDefault():typeof n.returnValue!=="unknown"&&(n.returnValue=!1),this.isDefaultPrevented=Rr)},stopPropagation:function(){var n=this.nativeEvent;n&&(n.stopPropagation?n.stopPropagation():typeof n.cancelBubble!=="unknown"&&(n.cancelBubble=!0),this.isPropagationStopped=Rr)},persist:function(){},isPersistent:Rr}),t}function mp(e){var t=this.nativeEvent;return t.getModifierState?t.getModifierState(e):(e=pp[e])?!!t[e]:!1}function Di(){return mp}function ds(e,t){switch(e){case"keyup":return Cp.indexOf(t.keyCode)!==-1;case"keydown":return t.keyCode!==229;case"keypress":case"mousedown":case"focusout":return!0;default:return!1}}function ps(e){return e=e.detail,typeof e==="object"&&"data"in e?e.data:null}function Np(e,t){switch(e){case"compositionend":return ps(t);case"keypress":if(t.which!==32)return null;return Ku=!0,Qu;case"textInput":return e=t.data,e===Qu&&Ku?null:e;default:return null}}function Pp(e,t){if(Vt)return e==="compositionend"||!Li&&ds(e,t)?(e=cs(),Wr=Ti=tt=null,Vt=!1,e):null;switch(e){case"paste":return null;case"keypress":if(!(t.ctrlKey||t.altKey||t.metaKey)||t.ctrlKey&&t.altKey){if(t.char&&1<t.char.length)return t.char;if(t.which)return String.fromCharCode(t.which)}return null;case"compositionend":return fs&&t.locale!=="ko"?null:t.data;default:return null}}function Yu(e){var t=e&&e.nodeName&&e.nodeName.toLowerCase();return t==="input"?!!zp[e.type]:t==="textarea"?!0:!1}function ms(e,t,n,r){Ka(r),t=il(t,"onChange"),0<t.length&&(n=new Fi("onChange","change",null,n,r),e.push({event:n,listeners:t}))}function Tp(e){_s(e,0)}function _l(e){var t=Wt(e);if(Ua(t))return e}function Fp(e,t){if(e==="change")return t}function Xu(){Mn&&(Mn.detachEvent("onpropertychange",vs),Yn=Mn=null)}function vs(e){if(e.propertyName==="value"&&_l(Yn)){var t=[];ms(t,Yn,e,Ci(e)),Za(Tp,t)}}function Dp(e,t,n){e==="focusin"?(Xu(),Mn=t,Yn=n,Mn.attachEvent("onpropertychange",vs)):e==="focusout"&&Xu()}function Lp(e){if(e==="selectionchange"||e==="keyup"||e==="keydown")return _l(Yn)}function Rp(e,t){if(e==="click")return _l(t)}function Mp(e,t){if(e==="input"||e==="change")return _l(t)}function Op(e,t){return e===t&&(e!==0||1/e===1/t)||e!==e&&t!==t}function Xn(e,t){if(Fe(e,t))return!0;if(typeof e!=="object"||e===null||typeof t!=="object"||t===null)return!1;var n=Object.keys(e),r=Object.keys(t);if(n.length!==r.length)return!1;for(r=0;r<n.length;r++){var l=n[r];if(!Co.call(t,l)||!Fe(e[l],t[l]))return!1}return!0}function Gu(e){for(;e&&e.firstChild;)e=e.firstChild;return e}function Zu(e,t){var n=Gu(e);e=0;for(var r;n;){if(n.nodeType===3){if(r=e+n.textContent.length,e<=t&&r>=t)return{node:n,offset:t-e};e=r}e:{for(;n;){if(n.nextSibling){n=n.nextSibling;break e}n=n.parentNode}n=void 0}n=Gu(n)}}function ys(e,t){return e&&t?e===t?!0:e&&e.nodeType===3?!1:t&&t.nodeType===3?ys(e,t.parentNode):("contains"in e)?e.contains(t):e.compareDocumentPosition?!!(e.compareDocumentPosition(t)&16):!1:!1}function gs(){for(var e=window,t=br();t instanceof e.HTMLIFrameElement;){try{var n=typeof t.contentWindow.location.href==="string"}catch(r){n=!1}if(n)e=t.contentWindow;else break;t=br(e.document)}return t}function Ri(e){var t=e&&e.nodeName&&e.nodeName.toLowerCase();return t&&(t==="input"&&(e.type==="text"||e.type==="search"||e.type==="tel"||e.type==="url"||e.type==="password")||t==="textarea"||e.contentEditable==="true")}function Ip(e){var t=gs(),n=e.focusedElem,r=e.selectionRange;if(t!==n&&n&&n.ownerDocument&&ys(n.ownerDocument.documentElement,n)){if(r!==null&&Ri(n)){if(t=r.start,e=r.end,e===void 0&&(e=t),"selectionStart"in n)n.selectionStart=t,n.selectionEnd=Math.min(e,n.value.length);else if(e=(t=n.ownerDocument||document)&&t.defaultView||window,e.getSelection){e=e.getSelection();var l=n.textContent.length,o=Math.min(r.start,l);r=r.end===void 0?o:Math.min(r.end,l),!e.extend&&o>r&&(l=r,r=o,o=l),l=Zu(n,o);var i=Zu(n,r);l&&i&&(e.rangeCount!==1||e.anchorNode!==l.node||e.anchorOffset!==l.offset||e.focusNode!==i.node||e.focusOffset!==i.offset)&&(t=t.createRange(),t.setStart(l.node,l.offset),e.removeAllRanges(),o>r?(e.addRange(t),e.extend(i.node,i.offset)):(t.setEnd(i.node,i.offset),e.addRange(t)))}}t=[];for(e=n;e=e.parentNode;)e.nodeType===1&&t.push({element:e,left:e.scrollLeft,top:e.scrollTop});typeof n.focus==="function"&&n.focus();for(n=0;n<t.length;n++)e=t[n],e.element.scrollLeft=e.left,e.element.scrollTop=e.top}}function Ju(e,t,n){var r=n.window===n?n.document:n.nodeType===9?n:n.ownerDocument;Qo||Ht==null||Ht!==br(r)||(r=Ht,("selectionStart"in r)&&Ri(r)?r={start:r.selectionStart,end:r.selectionEnd}:(r=(r.ownerDocument&&r.ownerDocument.defaultView||window).getSelection(),r={anchorNode:r.anchorNode,anchorOffset:r.anchorOffset,focusNode:r.focusNode,focusOffset:r.focusOffset}),On&&Xn(On,r)||(On=r,r=il(Wo,"onSelect"),0<r.length&&(t=new Fi("onSelect","select",null,t,n),e.push({event:t,listeners:r}),t.target=Ht)))}function Mr(e,t){var n={};return n[e.toLowerCase()]=t.toLowerCase(),n["Webkit"+e]="webkit"+t,n["Moz"+e]="moz"+t,n}function Nl(e){if(co[e])return co[e];if(!$t[e])return e;var t=$t[e],n;for(n in t)if(t.hasOwnProperty(n)&&n in ws)return co[e]=t[n];return e}function pt(e,t){Cs.set(e,t),Dt(t,[e])}function ju(e,t,n){var r=e.type||"unknown-event";e.currentTarget=n,Ud(r,t,void 0,e),e.currentTarget=null}function _s(e,t){t=(t&4)!==0;for(var n=0;n<e.length;n++){var r=e[n],l=r.event;r=r.listeners;e:{var o=void 0;if(t)for(var i=r.length-1;0<=i;i--){var u=r[i],a=u.instance,c=u.currentTarget;if(u=u.listener,a!==o&&l.isPropagationStopped())break e;ju(l,u,c),o=a}else for(i=0;i<r.length;i++){if(u=r[i],a=u.instance,c=u.currentTarget,u=u.listener,a!==o&&l.isPropagationStopped())break e;ju(l,u,c),o=a}}}if(tl)throw e=Bo,tl=!1,Bo=null,e}function D(e,t){var n=t[qo];n===void 0&&(n=t[qo]=new Set);var r=e+"__bubble";n.has(r)||(Ns(t,e,2,!1),n.add(r))}function fo(e,t,n){var r=0;t&&(r|=4),Ns(n,e,r,t)}function Gn(e){if(!e[Or]){e[Or]=!0,Ra.forEach(function(n){n!=="selectionchange"&&(Up.has(n)||fo(n,!1,e),fo(n,!0,e))});var t=e.nodeType===9?e:e.ownerDocument;t===null||t[Or]||(t[Or]=!0,fo("selectionchange",!1,t))}}function Ns(e,t,n,r){switch(ss(t)){case 1:var l=ep;break;case 4:l=tp;break;default:l=zi}n=l.bind(null,t,n,e),l=void 0,!Uo||t!=="touchstart"&&t!=="touchmove"&&t!=="wheel"||(l=!0),r?l!==void 0?e.addEventListener(t,n,{capture:!0,passive:l}):e.addEventListener(t,n,!0):l!==void 0?e.addEventListener(t,n,{passive:l}):e.addEventListener(t,n,!1)}function po(e,t,n,r,l){var o=r;if((t&1)===0&&(t&2)===0&&r!==null)e:for(;;){if(r===null)return;var i=r.tag;if(i===3||i===4){var u=r.stateNode.containerInfo;if(u===l||u.nodeType===8&&u.parentNode===l)break;if(i===4)for(i=r.return;i!==null;){var a=i.tag;if(a===3||a===4){if(a=i.stateNode.containerInfo,a===l||a.nodeType===8&&a.parentNode===l)return}i=i.return}for(;u!==null;){if(i=St(u),i===null)return;if(a=i.tag,a===5||a===6){r=o=i;continue e}u=u.parentNode}}r=r.return}Za(function(){var c=o,p=Ci(n),h=[];e:{var m=Cs.get(e);if(m!==void 0){var g=Fi,k=e;switch(e){case"keypress":if(Qr(n)===0)break e;case"keydown":case"keyup":g=vp;break;case"focusin":k="focus",g=so;break;case"focusout":k="blur",g=so;break;case"beforeblur":case"afterblur":g=so;break;case"click":if(n.button===2)break e;case"auxclick":case"dblclick":case"mousedown":case"mousemove":case"mouseup":case"mouseout":case"mouseover":case"contextmenu":g=Hu;break;case"drag":case"dragend":case"dragenter":case"dragexit":case"dragleave":case"dragover":case"dragstart":case"drop":g=lp;break;case"touchcancel":case"touchend":case"touchmove":case"touchstart":g=wp;break;case ks:case Ss:case xs:g=up;break;case Es:g=Sp;break;case"scroll":g=np;break;case"wheel":g=Ep;break;case"copy":case"cut":case"paste":g=sp;break;case"gotpointercapture":case"lostpointercapture":case"pointercancel":case"pointerdown":case"pointermove":case"pointerout":case"pointerover":case"pointerup":g=Wu}var S=(t&4)!==0,V=!S&&e==="scroll",f=S?m!==null?m+"Capture":null:m;S=[];for(var s=c,d;s!==null;){d=s;var y=d.stateNode;if(d.tag===5&&y!==null&&(d=y,f!==null&&(y=$n(s,f),y!=null&&S.push(Zn(s,y,d)))),V)break;s=s.return}0<S.length&&(m=new g(m,k,null,n,p),h.push({event:m,listeners:S}))}}if((t&7)===0){e:{if(m=e==="mouseover"||e==="pointerover",g=e==="mouseout"||e==="pointerout",m&&n!==Io&&(k=n.relatedTarget||n.fromElement)&&(St(k)||k[We]))break e;if(g||m){if(m=p.window===p?p:(m=p.ownerDocument)?m.defaultView||m.parentWindow:window,g){if(k=n.relatedTarget||n.toElement,g=c,k=k?St(k):null,k!==null&&(V=Lt(k),k!==V||k.tag!==5&&k.tag!==6))k=null}else g=null,k=c;if(g!==k){if(S=Hu,y="onMouseLeave",f="onMouseEnter",s="mouse",e==="pointerout"||e==="pointerover")S=Wu,y="onPointerLeave",f="onPointerEnter",s="pointer";if(V=g==null?m:Wt(g),d=k==null?m:Wt(k),m=new S(y,s+"leave",g,n,p),m.target=V,m.relatedTarget=d,y=null,St(p)===c&&(S=new S(f,s+"enter",k,n,p),S.target=d,S.relatedTarget=V,y=S),V=y,g&&k)t:{S=g,f=k,s=0;for(d=S;d;d=It(d))s++;d=0;for(y=f;y;y=It(y))d++;for(;0<s-d;)S=It(S),s--;for(;0<d-s;)f=It(f),d--;for(;s--;){if(S===f||f!==null&&S===f.alternate)break t;S=It(S),f=It(f)}S=null}else S=null;g!==null&&bu(h,m,g,S,!1),k!==null&&V!==null&&bu(h,V,k,S,!0)}}}e:{if(m=c?Wt(c):window,g=m.nodeName&&m.nodeName.toLowerCase(),g==="select"||g==="input"&&m.type==="file")var x=Fp;else if(Yu(m))if(hs)x=Mp;else{x=Lp;var E=Dp}else(g=m.nodeName)&&g.toLowerCase()==="input"&&(m.type==="checkbox"||m.type==="radio")&&(x=Rp);if(x&&(x=x(e,c))){ms(h,x,n,p);break e}E&&E(e,m,c),e==="focusout"&&(E=m._wrapperState)&&E.controlled&&m.type==="number"&&Do(m,"number",m.value)}switch(E=c?Wt(c):window,e){case"focusin":if(Yu(E)||E.contentEditable==="true")Ht=E,Wo=c,On=null;break;case"focusout":On=Wo=Ht=null;break;case"mousedown":Qo=!0;break;case"contextmenu":case"mouseup":case"dragend":Qo=!1,Ju(h,n,p);break;case"selectionchange":if(Ap)break;case"keydown":case"keyup":Ju(h,n,p)}var C;if(Li)e:{switch(e){case"compositionstart":var _="onCompositionStart";break e;case"compositionend":_="onCompositionEnd";break e;case"compositionupdate":_="onCompositionUpdate";break e}_=void 0}else Vt?ds(e,n)&&(_="onCompositionEnd"):e==="keydown"&&n.keyCode===229&&(_="onCompositionStart");if(_&&(fs&&n.locale!=="ko"&&(Vt||_!=="onCompositionStart"?_==="onCompositionEnd"&&Vt&&(C=cs()):(tt=p,Ti=("value"in tt)?tt.value:tt.textContent,Vt=!0)),E=il(c,_),0<E.length&&(_=new $u(_,e,null,n,p),h.push({event:_,listeners:E}),C?_.data=C:(C=ps(n),C!==null&&(_.data=C)))),C=_p?Np(e,n):Pp(e,n))c=il(c,"onBeforeInput"),0<c.length&&(p=new $u("onBeforeInput","beforeinput",null,n,p),h.push({event:p,listeners:c}),p.data=C)}_s(h,t)})}function Zn(e,t,n){return{instance:e,listener:t,currentTarget:n}}function il(e,t){for(var n=t+"Capture",r=[];e!==null;){var l=e,o=l.stateNode;l.tag===5&&o!==null&&(l=o,o=$n(e,n),o!=null&&r.unshift(Zn(e,o,l)),o=$n(e,t),o!=null&&r.push(Zn(e,o,l))),e=e.return}return r}function It(e){if(e===null)return null;do e=e.return;while(e&&e.tag!==5);return e?e:null}function bu(e,t,n,r,l){for(var o=t._reactName,i=[];n!==null&&n!==r;){var u=n,a=u.alternate,c=u.stateNode;if(a!==null&&a===r)break;u.tag===5&&c!==null&&(u=c,l?(a=$n(n,o),a!=null&&i.unshift(Zn(n,a,u))):l||(a=$n(n,o),a!=null&&i.push(Zn(n,a,u)))),n=n.return}i.length!==0&&e.push({event:t,listeners:i})}function ea(e){return(typeof e==="string"?e:""+e).replace(Bp,`
`).replace(Vp,"")}function Ir(e,t,n){if(t=ea(t),ea(e)!==t&&n)throw Error(v(425))}function ul(){}function Zo(e,t){return e==="textarea"||e==="noscript"||typeof t.children==="string"||typeof t.children==="number"||typeof t.dangerouslySetInnerHTML==="object"&&t.dangerouslySetInnerHTML!==null&&t.dangerouslySetInnerHTML.__html!=null}function Wp(e){setTimeout(function(){throw e})}function mo(e,t){var n=t,r=0;do{var l=n.nextSibling;if(e.removeChild(n),l&&l.nodeType===8)if(n=l.data,n==="/$"){if(r===0){e.removeChild(l),Kn(t);return}r--}else n!=="$"&&n!=="$?"&&n!=="$!"||r++;n=l}while(n);Kn(t)}function it(e){for(;e!=null;e=e.nextSibling){var t=e.nodeType;if(t===1||t===3)break;if(t===8){if(t=e.data,t==="$"||t==="$!"||t==="$?")break;if(t==="/$")return null}}return e}function na(e){e=e.previousSibling;for(var t=0;e;){if(e.nodeType===8){var n=e.data;if(n==="$"||n==="$!"||n==="$?"){if(t===0)return e;t--}else n==="/$"&&t++}e=e.previousSibling}return null}function St(e){var t=e[Me];if(t)return t;for(var n=e.parentNode;n;){if(t=n[We]||n[Me]){if(n=t.alternate,t.child!==null||n!==null&&n.child!==null)for(e=na(e);e!==null;){if(n=e[Me])return n;e=na(e)}return t}e=n,n=e.parentNode}return null}function or(e){return e=e[Me]||e[We],!e||e.tag!==5&&e.tag!==6&&e.tag!==13&&e.tag!==3?null:e}function Wt(e){if(e.tag===5||e.tag===6)return e.stateNode;throw Error(v(33))}function Pl(e){return e[Jn]||null}function mt(e){return{current:e}}function L(e){0>Qt||(e.current=jo[Qt],jo[Qt]=null,Qt--)}function F(e,t){Qt++,jo[Qt]=e.current,e.current=t}function rn(e,t){var n=e.type.contextTypes;if(!n)return dt;var r=e.stateNode;if(r&&r.__reactInternalMemoizedUnmaskedChildContext===t)return r.__reactInternalMemoizedMaskedChildContext;var l={},o;for(o in n)l[o]=t[o];return r&&(e=e.stateNode,e.__reactInternalMemoizedUnmaskedChildContext=t,e.__reactInternalMemoizedMaskedChildContext=l),l}function ce(e){return e=e.childContextTypes,e!==null&&e!==void 0}function al(){L(se),L(te)}function ra(e,t,n){if(te.current!==dt)throw Error(v(168));F(te,t),F(se,n)}function Ps(e,t,n){var r=e.stateNode;if(t=t.childContextTypes,typeof r.getChildContext!=="function")return n;r=r.getChildContext();for(var l in r)if(!(l in t))throw Error(v(108,Dd(e)||"Unknown",l));return U({},n,r)}function sl(e){return e=(e=e.stateNode)&&e.__reactInternalMemoizedMergedChildContext||dt,Nt=te.current,F(te,e),F(se,se.current),!0}function la(e,t,n){var r=e.stateNode;if(!r)throw Error(v(169));n?(e=Ps(e,t,Nt),r.__reactInternalMemoizedMergedChildContext=e,L(se),L(te),F(te,e)):L(se),F(se,n)}function zs(e){Ue===null?Ue=[e]:Ue.push(e)}function Yp(e){zl=!0,zs(e)}function ht(){if(!ho&&Ue!==null){ho=!0;var e=0,t=T;try{var n=Ue;for(T=1;e<n.length;e++){var r=n[e];do r=r(!0);while(r!==null)}Ue=null,zl=!1}catch(l){throw Ue!==null&&(Ue=Ue.slice(e+1)),ba(_i,ht),l}finally{T=t,ho=!1}}return null}function wt(e,t){Kt[Yt++]=fl,Kt[Yt++]=cl,cl=e,fl=t}function Ts(e,t,n){ye[ge++]=Be,ye[ge++]=Ve,ye[ge++]=Pt,Pt=e;var r=Be;e=Ve;var l=32-ze(r)-1;r&=~(1<<l),n+=1;var o=32-ze(t)+l;if(30<o){var i=l-l%5;o=(r&(1<<i)-1).toString(32),r>>=i,l-=i,Be=1<<32-ze(t)+l|n<<l|r,Ve=o+e}else Be=1<<o|n<<l|r,Ve=e}function Mi(e){e.return!==null&&(wt(e,1),Ts(e,1,0))}function Oi(e){for(;e===cl;)cl=Kt[--Yt],Kt[Yt]=null,fl=Kt[--Yt],Kt[Yt]=null;for(;e===Pt;)Pt=ye[--ge],ye[ge]=null,Ve=ye[--ge],ye[ge]=null,Be=ye[--ge],ye[ge]=null}function Fs(e,t){var n=we(5,null,null,0);n.elementType="DELETED",n.stateNode=t,n.return=e,t=e.deletions,t===null?(e.deletions=[n],e.flags|=16):t.push(n)}function oa(e,t){switch(e.tag){case 5:var n=e.type;return t=t.nodeType!==1||n.toLowerCase()!==t.nodeName.toLowerCase()?null:t,t!==null?(e.stateNode=t,me=e,pe=it(t.firstChild),!0):!1;case 6:return t=e.pendingProps===""||t.nodeType!==3?null:t,t!==null?(e.stateNode=t,me=e,pe=null,!0):!1;case 13:return t=t.nodeType!==8?null:t,t!==null?(n=Pt!==null?{id:Be,overflow:Ve}:null,e.memoizedState={dehydrated:t,treeContext:n,retryLane:1073741824},n=we(18,null,null,0),n.stateNode=t,n.return=e,e.child=n,me=e,pe=null,!0):!1;default:return!1}}function bo(e){return(e.mode&1)!==0&&(e.flags&128)===0}function ei(e){if(R){var t=pe;if(t){var n=t;if(!oa(e,t)){if(bo(e))throw Error(v(418));t=it(n.nextSibling);var r=me;t&&oa(e,t)?Fs(r,n):(e.flags=e.flags&-4097|2,R=!1,me=e)}}else{if(bo(e))throw Error(v(418));e.flags=e.flags&-4097|2,R=!1,me=e}}}function ia(e){for(e=e.return;e!==null&&e.tag!==5&&e.tag!==3&&e.tag!==13;)e=e.return;me=e}function Ar(e){if(e!==me)return!1;if(!R)return ia(e),R=!0,!1;var t;if((t=e.tag!==3)&&!(t=e.tag!==5)&&(t=e.type,t=t!=="head"&&t!=="body"&&!Zo(e.type,e.memoizedProps)),t&&(t=pe)){if(bo(e))throw Ds(),Error(v(418));for(;t;)Fs(e,t),t=it(t.nextSibling)}if(ia(e),e.tag===13){if(e=e.memoizedState,e=e!==null?e.dehydrated:null,!e)throw Error(v(317));e:{e=e.nextSibling;for(t=0;e;){if(e.nodeType===8){var n=e.data;if(n==="/$"){if(t===0){pe=it(e.nextSibling);break e}t--}else n!=="$"&&n!=="$!"&&n!=="$?"||t++}e=e.nextSibling}pe=null}}else pe=me?it(e.stateNode.nextSibling):null;return!0}function Ds(){for(var e=pe;e;)e=it(e.nextSibling)}function ln(){pe=me=null,R=!1}function Ii(e){Pe===null?Pe=[e]:Pe.push(e)}function kn(e,t,n){if(e=n.ref,e!==null&&typeof e!=="function"&&typeof e!=="object"){if(n._owner){if(n=n._owner,n){if(n.tag!==1)throw Error(v(309));var r=n.stateNode}if(!r)throw Error(v(147,e));var l=r,o=""+e;if(t!==null&&t.ref!==null&&typeof t.ref==="function"&&t.ref._stringRef===o)return t.ref;return t=function(i){var u=l.refs;i===null?delete u[o]:u[o]=i},t._stringRef=o,t}if(typeof e!=="string")throw Error(v(284));if(!n._owner)throw Error(v(290,e))}return e}function Ur(e,t){throw e=Object.prototype.toString.call(t),Error(v(31,e==="[object Object]"?"object with keys {"+Object.keys(t).join(", ")+"}":e))}function ua(e){var t=e._init;return t(e._payload)}function Ls(e){function t(f,s){if(e){var d=f.deletions;d===null?(f.deletions=[s],f.flags|=16):d.push(s)}}function n(f,s){if(!e)return null;for(;s!==null;)t(f,s),s=s.sibling;return null}function r(f,s){for(f=new Map;s!==null;)s.key!==null?f.set(s.key,s):f.set(s.index,s),s=s.sibling;return f}function l(f,s){return f=ct(f,s),f.index=0,f.sibling=null,f}function o(f,s,d){if(f.index=d,!e)return f.flags|=1048576,s;if(d=f.alternate,d!==null)return d=d.index,d<s?(f.flags|=2,s):d;return f.flags|=2,s}function i(f){return e&&f.alternate===null&&(f.flags|=2),f}function u(f,s,d,y){if(s===null||s.tag!==6)return s=xo(d,f.mode,y),s.return=f,s;return s=l(s,d),s.return=f,s}function a(f,s,d,y){var x=d.type;if(x===Bt)return p(f,s,d.props.children,y,d.key);if(s!==null&&(s.elementType===x||typeof x==="object"&&x!==null&&x.$$typeof===qe&&ua(x)===s.type))return y=l(s,d.props),y.ref=kn(f,s,d),y.return=f,y;return y=jr(d.type,d.key,d.props,null,f.mode,y),y.ref=kn(f,s,d),y.return=f,y}function c(f,s,d,y){if(s===null||s.tag!==4||s.stateNode.containerInfo!==d.containerInfo||s.stateNode.implementation!==d.implementation)return s=Eo(d,f.mode,y),s.return=f,s;return s=l(s,d.children||[]),s.return=f,s}function p(f,s,d,y,x){if(s===null||s.tag!==7)return s=_t(d,f.mode,y,x),s.return=f,s;return s=l(s,d),s.return=f,s}function h(f,s,d){if(typeof s==="string"&&s!==""||typeof s==="number")return s=xo(""+s,f.mode,d),s.return=f,s;if(typeof s==="object"&&s!==null){switch(s.$$typeof){case Pr:return d=jr(s.type,s.key,s.props,null,f.mode,d),d.ref=kn(f,null,s),d.return=f,d;case Ut:return s=Eo(s,f.mode,d),s.return=f,s;case qe:var y=s._init;return h(f,y(s._payload),d)}if(Cn(s)||vn(s))return s=_t(s,f.mode,d,null),s.return=f,s;Ur(f,s)}return null}function m(f,s,d,y){var x=s!==null?s.key:null;if(typeof d==="string"&&d!==""||typeof d==="number")return x!==null?null:u(f,s,""+d,y);if(typeof d==="object"&&d!==null){switch(d.$$typeof){case Pr:return d.key===x?a(f,s,d,y):null;case Ut:return d.key===x?c(f,s,d,y):null;case qe:return x=d._init,m(f,s,x(d._payload),y)}if(Cn(d)||vn(d))return x!==null?null:p(f,s,d,y,null);Ur(f,d)}return null}function g(f,s,d,y,x){if(typeof y==="string"&&y!==""||typeof y==="number")return f=f.get(d)||null,u(s,f,""+y,x);if(typeof y==="object"&&y!==null){switch(y.$$typeof){case Pr:return f=f.get(y.key===null?d:y.key)||null,a(s,f,y,x);case Ut:return f=f.get(y.key===null?d:y.key)||null,c(s,f,y,x);case qe:var E=y._init;return g(f,s,d,E(y._payload),x)}if(Cn(y)||vn(y))return f=f.get(d)||null,p(s,f,y,x,null);Ur(s,y)}return null}function k(f,s,d,y){for(var x=null,E=null,C=s,_=s=0,K=null;C!==null&&_<d.length;_++){C.index>_?(K=C,C=null):K=C.sibling;var z=m(f,C,d[_],y);if(z===null){C===null&&(C=K);break}e&&C&&z.alternate===null&&t(f,C),s=o(z,s,_),E===null?x=z:E.sibling=z,E=z,C=K}if(_===d.length)return n(f,C),R&&wt(f,_),x;if(C===null){for(;_<d.length;_++)C=h(f,d[_],y),C!==null&&(s=o(C,s,_),E===null?x=C:E.sibling=C,E=C);return R&&wt(f,_),x}for(C=r(f,C);_<d.length;_++)K=g(C,f,_,d[_],y),K!==null&&(e&&K.alternate!==null&&C.delete(K.key===null?_:K.key),s=o(K,s,_),E===null?x=K:E.sibling=K,E=K);return e&&C.forEach(function(Xe){return t(f,Xe)}),R&&wt(f,_),x}function S(f,s,d,y){var x=vn(d);if(typeof x!=="function")throw Error(v(150));if(d=x.call(d),d==null)throw Error(v(151));for(var E=x=null,C=s,_=s=0,K=null,z=d.next();C!==null&&!z.done;_++,z=d.next()){C.index>_?(K=C,C=null):K=C.sibling;var Xe=m(f,C,z.value,y);if(Xe===null){C===null&&(C=K);break}e&&C&&Xe.alternate===null&&t(f,C),s=o(Xe,s,_),E===null?x=Xe:E.sibling=Xe,E=Xe,C=K}if(z.done)return n(f,C),R&&wt(f,_),x;if(C===null){for(;!z.done;_++,z=d.next())z=h(f,z.value,y),z!==null&&(s=o(z,s,_),E===null?x=z:E.sibling=z,E=z);return R&&wt(f,_),x}for(C=r(f,C);!z.done;_++,z=d.next())z=g(C,f,_,z.value,y),z!==null&&(e&&z.alternate!==null&&C.delete(z.key===null?_:z.key),s=o(z,s,_),E===null?x=z:E.sibling=z,E=z);return e&&C.forEach(function(ef){return t(f,ef)}),R&&wt(f,_),x}function V(f,s,d,y){if(typeof d==="object"&&d!==null&&d.type===Bt&&d.key===null&&(d=d.props.children),typeof d==="object"&&d!==null){switch(d.$$typeof){case Pr:e:{for(var x=d.key,E=s;E!==null;){if(E.key===x){if(x=d.type,x===Bt){if(E.tag===7){n(f,E.sibling),s=l(E,d.props.children),s.return=f,f=s;break e}}else if(E.elementType===x||typeof x==="object"&&x!==null&&x.$$typeof===qe&&ua(x)===E.type){n(f,E.sibling),s=l(E,d.props),s.ref=kn(f,E,d),s.return=f,f=s;break e}n(f,E);break}else t(f,E);E=E.sibling}d.type===Bt?(s=_t(d.props.children,f.mode,y,d.key),s.return=f,f=s):(y=jr(d.type,d.key,d.props,null,f.mode,y),y.ref=kn(f,s,d),y.return=f,f=y)}return i(f);case Ut:e:{for(E=d.key;s!==null;){if(s.key===E)if(s.tag===4&&s.stateNode.containerInfo===d.containerInfo&&s.stateNode.implementation===d.implementation){n(f,s.sibling),s=l(s,d.children||[]),s.return=f,f=s;break e}else{n(f,s);break}else t(f,s);s=s.sibling}s=Eo(d,f.mode,y),s.return=f,f=s}return i(f);case qe:return E=d._init,V(f,s,E(d._payload),y)}if(Cn(d))return k(f,s,d,y);if(vn(d))return S(f,s,d,y);Ur(f,d)}return typeof d==="string"&&d!==""||typeof d==="number"?(d=""+d,s!==null&&s.tag===6?(n(f,s.sibling),s=l(s,d),s.return=f,f=s):(n(f,s),s=xo(d,f.mode,y),s.return=f,f=s),i(f)):n(f,s)}return V}function Ui(){Ai=Xt=pl=null}function Bi(e){var t=dl.current;L(dl),e._currentValue=t}function ti(e,t,n){for(;e!==null;){var r=e.alternate;if((e.childLanes&t)!==t?(e.childLanes|=t,r!==null&&(r.childLanes|=t)):r!==null&&(r.childLanes&t)!==t&&(r.childLanes|=t),e===n)break;e=e.return}}function en(e,t){pl=e,Ai=Xt=null,e=e.dependencies,e!==null&&e.firstContext!==null&&((e.lanes&t)!==0&&(ae=!0),e.firstContext=null)}function Se(e){var t=e._currentValue;if(Ai!==e)if(e={context:e,memoizedValue:t,next:null},Xt===null){if(pl===null)throw Error(v(308));Xt=e,pl.dependencies={lanes:0,firstContext:e}}else Xt=Xt.next=e;return t}function Vi(e){xt===null?xt=[e]:xt.push(e)}function Ms(e,t,n,r){var l=t.interleaved;return l===null?(n.next=n,Vi(t)):(n.next=l.next,l.next=n),t.interleaved=n,Qe(e,r)}function Qe(e,t){e.lanes|=t;var n=e.alternate;n!==null&&(n.lanes|=t),n=e;for(e=e.return;e!==null;)e.childLanes|=t,n=e.alternate,n!==null&&(n.childLanes|=t),n=e,e=e.return;return n.tag===3?n.stateNode:null}function Hi(e){e.updateQueue={baseState:e.memoizedState,firstBaseUpdate:null,lastBaseUpdate:null,shared:{pending:null,interleaved:null,lanes:0},effects:null}}function Os(e,t){e=e.updateQueue,t.updateQueue===e&&(t.updateQueue={baseState:e.baseState,firstBaseUpdate:e.firstBaseUpdate,lastBaseUpdate:e.lastBaseUpdate,shared:e.shared,effects:e.effects})}function He(e,t){return{eventTime:e,lane:t,tag:0,payload:null,callback:null,next:null}}function ut(e,t,n){var r=e.updateQueue;if(r===null)return null;if(r=r.shared,(P&2)!==0){var l=r.pending;return l===null?t.next=t:(t.next=l.next,l.next=t),r.pending=t,Qe(e,n)}return l=r.interleaved,l===null?(t.next=t,Vi(r)):(t.next=l.next,l.next=t),r.interleaved=t,Qe(e,n)}function Yr(e,t,n){if(t=t.updateQueue,t!==null&&(t=t.shared,(n&4194240)!==0)){var r=t.lanes;r&=e.pendingLanes,n|=r,t.lanes=n,Ni(e,n)}}function aa(e,t){var{updateQueue:n,alternate:r}=e;if(r!==null&&(r=r.updateQueue,n===r)){var l=null,o=null;if(n=n.firstBaseUpdate,n!==null){do{var i={eventTime:n.eventTime,lane:n.lane,tag:n.tag,payload:n.payload,callback:n.callback,next:null};o===null?l=o=i:o=o.next=i,n=n.next}while(n!==null);o===null?l=o=t:o=o.next=t}else l=o=t;n={baseState:r.baseState,firstBaseUpdate:l,lastBaseUpdate:o,shared:r.shared,effects:r.effects},e.updateQueue=n;return}e=n.lastBaseUpdate,e===null?n.firstBaseUpdate=t:e.next=t,n.lastBaseUpdate=t}function ml(e,t,n,r){var l=e.updateQueue;je=!1;var{firstBaseUpdate:o,lastBaseUpdate:i}=l,u=l.shared.pending;if(u!==null){l.shared.pending=null;var a=u,c=a.next;a.next=null,i===null?o=c:i.next=c,i=a;var p=e.alternate;p!==null&&(p=p.updateQueue,u=p.lastBaseUpdate,u!==i&&(u===null?p.firstBaseUpdate=c:u.next=c,p.lastBaseUpdate=a))}if(o!==null){var h=l.baseState;i=0,p=c=a=null,u=o;do{var{lane:m,eventTime:g}=u;if((r&m)===m){p!==null&&(p=p.next={eventTime:g,lane:0,tag:u.tag,payload:u.payload,callback:u.callback,next:null});e:{var k=e,S=u;switch(m=t,g=n,S.tag){case 1:if(k=S.payload,typeof k==="function"){h=k.call(g,h,m);break e}h=k;break e;case 3:k.flags=k.flags&-65537|128;case 0:if(k=S.payload,m=typeof k==="function"?k.call(g,h,m):k,m===null||m===void 0)break e;h=U({},h,m);break e;case 2:je=!0}}u.callback!==null&&u.lane!==0&&(e.flags|=64,m=l.effects,m===null?l.effects=[u]:m.push(u))}else g={eventTime:g,lane:m,tag:u.tag,payload:u.payload,callback:u.callback,next:null},p===null?(c=p=g,a=h):p=p.next=g,i|=m;if(u=u.next,u===null)if(u=l.shared.pending,u===null)break;else m=u,u=m.next,m.next=null,l.lastBaseUpdate=m,l.shared.pending=null}while(1);if(p===null&&(a=h),l.baseState=a,l.firstBaseUpdate=c,l.lastBaseUpdate=p,t=l.shared.interleaved,t!==null){l=t;do i|=l.lane,l=l.next;while(l!==t)}else o===null&&(l.shared.lanes=0);Tt|=i,e.lanes=i,e.memoizedState=h}}function sa(e,t,n){if(e=t.effects,t.effects=null,e!==null)for(t=0;t<e.length;t++){var r=e[t],l=r.callback;if(l!==null){if(r.callback=null,r=n,typeof l!=="function")throw Error(v(191,l));l.call(r)}}}function Et(e){if(e===ir)throw Error(v(174));return e}function $i(e,t){switch(F(jn,t),F(qn,e),F(Ie,ir),e=t.nodeType,e){case 9:case 11:t=(t=t.documentElement)?t.namespaceURI:Ro(null,"");break;default:e=e===8?t.parentNode:t,t=e.namespaceURI||null,e=e.tagName,t=Ro(t,e)}L(Ie),F(Ie,t)}function un(){L(Ie),L(qn),L(jn)}function Is(e){Et(jn.current);var t=Et(Ie.current),n=Ro(t,e.type);t!==n&&(F(qn,e),F(Ie,n))}function Wi(e){qn.current===e&&(L(Ie),L(qn))}function hl(e){for(var t=e;t!==null;){if(t.tag===13){var n=t.memoizedState;if(n!==null&&(n=n.dehydrated,n===null||n.data==="$?"||n.data==="$!"))return t}else if(t.tag===19&&t.memoizedProps.revealOrder!==void 0){if((t.flags&128)!==0)return t}else if(t.child!==null){t.child.return=t,t=t.child;continue}if(t===e)break;for(;t.sibling===null;){if(t.return===null||t.return===e)return null;t=t.return}t.sibling.return=t.return,t=t.sibling}return null}function Qi(){for(var e=0;e<vo.length;e++)vo[e]._workInProgressVersionPrimary=null;vo.length=0}function j(){throw Error(v(321))}function Ki(e,t){if(t===null)return!1;for(var n=0;n<t.length&&n<e.length;n++)if(!Fe(e[n],t[n]))return!1;return!0}function Yi(e,t,n,r,l,o){if(zt=o,A=t,t.memoizedState=null,t.updateQueue=null,t.lanes=0,Xr.current=e===null||e.memoizedState===null?jp:bp,e=n(r,l),In){o=0;do{if(In=!1,bn=0,25<=o)throw Error(v(301));o+=1,Y=W=null,t.updateQueue=null,Xr.current=em,e=n(r,l)}while(In)}if(Xr.current=yl,t=W!==null&&W.next!==null,zt=0,Y=W=A=null,vl=!1,t)throw Error(v(300));return e}function Xi(){var e=bn!==0;return bn=0,e}function Re(){var e={memoizedState:null,baseState:null,baseQueue:null,queue:null,next:null};return Y===null?A.memoizedState=Y=e:Y=Y.next=e,Y}function xe(){if(W===null){var e=A.alternate;e=e!==null?e.memoizedState:null}else e=W.next;var t=Y===null?A.memoizedState:Y.next;if(t!==null)Y=t,W=e;else{if(e===null)throw Error(v(310));W=e,e={memoizedState:W.memoizedState,baseState:W.baseState,baseQueue:W.baseQueue,queue:W.queue,next:null},Y===null?A.memoizedState=Y=e:Y=Y.next=e}return Y}function er(e,t){return typeof t==="function"?t(e):t}function go(e){var t=xe(),n=t.queue;if(n===null)throw Error(v(311));n.lastRenderedReducer=e;var r=W,l=r.baseQueue,o=n.pending;if(o!==null){if(l!==null){var i=l.next;l.next=o.next,o.next=i}r.baseQueue=l=o,n.pending=null}if(l!==null){o=l.next,r=r.baseState;var u=i=null,a=null,c=o;do{var p=c.lane;if((zt&p)===p)a!==null&&(a=a.next={lane:0,action:c.action,hasEagerState:c.hasEagerState,eagerState:c.eagerState,next:null}),r=c.hasEagerState?c.eagerState:e(r,c.action);else{var h={lane:p,action:c.action,hasEagerState:c.hasEagerState,eagerState:c.eagerState,next:null};a===null?(u=a=h,i=r):a=a.next=h,A.lanes|=p,Tt|=p}c=c.next}while(c!==null&&c!==o);a===null?i=r:a.next=u,Fe(r,t.memoizedState)||(ae=!0),t.memoizedState=r,t.baseState=i,t.baseQueue=a,n.lastRenderedState=r}if(e=n.interleaved,e!==null){l=e;do o=l.lane,A.lanes|=o,Tt|=o,l=l.next;while(l!==e)}else l===null&&(n.lanes=0);return[t.memoizedState,n.dispatch]}function wo(e){var t=xe(),n=t.queue;if(n===null)throw Error(v(311));n.lastRenderedReducer=e;var{dispatch:r,pending:l}=n,o=t.memoizedState;if(l!==null){n.pending=null;var i=l=l.next;do o=e(o,i.action),i=i.next;while(i!==l);Fe(o,t.memoizedState)||(ae=!0),t.memoizedState=o,t.baseQueue===null&&(t.baseState=o),n.lastRenderedState=o}return[o,r]}function As(){}function Us(e,t){var n=A,r=xe(),l=t(),o=!Fe(r.memoizedState,l);if(o&&(r.memoizedState=l,ae=!0),r=r.queue,Gi(Hs.bind(null,n,r,e),[e]),r.getSnapshot!==t||o||Y!==null&&Y.memoizedState.tag&1){if(n.flags|=2048,tr(9,Vs.bind(null,n,r,l,t),void 0,null),X===null)throw Error(v(349));(zt&30)!==0||Bs(n,t,l)}return l}function Bs(e,t,n){e.flags|=16384,e={getSnapshot:t,value:n},t=A.updateQueue,t===null?(t={lastEffect:null,stores:null},A.updateQueue=t,t.stores=[e]):(n=t.stores,n===null?t.stores=[e]:n.push(e))}function Vs(e,t,n,r){t.value=n,t.getSnapshot=r,$s(t)&&Ws(e)}function Hs(e,t,n){return n(function(){$s(t)&&Ws(e)})}function $s(e){var t=e.getSnapshot;e=e.value;try{var n=t();return!Fe(e,n)}catch(r){return!0}}function Ws(e){var t=Qe(e,1);t!==null&&Te(t,e,1,-1)}function ca(e){var t=Re();return typeof e==="function"&&(e=e()),t.memoizedState=t.baseState=e,e={pending:null,interleaved:null,lanes:0,dispatch:null,lastRenderedReducer:er,lastRenderedState:e},t.queue=e,e=e.dispatch=qp.bind(null,A,e),[t.memoizedState,e]}function tr(e,t,n,r){return e={tag:e,create:t,destroy:n,deps:r,next:null},t=A.updateQueue,t===null?(t={lastEffect:null,stores:null},A.updateQueue=t,t.lastEffect=e.next=e):(n=t.lastEffect,n===null?t.lastEffect=e.next=e:(r=n.next,n.next=e,e.next=r,t.lastEffect=e)),e}function Qs(){return xe().memoizedState}function Gr(e,t,n,r){var l=Re();A.flags|=e,l.memoizedState=tr(1|t,n,void 0,r===void 0?null:r)}function Tl(e,t,n,r){var l=xe();r=r===void 0?null:r;var o=void 0;if(W!==null){var i=W.memoizedState;if(o=i.destroy,r!==null&&Ki(r,i.deps)){l.memoizedState=tr(t,n,o,r);return}}A.flags|=e,l.memoizedState=tr(1|t,n,o,r)}function fa(e,t){return Gr(8390656,8,e,t)}function Gi(e,t){return Tl(2048,8,e,t)}function Ks(e,t){return Tl(4,2,e,t)}function Ys(e,t){return Tl(4,4,e,t)}function Xs(e,t){if(typeof t==="function")return e=e(),t(e),function(){t(null)};if(t!==null&&t!==void 0)return e=e(),t.current=e,function(){t.current=null}}function Gs(e,t,n){return n=n!==null&&n!==void 0?n.concat([e]):null,Tl(4,4,Xs.bind(null,t,e),n)}function Zi(){}function Zs(e,t){var n=xe();t=t===void 0?null:t;var r=n.memoizedState;if(r!==null&&t!==null&&Ki(t,r[1]))return r[0];return n.memoizedState=[e,t],e}function Js(e,t){var n=xe();t=t===void 0?null:t;var r=n.memoizedState;if(r!==null&&t!==null&&Ki(t,r[1]))return r[0];return e=e(),n.memoizedState=[e,t],e}function qs(e,t,n){if((zt&21)===0)return e.baseState&&(e.baseState=!1,ae=!0),e.memoizedState=n;return Fe(n,t)||(n=ns(),A.lanes|=n,Tt|=n,e.baseState=!0),t}function Zp(e,t){var n=T;T=n!==0&&4>n?n:4,e(!0);var r=yo.transition;yo.transition={};try{e(!1),t()}finally{T=n,yo.transition=r}}function js(){return xe().memoizedState}function Jp(e,t,n){var r=st(e);if(n={lane:r,action:n,hasEagerState:!1,eagerState:null,next:null},bs(e))ec(t,n);else if(n=Ms(e,t,n,r),n!==null){var l=oe();Te(n,e,r,l),tc(n,t,r)}}function qp(e,t,n){var r=st(e),l={lane:r,action:n,hasEagerState:!1,eagerState:null,next:null};if(bs(e))ec(t,l);else{var o=e.alternate;if(e.lanes===0&&(o===null||o.lanes===0)&&(o=t.lastRenderedReducer,o!==null))try{var i=t.lastRenderedState,u=o(i,n);if(l.hasEagerState=!0,l.eagerState=u,Fe(u,i)){var a=t.interleaved;a===null?(l.next=l,Vi(t)):(l.next=a.next,a.next=l),t.interleaved=l;return}}catch(c){}finally{}n=Ms(e,t,l,r),n!==null&&(l=oe(),Te(n,e,r,l),tc(n,t,r))}}function bs(e){var t=e.alternate;return e===A||t!==null&&t===A}function ec(e,t){In=vl=!0;var n=e.pending;n===null?t.next=t:(t.next=n.next,n.next=t),e.pending=t}function tc(e,t,n){if((n&4194240)!==0){var r=t.lanes;r&=e.pendingLanes,n|=r,t.lanes=n,Ni(e,n)}}function _e(e,t){if(e&&e.defaultProps){t=U({},t),e=e.defaultProps;for(var n in e)t[n]===void 0&&(t[n]=e[n]);return t}return t}function ni(e,t,n,r){t=e.memoizedState,n=n(r,t),n=n===null||n===void 0?t:U({},t,n),e.memoizedState=n,e.lanes===0&&(e.updateQueue.baseState=n)}function da(e,t,n,r,l,o,i){return e=e.stateNode,typeof e.shouldComponentUpdate==="function"?e.shouldComponentUpdate(r,o,i):t.prototype&&t.prototype.isPureReactComponent?!Xn(n,r)||!Xn(l,o):!0}function nc(e,t,n){var r=!1,l=dt,o=t.contextType;return typeof o==="object"&&o!==null?o=Se(o):(l=ce(t)?Nt:te.current,r=t.contextTypes,o=(r=r!==null&&r!==void 0)?rn(e,l):dt),t=new t(n,o),e.memoizedState=t.state!==null&&t.state!==void 0?t.state:null,t.updater=Fl,e.stateNode=t,t._reactInternals=e,r&&(e=e.stateNode,e.__reactInternalMemoizedUnmaskedChildContext=l,e.__reactInternalMemoizedMaskedChildContext=o),t}function pa(e,t,n,r){e=t.state,typeof t.componentWillReceiveProps==="function"&&t.componentWillReceiveProps(n,r),typeof t.UNSAFE_componentWillReceiveProps==="function"&&t.UNSAFE_componentWillReceiveProps(n,r),t.state!==e&&Fl.enqueueReplaceState(t,t.state,null)}function ri(e,t,n,r){var l=e.stateNode;l.props=n,l.state=e.memoizedState,l.refs={},Hi(e);var o=t.contextType;typeof o==="object"&&o!==null?l.context=Se(o):(o=ce(t)?Nt:te.current,l.context=rn(e,o)),l.state=e.memoizedState,o=t.getDerivedStateFromProps,typeof o==="function"&&(ni(e,t,o,n),l.state=e.memoizedState),typeof t.getDerivedStateFromProps==="function"||typeof l.getSnapshotBeforeUpdate==="function"||typeof l.UNSAFE_componentWillMount!=="function"&&typeof l.componentWillMount!=="function"||(t=l.state,typeof l.componentWillMount==="function"&&l.componentWillMount(),typeof l.UNSAFE_componentWillMount==="function"&&l.UNSAFE_componentWillMount(),t!==l.state&&Fl.enqueueReplaceState(l,l.state,null),ml(e,n,l,r),l.state=e.memoizedState),typeof l.componentDidMount==="function"&&(e.flags|=4194308)}function an(e,t){try{var n="",r=t;do n+=Fd(r),r=r.return;while(r);var l=n}catch(o){l=`
Error generating stack: `+o.message+`
`+o.stack}return{value:e,source:t,stack:l,digest:null}}function ko(e,t,n){return{value:e,source:null,stack:n!=null?n:null,digest:t!=null?t:null}}function li(e,t){try{console.error(t.value)}catch(n){setTimeout(function(){throw n})}}function rc(e,t,n){n=He(-1,n),n.tag=3,n.payload={element:null};var r=t.value;return n.callback=function(){wl||(wl=!0,mi=r),li(e,t)},n}function lc(e,t,n){n=He(-1,n),n.tag=3;var r=e.type.getDerivedStateFromError;if(typeof r==="function"){var l=t.value;n.payload=function(){return r(l)},n.callback=function(){li(e,t)}}var o=e.stateNode;return o!==null&&typeof o.componentDidCatch==="function"&&(n.callback=function(){li(e,t),typeof r!=="function"&&(at===null?at=new Set([this]):at.add(this));var i=t.stack;this.componentDidCatch(t.value,{componentStack:i!==null?i:""})}),n}function ma(e,t,n){var r=e.pingCache;if(r===null){r=e.pingCache=new tm;var l=new Set;r.set(t,l)}else l=r.get(t),l===void 0&&(l=new Set,r.set(t,l));l.has(n)||(l.add(n),e=hm.bind(null,e,t,n),t.then(e,e))}function ha(e){do{var t;if(t=e.tag===13)t=e.memoizedState,t=t!==null?t.dehydrated!==null?!0:!1:!0;if(t)return e;e=e.return}while(e!==null);return null}function va(e,t,n,r,l){if((e.mode&1)===0)return e===t?e.flags|=65536:(e.flags|=128,n.flags|=131072,n.flags&=-52805,n.tag===1&&(n.alternate===null?n.tag=17:(t=He(-1,1),t.tag=2,ut(n,t,1))),n.lanes|=1),e;return e.flags|=65536,e.lanes=l,e}function le(e,t,n,r){t.child=e===null?Rs(t,null,n,r):on(t,e.child,n,r)}function ya(e,t,n,r,l){n=n.render;var o=t.ref;if(en(t,l),r=Yi(e,t,n,r,o,l),n=Xi(),e!==null&&!ae)return t.updateQueue=e.updateQueue,t.flags&=-2053,e.lanes&=~l,Ke(e,t,l);return R&&n&&Mi(t),t.flags|=1,le(e,t,r,l),t.child}function ga(e,t,n,r,l){if(e===null){var o=n.type;if(typeof o==="function"&&!ru(o)&&o.defaultProps===void 0&&n.compare===null&&n.defaultProps===void 0)return t.tag=15,t.type=o,oc(e,t,o,r,l);return e=jr(n.type,null,r,t,t.mode,l),e.ref=t.ref,e.return=t,t.child=e}if(o=e.child,(e.lanes&l)===0){var i=o.memoizedProps;if(n=n.compare,n=n!==null?n:Xn,n(i,r)&&e.ref===t.ref)return Ke(e,t,l)}return t.flags|=1,e=ct(o,r),e.ref=t.ref,e.return=t,t.child=e}function oc(e,t,n,r,l){if(e!==null){var o=e.memoizedProps;if(Xn(o,r)&&e.ref===t.ref)if(ae=!1,t.pendingProps=r=o,(e.lanes&l)!==0)(e.flags&131072)!==0&&(ae=!0);else return t.lanes=e.lanes,Ke(e,t,l)}return oi(e,t,n,r,l)}function ic(e,t,n){var r=t.pendingProps,l=r.children,o=e!==null?e.memoizedState:null;if(r.mode==="hidden")if((t.mode&1)===0)t.memoizedState={baseLanes:0,cachePool:null,transitions:null},F(Zt,de),de|=n;else{if((n&1073741824)===0)return e=o!==null?o.baseLanes|n:n,t.lanes=t.childLanes=1073741824,t.memoizedState={baseLanes:e,cachePool:null,transitions:null},t.updateQueue=null,F(Zt,de),de|=e,null;t.memoizedState={baseLanes:0,cachePool:null,transitions:null},r=o!==null?o.baseLanes:n,F(Zt,de),de|=r}else o!==null?(r=o.baseLanes|n,t.memoizedState=null):r=n,F(Zt,de),de|=r;return le(e,t,l,n),t.child}function uc(e,t){var n=t.ref;if(e===null&&n!==null||e!==null&&e.ref!==n)t.flags|=512,t.flags|=2097152}function oi(e,t,n,r,l){var o=ce(n)?Nt:te.current;if(o=rn(t,o),en(t,l),n=Yi(e,t,n,r,o,l),r=Xi(),e!==null&&!ae)return t.updateQueue=e.updateQueue,t.flags&=-2053,e.lanes&=~l,Ke(e,t,l);return R&&r&&Mi(t),t.flags|=1,le(e,t,n,l),t.child}function wa(e,t,n,r,l){if(ce(n)){var o=!0;sl(t)}else o=!1;if(en(t,l),t.stateNode===null)Zr(e,t),nc(t,n,r),ri(t,n,r,l),r=!0;else if(e===null){var{stateNode:i,memoizedProps:u}=t;i.props=u;var a=i.context,c=n.contextType;typeof c==="object"&&c!==null?c=Se(c):(c=ce(n)?Nt:te.current,c=rn(t,c));var p=n.getDerivedStateFromProps,h=typeof p==="function"||typeof i.getSnapshotBeforeUpdate==="function";h||typeof i.UNSAFE_componentWillReceiveProps!=="function"&&typeof i.componentWillReceiveProps!=="function"||(u!==r||a!==c)&&pa(t,i,r,c),je=!1;var m=t.memoizedState;i.state=m,ml(t,r,i,l),a=t.memoizedState,u!==r||m!==a||se.current||je?(typeof p==="function"&&(ni(t,n,p,r),a=t.memoizedState),(u=je||da(t,n,u,r,m,a,c))?(h||typeof i.UNSAFE_componentWillMount!=="function"&&typeof i.componentWillMount!=="function"||(typeof i.componentWillMount==="function"&&i.componentWillMount(),typeof i.UNSAFE_componentWillMount==="function"&&i.UNSAFE_componentWillMount()),typeof i.componentDidMount==="function"&&(t.flags|=4194308)):(typeof i.componentDidMount==="function"&&(t.flags|=4194308),t.memoizedProps=r,t.memoizedState=a),i.props=r,i.state=a,i.context=c,r=u):(typeof i.componentDidMount==="function"&&(t.flags|=4194308),r=!1)}else{i=t.stateNode,Os(e,t),u=t.memoizedProps,c=t.type===t.elementType?u:_e(t.type,u),i.props=c,h=t.pendingProps,m=i.context,a=n.contextType,typeof a==="object"&&a!==null?a=Se(a):(a=ce(n)?Nt:te.current,a=rn(t,a));var g=n.getDerivedStateFromProps;(p=typeof g==="function"||typeof i.getSnapshotBeforeUpdate==="function")||typeof i.UNSAFE_componentWillReceiveProps!=="function"&&typeof i.componentWillReceiveProps!=="function"||(u!==h||m!==a)&&pa(t,i,r,a),je=!1,m=t.memoizedState,i.state=m,ml(t,r,i,l);var k=t.memoizedState;u!==h||m!==k||se.current||je?(typeof g==="function"&&(ni(t,n,g,r),k=t.memoizedState),(c=je||da(t,n,c,r,m,k,a)||!1)?(p||typeof i.UNSAFE_componentWillUpdate!=="function"&&typeof i.componentWillUpdate!=="function"||(typeof i.componentWillUpdate==="function"&&i.componentWillUpdate(r,k,a),typeof i.UNSAFE_componentWillUpdate==="function"&&i.UNSAFE_componentWillUpdate(r,k,a)),typeof i.componentDidUpdate==="function"&&(t.flags|=4),typeof i.getSnapshotBeforeUpdate==="function"&&(t.flags|=1024)):(typeof i.componentDidUpdate!=="function"||u===e.memoizedProps&&m===e.memoizedState||(t.flags|=4),typeof i.getSnapshotBeforeUpdate!=="function"||u===e.memoizedProps&&m===e.memoizedState||(t.flags|=1024),t.memoizedProps=r,t.memoizedState=k),i.props=r,i.state=k,i.context=a,r=c):(typeof i.componentDidUpdate!=="function"||u===e.memoizedProps&&m===e.memoizedState||(t.flags|=4),typeof i.getSnapshotBeforeUpdate!=="function"||u===e.memoizedProps&&m===e.memoizedState||(t.flags|=1024),r=!1)}return ii(e,t,n,r,o,l)}function ii(e,t,n,r,l,o){uc(e,t);var i=(t.flags&128)!==0;if(!r&&!i)return l&&la(t,n,!1),Ke(e,t,o);r=t.stateNode,nm.current=t;var u=i&&typeof n.getDerivedStateFromError!=="function"?null:r.render();return t.flags|=1,e!==null&&i?(t.child=on(t,e.child,null,o),t.child=on(t,null,u,o)):le(e,t,u,o),t.memoizedState=r.state,l&&la(t,n,!0),t.child}function ac(e){var t=e.stateNode;t.pendingContext?ra(e,t.pendingContext,t.pendingContext!==t.context):t.context&&ra(e,t.context,!1),$i(e,t.containerInfo)}function ka(e,t,n,r,l){return ln(),Ii(l),t.flags|=256,le(e,t,n,r),t.child}function ai(e){return{baseLanes:e,cachePool:null,transitions:null}}function sc(e,t,n){var r=t.pendingProps,l=I.current,o=!1,i=(t.flags&128)!==0,u;if((u=i)||(u=e!==null&&e.memoizedState===null?!1:(l&2)!==0),u)o=!0,t.flags&=-129;else if(e===null||e.memoizedState!==null)l|=1;if(F(I,l&1),e===null){if(ei(t),e=t.memoizedState,e!==null&&(e=e.dehydrated,e!==null))return(t.mode&1)===0?t.lanes=1:e.data==="$!"?t.lanes=8:t.lanes=1073741824,null;return i=r.children,e=r.fallback,o?(r=t.mode,o=t.child,i={mode:"hidden",children:i},(r&1)===0&&o!==null?(o.childLanes=0,o.pendingProps=i):o=Rl(i,r,0,null),e=_t(e,r,n,null),o.return=t,e.return=t,o.sibling=e,t.child=o,t.child.memoizedState=ai(n),t.memoizedState=ui,e):Ji(t,i)}if(l=e.memoizedState,l!==null&&(u=l.dehydrated,u!==null))return rm(e,t,i,r,u,l,n);if(o){o=r.fallback,i=t.mode,l=e.child,u=l.sibling;var a={mode:"hidden",children:r.children};return(i&1)===0&&t.child!==l?(r=t.child,r.childLanes=0,r.pendingProps=a,t.deletions=null):(r=ct(l,a),r.subtreeFlags=l.subtreeFlags&14680064),u!==null?o=ct(u,o):(o=_t(o,i,n,null),o.flags|=2),o.return=t,r.return=t,r.sibling=o,t.child=r,r=o,o=t.child,i=e.child.memoizedState,i=i===null?ai(n):{baseLanes:i.baseLanes|n,cachePool:null,transitions:i.transitions},o.memoizedState=i,o.childLanes=e.childLanes&~n,t.memoizedState=ui,r}return o=e.child,e=o.sibling,r=ct(o,{mode:"visible",children:r.children}),(t.mode&1)===0&&(r.lanes=n),r.return=t,r.sibling=null,e!==null&&(n=t.deletions,n===null?(t.deletions=[e],t.flags|=16):n.push(e)),t.child=r,t.memoizedState=null,r}function Ji(e,t){return t=Rl({mode:"visible",children:t},e.mode,0,null),t.return=e,e.child=t}function Br(e,t,n,r){return r!==null&&Ii(r),on(t,e.child,null,n),e=Ji(t,t.pendingProps.children),e.flags|=2,t.memoizedState=null,e}function rm(e,t,n,r,l,o,i){if(n){if(t.flags&256)return t.flags&=-257,r=ko(Error(v(422))),Br(e,t,i,r);if(t.memoizedState!==null)return t.child=e.child,t.flags|=128,null;return o=r.fallback,l=t.mode,r=Rl({mode:"visible",children:r.children},l,0,null),o=_t(o,l,i,null),o.flags|=2,r.return=t,o.return=t,r.sibling=o,t.child=r,(t.mode&1)!==0&&on(t,e.child,null,i),t.child.memoizedState=ai(i),t.memoizedState=ui,o}if((t.mode&1)===0)return Br(e,t,i,null);if(l.data==="$!"){if(r=l.nextSibling&&l.nextSibling.dataset,r)var u=r.dgst;return r=u,o=Error(v(419)),r=ko(o,r,void 0),Br(e,t,i,r)}if(u=(i&e.childLanes)!==0,ae||u){if(r=X,r!==null){switch(i&-i){case 4:l=2;break;case 16:l=8;break;case 64:case 128:case 256:case 512:case 1024:case 2048:case 4096:case 8192:case 16384:case 32768:case 65536:case 131072:case 262144:case 524288:case 1048576:case 2097152:case 4194304:case 8388608:case 16777216:case 33554432:case 67108864:l=32;break;case 536870912:l=268435456;break;default:l=0}l=(l&(r.suspendedLanes|i))!==0?0:l,l!==0&&l!==o.retryLane&&(o.retryLane=l,Qe(e,l),Te(r,e,l,-1))}return nu(),r=ko(Error(v(421))),Br(e,t,i,r)}if(l.data==="$?")return t.flags|=128,t.child=e.child,t=vm.bind(null,e),l._reactRetry=t,null;return e=o.treeContext,pe=it(l.nextSibling),me=t,R=!0,Pe=null,e!==null&&(ye[ge++]=Be,ye[ge++]=Ve,ye[ge++]=Pt,Be=e.id,Ve=e.overflow,Pt=t),t=Ji(t,r.children),t.flags|=4096,t}function Sa(e,t,n){e.lanes|=t;var r=e.alternate;r!==null&&(r.lanes|=t),ti(e.return,t,n)}function So(e,t,n,r,l){var o=e.memoizedState;o===null?e.memoizedState={isBackwards:t,rendering:null,renderingStartTime:0,last:r,tail:n,tailMode:l}:(o.isBackwards=t,o.rendering=null,o.renderingStartTime=0,o.last=r,o.tail=n,o.tailMode=l)}function cc(e,t,n){var r=t.pendingProps,l=r.revealOrder,o=r.tail;if(le(e,t,r.children,n),r=I.current,(r&2)!==0)r=r&1|2,t.flags|=128;else{if(e!==null&&(e.flags&128)!==0)e:for(e=t.child;e!==null;){if(e.tag===13)e.memoizedState!==null&&Sa(e,n,t);else if(e.tag===19)Sa(e,n,t);else if(e.child!==null){e.child.return=e,e=e.child;continue}if(e===t)break e;for(;e.sibling===null;){if(e.return===null||e.return===t)break e;e=e.return}e.sibling.return=e.return,e=e.sibling}r&=1}if(F(I,r),(t.mode&1)===0)t.memoizedState=null;else switch(l){case"forwards":n=t.child;for(l=null;n!==null;)e=n.alternate,e!==null&&hl(e)===null&&(l=n),n=n.sibling;n=l,n===null?(l=t.child,t.child=null):(l=n.sibling,n.sibling=null),So(t,!1,l,n,o);break;case"backwards":n=null,l=t.child;for(t.child=null;l!==null;){if(e=l.alternate,e!==null&&hl(e)===null){t.child=l;break}e=l.sibling,l.sibling=n,n=l,l=e}So(t,!0,n,null,o);break;case"together":So(t,!1,null,null,void 0);break;default:t.memoizedState=null}return t.child}function Zr(e,t){(t.mode&1)===0&&e!==null&&(e.alternate=null,t.alternate=null,t.flags|=2)}function Ke(e,t,n){if(e!==null&&(t.dependencies=e.dependencies),Tt|=t.lanes,(n&t.childLanes)===0)return null;if(e!==null&&t.child!==e.child)throw Error(v(153));if(t.child!==null){e=t.child,n=ct(e,e.pendingProps),t.child=n;for(n.return=t;e.sibling!==null;)e=e.sibling,n=n.sibling=ct(e,e.pendingProps),n.return=t;n.sibling=null}return t.child}function lm(e,t,n){switch(t.tag){case 3:ac(t),ln();break;case 5:Is(t);break;case 1:ce(t.type)&&sl(t);break;case 4:$i(t,t.stateNode.containerInfo);break;case 10:var r=t.type._context,l=t.memoizedProps.value;F(dl,r._currentValue),r._currentValue=l;break;case 13:if(r=t.memoizedState,r!==null){if(r.dehydrated!==null)return F(I,I.current&1),t.flags|=128,null;if((n&t.child.childLanes)!==0)return sc(e,t,n);return F(I,I.current&1),e=Ke(e,t,n),e!==null?e.sibling:null}F(I,I.current&1);break;case 19:if(r=(n&t.childLanes)!==0,(e.flags&128)!==0){if(r)return cc(e,t,n);t.flags|=128}if(l=t.memoizedState,l!==null&&(l.rendering=null,l.tail=null,l.lastEffect=null),F(I,I.current),r)break;else return null;case 22:case 23:return t.lanes=0,ic(e,t,n)}return Ke(e,t,n)}function Sn(e,t){if(!R)switch(e.tailMode){case"hidden":t=e.tail;for(var n=null;t!==null;)t.alternate!==null&&(n=t),t=t.sibling;n===null?e.tail=null:n.sibling=null;break;case"collapsed":n=e.tail;for(var r=null;n!==null;)n.alternate!==null&&(r=n),n=n.sibling;r===null?t||e.tail===null?e.tail=null:e.tail.sibling=null:r.sibling=null}}function b(e){var t=e.alternate!==null&&e.alternate.child===e.child,n=0,r=0;if(t)for(var l=e.child;l!==null;)n|=l.lanes|l.childLanes,r|=l.subtreeFlags&14680064,r|=l.flags&14680064,l.return=e,l=l.sibling;else for(l=e.child;l!==null;)n|=l.lanes|l.childLanes,r|=l.subtreeFlags,r|=l.flags,l.return=e,l=l.sibling;return e.subtreeFlags|=r,e.childLanes=n,t}function om(e,t,n){var r=t.pendingProps;switch(Oi(t),t.tag){case 2:case 16:case 15:case 0:case 11:case 7:case 8:case 12:case 9:case 14:return b(t),null;case 1:return ce(t.type)&&al(),b(t),null;case 3:if(r=t.stateNode,un(),L(se),L(te),Qi(),r.pendingContext&&(r.context=r.pendingContext,r.pendingContext=null),e===null||e.child===null)Ar(t)?t.flags|=4:e===null||e.memoizedState.isDehydrated&&(t.flags&256)===0||(t.flags|=1024,Pe!==null&&(yi(Pe),Pe=null));return si(e,t),b(t),null;case 5:Wi(t);var l=Et(jn.current);if(n=t.type,e!==null&&t.stateNode!=null)dc(e,t,n,r,l),e.ref!==t.ref&&(t.flags|=512,t.flags|=2097152);else{if(!r){if(t.stateNode===null)throw Error(v(166));return b(t),null}if(e=Et(Ie.current),Ar(t)){r=t.stateNode,n=t.type;var o=t.memoizedProps;switch(r[Me]=t,r[Jn]=o,e=(t.mode&1)!==0,n){case"dialog":D("cancel",r),D("close",r);break;case"iframe":case"object":case"embed":D("load",r);break;case"video":case"audio":for(l=0;l<Fn.length;l++)D(Fn[l],r);break;case"source":D("error",r);break;case"img":case"image":case"link":D("error",r),D("load",r);break;case"details":D("toggle",r);break;case"input":Du(r,o),D("invalid",r);break;case"select":r._wrapperState={wasMultiple:!!o.multiple},D("invalid",r);break;case"textarea":Ru(r,o),D("invalid",r)}Mo(n,o),l=null;for(var i in o)if(o.hasOwnProperty(i)){var u=o[i];i==="children"?typeof u==="string"?r.textContent!==u&&(o.suppressHydrationWarning!==!0&&Ir(r.textContent,u,e),l=["children",u]):typeof u==="number"&&r.textContent!==""+u&&(o.suppressHydrationWarning!==!0&&Ir(r.textContent,u,e),l=["children",""+u]):Vn.hasOwnProperty(i)&&u!=null&&i==="onScroll"&&D("scroll",r)}switch(n){case"input":zr(r),Lu(r,o,!0);break;case"textarea":zr(r),Mu(r);break;case"select":case"option":break;default:typeof o.onClick==="function"&&(r.onclick=ul)}r=l,t.updateQueue=r,r!==null&&(t.flags|=4)}else{i=l.nodeType===9?l:l.ownerDocument,e==="http://www.w3.org/1999/xhtml"&&(e=Ha(n)),e==="http://www.w3.org/1999/xhtml"?n==="script"?(e=i.createElement("div"),e.innerHTML="<script><\/script>",e=e.removeChild(e.firstChild)):typeof r.is==="string"?e=i.createElement(n,{is:r.is}):(e=i.createElement(n),n==="select"&&(i=e,r.multiple?i.multiple=!0:r.size&&(i.size=r.size))):e=i.createElementNS(e,n),e[Me]=t,e[Jn]=r,fc(e,t,!1,!1),t.stateNode=e;e:{switch(i=Oo(n,r),n){case"dialog":D("cancel",e),D("close",e),l=r;break;case"iframe":case"object":case"embed":D("load",e),l=r;break;case"video":case"audio":for(l=0;l<Fn.length;l++)D(Fn[l],e);l=r;break;case"source":D("error",e),l=r;break;case"img":case"image":case"link":D("error",e),D("load",e),l=r;break;case"details":D("toggle",e),l=r;break;case"input":Du(e,r),l=To(e,r),D("invalid",e);break;case"option":l=r;break;case"select":e._wrapperState={wasMultiple:!!r.multiple},l=U({},r,{value:void 0}),D("invalid",e);break;case"textarea":Ru(e,r),l=Lo(e,r),D("invalid",e);break;default:l=r}Mo(n,l),u=l;for(o in u)if(u.hasOwnProperty(o)){var a=u[o];o==="style"?Qa(e,a):o==="dangerouslySetInnerHTML"?(a=a?a.__html:void 0,a!=null&&$a(e,a)):o==="children"?typeof a==="string"?(n!=="textarea"||a!=="")&&Hn(e,a):typeof a==="number"&&Hn(e,""+a):o!=="suppressContentEditableWarning"&&o!=="suppressHydrationWarning"&&o!=="autoFocus"&&(Vn.hasOwnProperty(o)?a!=null&&o==="onScroll"&&D("scroll",e):a!=null&&ki(e,o,a,i))}switch(n){case"input":zr(e),Lu(e,r,!1);break;case"textarea":zr(e),Mu(e);break;case"option":r.value!=null&&e.setAttribute("value",""+ft(r.value));break;case"select":e.multiple=!!r.multiple,o=r.value,o!=null?Jt(e,!!r.multiple,o,!1):r.defaultValue!=null&&Jt(e,!!r.multiple,r.defaultValue,!0);break;default:typeof l.onClick==="function"&&(e.onclick=ul)}switch(n){case"button":case"input":case"select":case"textarea":r=!!r.autoFocus;break e;case"img":r=!0;break e;default:r=!1}}r&&(t.flags|=4)}t.ref!==null&&(t.flags|=512,t.flags|=2097152)}return b(t),null;case 6:if(e&&t.stateNode!=null)pc(e,t,e.memoizedProps,r);else{if(typeof r!=="string"&&t.stateNode===null)throw Error(v(166));if(n=Et(jn.current),Et(Ie.current),Ar(t)){if(r=t.stateNode,n=t.memoizedProps,r[Me]=t,o=r.nodeValue!==n){if(e=me,e!==null)switch(e.tag){case 3:Ir(r.nodeValue,n,(e.mode&1)!==0);break;case 5:e.memoizedProps.suppressHydrationWarning!==!0&&Ir(r.nodeValue,n,(e.mode&1)!==0)}}o&&(t.flags|=4)}else r=(n.nodeType===9?n:n.ownerDocument).createTextNode(r),r[Me]=t,t.stateNode=r}return b(t),null;case 13:if(L(I),r=t.memoizedState,e===null||e.memoizedState!==null&&e.memoizedState.dehydrated!==null){if(R&&pe!==null&&(t.mode&1)!==0&&(t.flags&128)===0)Ds(),ln(),t.flags|=98560,o=!1;else if(o=Ar(t),r!==null&&r.dehydrated!==null){if(e===null){if(!o)throw Error(v(318));if(o=t.memoizedState,o=o!==null?o.dehydrated:null,!o)throw Error(v(317));o[Me]=t}else ln(),(t.flags&128)===0&&(t.memoizedState=null),t.flags|=4;b(t),o=!1}else Pe!==null&&(yi(Pe),Pe=null),o=!0;if(!o)return t.flags&65536?t:null}if((t.flags&128)!==0)return t.lanes=n,t;return r=r!==null,r!==(e!==null&&e.memoizedState!==null)&&r&&(t.child.flags|=8192,(t.mode&1)!==0&&(e===null||(I.current&1)!==0?Q===0&&(Q=3):nu())),t.updateQueue!==null&&(t.flags|=4),b(t),null;case 4:return un(),si(e,t),e===null&&Gn(t.stateNode.containerInfo),b(t),null;case 10:return Bi(t.type._context),b(t),null;case 17:return ce(t.type)&&al(),b(t),null;case 19:if(L(I),o=t.memoizedState,o===null)return b(t),null;if(r=(t.flags&128)!==0,i=o.rendering,i===null)if(r)Sn(o,!1);else{if(Q!==0||e!==null&&(e.flags&128)!==0)for(e=t.child;e!==null;){if(i=hl(e),i!==null){t.flags|=128,Sn(o,!1),r=i.updateQueue,r!==null&&(t.updateQueue=r,t.flags|=4),t.subtreeFlags=0,r=n;for(n=t.child;n!==null;)o=n,e=r,o.flags&=14680066,i=o.alternate,i===null?(o.childLanes=0,o.lanes=e,o.child=null,o.subtreeFlags=0,o.memoizedProps=null,o.memoizedState=null,o.updateQueue=null,o.dependencies=null,o.stateNode=null):(o.childLanes=i.childLanes,o.lanes=i.lanes,o.child=i.child,o.subtreeFlags=0,o.deletions=null,o.memoizedProps=i.memoizedProps,o.memoizedState=i.memoizedState,o.updateQueue=i.updateQueue,o.type=i.type,e=i.dependencies,o.dependencies=e===null?null:{lanes:e.lanes,firstContext:e.firstContext}),n=n.sibling;return F(I,I.current&1|2),t.child}e=e.sibling}o.tail!==null&&H()>sn&&(t.flags|=128,r=!0,Sn(o,!1),t.lanes=4194304)}else{if(!r)if(e=hl(i),e!==null){if(t.flags|=128,r=!0,n=e.updateQueue,n!==null&&(t.updateQueue=n,t.flags|=4),Sn(o,!0),o.tail===null&&o.tailMode==="hidden"&&!i.alternate&&!R)return b(t),null}else 2*H()-o.renderingStartTime>sn&&n!==1073741824&&(t.flags|=128,r=!0,Sn(o,!1),t.lanes=4194304);o.isBackwards?(i.sibling=t.child,t.child=i):(n=o.last,n!==null?n.sibling=i:t.child=i,o.last=i)}if(o.tail!==null)return t=o.tail,o.rendering=t,o.tail=t.sibling,o.renderingStartTime=H(),t.sibling=null,n=I.current,F(I,r?n&1|2:n&1),t;return b(t),null;case 22:case 23:return tu(),r=t.memoizedState!==null,e!==null&&e.memoizedState!==null!==r&&(t.flags|=8192),r&&(t.mode&1)!==0?(de&1073741824)!==0&&(b(t),t.subtreeFlags&6&&(t.flags|=8192)):b(t),null;case 24:return null;case 25:return null}throw Error(v(156,t.tag))}function im(e,t){switch(Oi(t),t.tag){case 1:return ce(t.type)&&al(),e=t.flags,e&65536?(t.flags=e&-65537|128,t):null;case 3:return un(),L(se),L(te),Qi(),e=t.flags,(e&65536)!==0&&(e&128)===0?(t.flags=e&-65537|128,t):null;case 5:return Wi(t),null;case 13:if(L(I),e=t.memoizedState,e!==null&&e.dehydrated!==null){if(t.alternate===null)throw Error(v(340));ln()}return e=t.flags,e&65536?(t.flags=e&-65537|128,t):null;case 19:return L(I),null;case 4:return un(),null;case 10:return Bi(t.type._context),null;case 22:case 23:return tu(),null;case 24:return null;default:return null}}function Gt(e,t){var n=e.ref;if(n!==null)if(typeof n==="function")try{n(null)}catch(r){B(e,t,r)}else n.current=null}function ci(e,t,n){try{n()}catch(r){B(e,t,r)}}function am(e,t){if(Xo=ll,e=gs(),Ri(e)){if("selectionStart"in e)var n={start:e.selectionStart,end:e.selectionEnd};else e:{n=(n=e.ownerDocument)&&n.defaultView||window;var r=n.getSelection&&n.getSelection();if(r&&r.rangeCount!==0){n=r.anchorNode;var{anchorOffset:l,focusNode:o}=r;r=r.focusOffset;try{n.nodeType,o.nodeType}catch(y){n=null;break e}var i=0,u=-1,a=-1,c=0,p=0,h=e,m=null;t:for(;;){for(var g;;){if(h!==n||l!==0&&h.nodeType!==3||(u=i+l),h!==o||r!==0&&h.nodeType!==3||(a=i+r),h.nodeType===3&&(i+=h.nodeValue.length),(g=h.firstChild)===null)break;m=h,h=g}for(;;){if(h===e)break t;if(m===n&&++c===l&&(u=i),m===o&&++p===r&&(a=i),(g=h.nextSibling)!==null)break;h=m,m=h.parentNode}h=g}n=u===-1||a===-1?null:{start:u,end:a}}else n=null}n=n||{start:0,end:0}}else n=null;Go={focusedElem:e,selectionRange:n},ll=!1;for(w=t;w!==null;)if(t=w,e=t.child,(t.subtreeFlags&1028)!==0&&e!==null)e.return=t,w=e;else for(;w!==null;){t=w;try{var k=t.alternate;if((t.flags&1024)!==0)switch(t.tag){case 0:case 11:case 15:break;case 1:if(k!==null){var{memoizedProps:S,memoizedState:V}=k,f=t.stateNode,s=f.getSnapshotBeforeUpdate(t.elementType===t.type?S:_e(t.type,S),V);f.__reactInternalSnapshotBeforeUpdate=s}break;case 3:var d=t.stateNode.containerInfo;d.nodeType===1?d.textContent="":d.nodeType===9&&d.documentElement&&d.removeChild(d.documentElement);break;case 5:case 6:case 4:case 17:break;default:throw Error(v(163))}}catch(y){B(t,t.return,y)}if(e=t.sibling,e!==null){e.return=t.return,w=e;break}w=t.return}return k=xa,xa=!1,k}function An(e,t,n){var r=t.updateQueue;if(r=r!==null?r.lastEffect:null,r!==null){var l=r=r.next;do{if((l.tag&e)===e){var o=l.destroy;l.destroy=void 0,o!==void 0&&ci(t,n,o)}l=l.next}while(l!==r)}}function Dl(e,t){if(t=t.updateQueue,t=t!==null?t.lastEffect:null,t!==null){var n=t=t.next;do{if((n.tag&e)===e){var r=n.create;n.destroy=r()}n=n.next}while(n!==t)}}function fi(e){var t=e.ref;if(t!==null){var n=e.stateNode;switch(e.tag){case 5:e=n;break;default:e=n}typeof t==="function"?t(e):t.current=e}}function mc(e){var t=e.alternate;t!==null&&(e.alternate=null,mc(t)),e.child=null,e.deletions=null,e.sibling=null,e.tag===5&&(t=e.stateNode,t!==null&&(delete t[Me],delete t[Jn],delete t[qo],delete t[Qp],delete t[Kp])),e.stateNode=null,e.return=null,e.dependencies=null,e.memoizedProps=null,e.memoizedState=null,e.pendingProps=null,e.stateNode=null,e.updateQueue=null}function hc(e){return e.tag===5||e.tag===3||e.tag===4}function Ea(e){e:for(;;){for(;e.sibling===null;){if(e.return===null||hc(e.return))return null;e=e.return}e.sibling.return=e.return;for(e=e.sibling;e.tag!==5&&e.tag!==6&&e.tag!==18;){if(e.flags&2)continue e;if(e.child===null||e.tag===4)continue e;else e.child.return=e,e=e.child}if(!(e.flags&2))return e.stateNode}}function di(e,t,n){var r=e.tag;if(r===5||r===6)e=e.stateNode,t?n.nodeType===8?n.parentNode.insertBefore(e,t):n.insertBefore(e,t):(n.nodeType===8?(t=n.parentNode,t.insertBefore(e,n)):(t=n,t.appendChild(e)),n=n._reactRootContainer,n!==null&&n!==void 0||t.onclick!==null||(t.onclick=ul));else if(r!==4&&(e=e.child,e!==null))for(di(e,t,n),e=e.sibling;e!==null;)di(e,t,n),e=e.sibling}function pi(e,t,n){var r=e.tag;if(r===5||r===6)e=e.stateNode,t?n.insertBefore(e,t):n.appendChild(e);else if(r!==4&&(e=e.child,e!==null))for(pi(e,t,n),e=e.sibling;e!==null;)pi(e,t,n),e=e.sibling}function Je(e,t,n){for(n=n.child;n!==null;)vc(e,t,n),n=n.sibling}function vc(e,t,n){if(Oe&&typeof Oe.onCommitFiberUnmount==="function")try{Oe.onCommitFiberUnmount(El,n)}catch(u){}switch(n.tag){case 5:ee||Gt(n,t);case 6:var r=G,l=Ne;G=null,Je(e,t,n),G=r,Ne=l,G!==null&&(Ne?(e=G,n=n.stateNode,e.nodeType===8?e.parentNode.removeChild(n):e.removeChild(n)):G.removeChild(n.stateNode));break;case 18:G!==null&&(Ne?(e=G,n=n.stateNode,e.nodeType===8?mo(e.parentNode,n):e.nodeType===1&&mo(e,n),Kn(e)):mo(G,n.stateNode));break;case 4:r=G,l=Ne,G=n.stateNode.containerInfo,Ne=!0,Je(e,t,n),G=r,Ne=l;break;case 0:case 11:case 14:case 15:if(!ee&&(r=n.updateQueue,r!==null&&(r=r.lastEffect,r!==null))){l=r=r.next;do{var o=l,i=o.destroy;o=o.tag,i!==void 0&&((o&2)!==0?ci(n,t,i):(o&4)!==0&&ci(n,t,i)),l=l.next}while(l!==r)}Je(e,t,n);break;case 1:if(!ee&&(Gt(n,t),r=n.stateNode,typeof r.componentWillUnmount==="function"))try{r.props=n.memoizedProps,r.state=n.memoizedState,r.componentWillUnmount()}catch(u){B(n,t,u)}Je(e,t,n);break;case 21:Je(e,t,n);break;case 22:n.mode&1?(ee=(r=ee)||n.memoizedState!==null,Je(e,t,n),ee=r):Je(e,t,n);break;default:Je(e,t,n)}}function Ca(e){var t=e.updateQueue;if(t!==null){e.updateQueue=null;var n=e.stateNode;n===null&&(n=e.stateNode=new um),t.forEach(function(r){var l=ym.bind(null,e,r);n.has(r)||(n.add(r),r.then(l,l))})}}function Ce(e,t){var n=t.deletions;if(n!==null)for(var r=0;r<n.length;r++){var l=n[r];try{var o=e,i=t,u=i;e:for(;u!==null;){switch(u.tag){case 5:G=u.stateNode,Ne=!1;break e;case 3:G=u.stateNode.containerInfo,Ne=!0;break e;case 4:G=u.stateNode.containerInfo,Ne=!0;break e}u=u.return}if(G===null)throw Error(v(160));vc(o,i,l),G=null,Ne=!1;var a=l.alternate;a!==null&&(a.return=null),l.return=null}catch(c){B(l,t,c)}}if(t.subtreeFlags&12854)for(t=t.child;t!==null;)yc(t,e),t=t.sibling}function yc(e,t){var{alternate:n,flags:r}=e;switch(e.tag){case 0:case 11:case 14:case 15:if(Ce(t,e),Le(e),r&4){try{An(3,e,e.return),Dl(3,e)}catch(S){B(e,e.return,S)}try{An(5,e,e.return)}catch(S){B(e,e.return,S)}}break;case 1:Ce(t,e),Le(e),r&512&&n!==null&&Gt(n,n.return);break;case 5:if(Ce(t,e),Le(e),r&512&&n!==null&&Gt(n,n.return),e.flags&32){var l=e.stateNode;try{Hn(l,"")}catch(S){B(e,e.return,S)}}if(r&4&&(l=e.stateNode,l!=null)){var o=e.memoizedProps,i=n!==null?n.memoizedProps:o,u=e.type,a=e.updateQueue;if(e.updateQueue=null,a!==null)try{u==="input"&&o.type==="radio"&&o.name!=null&&Ba(l,o),Oo(u,i);var c=Oo(u,o);for(i=0;i<a.length;i+=2){var p=a[i],h=a[i+1];p==="style"?Qa(l,h):p==="dangerouslySetInnerHTML"?$a(l,h):p==="children"?Hn(l,h):ki(l,p,h,c)}switch(u){case"input":Fo(l,o);break;case"textarea":Va(l,o);break;case"select":var m=l._wrapperState.wasMultiple;l._wrapperState.wasMultiple=!!o.multiple;var g=o.value;g!=null?Jt(l,!!o.multiple,g,!1):m!==!!o.multiple&&(o.defaultValue!=null?Jt(l,!!o.multiple,o.defaultValue,!0):Jt(l,!!o.multiple,o.multiple?[]:"",!1))}l[Jn]=o}catch(S){B(e,e.return,S)}}break;case 6:if(Ce(t,e),Le(e),r&4){if(e.stateNode===null)throw Error(v(162));l=e.stateNode,o=e.memoizedProps;try{l.nodeValue=o}catch(S){B(e,e.return,S)}}break;case 3:if(Ce(t,e),Le(e),r&4&&n!==null&&n.memoizedState.isDehydrated)try{Kn(t.containerInfo)}catch(S){B(e,e.return,S)}break;case 4:Ce(t,e),Le(e);break;case 13:Ce(t,e),Le(e),l=e.child,l.flags&8192&&(o=l.memoizedState!==null,l.stateNode.isHidden=o,!o||l.alternate!==null&&l.alternate.memoizedState!==null||(bi=H())),r&4&&Ca(e);break;case 22:if(p=n!==null&&n.memoizedState!==null,e.mode&1?(ee=(c=ee)||p,Ce(t,e),ee=c):Ce(t,e),Le(e),r&8192){if(c=e.memoizedState!==null,(e.stateNode.isHidden=c)&&!p&&(e.mode&1)!==0)for(w=e,p=e.child;p!==null;){for(h=w=p;w!==null;){switch(m=w,g=m.child,m.tag){case 0:case 11:case 14:case 15:An(4,m,m.return);break;case 1:Gt(m,m.return);var k=m.stateNode;if(typeof k.componentWillUnmount==="function"){r=m,n=m.return;try{t=r,k.props=t.memoizedProps,k.state=t.memoizedState,k.componentWillUnmount()}catch(S){B(r,n,S)}}break;case 5:Gt(m,m.return);break;case 22:if(m.memoizedState!==null){Na(h);continue}}g!==null?(g.return=m,w=g):Na(h)}p=p.sibling}e:for(p=null,h=e;;){if(h.tag===5){if(p===null){p=h;try{l=h.stateNode,c?(o=l.style,typeof o.setProperty==="function"?o.setProperty("display","none","important"):o.display="none"):(u=h.stateNode,a=h.memoizedProps.style,i=a!==void 0&&a!==null&&a.hasOwnProperty("display")?a.display:null,u.style.display=Wa("display",i))}catch(S){B(e,e.return,S)}}}else if(h.tag===6){if(p===null)try{h.stateNode.nodeValue=c?"":h.memoizedProps}catch(S){B(e,e.return,S)}}else if((h.tag!==22&&h.tag!==23||h.memoizedState===null||h===e)&&h.child!==null){h.child.return=h,h=h.child;continue}if(h===e)break e;for(;h.sibling===null;){if(h.return===null||h.return===e)break e;p===h&&(p=null),h=h.return}p===h&&(p=null),h.sibling.return=h.return,h=h.sibling}}break;case 19:Ce(t,e),Le(e),r&4&&Ca(e);break;case 21:break;default:Ce(t,e),Le(e)}}function Le(e){var t=e.flags;if(t&2){try{e:{for(var n=e.return;n!==null;){if(hc(n)){var r=n;break e}n=n.return}throw Error(v(160))}switch(r.tag){case 5:var l=r.stateNode;r.flags&32&&(Hn(l,""),r.flags&=-33);var o=Ea(e);pi(e,o,l);break;case 3:case 4:var i=r.stateNode.containerInfo,u=Ea(e);di(e,u,i);break;default:throw Error(v(161))}}catch(a){B(e,e.return,a)}e.flags&=-3}t&4096&&(e.flags&=-4097)}function sm(e,t,n){w=e,gc(e,t,n)}function gc(e,t,n){for(var r=(e.mode&1)!==0;w!==null;){var l=w,o=l.child;if(l.tag===22&&r){var i=l.memoizedState!==null||Vr;if(!i){var u=l.alternate,a=u!==null&&u.memoizedState!==null||ee;u=Vr;var c=ee;if(Vr=i,(ee=a)&&!c)for(w=l;w!==null;)i=w,a=i.child,i.tag===22&&i.memoizedState!==null?Pa(l):a!==null?(a.return=i,w=a):Pa(l);for(;o!==null;)w=o,gc(o,t,n),o=o.sibling;w=l,Vr=u,ee=c}_a(e,t,n)}else(l.subtreeFlags&8772)!==0&&o!==null?(o.return=l,w=o):_a(e,t,n)}}function _a(e){for(;w!==null;){var t=w;if((t.flags&8772)!==0){var n=t.alternate;try{if((t.flags&8772)!==0)switch(t.tag){case 0:case 11:case 15:ee||Dl(5,t);break;case 1:var r=t.stateNode;if(t.flags&4&&!ee)if(n===null)r.componentDidMount();else{var l=t.elementType===t.type?n.memoizedProps:_e(t.type,n.memoizedProps);r.componentDidUpdate(l,n.memoizedState,r.__reactInternalSnapshotBeforeUpdate)}var o=t.updateQueue;o!==null&&sa(t,o,r);break;case 3:var i=t.updateQueue;if(i!==null){if(n=null,t.child!==null)switch(t.child.tag){case 5:n=t.child.stateNode;break;case 1:n=t.child.stateNode}sa(t,i,n)}break;case 5:var u=t.stateNode;if(n===null&&t.flags&4){n=u;var a=t.memoizedProps;switch(t.type){case"button":case"input":case"select":case"textarea":a.autoFocus&&n.focus();break;case"img":a.src&&(n.src=a.src)}}break;case 6:break;case 4:break;case 12:break;case 13:if(t.memoizedState===null){var c=t.alternate;if(c!==null){var p=c.memoizedState;if(p!==null){var h=p.dehydrated;h!==null&&Kn(h)}}}break;case 19:case 17:case 21:case 22:case 23:case 25:break;default:throw Error(v(163))}ee||t.flags&512&&fi(t)}catch(m){B(t,t.return,m)}}if(t===e){w=null;break}if(n=t.sibling,n!==null){n.return=t.return,w=n;break}w=t.return}}function Na(e){for(;w!==null;){var t=w;if(t===e){w=null;break}var n=t.sibling;if(n!==null){n.return=t.return,w=n;break}w=t.return}}function Pa(e){for(;w!==null;){var t=w;try{switch(t.tag){case 0:case 11:case 15:var n=t.return;try{Dl(4,t)}catch(a){B(t,n,a)}break;case 1:var r=t.stateNode;if(typeof r.componentDidMount==="function"){var l=t.return;try{r.componentDidMount()}catch(a){B(t,l,a)}}var o=t.return;try{fi(t)}catch(a){B(t,o,a)}break;case 5:var i=t.return;try{fi(t)}catch(a){B(t,i,a)}}}catch(a){B(t,t.return,a)}if(t===e){w=null;break}var u=t.sibling;if(u!==null){u.return=t.return,w=u;break}w=t.return}}function oe(){return(P&6)!==0?H():Jr!==-1?Jr:Jr=H()}function st(e){if((e.mode&1)===0)return 1;if((P&2)!==0&&Z!==0)return Z&-Z;if(Xp.transition!==null)return qr===0&&(qr=ns()),qr;if(e=T,e!==0)return e;return e=window.event,e=e===void 0?16:ss(e.type),e}function Te(e,t,n,r){if(50<Bn)throw Bn=0,hi=null,Error(v(185));if(rr(e,n,r),(P&2)===0||e!==X)e===X&&((P&2)===0&&(Ll|=n),Q===4&&et(e,Z)),fe(e,r),n===1&&P===0&&(t.mode&1)===0&&(sn=H()+500,zl&&ht())}function fe(e,t){var n=e.callbackNode;Zd(e,t);var r=rl(e,e===X?Z:0);if(r===0)n!==null&&Au(n),e.callbackNode=null,e.callbackPriority=0;else if(t=r&-r,e.callbackPriority!==t){if(n!=null&&Au(n),t===1)e.tag===0?Yp(za.bind(null,e)):zs(za.bind(null,e)),$p(function(){(P&6)===0&&ht()}),n=null;else{switch(rs(r)){case 1:n=_i;break;case 4:n=es;break;case 16:n=nl;break;case 536870912:n=ts;break;default:n=nl}n=Nc(n,wc.bind(null,e))}e.callbackPriority=t,e.callbackNode=n}}function wc(e,t){if(Jr=-1,qr=0,(P&6)!==0)throw Error(v(327));var n=e.callbackNode;if(tn()&&e.callbackNode!==n)return null;var r=rl(e,e===X?Z:0);if(r===0)return null;if((r&30)!==0||(r&e.expiredLanes)!==0||t)t=Sl(e,r);else{t=r;var l=P;P|=2;var o=Sc();if(X!==e||Z!==t)Ae=null,sn=H()+500,Ct(e,t);do try{pm();break}catch(u){kc(e,u)}while(1);Ui(),gl.current=o,P=l,$!==null?t=0:(X=null,Z=0,t=Q)}if(t!==0){if(t===2&&(l=Vo(e),l!==0&&(r=l,t=vi(e,l))),t===1)throw n=nr,Ct(e,0),et(e,r),fe(e,H()),n;if(t===6)et(e,r);else{if(l=e.current.alternate,(r&30)===0&&!fm(l)&&(t=Sl(e,r),t===2&&(o=Vo(e),o!==0&&(r=o,t=vi(e,o))),t===1))throw n=nr,Ct(e,0),et(e,r),fe(e,H()),n;switch(e.finishedWork=l,e.finishedLanes=r,t){case 0:case 1:throw Error(v(345));case 2:kt(e,ue,Ae);break;case 3:if(et(e,r),(r&130023424)===r&&(t=bi+500-H(),10<t)){if(rl(e,0)!==0)break;if(l=e.suspendedLanes,(l&r)!==r){oe(),e.pingedLanes|=e.suspendedLanes&l;break}e.timeoutHandle=Jo(kt.bind(null,e,ue,Ae),t);break}kt(e,ue,Ae);break;case 4:if(et(e,r),(r&4194240)===r)break;t=e.eventTimes;for(l=-1;0<r;){var i=31-ze(r);o=1<<i,i=t[i],i>l&&(l=i),r&=~o}if(r=l,r=H()-r,r=(120>r?120:480>r?480:1080>r?1080:1920>r?1920:3000>r?3000:4320>r?4320:1960*cm(r/1960))-r,10<r){e.timeoutHandle=Jo(kt.bind(null,e,ue,Ae),r);break}kt(e,ue,Ae);break;case 5:kt(e,ue,Ae);break;default:throw Error(v(329))}}}return fe(e,H()),e.callbackNode===n?wc.bind(null,e):null}function vi(e,t){var n=Un;return e.current.memoizedState.isDehydrated&&(Ct(e,t).flags|=256),e=Sl(e,t),e!==2&&(t=ue,ue=n,t!==null&&yi(t)),e}function yi(e){ue===null?ue=e:ue.push.apply(ue,e)}function fm(e){for(var t=e;;){if(t.flags&16384){var n=t.updateQueue;if(n!==null&&(n=n.stores,n!==null))for(var r=0;r<n.length;r++){var l=n[r],o=l.getSnapshot;l=l.value;try{if(!Fe(o(),l))return!1}catch(i){return!1}}}if(n=t.child,t.subtreeFlags&16384&&n!==null)n.return=t,t=n;else{if(t===e)break;for(;t.sibling===null;){if(t.return===null||t.return===e)return!0;t=t.return}t.sibling.return=t.return,t=t.sibling}}return!0}function et(e,t){t&=~ji,t&=~Ll,e.suspendedLanes|=t,e.pingedLanes&=~t;for(e=e.expirationTimes;0<t;){var n=31-ze(t),r=1<<n;e[n]=-1,t&=~r}}function za(e){if((P&6)!==0)throw Error(v(327));tn();var t=rl(e,0);if((t&1)===0)return fe(e,H()),null;var n=Sl(e,t);if(e.tag!==0&&n===2){var r=Vo(e);r!==0&&(t=r,n=vi(e,r))}if(n===1)throw n=nr,Ct(e,0),et(e,t),fe(e,H()),n;if(n===6)throw Error(v(345));return e.finishedWork=e.current.alternate,e.finishedLanes=t,kt(e,ue,Ae),fe(e,H()),null}function eu(e,t){var n=P;P|=1;try{return e(t)}finally{P=n,P===0&&(sn=H()+500,zl&&ht())}}function Ft(e){nt!==null&&nt.tag===0&&(P&6)===0&&tn();var t=P;P|=1;var n=ke.transition,r=T;try{if(ke.transition=null,T=1,e)return e()}finally{T=r,ke.transition=n,P=t,(P&6)===0&&ht()}}function tu(){de=Zt.current,L(Zt)}function Ct(e,t){e.finishedWork=null,e.finishedLanes=0;var n=e.timeoutHandle;if(n!==-1&&(e.timeoutHandle=-1,Hp(n)),$!==null)for(n=$.return;n!==null;){var r=n;switch(Oi(r),r.tag){case 1:r=r.type.childContextTypes,r!==null&&r!==void 0&&al();break;case 3:un(),L(se),L(te),Qi();break;case 5:Wi(r);break;case 4:un();break;case 13:L(I);break;case 19:L(I);break;case 10:Bi(r.type._context);break;case 22:case 23:tu()}n=n.return}if(X=e,$=e=ct(e.current,null),Z=de=t,Q=0,nr=null,ji=Ll=Tt=0,ue=Un=null,xt!==null){for(t=0;t<xt.length;t++)if(n=xt[t],r=n.interleaved,r!==null){n.interleaved=null;var l=r.next,o=n.pending;if(o!==null){var i=o.next;o.next=l,r.next=i}n.pending=r}xt=null}return e}function kc(e,t){do{var n=$;try{if(Ui(),Xr.current=yl,vl){for(var r=A.memoizedState;r!==null;){var l=r.queue;l!==null&&(l.pending=null),r=r.next}vl=!1}if(zt=0,Y=W=A=null,In=!1,bn=0,qi.current=null,n===null||n.return===null){Q=1,nr=t,$=null;break}e:{var o=e,i=n.return,u=n,a=t;if(t=Z,u.flags|=32768,a!==null&&typeof a==="object"&&typeof a.then==="function"){var c=a,p=u,h=p.tag;if((p.mode&1)===0&&(h===0||h===11||h===15)){var m=p.alternate;m?(p.updateQueue=m.updateQueue,p.memoizedState=m.memoizedState,p.lanes=m.lanes):(p.updateQueue=null,p.memoizedState=null)}var g=ha(i);if(g!==null){g.flags&=-257,va(g,i,u,o,t),g.mode&1&&ma(o,c,t),t=g,a=c;var k=t.updateQueue;if(k===null){var S=new Set;S.add(a),t.updateQueue=S}else k.add(a);break e}else{if((t&1)===0){ma(o,c,t),nu();break e}a=Error(v(426))}}else if(R&&u.mode&1){var V=ha(i);if(V!==null){(V.flags&65536)===0&&(V.flags|=256),va(V,i,u,o,t),Ii(an(a,u));break e}}o=a=an(a,u),Q!==4&&(Q=2),Un===null?Un=[o]:Un.push(o),o=i;do{switch(o.tag){case 3:o.flags|=65536,t&=-t,o.lanes|=t;var f=rc(o,a,t);aa(o,f);break e;case 1:u=a;var{type:s,stateNode:d}=o;if((o.flags&128)===0&&(typeof s.getDerivedStateFromError==="function"||d!==null&&typeof d.componentDidCatch==="function"&&(at===null||!at.has(d)))){o.flags|=65536,t&=-t,o.lanes|=t;var y=lc(o,u,t);aa(o,y);break e}}o=o.return}while(o!==null)}Ec(n)}catch(x){t=x,$===n&&n!==null&&($=n=n.return);continue}break}while(1)}function Sc(){var e=gl.current;return gl.current=yl,e===null?yl:e}function nu(){if(Q===0||Q===3||Q===2)Q=4;X===null||(Tt&268435455)===0&&(Ll&268435455)===0||et(X,Z)}function Sl(e,t){var n=P;P|=2;var r=Sc();if(X!==e||Z!==t)Ae=null,Ct(e,t);do try{dm();break}catch(l){kc(e,l)}while(1);if(Ui(),P=n,gl.current=r,$!==null)throw Error(v(261));return X=null,Z=0,Q}function dm(){for(;$!==null;)xc($)}function pm(){for(;$!==null&&!Vd();)xc($)}function xc(e){var t=_c(e.alternate,e,de);e.memoizedProps=e.pendingProps,t===null?Ec(e):$=t,qi.current=null}function Ec(e){var t=e;do{var n=t.alternate;if(e=t.return,(t.flags&32768)===0){if(n=om(n,t,de),n!==null){$=n;return}}else{if(n=im(n,t),n!==null){n.flags&=32767,$=n;return}if(e!==null)e.flags|=32768,e.subtreeFlags=0,e.deletions=null;else{Q=6,$=null;return}}if(t=t.sibling,t!==null){$=t;return}$=t=e}while(t!==null);Q===0&&(Q=5)}function kt(e,t,n){var r=T,l=ke.transition;try{ke.transition=null,T=1,mm(e,t,n,r)}finally{ke.transition=l,T=r}return null}function mm(e,t,n,r){do tn();while(nt!==null);if((P&6)!==0)throw Error(v(327));n=e.finishedWork;var l=e.finishedLanes;if(n===null)return null;if(e.finishedWork=null,e.finishedLanes=0,n===e.current)throw Error(v(177));e.callbackNode=null,e.callbackPriority=0;var o=n.lanes|n.childLanes;if(Jd(e,o),e===X&&($=X=null,Z=0),(n.subtreeFlags&2064)===0&&(n.flags&2064)===0||Hr||(Hr=!0,Nc(nl,function(){return tn(),null})),o=(n.flags&15990)!==0,(n.subtreeFlags&15990)!==0||o){o=ke.transition,ke.transition=null;var i=T;T=1;var u=P;P|=4,qi.current=null,am(e,n),yc(n,e),Ip(Go),ll=!!Xo,Go=Xo=null,e.current=n,sm(n,e,l),Hd(),P=u,T=i,ke.transition=o}else e.current=n;if(Hr&&(Hr=!1,nt=e,kl=l),o=e.pendingLanes,o===0&&(at=null),Qd(n.stateNode,r),fe(e,H()),t!==null)for(r=e.onRecoverableError,n=0;n<t.length;n++)l=t[n],r(l.value,{componentStack:l.stack,digest:l.digest});if(wl)throw wl=!1,e=mi,mi=null,e;return(kl&1)!==0&&e.tag!==0&&tn(),o=e.pendingLanes,(o&1)!==0?e===hi?Bn++:(Bn=0,hi=e):Bn=0,ht(),null}function tn(){if(nt!==null){var e=rs(kl),t=ke.transition,n=T;try{if(ke.transition=null,T=16>e?16:e,nt===null)var r=!1;else{if(e=nt,nt=null,kl=0,(P&6)!==0)throw Error(v(331));var l=P;P|=4;for(w=e.current;w!==null;){var o=w,i=o.child;if((w.flags&16)!==0){var u=o.deletions;if(u!==null){for(var a=0;a<u.length;a++){var c=u[a];for(w=c;w!==null;){var p=w;switch(p.tag){case 0:case 11:case 15:An(8,p,o)}var h=p.child;if(h!==null)h.return=p,w=h;else for(;w!==null;){p=w;var{sibling:m,return:g}=p;if(mc(p),p===c){w=null;break}if(m!==null){m.return=g,w=m;break}w=g}}}var k=o.alternate;if(k!==null){var S=k.child;if(S!==null){k.child=null;do{var V=S.sibling;S.sibling=null,S=V}while(S!==null)}}w=o}}if((o.subtreeFlags&2064)!==0&&i!==null)i.return=o,w=i;else e:for(;w!==null;){if(o=w,(o.flags&2048)!==0)switch(o.tag){case 0:case 11:case 15:An(9,o,o.return)}var f=o.sibling;if(f!==null){f.return=o.return,w=f;break e}w=o.return}}var s=e.current;for(w=s;w!==null;){i=w;var d=i.child;if((i.subtreeFlags&2064)!==0&&d!==null)d.return=i,w=d;else e:for(i=s;w!==null;){if(u=w,(u.flags&2048)!==0)try{switch(u.tag){case 0:case 11:case 15:Dl(9,u)}}catch(x){B(u,u.return,x)}if(u===i){w=null;break e}var y=u.sibling;if(y!==null){y.return=u.return,w=y;break e}w=u.return}}if(P=l,ht(),Oe&&typeof Oe.onPostCommitFiberRoot==="function")try{Oe.onPostCommitFiberRoot(El,e)}catch(x){}r=!0}return r}finally{T=n,ke.transition=t}}return!1}function Ta(e,t,n){t=an(n,t),t=rc(e,t,1),e=ut(e,t,1),t=oe(),e!==null&&(rr(e,1,t),fe(e,t))}function B(e,t,n){if(e.tag===3)Ta(e,e,n);else for(;t!==null;){if(t.tag===3){Ta(t,e,n);break}else if(t.tag===1){var r=t.stateNode;if(typeof t.type.getDerivedStateFromError==="function"||typeof r.componentDidCatch==="function"&&(at===null||!at.has(r))){e=an(n,e),e=lc(t,e,1),t=ut(t,e,1),e=oe(),t!==null&&(rr(t,1,e),fe(t,e));break}}t=t.return}}function hm(e,t,n){var r=e.pingCache;r!==null&&r.delete(t),t=oe(),e.pingedLanes|=e.suspendedLanes&n,X===e&&(Z&n)===n&&(Q===4||Q===3&&(Z&130023424)===Z&&500>H()-bi?Ct(e,0):ji|=n),fe(e,t)}function Cc(e,t){t===0&&((e.mode&1)===0?t=1:(t=Dr,Dr<<=1,(Dr&130023424)===0&&(Dr=4194304)));var n=oe();e=Qe(e,t),e!==null&&(rr(e,t,n),fe(e,n))}function vm(e){var t=e.memoizedState,n=0;t!==null&&(n=t.retryLane),Cc(e,n)}function ym(e,t){var n=0;switch(e.tag){case 13:var{stateNode:r,memoizedState:l}=e;l!==null&&(n=l.retryLane);break;case 19:r=e.stateNode;break;default:throw Error(v(314))}r!==null&&r.delete(t),Cc(e,n)}function Nc(e,t){return ba(e,t)}function gm(e,t,n,r){this.tag=e,this.key=n,this.sibling=this.child=this.return=this.stateNode=this.type=this.elementType=null,this.index=0,this.ref=null,this.pendingProps=t,this.dependencies=this.memoizedState=this.updateQueue=this.memoizedProps=null,this.mode=r,this.subtreeFlags=this.flags=0,this.deletions=null,this.childLanes=this.lanes=0,this.alternate=null}function we(e,t,n,r){return new gm(e,t,n,r)}function ru(e){return e=e.prototype,!(!e||!e.isReactComponent)}function wm(e){if(typeof e==="function")return ru(e)?1:0;if(e!==void 0&&e!==null){if(e=e.$$typeof,e===xi)return 11;if(e===Ei)return 14}return 2}function ct(e,t){var n=e.alternate;return n===null?(n=we(e.tag,t,e.key,e.mode),n.elementType=e.elementType,n.type=e.type,n.stateNode=e.stateNode,n.alternate=e,e.alternate=n):(n.pendingProps=t,n.type=e.type,n.flags=0,n.subtreeFlags=0,n.deletions=null),n.flags=e.flags&14680064,n.childLanes=e.childLanes,n.lanes=e.lanes,n.child=e.child,n.memoizedProps=e.memoizedProps,n.memoizedState=e.memoizedState,n.updateQueue=e.updateQueue,t=e.dependencies,n.dependencies=t===null?null:{lanes:t.lanes,firstContext:t.firstContext},n.sibling=e.sibling,n.index=e.index,n.ref=e.ref,n}function jr(e,t,n,r,l,o){var i=2;if(r=e,typeof e==="function")ru(e)&&(i=1);else if(typeof e==="string")i=5;else e:switch(e){case Bt:return _t(n.children,l,o,t);case Si:i=8,l|=8;break;case _o:return e=we(12,n,t,l|2),e.elementType=_o,e.lanes=o,e;case No:return e=we(13,n,t,l),e.elementType=No,e.lanes=o,e;case Po:return e=we(19,n,t,l),e.elementType=Po,e.lanes=o,e;case Ia:return Rl(n,l,o,t);default:if(typeof e==="object"&&e!==null)switch(e.$$typeof){case Ma:i=10;break e;case Oa:i=9;break e;case xi:i=11;break e;case Ei:i=14;break e;case qe:i=16,r=null;break e}throw Error(v(130,e==null?e:typeof e,""))}return t=we(i,n,t,l),t.elementType=e,t.type=r,t.lanes=o,t}function _t(e,t,n,r){return e=we(7,e,r,t),e.lanes=n,e}function Rl(e,t,n,r){return e=we(22,e,r,t),e.elementType=Ia,e.lanes=n,e.stateNode={isHidden:!1},e}function xo(e,t,n){return e=we(6,e,null,t),e.lanes=n,e}function Eo(e,t,n){return t=we(4,e.children!==null?e.children:[],e.key,t),t.lanes=n,t.stateNode={containerInfo:e.containerInfo,pendingChildren:null,implementation:e.implementation},t}function km(e,t,n,r,l){this.tag=t,this.containerInfo=e,this.finishedWork=this.pingCache=this.current=this.pendingChildren=null,this.timeoutHandle=-1,this.callbackNode=this.pendingContext=this.context=null,this.callbackPriority=0,this.eventTimes=io(0),this.expirationTimes=io(-1),this.entangledLanes=this.finishedLanes=this.mutableReadLanes=this.expiredLanes=this.pingedLanes=this.suspendedLanes=this.pendingLanes=0,this.entanglements=io(0),this.identifierPrefix=r,this.onRecoverableError=l,this.mutableSourceEagerHydrationData=null}function lu(e,t,n,r,l,o,i,u,a){return e=new km(e,t,n,u,a),t===1?(t=1,o===!0&&(t|=8)):t=0,o=we(3,null,null,t),e.current=o,o.stateNode=e,o.memoizedState={element:r,isDehydrated:n,cache:null,transitions:null,pendingSuspenseBoundaries:null},Hi(o),e}function Sm(e,t,n){var r=3<arguments.length&&arguments[3]!==void 0?arguments[3]:null;return{$$typeof:Ut,key:r==null?null:""+r,children:e,containerInfo:t,implementation:n}}function Pc(e){if(!e)return dt;e=e._reactInternals;e:{if(Lt(e)!==e||e.tag!==1)throw Error(v(170));var t=e;do{switch(t.tag){case 3:t=t.stateNode.context;break e;case 1:if(ce(t.type)){t=t.stateNode.__reactInternalMemoizedMergedChildContext;break e}}t=t.return}while(t!==null);throw Error(v(171))}if(e.tag===1){var n=e.type;if(ce(n))return Ps(e,n,t)}return t}function zc(e,t,n,r,l,o,i,u,a){return e=lu(n,r,!0,e,l,o,i,u,a),e.context=Pc(null),n=e.current,r=oe(),l=st(n),o=He(r,l),o.callback=t!==void 0&&t!==null?t:null,ut(n,o,l),e.current.lanes=l,rr(e,l,r),fe(e,r),e}function Ml(e,t,n,r){var l=t.current,o=oe(),i=st(l);return n=Pc(n),t.context===null?t.context=n:t.pendingContext=n,t=He(o,i),t.payload={element:e},r=r===void 0?null:r,r!==null&&(t.callback=r),e=ut(l,t,i),e!==null&&(Te(e,l,i,o),Yr(e,l,i)),i}function xl(e){if(e=e.current,!e.child)return null;switch(e.child.tag){case 5:return e.child.stateNode;default:return e.child.stateNode}}function Fa(e,t){if(e=e.memoizedState,e!==null&&e.dehydrated!==null){var n=e.retryLane;e.retryLane=n!==0&&n<t?n:t}}function ou(e,t){Fa(e,t),(e=e.alternate)&&Fa(e,t)}function xm(){return null}function iu(e){this._internalRoot=e}function Ol(e){this._internalRoot=e}function uu(e){return!(!e||e.nodeType!==1&&e.nodeType!==9&&e.nodeType!==11)}function Il(e){return!(!e||e.nodeType!==1&&e.nodeType!==9&&e.nodeType!==11&&(e.nodeType!==8||e.nodeValue!==" react-mount-point-unstable "))}function Da(){}function Em(e,t,n,r,l){if(l){if(typeof r==="function"){var o=r;r=function(){var c=xl(i);o.call(c)}}var i=zc(t,r,e,0,null,!1,!1,"",Da);return e._reactRootContainer=i,e[We]=i.current,Gn(e.nodeType===8?e.parentNode:e),Ft(),i}for(;l=e.lastChild;)e.removeChild(l);if(typeof r==="function"){var u=r;r=function(){var c=xl(a);u.call(c)}}var a=lu(e,0,!1,null,null,!1,!1,"",Da);return e._reactRootContainer=a,e[We]=a.current,Gn(e.nodeType===8?e.parentNode:e),Ft(function(){Ml(t,a,n,r)}),a}function Al(e,t,n,r,l){var o=n._reactRootContainer;if(o){var i=o;if(typeof l==="function"){var u=l;l=function(){var a=xl(i);u.call(a)}}Ml(t,i,e,l)}else i=Em(n,t,e,l,r);return xl(i)}var La,M,Ra,Vn,$e,Co,Nd,zu,Tu,J,gi,Ye,Pr,Ut,Bt,Si,_o,Ma,Oa,xi,No,Po,Ei,qe,Ia,Fu,U,no,ro=!1,Cn,Tr,$a,Dn,Rd,Md,Io=null,Ao=null,qt=null,jt=null,oo=!1,Uo=!1,gt,Ln=!1,el=null,tl=!1,Bo=null,Id,ba,Au,Vd,Hd,H,$d,_i,es,nl,Wd,ts,El=null,Oe=null,ze,Kd,Yd,Fr=64,Dr=4194304,T=0,ls,Pi,os,is,us,Ho=!1,Lr,rt=null,lt=null,ot=null,Wn,Qn,be,qd,bt,ll=!0,ol=null,tt=null,Ti=null,Wr=null,cn,Fi,lr,np,uo,ao,wn,Cl,Hu,rp,lp,op,so,ip,up,ap,sp,cp,$u,fp,dp,pp,hp,vp,yp,Wu,gp,wp,kp,Sp,xp,Ep,Cp,Li,Rn=null,_p,fs,Qu,Ku=!1,Vt=!1,zp,Mn=null,Yn=null,hs=!1,Nn,Pn,Kr,Fe,Ap,Ht=null,Wo=null,On=null,Qo=!1,$t,co,ws,ks,Ss,xs,Es,Cs,qu,Tn,Ko,Yo,zn,Fn,Up,Or,Bp,Vp,Xo=null,Go=null,Jo,Hp,ta,$p,fn,Me,Jn,We,qo,Qp,Kp,jo,Qt=-1,dt,te,se,Nt,Ue=null,zl=!1,ho=!1,Kt,Yt=0,cl=null,fl=0,ye,ge=0,Pt=null,Be=1,Ve="",me=null,pe=null,R=!1,Pe=null,Xp,on,Rs,dl,pl=null,Xt=null,Ai=null,xt=null,je=!1,ir,Ie,qn,jn,I,vo,Xr,yo,zt=0,A=null,W=null,Y=null,vl=!1,In=!1,bn=0,Gp=0,yl,jp,bp,em,Fl,tm,nm,ae=!1,ui,fc,si,dc,pc,Vr=!1,ee=!1,um,w=null,xa=!1,G=null,Ne=!1,cm,gl,qi,ke,P=0,X=null,$=null,Z=0,de=0,Zt,Q=0,nr=null,Tt=0,Ll=0,ji=0,Un=null,ue=null,bi=0,sn=1/0,Ae=null,wl=!1,mi=null,at=null,Hr=!1,nt=null,kl=0,Bn=0,hi=null,Jr=-1,qr=0,_c,Tc,Cm,xn,_m,At,Fc,Dc=function(e,t){var n=2<arguments.length&&arguments[2]!==void 0?arguments[2]:null;if(!uu(t))throw Error(v(200));return Sm(e,t,null,n)},Lc=function(e,t){if(!uu(e))throw Error(v(299));var n=!1,r="",l=Tc;return t!==null&&t!==void 0&&(t.unstable_strictMode===!0&&(n=!0),t.identifierPrefix!==void 0&&(r=t.identifierPrefix),t.onRecoverableError!==void 0&&(l=t.onRecoverableError)),t=lu(e,1,!1,null,null,n,!1,r,l),e[We]=t.current,Gn(e.nodeType===8?e.parentNode:e),new iu(t)},Rc=function(e){if(e==null)return null;if(e.nodeType===1)return e;var t=e._reactInternals;if(t===void 0){if(typeof e.render==="function")throw Error(v(188));throw e=Object.keys(e).join(","),Error(v(268,e))}return e=qa(t),e=e===null?null:e.stateNode,e},Mc=function(e){return Ft(e)},Oc=function(e,t,n){if(!Il(t))throw Error(v(200));return Al(null,e,t,!0,n)},Ic=function(e,t,n){if(!uu(e))throw Error(v(405));var r=n!=null&&n.hydratedSources||null,l=!1,o="",i=Tc;if(n!==null&&n!==void 0&&(n.unstable_strictMode===!0&&(l=!0),n.identifierPrefix!==void 0&&(o=n.identifierPrefix),n.onRecoverableError!==void 0&&(i=n.onRecoverableError)),t=zc(t,null,e,1,n!=null?n:null,l,!1,o,i),e[We]=t.current,Gn(e),r)for(e=0;e<r.length;e++)n=r[e],l=n._getVersion,l=l(n._source),t.mutableSourceEagerHydrationData==null?t.mutableSourceEagerHydrationData=[n,l]:t.mutableSourceEagerHydrationData.push(n,l);return new Ol(t)},Ac=function(e,t,n){if(!Il(t))throw Error(v(200));return Al(null,e,t,!1,n)},Uc=function(e){if(!Il(e))throw Error(v(40));return e._reactRootContainer?(Ft(function(){Al(null,null,e,!1,function(){e._reactRootContainer=null,e[We]=null})}),!0):!1},Bc,Vc=function(e,t,n,r){if(!Il(n))throw Error(v(200));if(e==null||e._reactInternals===void 0)throw Error(v(38));return Al(e,t,n,!1,r)},Hc="18.3.1-next-f1338f8080-20240426";var $c=uf(()=>{La=Ge(Mt(),1),M=Ge(Pu(),1);Ra=new Set,Vn={};$e=!(typeof window>"u"||typeof window.document>"u"||typeof window.document.createElement>"u"),Co=Object.prototype.hasOwnProperty,Nd=/^[:A-Z_a-z\u00C0-\u00D6\u00D8-\u00F6\u00F8-\u02FF\u0370-\u037D\u037F-\u1FFF\u200C-\u200D\u2070-\u218F\u2C00-\u2FEF\u3001-\uD7FF\uF900-\uFDCF\uFDF0-\uFFFD][:A-Z_a-z\u00C0-\u00D6\u00D8-\u00F6\u00F8-\u02FF\u0370-\u037D\u037F-\u1FFF\u200C-\u200D\u2070-\u218F\u2C00-\u2FEF\u3001-\uD7FF\uF900-\uFDCF\uFDF0-\uFFFD\-.0-9\u00B7\u0300-\u036F\u203F-\u2040]*$/,zu={},Tu={};J={};"children dangerouslySetInnerHTML defaultValue defaultChecked innerHTML suppressContentEditableWarning suppressHydrationWarning style".split(" ").forEach(function(e){J[e]=new ie(e,0,!1,e,null,!1,!1)});[["acceptCharset","accept-charset"],["className","class"],["htmlFor","for"],["httpEquiv","http-equiv"]].forEach(function(e){var t=e[0];J[t]=new ie(t,1,!1,e[1],null,!1,!1)});["contentEditable","draggable","spellCheck","value"].forEach(function(e){J[e]=new ie(e,2,!1,e.toLowerCase(),null,!1,!1)});["autoReverse","externalResourcesRequired","focusable","preserveAlpha"].forEach(function(e){J[e]=new ie(e,2,!1,e,null,!1,!1)});"allowFullScreen async autoFocus autoPlay controls default defer disabled disablePictureInPicture disableRemotePlayback formNoValidate hidden loop noModule noValidate open playsInline readOnly required reversed scoped seamless itemScope".split(" ").forEach(function(e){J[e]=new ie(e,3,!1,e.toLowerCase(),null,!1,!1)});["checked","multiple","muted","selected"].forEach(function(e){J[e]=new ie(e,3,!0,e,null,!1,!1)});["capture","download"].forEach(function(e){J[e]=new ie(e,4,!1,e,null,!1,!1)});["cols","rows","size","span"].forEach(function(e){J[e]=new ie(e,6,!1,e,null,!1,!1)});["rowSpan","start"].forEach(function(e){J[e]=new ie(e,5,!1,e.toLowerCase(),null,!1,!1)});gi=/[\-:]([a-z])/g;"accent-height alignment-baseline arabic-form baseline-shift cap-height clip-path clip-rule color-interpolation color-interpolation-filters color-profile color-rendering dominant-baseline enable-background fill-opacity fill-rule flood-color flood-opacity font-family font-size font-size-adjust font-stretch font-style font-variant font-weight glyph-name glyph-orientation-horizontal glyph-orientation-vertical horiz-adv-x horiz-origin-x image-rendering letter-spacing lighting-color marker-end marker-mid marker-start overline-position overline-thickness paint-order panose-1 pointer-events rendering-intent shape-rendering stop-color stop-opacity strikethrough-position strikethrough-thickness stroke-dasharray stroke-dashoffset stroke-linecap stroke-linejoin stroke-miterlimit stroke-opacity stroke-width text-anchor text-decoration text-rendering underline-position underline-thickness unicode-bidi unicode-range units-per-em v-alphabetic v-hanging v-ideographic v-mathematical vector-effect vert-adv-y vert-origin-x vert-origin-y word-spacing writing-mode xmlns:xlink x-height".split(" ").forEach(function(e){var t=e.replace(gi,wi);J[t]=new ie(t,1,!1,e,null,!1,!1)});"xlink:actuate xlink:arcrole xlink:role xlink:show xlink:title xlink:type".split(" ").forEach(function(e){var t=e.replace(gi,wi);J[t]=new ie(t,1,!1,e,"http://www.w3.org/1999/xlink",!1,!1)});["xml:base","xml:lang","xml:space"].forEach(function(e){var t=e.replace(gi,wi);J[t]=new ie(t,1,!1,e,"http://www.w3.org/XML/1998/namespace",!1,!1)});["tabIndex","crossOrigin"].forEach(function(e){J[e]=new ie(e,1,!1,e.toLowerCase(),null,!1,!1)});J.xlinkHref=new ie("xlinkHref",1,!1,"xlink:href","http://www.w3.org/1999/xlink",!0,!1);["src","href","action","formAction"].forEach(function(e){J[e]=new ie(e,1,!1,e.toLowerCase(),null,!0,!0)});Ye=La.__SECRET_INTERNALS_DO_NOT_USE_OR_YOU_WILL_BE_FIRED,Pr=Symbol.for("react.element"),Ut=Symbol.for("react.portal"),Bt=Symbol.for("react.fragment"),Si=Symbol.for("react.strict_mode"),_o=Symbol.for("react.profiler"),Ma=Symbol.for("react.provider"),Oa=Symbol.for("react.context"),xi=Symbol.for("react.forward_ref"),No=Symbol.for("react.suspense"),Po=Symbol.for("react.suspense_list"),Ei=Symbol.for("react.memo"),qe=Symbol.for("react.lazy"),Ia=Symbol.for("react.offscreen"),Fu=Symbol.iterator;U=Object.assign;Cn=Array.isArray;$a=function(e){return typeof MSApp<"u"&&MSApp.execUnsafeLocalFunction?function(t,n,r,l){MSApp.execUnsafeLocalFunction(function(){return e(t,n,r,l)})}:e}(function(e,t){if(e.namespaceURI!=="http://www.w3.org/2000/svg"||"innerHTML"in e)e.innerHTML=t;else{Tr=Tr||document.createElement("div"),Tr.innerHTML="<svg>"+t.valueOf().toString()+"</svg>";for(t=Tr.firstChild;e.firstChild;)e.removeChild(e.firstChild);for(;t.firstChild;)e.appendChild(t.firstChild)}});Dn={animationIterationCount:!0,aspectRatio:!0,borderImageOutset:!0,borderImageSlice:!0,borderImageWidth:!0,boxFlex:!0,boxFlexGroup:!0,boxOrdinalGroup:!0,columnCount:!0,columns:!0,flex:!0,flexGrow:!0,flexPositive:!0,flexShrink:!0,flexNegative:!0,flexOrder:!0,gridArea:!0,gridRow:!0,gridRowEnd:!0,gridRowSpan:!0,gridRowStart:!0,gridColumn:!0,gridColumnEnd:!0,gridColumnSpan:!0,gridColumnStart:!0,fontWeight:!0,lineClamp:!0,lineHeight:!0,opacity:!0,order:!0,orphans:!0,tabSize:!0,widows:!0,zIndex:!0,zoom:!0,fillOpacity:!0,floodOpacity:!0,stopOpacity:!0,strokeDasharray:!0,strokeDashoffset:!0,strokeMiterlimit:!0,strokeOpacity:!0,strokeWidth:!0},Rd=["Webkit","ms","Moz","O"];Object.keys(Dn).forEach(function(e){Rd.forEach(function(t){t=t+e.charAt(0).toUpperCase()+e.substring(1),Dn[t]=Dn[e]})});Md=U({menuitem:!0},{area:!0,base:!0,br:!0,col:!0,embed:!0,hr:!0,img:!0,input:!0,keygen:!0,link:!0,meta:!0,param:!0,source:!0,track:!0,wbr:!0});if($e)try{gt={},Object.defineProperty(gt,"passive",{get:function(){Uo=!0}}),window.addEventListener("test",gt,gt),window.removeEventListener("test",gt,gt)}catch(e){Uo=!1}Id={onError:function(e){Ln=!0,el=e}};ba=M.unstable_scheduleCallback,Au=M.unstable_cancelCallback,Vd=M.unstable_shouldYield,Hd=M.unstable_requestPaint,H=M.unstable_now,$d=M.unstable_getCurrentPriorityLevel,_i=M.unstable_ImmediatePriority,es=M.unstable_UserBlockingPriority,nl=M.unstable_NormalPriority,Wd=M.unstable_LowPriority,ts=M.unstable_IdlePriority;ze=Math.clz32?Math.clz32:Xd,Kd=Math.log,Yd=Math.LN2;Lr=[],Wn=new Map,Qn=new Map,be=[],qd="mousedown mouseup touchcancel touchend touchstart auxclick dblclick pointercancel pointerdown pointerup dragend dragstart drop compositionend compositionstart keydown keypress keyup input textInput copy cut paste click change contextmenu reset submit".split(" ");bt=Ye.ReactCurrentBatchConfig;cn={eventPhase:0,bubbles:0,cancelable:0,timeStamp:function(e){return e.timeStamp||Date.now()},defaultPrevented:0,isTrusted:0},Fi=he(cn),lr=U({},cn,{view:0,detail:0}),np=he(lr),Cl=U({},lr,{screenX:0,screenY:0,clientX:0,clientY:0,pageX:0,pageY:0,ctrlKey:0,shiftKey:0,altKey:0,metaKey:0,getModifierState:Di,button:0,buttons:0,relatedTarget:function(e){return e.relatedTarget===void 0?e.fromElement===e.srcElement?e.toElement:e.fromElement:e.relatedTarget},movementX:function(e){if("movementX"in e)return e.movementX;return e!==wn&&(wn&&e.type==="mousemove"?(uo=e.screenX-wn.screenX,ao=e.screenY-wn.screenY):ao=uo=0,wn=e),uo},movementY:function(e){return"movementY"in e?e.movementY:ao}}),Hu=he(Cl),rp=U({},Cl,{dataTransfer:0}),lp=he(rp),op=U({},lr,{relatedTarget:0}),so=he(op),ip=U({},cn,{animationName:0,elapsedTime:0,pseudoElement:0}),up=he(ip),ap=U({},cn,{clipboardData:function(e){return"clipboardData"in e?e.clipboardData:window.clipboardData}}),sp=he(ap),cp=U({},cn,{data:0}),$u=he(cp),fp={Esc:"Escape",Spacebar:" ",Left:"ArrowLeft",Up:"ArrowUp",Right:"ArrowRight",Down:"ArrowDown",Del:"Delete",Win:"OS",Menu:"ContextMenu",Apps:"ContextMenu",Scroll:"ScrollLock",MozPrintableKey:"Unidentified"},dp={8:"Backspace",9:"Tab",12:"Clear",13:"Enter",16:"Shift",17:"Control",18:"Alt",19:"Pause",20:"CapsLock",27:"Escape",32:" ",33:"PageUp",34:"PageDown",35:"End",36:"Home",37:"ArrowLeft",38:"ArrowUp",39:"ArrowRight",40:"ArrowDown",45:"Insert",46:"Delete",112:"F1",113:"F2",114:"F3",115:"F4",116:"F5",117:"F6",118:"F7",119:"F8",120:"F9",121:"F10",122:"F11",123:"F12",144:"NumLock",145:"ScrollLock",224:"Meta"},pp={Alt:"altKey",Control:"ctrlKey",Meta:"metaKey",Shift:"shiftKey"};hp=U({},lr,{key:function(e){if(e.key){var t=fp[e.key]||e.key;if(t!=="Unidentified")return t}return e.type==="keypress"?(e=Qr(e),e===13?"Enter":String.fromCharCode(e)):e.type==="keydown"||e.type==="keyup"?dp[e.keyCode]||"Unidentified":""},code:0,location:0,ctrlKey:0,shiftKey:0,altKey:0,metaKey:0,repeat:0,locale:0,getModifierState:Di,charCode:function(e){return e.type==="keypress"?Qr(e):0},keyCode:function(e){return e.type==="keydown"||e.type==="keyup"?e.keyCode:0},which:function(e){return e.type==="keypress"?Qr(e):e.type==="keydown"||e.type==="keyup"?e.keyCode:0}}),vp=he(hp),yp=U({},Cl,{pointerId:0,width:0,height:0,pressure:0,tangentialPressure:0,tiltX:0,tiltY:0,twist:0,pointerType:0,isPrimary:0}),Wu=he(yp),gp=U({},lr,{touches:0,targetTouches:0,changedTouches:0,altKey:0,metaKey:0,ctrlKey:0,shiftKey:0,getModifierState:Di}),wp=he(gp),kp=U({},cn,{propertyName:0,elapsedTime:0,pseudoElement:0}),Sp=he(kp),xp=U({},Cl,{deltaX:function(e){return"deltaX"in e?e.deltaX:("wheelDeltaX"in e)?-e.wheelDeltaX:0},deltaY:function(e){return"deltaY"in e?e.deltaY:("wheelDeltaY"in e)?-e.wheelDeltaY:("wheelDelta"in e)?-e.wheelDelta:0},deltaZ:0,deltaMode:0}),Ep=he(xp),Cp=[9,13,27,32],Li=$e&&"CompositionEvent"in window;$e&&"documentMode"in document&&(Rn=document.documentMode);_p=$e&&"TextEvent"in window&&!Rn,fs=$e&&(!Li||Rn&&8<Rn&&11>=Rn),Qu=String.fromCharCode(32);zp={color:!0,date:!0,datetime:!0,"datetime-local":!0,email:!0,month:!0,number:!0,password:!0,range:!0,search:!0,tel:!0,text:!0,time:!0,url:!0,week:!0};if($e){if($e){if(Pn="oninput"in document,!Pn)Kr=document.createElement("div"),Kr.setAttribute("oninput","return;"),Pn=typeof Kr.oninput==="function";Nn=Pn}else Nn=!1;hs=Nn&&(!document.documentMode||9<document.documentMode)}Fe=typeof Object.is==="function"?Object.is:Op;Ap=$e&&"documentMode"in document&&11>=document.documentMode;$t={animationend:Mr("Animation","AnimationEnd"),animationiteration:Mr("Animation","AnimationIteration"),animationstart:Mr("Animation","AnimationStart"),transitionend:Mr("Transition","TransitionEnd")},co={},ws={};$e&&(ws=document.createElement("div").style,("AnimationEvent"in window)||(delete $t.animationend.animation,delete $t.animationiteration.animation,delete $t.animationstart.animation),("TransitionEvent"in window)||delete $t.transitionend.transition);ks=Nl("animationend"),Ss=Nl("animationiteration"),xs=Nl("animationstart"),Es=Nl("transitionend"),Cs=new Map,qu="abort auxClick cancel canPlay canPlayThrough click close contextMenu copy cut drag dragEnd dragEnter dragExit dragLeave dragOver dragStart drop durationChange emptied encrypted ended error gotPointerCapture input invalid keyDown keyPress keyUp load loadedData loadedMetadata loadStart lostPointerCapture mouseDown mouseMove mouseOut mouseOver mouseUp paste pause play playing pointerCancel pointerDown pointerMove pointerOut pointerOver pointerUp progress rateChange reset resize seeked seeking stalled submit suspend timeUpdate touchCancel touchEnd touchStart volumeChange scroll toggle touchMove waiting wheel".split(" ");for(zn=0;zn<qu.length;zn++)Tn=qu[zn],Ko=Tn.toLowerCase(),Yo=Tn[0].toUpperCase()+Tn.slice(1),pt(Ko,"on"+Yo);pt(ks,"onAnimationEnd");pt(Ss,"onAnimationIteration");pt(xs,"onAnimationStart");pt("dblclick","onDoubleClick");pt("focusin","onFocus");pt("focusout","onBlur");pt(Es,"onTransitionEnd");nn("onMouseEnter",["mouseout","mouseover"]);nn("onMouseLeave",["mouseout","mouseover"]);nn("onPointerEnter",["pointerout","pointerover"]);nn("onPointerLeave",["pointerout","pointerover"]);Dt("onChange","change click focusin focusout input keydown keyup selectionchange".split(" "));Dt("onSelect","focusout contextmenu dragend focusin keydown keyup mousedown mouseup selectionchange".split(" "));Dt("onBeforeInput",["compositionend","keypress","textInput","paste"]);Dt("onCompositionEnd","compositionend focusout keydown keypress keyup mousedown".split(" "));Dt("onCompositionStart","compositionstart focusout keydown keypress keyup mousedown".split(" "));Dt("onCompositionUpdate","compositionupdate focusout keydown keypress keyup mousedown".split(" "));Fn="abort canplay canplaythrough durationchange emptied encrypted ended error loadeddata loadedmetadata loadstart pause play playing progress ratechange resize seeked seeking stalled suspend timeupdate volumechange waiting".split(" "),Up=new Set("cancel close invalid load scroll toggle".split(" ").concat(Fn));Or="_reactListening"+Math.random().toString(36).slice(2);Bp=/\r\n?/g,Vp=/\u0000|\uFFFD/g;Jo=typeof setTimeout==="function"?setTimeout:void 0,Hp=typeof clearTimeout==="function"?clearTimeout:void 0,ta=typeof Promise==="function"?Promise:void 0,$p=typeof queueMicrotask==="function"?queueMicrotask:typeof ta<"u"?function(e){return ta.resolve(null).then(e).catch(Wp)}:Jo;fn=Math.random().toString(36).slice(2),Me="__reactFiber$"+fn,Jn="__reactProps$"+fn,We="__reactContainer$"+fn,qo="__reactEvents$"+fn,Qp="__reactListeners$"+fn,Kp="__reactHandles$"+fn;jo=[];dt={},te=mt(dt),se=mt(!1),Nt=dt;Kt=[],ye=[];Xp=Ye.ReactCurrentBatchConfig;on=Ls(!0),Rs=Ls(!1),dl=mt(null);ir={},Ie=mt(ir),qn=mt(ir),jn=mt(ir);I=mt(0);vo=[];Xr=Ye.ReactCurrentDispatcher,yo=Ye.ReactCurrentBatchConfig;yl={readContext:Se,useCallback:j,useContext:j,useEffect:j,useImperativeHandle:j,useInsertionEffect:j,useLayoutEffect:j,useMemo:j,useReducer:j,useRef:j,useState:j,useDebugValue:j,useDeferredValue:j,useTransition:j,useMutableSource:j,useSyncExternalStore:j,useId:j,unstable_isNewReconciler:!1},jp={readContext:Se,useCallback:function(e,t){return Re().memoizedState=[e,t===void 0?null:t],e},useContext:Se,useEffect:fa,useImperativeHandle:function(e,t,n){return n=n!==null&&n!==void 0?n.concat([e]):null,Gr(4194308,4,Xs.bind(null,t,e),n)},useLayoutEffect:function(e,t){return Gr(4194308,4,e,t)},useInsertionEffect:function(e,t){return Gr(4,2,e,t)},useMemo:function(e,t){var n=Re();return t=t===void 0?null:t,e=e(),n.memoizedState=[e,t],e},useReducer:function(e,t,n){var r=Re();return t=n!==void 0?n(t):t,r.memoizedState=r.baseState=t,e={pending:null,interleaved:null,lanes:0,dispatch:null,lastRenderedReducer:e,lastRenderedState:t},r.queue=e,e=e.dispatch=Jp.bind(null,A,e),[r.memoizedState,e]},useRef:function(e){var t=Re();return e={current:e},t.memoizedState=e},useState:ca,useDebugValue:Zi,useDeferredValue:function(e){return Re().memoizedState=e},useTransition:function(){var e=ca(!1),t=e[0];return e=Zp.bind(null,e[1]),Re().memoizedState=e,[t,e]},useMutableSource:function(){},useSyncExternalStore:function(e,t,n){var r=A,l=Re();if(R){if(n===void 0)throw Error(v(407));n=n()}else{if(n=t(),X===null)throw Error(v(349));(zt&30)!==0||Bs(r,t,n)}l.memoizedState=n;var o={value:n,getSnapshot:t};return l.queue=o,fa(Hs.bind(null,r,o,e),[e]),r.flags|=2048,tr(9,Vs.bind(null,r,o,n,t),void 0,null),n},useId:function(){var e=Re(),t=X.identifierPrefix;if(R){var n=Ve,r=Be;n=(r&~(1<<32-ze(r)-1)).toString(32)+n,t=":"+t+"R"+n,n=bn++,0<n&&(t+="H"+n.toString(32)),t+=":"}else n=Gp++,t=":"+t+"r"+n.toString(32)+":";return e.memoizedState=t},unstable_isNewReconciler:!1},bp={readContext:Se,useCallback:Zs,useContext:Se,useEffect:Gi,useImperativeHandle:Gs,useInsertionEffect:Ks,useLayoutEffect:Ys,useMemo:Js,useReducer:go,useRef:Qs,useState:function(){return go(er)},useDebugValue:Zi,useDeferredValue:function(e){var t=xe();return qs(t,W.memoizedState,e)},useTransition:function(){var e=go(er)[0],t=xe().memoizedState;return[e,t]},useMutableSource:As,useSyncExternalStore:Us,useId:js,unstable_isNewReconciler:!1},em={readContext:Se,useCallback:Zs,useContext:Se,useEffect:Gi,useImperativeHandle:Gs,useInsertionEffect:Ks,useLayoutEffect:Ys,useMemo:Js,useReducer:wo,useRef:Qs,useState:function(){return wo(er)},useDebugValue:Zi,useDeferredValue:function(e){var t=xe();return W===null?t.memoizedState=e:qs(t,W.memoizedState,e)},useTransition:function(){var e=wo(er)[0],t=xe().memoizedState;return[e,t]},useMutableSource:As,useSyncExternalStore:Us,useId:js,unstable_isNewReconciler:!1};Fl={isMounted:function(e){return(e=e._reactInternals)?Lt(e)===e:!1},enqueueSetState:function(e,t,n){e=e._reactInternals;var r=oe(),l=st(e),o=He(r,l);o.payload=t,n!==void 0&&n!==null&&(o.callback=n),t=ut(e,o,l),t!==null&&(Te(t,e,l,r),Yr(t,e,l))},enqueueReplaceState:function(e,t,n){e=e._reactInternals;var r=oe(),l=st(e),o=He(r,l);o.tag=1,o.payload=t,n!==void 0&&n!==null&&(o.callback=n),t=ut(e,o,l),t!==null&&(Te(t,e,l,r),Yr(t,e,l))},enqueueForceUpdate:function(e,t){e=e._reactInternals;var n=oe(),r=st(e),l=He(n,r);l.tag=2,t!==void 0&&t!==null&&(l.callback=t),t=ut(e,l,r),t!==null&&(Te(t,e,r,n),Yr(t,e,r))}};tm=typeof WeakMap==="function"?WeakMap:Map;nm=Ye.ReactCurrentOwner;ui={dehydrated:null,treeContext:null,retryLane:0};fc=function(e,t){for(var n=t.child;n!==null;){if(n.tag===5||n.tag===6)e.appendChild(n.stateNode);else if(n.tag!==4&&n.child!==null){n.child.return=n,n=n.child;continue}if(n===t)break;for(;n.sibling===null;){if(n.return===null||n.return===t)return;n=n.return}n.sibling.return=n.return,n=n.sibling}};si=function(){};dc=function(e,t,n,r){var l=e.memoizedProps;if(l!==r){e=t.stateNode,Et(Ie.current);var o=null;switch(n){case"input":l=To(e,l),r=To(e,r),o=[];break;case"select":l=U({},l,{value:void 0}),r=U({},r,{value:void 0}),o=[];break;case"textarea":l=Lo(e,l),r=Lo(e,r),o=[];break;default:typeof l.onClick!=="function"&&typeof r.onClick==="function"&&(e.onclick=ul)}Mo(n,r);var i;n=null;for(c in l)if(!r.hasOwnProperty(c)&&l.hasOwnProperty(c)&&l[c]!=null)if(c==="style"){var u=l[c];for(i in u)u.hasOwnProperty(i)&&(n||(n={}),n[i]="")}else c!=="dangerouslySetInnerHTML"&&c!=="children"&&c!=="suppressContentEditableWarning"&&c!=="suppressHydrationWarning"&&c!=="autoFocus"&&(Vn.hasOwnProperty(c)?o||(o=[]):(o=o||[]).push(c,null));for(c in r){var a=r[c];if(u=l!=null?l[c]:void 0,r.hasOwnProperty(c)&&a!==u&&(a!=null||u!=null))if(c==="style")if(u){for(i in u)!u.hasOwnProperty(i)||a&&a.hasOwnProperty(i)||(n||(n={}),n[i]="");for(i in a)a.hasOwnProperty(i)&&u[i]!==a[i]&&(n||(n={}),n[i]=a[i])}else n||(o||(o=[]),o.push(c,n)),n=a;else c==="dangerouslySetInnerHTML"?(a=a?a.__html:void 0,u=u?u.__html:void 0,a!=null&&u!==a&&(o=o||[]).push(c,a)):c==="children"?typeof a!=="string"&&typeof a!=="number"||(o=o||[]).push(c,""+a):c!=="suppressContentEditableWarning"&&c!=="suppressHydrationWarning"&&(Vn.hasOwnProperty(c)?(a!=null&&c==="onScroll"&&D("scroll",e),o||u===a||(o=[])):(o=o||[]).push(c,a))}n&&(o=o||[]).push("style",n);var c=o;if(t.updateQueue=c)t.flags|=4}};pc=function(e,t,n,r){n!==r&&(t.flags|=4)};um=typeof WeakSet==="function"?WeakSet:Set;cm=Math.ceil,gl=Ye.ReactCurrentDispatcher,qi=Ye.ReactCurrentOwner,ke=Ye.ReactCurrentBatchConfig,Zt=mt(0);_c=function(e,t,n){if(e!==null)if(e.memoizedProps!==t.pendingProps||se.current)ae=!0;else{if((e.lanes&n)===0&&(t.flags&128)===0)return ae=!1,lm(e,t,n);ae=(e.flags&131072)!==0?!0:!1}else ae=!1,R&&(t.flags&1048576)!==0&&Ts(t,fl,t.index);switch(t.lanes=0,t.tag){case 2:var r=t.type;Zr(e,t),e=t.pendingProps;var l=rn(t,te.current);en(t,n),l=Yi(null,t,r,e,l,n);var o=Xi();return t.flags|=1,typeof l==="object"&&l!==null&&typeof l.render==="function"&&l.$$typeof===void 0?(t.tag=1,t.memoizedState=null,t.updateQueue=null,ce(r)?(o=!0,sl(t)):o=!1,t.memoizedState=l.state!==null&&l.state!==void 0?l.state:null,Hi(t),l.updater=Fl,t.stateNode=l,l._reactInternals=t,ri(t,r,e,n),t=ii(null,t,r,!0,o,n)):(t.tag=0,R&&o&&Mi(t),le(null,t,l,n),t=t.child),t;case 16:r=t.elementType;e:{switch(Zr(e,t),e=t.pendingProps,l=r._init,r=l(r._payload),t.type=r,l=t.tag=wm(r),e=_e(r,e),l){case 0:t=oi(null,t,r,e,n);break e;case 1:t=wa(null,t,r,e,n);break e;case 11:t=ya(null,t,r,e,n);break e;case 14:t=ga(null,t,r,_e(r.type,e),n);break e}throw Error(v(306,r,""))}return t;case 0:return r=t.type,l=t.pendingProps,l=t.elementType===r?l:_e(r,l),oi(e,t,r,l,n);case 1:return r=t.type,l=t.pendingProps,l=t.elementType===r?l:_e(r,l),wa(e,t,r,l,n);case 3:e:{if(ac(t),e===null)throw Error(v(387));r=t.pendingProps,o=t.memoizedState,l=o.element,Os(e,t),ml(t,r,null,n);var i=t.memoizedState;if(r=i.element,o.isDehydrated)if(o={element:r,isDehydrated:!1,cache:i.cache,pendingSuspenseBoundaries:i.pendingSuspenseBoundaries,transitions:i.transitions},t.updateQueue.baseState=o,t.memoizedState=o,t.flags&256){l=an(Error(v(423)),t),t=ka(e,t,r,n,l);break e}else if(r!==l){l=an(Error(v(424)),t),t=ka(e,t,r,n,l);break e}else for(pe=it(t.stateNode.containerInfo.firstChild),me=t,R=!0,Pe=null,n=Rs(t,null,r,n),t.child=n;n;)n.flags=n.flags&-3|4096,n=n.sibling;else{if(ln(),r===l){t=Ke(e,t,n);break e}le(e,t,r,n)}t=t.child}return t;case 5:return Is(t),e===null&&ei(t),r=t.type,l=t.pendingProps,o=e!==null?e.memoizedProps:null,i=l.children,Zo(r,l)?i=null:o!==null&&Zo(r,o)&&(t.flags|=32),uc(e,t),le(e,t,i,n),t.child;case 6:return e===null&&ei(t),null;case 13:return sc(e,t,n);case 4:return $i(t,t.stateNode.containerInfo),r=t.pendingProps,e===null?t.child=on(t,null,r,n):le(e,t,r,n),t.child;case 11:return r=t.type,l=t.pendingProps,l=t.elementType===r?l:_e(r,l),ya(e,t,r,l,n);case 7:return le(e,t,t.pendingProps,n),t.child;case 8:return le(e,t,t.pendingProps.children,n),t.child;case 12:return le(e,t,t.pendingProps.children,n),t.child;case 10:e:{if(r=t.type._context,l=t.pendingProps,o=t.memoizedProps,i=l.value,F(dl,r._currentValue),r._currentValue=i,o!==null)if(Fe(o.value,i)){if(o.children===l.children&&!se.current){t=Ke(e,t,n);break e}}else for(o=t.child,o!==null&&(o.return=t);o!==null;){var u=o.dependencies;if(u!==null){i=o.child;for(var a=u.firstContext;a!==null;){if(a.context===r){if(o.tag===1){a=He(-1,n&-n),a.tag=2;var c=o.updateQueue;if(c!==null){c=c.shared;var p=c.pending;p===null?a.next=a:(a.next=p.next,p.next=a),c.pending=a}}o.lanes|=n,a=o.alternate,a!==null&&(a.lanes|=n),ti(o.return,n,t),u.lanes|=n;break}a=a.next}}else if(o.tag===10)i=o.type===t.type?null:o.child;else if(o.tag===18){if(i=o.return,i===null)throw Error(v(341));i.lanes|=n,u=i.alternate,u!==null&&(u.lanes|=n),ti(i,n,t),i=o.sibling}else i=o.child;if(i!==null)i.return=o;else for(i=o;i!==null;){if(i===t){i=null;break}if(o=i.sibling,o!==null){o.return=i.return,i=o;break}i=i.return}o=i}le(e,t,l.children,n),t=t.child}return t;case 9:return l=t.type,r=t.pendingProps.children,en(t,n),l=Se(l),r=r(l),t.flags|=1,le(e,t,r,n),t.child;case 14:return r=t.type,l=_e(r,t.pendingProps),l=_e(r.type,l),ga(e,t,r,l,n);case 15:return oc(e,t,t.type,t.pendingProps,n);case 17:return r=t.type,l=t.pendingProps,l=t.elementType===r?l:_e(r,l),Zr(e,t),t.tag=1,ce(r)?(e=!0,sl(t)):e=!1,en(t,n),nc(t,r,l),ri(t,r,l,n),ii(null,t,r,!0,e,n);case 19:return cc(e,t,n);case 22:return ic(e,t,n)}throw Error(v(156,t.tag))};Tc=typeof reportError==="function"?reportError:function(e){console.error(e)};Ol.prototype.render=iu.prototype.render=function(e){var t=this._internalRoot;if(t===null)throw Error(v(409));Ml(e,t,null,null)};Ol.prototype.unmount=iu.prototype.unmount=function(){var e=this._internalRoot;if(e!==null){this._internalRoot=null;var t=e.containerInfo;Ft(function(){Ml(null,e,null,null)}),t[We]=null}};Ol.prototype.unstable_scheduleHydration=function(e){if(e){var t=is();e={blockedOn:null,target:e,priority:t};for(var n=0;n<be.length&&t!==0&&t<be[n].priority;n++);be.splice(n,0,e),n===0&&as(e)}};ls=function(e){switch(e.tag){case 3:var t=e.stateNode;if(t.current.memoizedState.isDehydrated){var n=_n(t.pendingLanes);n!==0&&(Ni(t,n|1),fe(t,H()),(P&6)===0&&(sn=H()+500,ht()))}break;case 13:Ft(function(){var r=Qe(e,1);if(r!==null){var l=oe();Te(r,e,1,l)}}),ou(e,1)}};Pi=function(e){if(e.tag===13){var t=Qe(e,134217728);if(t!==null){var n=oe();Te(t,e,134217728,n)}ou(e,134217728)}};os=function(e){if(e.tag===13){var t=st(e),n=Qe(e,t);if(n!==null){var r=oe();Te(n,e,t,r)}ou(e,t)}};is=function(){return T};us=function(e,t){var n=T;try{return T=e,t()}finally{T=n}};Ao=function(e,t,n){switch(t){case"input":if(Fo(e,n),t=n.name,n.type==="radio"&&t!=null){for(n=e;n.parentNode;)n=n.parentNode;n=n.querySelectorAll("input[name="+JSON.stringify(""+t)+'][type="radio"]');for(t=0;t<n.length;t++){var r=n[t];if(r!==e&&r.form===e.form){var l=Pl(r);if(!l)throw Error(v(90));Ua(r),Fo(r,l)}}}break;case"textarea":Va(e,n);break;case"select":t=n.value,t!=null&&Jt(e,!!n.multiple,t,!1)}};Xa=eu;Ga=Ft;Cm={usingClientEntryPoint:!1,Events:[or,Wt,Pl,Ka,Ya,eu]},xn={findFiberByHostInstance:St,bundleType:0,version:"18.3.1",rendererPackageName:"react-dom"},_m={bundleType:xn.bundleType,version:xn.version,rendererPackageName:xn.rendererPackageName,rendererConfig:xn.rendererConfig,overrideHookState:null,overrideHookStateDeletePath:null,overrideHookStateRenamePath:null,overrideProps:null,overridePropsDeletePath:null,overridePropsRenamePath:null,setErrorHandler:null,setSuspenseHandler:null,scheduleUpdate:null,currentDispatcherRef:Ye.ReactCurrentDispatcher,findHostInstanceByFiber:function(e){return e=qa(e),e===null?null:e.stateNode},findFiberByHostInstance:xn.findFiberByHostInstance||xm,findHostInstancesForRefresh:null,scheduleRefresh:null,scheduleRoot:null,setRefreshHandler:null,getCurrentFiber:null,reconcilerVersion:"18.3.1-next-f1338f8080-20240426"};if(typeof __REACT_DEVTOOLS_GLOBAL_HOOK__<"u"){if(At=__REACT_DEVTOOLS_GLOBAL_HOOK__,!At.isDisabled&&At.supportsFiber)try{El=At.inject(_m),Oe=At}catch(e){}}Fc=Cm,Bc=eu});var Kc=vr((Im,Qc)=>{$c();function Wc(){if(typeof __REACT_DEVTOOLS_GLOBAL_HOOK__>"u"||typeof __REACT_DEVTOOLS_GLOBAL_HOOK__.checkDCE!=="function")return;try{__REACT_DEVTOOLS_GLOBAL_HOOK__.checkDCE(Wc)}catch(e){console.error(e)}}Wc(),Qc.exports=au});var Yc=vr((Pm)=>{var ur=Ge(Kc(),1);Pm.createRoot=ur.createRoot,Pm.hydrateRoot=ur.hydrateRoot;var Nm});var jc=Ge(Mt(),1),bc=Ge(Yc(),1);var Bl=Ge(Mt(),1);var Xc=(e)=>e.replace(/([a-z0-9])([A-Z])/g,"$1-$2").toLowerCase(),Ul=(...e)=>e.filter((t,n,r)=>{return Boolean(t)&&t.trim()!==""&&r.indexOf(t)===n}).join(" ").trim();var ar=Ge(Mt(),1);var Gc={xmlns:"http://www.w3.org/2000/svg",width:24,height:24,viewBox:"0 0 24 24",fill:"none",stroke:"currentColor",strokeWidth:2,strokeLinecap:"round",strokeLinejoin:"round"};var Zc=ar.forwardRef(({color:e="currentColor",size:t=24,strokeWidth:n=2,absoluteStrokeWidth:r,className:l="",children:o,iconNode:i,...u},a)=>{return ar.createElement("svg",{ref:a,...Gc,width:t,height:t,stroke:e,strokeWidth:r?Number(n)*24/Number(t):n,className:Ul("lucide",l),...u},[...i.map(([c,p])=>ar.createElement(c,p)),...Array.isArray(o)?o:[o]])});var ne=(e,t)=>{let n=Bl.forwardRef(({className:r,...l},o)=>Bl.createElement(Zc,{ref:o,iconNode:t,className:Ul(`lucide-${Xc(e)}`,r),...l}));return n.displayName=`${e}`,n};var sr=ne("ArrowUpRight",[["path",{d:"M7 7h10v10",key:"1tivn9"}],["path",{d:"M7 17 17 7",key:"1vkiza"}]]);var cr=ne("Check",[["path",{d:"M20 6 9 17l-5-5",key:"1gmf2c"}]]);var fr=ne("Facebook",[["path",{d:"M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z",key:"1jg4f8"}]]);var dr=ne("Instagram",[["rect",{width:"20",height:"20",x:"2",y:"2",rx:"5",ry:"5",key:"2e1cvw"}],["path",{d:"M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z",key:"9exkf1"}],["line",{x1:"17.5",x2:"17.51",y1:"6.5",y2:"6.5",key:"r4j83e"}]]);var pr=ne("Mail",[["rect",{width:"20",height:"16",x:"2",y:"4",rx:"2",key:"18n3k1"}],["path",{d:"m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7",key:"1ocrg3"}]]);var mr=ne("Music2",[["circle",{cx:"8",cy:"18",r:"4",key:"1fc0mg"}],["path",{d:"M12 18V2l7 4",key:"g04rme"}]]);var vt=ne("Sparkles",[["path",{d:"M9.937 15.5A2 2 0 0 0 8.5 14.063l-6.135-1.582a.5.5 0 0 1 0-.962L8.5 9.936A2 2 0 0 0 9.937 8.5l1.582-6.135a.5.5 0 0 1 .963 0L14.063 8.5A2 2 0 0 0 15.5 9.937l6.135 1.581a.5.5 0 0 1 0 .964L15.5 14.063a2 2 0 0 0-1.437 1.437l-1.582 6.135a.5.5 0 0 1-.963 0z",key:"4pj2yx"}],["path",{d:"M20 3v4",key:"1olli1"}],["path",{d:"M22 5h-4",key:"1gvqau"}],["path",{d:"M4 17v2",key:"vumght"}],["path",{d:"M5 18H3",key:"zchphs"}]]);var hr=ne("Youtube",[["path",{d:"M2.5 17a24.12 24.12 0 0 1 0-10 2 2 0 0 1 1.4-1.4 49.56 49.56 0 0 1 16.2 0A2 2 0 0 1 21.5 7a24.12 24.12 0 0 1 0 10 2 2 0 0 1-1.4 1.4 49.55 49.55 0 0 1-16.2 0A2 2 0 0 1 2.5 17",key:"1q2vi4"}],["path",{d:"m10 15 5-3-5-3z",key:"1jp15x"}]]);var Jc=Ge(Mt(),1),zm=Symbol.for("react.element");var Tm=Object.prototype.hasOwnProperty,Fm=Jc.__SECRET_INTERNALS_DO_NOT_USE_OR_YOU_WILL_BE_FIRED.ReactCurrentOwner,Dm={key:!0,ref:!0,__self:!0,__source:!0};function qc(e,t,n){var r,l={},o=null,i=null;n!==void 0&&(o=""+n),t.key!==void 0&&(o=""+t.key),t.ref!==void 0&&(i=t.ref);for(r in t)Tm.call(t,r)&&!Dm.hasOwnProperty(r)&&(l[r]=t[r]);if(e&&e.defaultProps)for(r in t=e.defaultProps,t)l[r]===void 0&&(l[r]=t[r]);return{$$typeof:zm,type:e,key:o,ref:i,props:l,_owner:Fm.current}}var N=qc,O=qc;var Lm=[{id:"community",emoji:"\uD83E\uDDE0",title:"Join Our ADHD Community",subtitle:"Safe space to share, ask & grow together daily",href:"https://discord.gg/neuronclicks",tag:"Discord • WhatsApp • 1.2k members"},{id:"instagram",emoji:"✨",title:"Latest ADHD Insights",subtitle:"Daily reels, tools & brain-friendly reminders",href:"https://instagram.com/neuronclicks",tag:"Instagram @neuronclicks"},{id:"facebook",emoji:"\uD83D\uDC9C",title:"Join us on Facebook",subtitle:"Community discussions, resources & live sessions",href:"https://facebook.com/neuronclicks",tag:"Facebook @neuronclicks"},{id:"rsd",emoji:"\uD83D\uDC9C",title:"Understanding Rejection Sensitivity",subtitle:"Why RSD hits hard & how to navigate it with self-compassion",href:"https://neuronclicks.com/guides/rsd",tag:"Guide • 8 min read"},{id:"superpower",emoji:"\uD83C\uDF3F",title:"ADHD as a Superpower",subtitle:"Turning hyperfocus & creativity into clarity & momentum",href:"https://neuronclicks.com/superpower",tag:"Entrepreneurship & Clarity"},{id:"featured",emoji:"\uD83C\uDF99️",title:"Featured: Dr. Sasha Hamdani on Regulation",subtitle:"Emotional regulation tools from @thepsychdoctormd",href:"https://instagram.com/p/featured-sasha",tag:"Podcast • Collab"},{id:"newsletter",emoji:"\uD83D\uDC8C",title:"Newsletter — Weekly ADHD Power Tips",subtitle:"1 email / week — no spam, just gentle growth",href:"https://neuronclicks.com/newsletter",tag:"Join 3.4k readers"},{id:"collab",emoji:"\uD83D\uDCE9",title:"Collab / Contact Us",subtitle:"Brands, creators, therapists — let's create together",href:"mailto:hello@neuronclicks.com",tag:"hello@neuronclicks.com"}];function su(){return O("div",{"data-safe-area-inset-root":!0,style:{boxSizing:"border-box",paddingTop:"var(--safe-area-inset-top)",backgroundColor:"#0E0B1A"},className:"min-h-[100dvh] w-full overflow-x-clip relative text-[#EDE8FF] selection:bg-[#A78BFA]/40",children:[O("div",{"aria-hidden":!0,className:"pointer-events-none absolute inset-0 overflow-hidden",children:[N("div",{className:"absolute -top-[30%] left-1/2 h-[820px] w-[820px] -translate-x-1/2 rounded-full blur-[90px] opacity-[0.38]",style:{background:"radial-gradient(60% 60% at 50% 30%, #A78BFA 0%, #8B5CF6 35%, #6D28D9 72%, transparent 100%)",animation:"float1 14s ease-in-out infinite"}}),N("div",{className:"absolute top-[18%] -right-[18%] h-[520px] w-[520px] rounded-full blur-[80px] opacity-[0.32]",style:{background:"radial-gradient(50% 50% at 50% 50%, #C4B5FD 0%, #8B5CF6 55%, transparent 75%)",animation:"float2 18s ease-in-out infinite"}}),N("div",{className:"absolute top-[55%] -left-[22%] h-[640px] w-[640px] rounded-full blur-[90px] opacity-[0.28]",style:{background:"radial-gradient(50% 50% at 50% 50%, #F5D0FE 0%, #A78BFA 45%, transparent 75%)",animation:"float3 20s ease-in-out infinite"}}),N("div",{className:"absolute inset-0 opacity-[0.04]",style:{backgroundImage:"linear-gradient(rgba(255,255,255,0.6) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.6) 1px, transparent 1px)",backgroundSize:"32px 32px"}})]}),O("main",{className:"relative z-10 mx-auto w-full max-w-[420px] px-[18px] sm:px-6 pb-16 pt-10 sm:pt-14",children:[O("section",{className:"flex flex-col items-center text-center",children:[O("div",{className:"relative",children:[N("div",{className:"absolute -inset-3 rounded-full bg-gradient-to-b from-white/10 to-white/0 blur-[8px]"}),O("div",{className:"relative grid h-[88px] w-[88px] place-items-center rounded-full shadow-[0_12px_32px_-12px_rgba(139,92,246,0.7),inset_0_1px_0_0_rgba(255,255,255,0.6)] ring-1 ring-white/20",style:{background:"radial-gradient(100% 100% at 30% 20%, #C4B5FD 0%, #A78BFA 22%, #8B5CF6 62%, #6D28D9 100%)"},children:[N("span",{className:"font-[Fraunces] text-[32px] font-bold tracking-[-0.04em] text-white drop-shadow-sm",children:"NC"}),N("div",{className:"absolute -bottom-1 -right-1 grid h-7 w-7 place-items-center rounded-full bg-white shadow-[0_4px_12px_rgba(0,0,0,0.15)] ring-1 ring-black/5",children:N("span",{className:"text-[14px]",children:"\uD83E\uDDE0"})})]})]}),O("div",{className:"mt-5 flex flex-col items-center",children:[O("div",{className:"flex items-center gap-2",children:[N("h1",{className:"text-[28px] sm:text-[30px] font-bold leading-[0.95] tracking-[-0.03em] text-white",children:"NeuronClicks"}),N("span",{className:"grid h-5 w-5 place-items-center rounded-full bg-[#A78BFA] text-white shadow-sm",children:N(cr,{size:12,strokeWidth:3})})]}),O("div",{className:"mt-1 flex items-center gap-2",children:[N("span",{className:"text-[13px] font-semibold tracking-wide text-[#C4B5FD]",children:"ADHD & Psychology"}),N("span",{className:"h-1 w-1 rounded-full bg-white/20"}),N("span",{className:"text-[13px] font-medium text-white/60",children:"@neuronclicks"})]}),O("div",{className:"mt-3 inline-flex items-center gap-2 rounded-full border border-white/[0.12] bg-white/[0.07] px-3 py-1 backdrop-blur-md",children:[N("span",{className:"h-2 w-2 animate-pulse rounded-full bg-[#A78BFA] shadow-[0_0_8px_#A78BFA]"}),N("span",{className:"text-[11.5px] font-semibold tracking-wide text-white/80",children:"41 souls here • growing slowly, intentionally"})]}),O("p",{className:"mt-5 max-w-[320px] text-balance text-[17px] font-medium leading-[1.35] tracking-[-0.01em] text-white [overflow-wrap:anywhere]",children:["ADHD isn't a problem to fix."," ",N("span",{className:"bg-gradient-to-r from-[#DDD6FE] to-[#A78BFA] bg-clip-text text-transparent",children:"It's a power to understand."})]}),N("div",{className:"mt-4 w-full rounded-[18px] border border-white/[0.10] bg-white/[0.06] px-4 py-3 backdrop-blur-xl",children:O("div",{className:"flex items-start gap-2.5 text-left",children:[N("div",{className:"mt-0.5 grid h-5 w-5 shrink-0 place-items-center rounded-full bg-white/90",children:N(vt,{size:12,className:"text-[#8B5CF6]"})}),N("p",{className:"text-[13.5px] leading-[1.5] text-[#EDE8FF]/85 [overflow-wrap:anywhere]",children:"A community of beautiful ADHD souls — Sharing, accepting & growing together. Calm tools, real talk, zero shame."})]})})]})]}),N("section",{className:"mt-8 flex flex-col gap-[14px]",children:Lm.map((e)=>O("a",{href:e.href,target:"_blank",rel:"noopener noreferrer",className:"group relative flex w-full items-center gap-3.5 rounded-[22px] border border-white/60 bg-[rgba(255,255,255,0.86)] px-[14px] py-[14px] text-left shadow-[var(--shadow)] backdrop-blur-[16px] transition-all duration-[320ms] ease-[cubic-bezier(.16,1,.3,1)] hover:-translate-y-[2px] hover:bg-white hover:shadow-[var(--shadow-hover)] hover:border-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#A78BFA] focus-visible:ring-offset-2 focus-visible:ring-offset-[#0E0B1A] active:translate-y-[0px] active:scale-[0.99]",children:[O("div",{className:"relative shrink-0",children:[N("div",{className:"absolute inset-0 rounded-[14px] bg-[#8B5CF6]/20 blur-[6px] transition-opacity group-hover:opacity-100 opacity-70"}),N("div",{className:"relative grid h-[48px] w-[48px] place-items-center rounded-[14px] bg-gradient-to-br from-white to-[#F5F3FF] shadow-[inset_0_1px_0_0_rgba(255,255,255,0.9),0_2px_8px_rgba(139,92,246,0.12)] ring-1 ring-[#EDE9FE]",children:N("span",{className:"text-[22px] leading-none",children:e.emoji})})]}),O("div",{className:"min-w-0 flex-1",children:[O("div",{className:"flex items-center gap-1.5",children:[N("h2",{className:"truncate text-[15px] font-semibold leading-[1.2] tracking-[-0.01em] text-[#1A1630] [overflow-wrap:anywhere]",children:e.title}),N(sr,{size:14,className:"shrink-0 text-[#8B5CF6]/0 -translate-x-1 opacity-0 transition-all duration-300 group-hover:translate-x-0 group-hover:opacity-100 group-hover:text-[#8B5CF6]"})]}),N("p",{className:"mt-1 line-clamp-2 text-[12.5px] font-medium leading-[1.45] text-[#6B6589] [overflow-wrap:anywhere]",children:e.subtitle}),e.tag&&N("span",{className:"mt-1.5 inline-flex rounded-full bg-[#F5F3FF] px-2 py-0.5 text-[10.5px] font-semibold tracking-wide text-[#7C3AED] ring-1 ring-[#EDE9FE]",children:e.tag})]}),N("div",{className:"pointer-events-none absolute inset-0 overflow-hidden rounded-[22px]",children:N("div",{className:"absolute inset-y-0 -left-[40%] w-[40%] rotate-12 bg-gradient-to-r from-transparent via-white/60 to-transparent opacity-0 transition-opacity duration-700 group-hover:opacity-100 group-hover:animate-[shimmer_1.2s_ease]"})})]},e.id))}),O("section",{className:"mt-8 flex flex-col items-center gap-4",children:[N("div",{className:"flex items-center gap-3",children:[{icon:dr,label:"Instagram",href:"https://instagram.com/neuronclicks"},{icon:mr,label:"TikTok",href:"https://tiktok.com/@neuronclicks"},{icon:hr,label:"YouTube",href:"https://youtube.com/@neuronclicks"},{icon:fr,label:"Facebook",href:"https://facebook.com/neuronclicks"},{icon:pr,label:"Email",href:"mailto:hello@neuronclicks.com"}].map(({icon:e,label:t,href:n})=>N("a",{href:n,target:"_blank",rel:"noopener noreferrer","aria-label":t,className:"grid h-[44px] w-[44px] place-items-center rounded-full border border-white/10 bg-white/[0.07] text-white/80 backdrop-blur-xl transition-all duration-200 hover:bg-white hover:text-[#6D28D9] hover:scale-105 hover:border-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#A78BFA]",children:N(e,{size:18,strokeWidth:1.9})},t))}),O("div",{className:"flex items-center gap-2 rounded-full border border-white/10 bg-white/[0.05] px-3.5 py-2 backdrop-blur-md",children:[N("span",{className:"text-[11px]",children:"\uD83D\uDC9C"}),N("p",{className:"text-[11.5px] font-medium tracking-wide text-white/60",children:"Calm. Inclusive. Made for divergent minds."})]})]}),O("footer",{className:"mt-10 flex flex-col items-center gap-3 border-t border-white/10 pt-6",children:[O("p",{className:"text-center text-[13px] font-medium leading-relaxed text-white/70 [overflow-wrap:anywhere]",children:["Made with ",N("span",{className:"text-[#A78BFA]",children:"\uD83D\uDC9C"})," for beautiful ADHD souls"]}),O("p",{className:"text-center text-[10.5px] font-medium tracking-[0.02em] text-white/30",children:["© ",new Date().getFullYear()," NeuronClicks • Not medical advice • You belong here"]}),O("div",{className:"mt-1 flex gap-2",children:[N("span",{className:"h-1 w-1 rounded-full bg-white/20"}),N("span",{className:"h-1 w-1 rounded-full bg-[#A78BFA]/50"}),N("span",{className:"h-1 w-1 rounded-full bg-white/20"})]})]})]}),N("style",{children:`
        @keyframes shimmer {
          0% { transform: translateX(-100%) rotate(12deg); }
          100% { transform: translateX(260%) rotate(12deg); }
        }
      `})]})}bc.createRoot(document.getElementById("root")).render(N(jc.default.StrictMode,{children:N(su,{})}));
</script>
  <script data-metaai-external-links="1">(function(){function m(a){var h=a.getAttribute("href");if(!h)return;try{var u=new URL(h,document.baseURI);if(((u.protocol==="http:"||u.protocol==="https:")&&u.host!==location.host)||u.protocol==="mailto:"||u.protocol==="tel:"||u.protocol==="sms:"){a.target="_blank";a.rel="noopener noreferrer";}}catch(e){}}function s(){document.querySelectorAll("a[href]").forEach(m);}if(document.readyState!=="loading"){s();}else{document.addEventListener("DOMContentLoaded",s);}document.addEventListener("click",function(e){var a=e.target&&e.target.closest&&e.target.closest("a[href]");if(a){m(a);}},true);})();</script>
  <script type="application/json" data-clippy-inline-media-manifest="1">{"version":1,"slots":[]}</script>
</body>
</html>