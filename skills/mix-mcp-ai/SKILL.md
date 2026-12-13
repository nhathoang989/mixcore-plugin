---
name: mix-mcp-ai
description: Implement AI chat backend functions for Mixcore CMS — SignalR hub connection, AskAI invocation, streaming event handlers, auth failure detection, token management. UI layout and CSS are handled by the mixcore:mix-mcp-cms skill.
argument-hint: "[hub-connection|auth|streaming|token] [context]"
---

You are implementing **AI chat backend functions** for Mixcore CMS — the SignalR hub wiring, event handlers, auth logic, and streaming pipeline that power chat widgets.

**Scope boundary:**
- **This skill covers:** Hub connection setup, `AskAI` invocation, `ReceiveChunk`/`ReceiveComplete`/`ReceiveError` handlers, auth failure detection, login flow, token management, markdown rendering JS, suggestion button JS handlers, MCP deployment.
- **Not covered here:** Drawer/overlay HTML structure, CSS layout, trigger button HTML, header button HTML/CSS. For UI implementation invoke the **`mixcore:mix-mcp-cms`** skill (it owns Razor templates and CSS-in-content-field).
- **Full copy-paste widget (CSS + HTML + assembled skeleton):** [references/chat-widget.md](references/chat-widget.md) — the UI/markup half; the JS inside its skeleton is the same wiring this skill documents below.
- **Hub integration reference (incl. the server-side `LoadHistory` persistence alternative and the typed `ReceiveEvent` stream):** [references/ai-chat-widget.md](references/ai-chat-widget.md).
- **Portal Ask AI panel — image and voice input** (attach/paste/drop images, record voice, vision-model routing, speech-to-text setup, dictation language): [references/portal-chat-attachments.md](references/portal-chat-attachments.md).
- **Realtime rooms — multiplayer games and live presence** (`ClientLobbyHub` at `/hubs/client-lobby`: `CreateRoom`/`JoinRoom`, named shared rooms via `JoinOrCreateRoom`, live `Broadcast`, AI opponents): [references/realtime-hubs.md](references/realtime-hubs.md).

---

## Hub facts

| Item | Value |
|---|---|
| Hub URL | `/hubs/site-knowledge` |
| Auth requirement | **Anonymous-friendly** — the shipped `SiteWikiHub` has **no** `[Authorize]`; it falls back to `Context.ConnectionId` for anonymous visitors. A Bearer JWT is **optional** (enables user-scoped history). The sign-in gate below applies only to deployments that enforce auth on the hub externally. |
| Client method to invoke | `hub.invoke('AskAI', message, sessionId, provider, model, thinking)` — **5 args** (server: `AskAI(string message, string? sessionId, string? provider, string? model, string? thinking)`) |
| ⚠️ Arg count is strict | SignalR does **not** apply C# default values — the client **must** pass all 5 args. A short list (e.g. just `message`) fails argument binding → the invoke rejects ("cannot invoke AskAI"). Pass `null` for the trailing optionals. |
| `provider` / `model` / `thinking` | All nullable — pass `null` to use the server default |
| Server → client: chunk | `ReceiveChunk` → string chunk |
| Server → client: complete | `ReceiveComplete` → object `{content, success, planId, error}` (camelCase from SignalR) |
| Server → client: error | `ReceiveError` → object `{title, detail}` |
| Client method: clear history | `hub.invoke('ClearHistory', sessionId)` — deletes server-side conversation |
| Token source (vanilla JS) | `localStorage['mix_access_token']` |
| Conversation history key | `localStorage['mix_chat_history']` — JSON `[{role, text, ts}]` |
| Persisted session id key | `localStorage['mix_chat_session_id']` — string |
| History cap | 50 messages (FIFO trim before persist) |
| SignalR CDN | `https://unpkg.com/@@microsoft/signalr@@8.0.7/dist/browser/signalr.min.js` (note double-`@@` in Razor) |

---

## Razor escaping (CDN URLs in content field)

| Raw | Escaped | Why |
|---|---|---|
| `@microsoft` (in CDN URL) | `@@microsoft` | Razor parses `@` as code expression start |
| `@8.0.7` | `@8.0.7` | Digits cannot start a Razor expression — safe as-is |
| `@keyframes` | `@@keyframes` | Same rule — applies when CSS lands in content field |
| `@media` | `@@media` | Same rule |

---

## Hub connection — minimal setup

```js
var TOKEN_KEY = 'mix_access_token';
var token = localStorage.getItem(TOKEN_KEY) || '';

var hub = new signalR.HubConnectionBuilder()
    .withUrl('/hubs/site-knowledge', {
        accessTokenFactory: function () { return token; }
    })
    .withAutomaticReconnect()
    .build();

hub.on('ReceiveChunk', onChunk);
hub.on('ReceiveComplete', onComplete);
hub.on('ReceiveError', onError);

hub.start()
    .then(function () { /* show chat UI */ })
    .catch(function (e) { handleConnectError(e); });

window.addEventListener('beforeunload', function () { if (hub) hub.stop(); });
```

---

## Sending a message — and the single `endTurn()` reset

🚨 **CRITICAL RULE: `endTurn()` is the ONLY place the busy flag is cleared, and every terminal path goes through it** — `onComplete`, `onError`, the `AskAI` invoke rejection, `hub.onclose`, the idle watchdog, and "New chat". A reset written *after* render calls (`bubble.innerHTML = fmt(...)`; `busy = false;`) is skipped by any render throw and leaves Send disabled for the rest of the session.

```js
var sid = null;            // session ID — null starts a new session, reuse to continue
var busy = false;          // a turn is in flight
var TURN_IDLE_MS = 90000;  // no chunk/complete/error for this long → recover
var watchdog = null;

function endTurn() {
    clearTimeout(watchdog); watchdog = null;
    rawText = ''; bubble = null; busy = false;
    setSend();             // re-enable Send if the input has text
}

function armWatchdog() {   // re-armed on every chunk so long streamed answers are never cut off
    clearTimeout(watchdog);
    watchdog = setTimeout(function () {
        if (!busy) return;
        try { if (bubble) bubble.textContent = 'No response — please try again.'; } finally { endTurn(); }
    }, TURN_IDLE_MS);
}

function send(message) {
    if (busy || !message.trim()) return;
    busy = true; setSend();
    sid = sid || crypto.randomUUID();
    armWatchdog();
    hub.invoke('AskAI', message, sid, null, null, null)
       .catch(function (e) {
           try { if (bubble) bubble.textContent = 'Error: ' + ((e && e.message) || e); } finally { endTurn(); }
       });
}

hub.onclose(function () {  // connection dropped mid-turn
    if (busy) endTurn();
});
```

---

## Streaming event handlers

```js
var rawText = '';   // accumulator — never use bubble.textContent to recover streamed text
var bubble  = null; // current AI message element

function onChunk(chunk) {
    if (!bubble) return;
    armWatchdog();
    rawText += chunk;
    bubble.innerHTML = fmt(rawText);
    msgs.scrollTop = msgs.scrollHeight;
}

function onComplete(vm) {
    try {
        var ok       = !vm || vm.success !== false;
        var fallback = (vm && (vm.content || vm.Content)) || '';
        if (!ok) {
            var errMsg = (vm && (vm.error || vm.Error)) || 'AI request failed.';
            if (bubble) bubble.textContent = errMsg;
        } else {
            if (bubble) bubble.innerHTML = fmt(rawText || fallback);
        }
    } catch (e) { console.warn('[chat] complete render failed', e); }
    finally { endTurn(); }
}

function onError(err) {
    try { if (bubble) bubble.textContent = (err && (err.detail || err.message)) || 'Error.'; }
    catch (e) { console.warn('[chat] error render failed', e); }
    finally { endTurn(); }
}
```

`ReceiveComplete` uses defensive camelCase/PascalCase read because SignalR serializes with camelCase by default.

---

## Conversation persistence (localStorage)

Persist the full conversation and the server session id so a returning visitor continues mid-thread instead of starting from scratch. Save **after each user send** and **after each `onComplete`** — never on every chunk (write amplification + risk of saving half-streamed text).

```js
var HISTORY_KEY = 'mix_chat_history';
var SESSION_KEY = 'mix_chat_session_id';
var HISTORY_CAP = 50;
var history = [];   // [{role: 'user'|'assistant', text, ts}]

function loadHistory() {
    try {
        var parsed = JSON.parse(localStorage.getItem(HISTORY_KEY) || '[]');
        // Shape-validate — storage written by an older build can hold null/malformed rows.
        history = Array.isArray(parsed) ? parsed.filter(function (m) {
            return m && (m.role === 'user' || m.role === 'assistant') && typeof m.text === 'string';
        }) : [];
    } catch (e) { history = []; }
    sid = localStorage.getItem(SESSION_KEY) || null;
}

function persistHistory() {
    try {
        if (history.length > HISTORY_CAP) history = history.slice(-HISTORY_CAP);
        localStorage.setItem(HISTORY_KEY, JSON.stringify(history));
        if (sid) localStorage.setItem(SESSION_KEY, sid);
    } catch (e) { /* quota exceeded — drop oldest half and retry once */
        history = history.slice(-Math.floor(HISTORY_CAP / 2));
        try { localStorage.setItem(HISTORY_KEY, JSON.stringify(history)); } catch (_) {}
    }
}

function renderHistory() {
    history.forEach(function (m) {
        if (m.role === 'user') addUserBubble(m.text);
        else addAssistantBubbleFinal(m.text);   // render markdown, no streaming class
    });
}

function clearHistory() {
    var oldSid = sid;
    history = [];
    sid = null;
    try {
        localStorage.removeItem(HISTORY_KEY);
        localStorage.removeItem(SESSION_KEY);
    } catch (e) {}
    // Delete the server-side conversation too — orphaned sessions accumulate forever otherwise.
    if (hub && oldSid) hub.invoke('ClearHistory', oldSid).catch(function () {});
}
```

**Init order** — load before connecting so `sid` is reused server-side. Guard the history paint and the hub init so `wireUI()`/`setSend()` **always** run — an unguarded throw there leaves the widget with zero listeners (drawer dead, Send never enables):

```js
document.addEventListener('DOMContentLoaded', function () {
    loadHistory();
    try { renderHistory(); } catch (e) { console.warn('[chat] history render failed', e); }
    wireUI();
    setSend();
    try { initHub(); } catch (e) { console.warn('[chat] hub init failed', e); }   // e.g. SignalR CDN blocked
});
```

**Push to history** at exactly two points:

```js
function send(message) {
    if (busy || !message.trim()) return;
    busy = true; setSend();
    sid = sid || crypto.randomUUID();
    history.push({ role: 'user', text: message, ts: Date.now() });
    persistHistory();
    armWatchdog();
    hub.invoke('AskAI', message, sid, null, null, null)
       .catch(function () { endTurn(); });
}

function onComplete(vm) {
    try {
        var ok       = !vm || vm.success !== false;
        var fallback = (vm && (vm.content || vm.Content)) || '';
        var finalText;
        if (!ok) {
            finalText = (vm && (vm.error || vm.Error)) || 'AI request failed.';
            if (bubble) bubble.textContent = finalText;
        } else {
            finalText = rawText || fallback;
            if (bubble) bubble.innerHTML = fmt(finalText);
            history.push({ role: 'assistant', text: finalText, ts: Date.now() });
            persistHistory();   // ← persist only the final text, not chunks
        }
    } finally { endTurn(); }
}
```

> **Privacy:** `localStorage` is per-origin and survives logout. If your token rotation flow signs out the user, also clear `mix_chat_history` and `mix_chat_session_id` — otherwise a new account on the same browser inherits the previous chat.

---

## Markdown rendering (JS only)

Add `marked.js` after the SignalR CDN in the content field — **pin the exact version and add `crossorigin="anonymous"`** (an unpinned "latest" can drift to a release that no longer ships the root file; the 404 body runs as script and every page logs an opaque `Script error.`):

```html
<script src="https://cdn.jsdelivr.net/npm/marked@12.0.2/marked.min.js" crossorigin="anonymous"></script>
```

`fmt()` is the single render choke point (streaming, completion, history) — coerce to string **first** (`marked.parse` throws on `null`/`undefined`) and fall back to escaped plain text if `marked` is missing or throws:

```js
function fmt(t) {
    var s = (t === null || t === undefined) ? '' : String(t);
    if (typeof marked !== 'undefined' && typeof marked.parse === 'function') {
        try { return marked.parse(s, { breaks: true, gfm: true }); } catch (e) { /* fall through */ }
    }
    return s
        .replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;')
        .replace(/\n/g,'<br>');
}
```

CSS for the AI bubble (`.mix-b`) belongs in the template content field — implement via the mixcore:mix-mcp-cms skill.

---

## Auth failure detection

**Do not force login up front — connect first, reveal the gate only when the connection fails.** Always attempt `hub.start()` when the drawer opens, even with no token: a logged-out visitor sees the chat UI immediately and the sign-in gate appears *only* if the connection is actually rejected. The shipped `SiteWikiHub` is anonymous-friendly, so anonymous visitors connect fine and this gate never fires for them. **When a deployment enforces auth on the hub**, an unauthenticated `negotiate` fails with `statusCode === 401` — the clean, primary auth signal. Some hosts instead redirect the anonymous `negotiate` to an HTML login page (302 → `/p/login`), so `hub.start()` throws a JSON parse error (`Unexpected token '<', "<!DOCTYPE "…`) rather than a 401 — treat that as an auth failure too, because the redirect *is* the auth challenge. Every other failure (network drop, proxy error, server 500) is **not** auth — show a generic error.

```js
function handleConnectError(e) {
    var m = (e && e.message) || String(e);
    var isAuthFail = (e && e.statusCode === 401)        // primary: Bearer hub returns a clean 401
        || m.indexOf('401') !== -1
        // a host that redirects the anonymous negotiate to an HTML login page (cookie-auth):
        || m.indexOf('DOCTYPE') !== -1
        || m.indexOf('not valid JSON') !== -1
        || m.indexOf('Unexpected token') !== -1;
    if (isAuthFail) {
        showGate();   // reveal the full-cover sign-in overlay (see chat-widget.md)
    } else {
        showError('Could not connect to AI.');   // network / 500 / proxy — not an auth problem
    }
}
```

**Why connect first?** Gating before any connection attempt meets a logged-out visitor with a login wall on pages they could otherwise browse. Attempting the connection and gating only on a real auth failure keeps the widget unobtrusive, while the two auth signals above (a 401, or an HTML-login redirect) reliably surface the gate when sign-in is genuinely required. A true network blip or server 500 shows a generic error instead, so it is never mistaken for "please sign in".

**Present sign-in as a full-cover gate, not an inline bubble.** When auth fails, reveal a `position:absolute; inset:0` overlay inside the drawer (its own bar + close, centered login form) that covers the messages list AND the input row — so a logged-out visitor can't type into a dead chat. Hide it on a successful `hub.start()` and after login. Markup, CSS, and the `showGate`/`hideGate`/`wireGate` wiring are in [references/chat-widget.md](references/chat-widget.md) § Auth failure → full-cover sign-in gate.

**Connect whenever the drawer opens — never gate before trying.** Don't check for a token first; just connect. `initHub()` wires the handlers and calls `hub.start()`, routing any failure through `handleConnectError` (above), which is what reveals the gate. A logged-out visitor therefore sees the live chat UI, and the sign-in overlay only appears once the doomed `negotiate` comes back 401 (or an HTML-login redirect). One unavoidable cost: a logged-out connect attempt logs one expected SignalR error to the console — that is fine; it is the trigger for the gate, not a bug to suppress.

```js
function connect() {
    if (!hub) initHub();   // initHub wires handlers + hub.start().catch(handleConnectError)
    else hub.start().then(function () { started = true; hideGate(); }).catch(handleConnectError);
}
// open drawer → connect(); after a successful login → set token, then connect()
```

---

## Login endpoint and reconnect

```
POST /api/v1/rest/auth/login
Content-Type: application/json

{ "userName": "...", "password": "...", "rememberMe": true }
```

Response is `ApiResponseModel<TokenResponseModel>` — field is `Result` (not `data`):

```js
// Defensive read — handles PascalCase or camelCase
var r   = res && (res.result || res.Result || res.data || res.Data);
var tok = r   && (r.accessToken || r.AccessToken);

// After successful login: update closure and reconnect
localStorage.setItem(TOKEN_KEY, tok);
token = tok;   // updates accessTokenFactory closure
hub.start()
   .then(function () { /* show chat */ })
   .catch(function () { /* show generic error */ });
```

---

## Suggestion buttons — programmatic value + send state

Setting `input.value` via JavaScript does **not** fire the `input` event. Always call `setSend()` explicitly after a programmatic assignment:

```js
suggBtn.addEventListener('click', function () {
    input.value = suggBtn.textContent;
    setSend();   // required — input event does not fire on programmatic assignment
    input.focus();
});
```

---

## MCP tool to deploy

Deploy widgets via:
```
CreateTemplate(
  folderType: "Widgets",
  fileName:   "AIChatWidget.cshtml",   // MUST include .cshtml
  content:    "... full HTML + <style> + <script src CDN> + <script> ..."
)
```

**ALL CSS, ALL CDN `<script src>` tags, and ALL JavaScript MUST go in the `content` field.** The `styles` and `scripts` parameters are silently discarded when templates are rendered via `Html.PartialAsync`. There is no workaround.

Include in a master layout before `@await RenderSectionAsync("Scripts", false)`:
```cshtml
@await Html.PartialAsync("../Widgets/AIChatWidget.cshtml")
@await RenderSectionAsync("Scripts", false)
</body>
</html>
```

---

## Verify (run after every deploy)

After deploying the widget template and the page that includes it, verify with Playwright before reporting done. A passing typecheck or build is not evidence the hub wired up.

> **Verify against the live MCP-server origin, not `localhost`.** The MCP tools mutate the deployment behind the configured Mixcore server, so that is the only place your change is live. Derive the base URL from the `mixcore` entry in `.mcp.json` (e.g. `https://mixcore.cloud/mcp` → origin `https://mixcore.cloud`), then `browser_navigate` to `{origin}/{page}`. `http://localhost:5000` may be a different instance with none of your edits — a green screenshot there proves nothing about the live site.

### Minimum verification procedure

```
1. Navigate to the page URL with browser_navigate
2. Screenshot — confirm widget renders (trigger button visible, no broken layout)
3. Open the widget and send a test message (e.g. "hello")
4. Screenshot — confirm a streaming reply appears in the bubble
5. Check console_messages — must be zero SignalR errors
```

### Observable checks

| Check | Pass | Fail |
|---|---|---|
| Trigger button visible | button rendered in corner | page blank or button missing |
| Hub connects | no `negotiate` 401 / parse error in console | red error, login form shown unexpectedly |
| Streaming reply | bubble fills with text as chunks arrive | spinner hangs, bubble stays empty |
| `onComplete` fires | busy flag clears (via `endTurn()`), input re-enables | input stays disabled after response |
| localStorage written | `mix_chat_history` key exists after send | key absent |
| `marked.js` renders | reply is formatted HTML (bold, code) | raw `**` markdown text |
| New chat button | clears bubbles AND `mix_chat_history` / `mix_chat_session_id` | old messages persist on reload |

### Playwright snippet (adapt as needed)

```js
// After navigate:
// 1. Open the widget
await page.click('.ai-trigger-btn');  // adjust selector to actual trigger

// 2. Send a message
await page.fill('.ai-input', 'hello');
await page.press('.ai-input', 'Enter');

// 3. Wait for response and screenshot
await page.waitForFunction(() =>
  document.querySelector('.mix-b.assistant') !== null
);
await page.screenshot({ path: '.playwright-mcp/ai-chat-verify.png' });

// 4. Check localStorage
const history = await page.evaluate(() => localStorage.getItem('mix_chat_history'));
console.assert(history !== null, 'mix_chat_history should be set after a message');
```

### Common failures and fixes

| Symptom | Cause | Fix |
|---|---|---|
| Login form shown on widget open | Token missing or expired in `localStorage` | Set `mix_access_token` before navigating, or log in first |
| Spinner hangs, no reply | Hub URL wrong (`/hubs/llm` vs `/hubs/site-knowledge`) | Check hub URL constant in JS |
| `@@microsoft` visible in page source | `@` not escaped in template | Double every `@` in CDN URLs in the content field |
| Reply renders as raw markdown | `marked.js` not loaded or loaded after the script that calls `fmt()` | Move marked CDN `<script>` before the widget `<script>` |
| "New chat" leaves history on reload | `clearHistory()` not calling server | Ensure `clearHistory()` calls `hub.invoke('ClearHistory', oldSid)` AND wipes localStorage |
| Send stays disabled after a reply/error | Busy reset after render calls, or a terminal path that never resets | Route every terminal path through `endTurn()` (try/catch/finally), plus `hub.onclose` and the idle watchdog |
| Widget dead from page load (no listeners) | Unguarded `renderHistory()`/`initHub()` threw before `wireUI()` | Wrap both in `try/catch` — `wireUI()` + `setSend()` must always run |
| `marked(): input parameter is undefined or null` | `fmt()` got `null` (missing content or a poisoned stored row) | Coerce in `fmt()` + `try/catch`; shape-validate history after `JSON.parse` so old storage self-heals |
| Every page logs `Script error.` | Unpinned/404 CDN script served cross-origin | Pin CDN versions; add `crossorigin="anonymous"` |

---

## New session reset

A "New chat" button must clear both UI state AND persisted storage — otherwise the next reload re-renders the abandoned conversation.

```js
function onNewChat() {
    endTurn();                      // the single busy/watchdog reset
    clearHistory();                 // wipes localStorage + in-memory history + sid + server-side conversation
    msgs.innerHTML = '';            // clear rendered bubbles
}
```

Also call `clearHistory()` from your sign-out / token-rotation flow.

---

## Quick start checklist

- [ ] All CSS and JS are inside the `content` field — nothing in `styles`/`scripts`
- [ ] `@@microsoft` in the SignalR CDN URL (Razor escaping)
- [ ] Hub URL is `/hubs/site-knowledge`
- [ ] Token read from `localStorage['mix_access_token']`
- [ ] `hub.invoke('AskAI', message, sessionId, null, null, null)` — **5 args** (provider/model/thinking passed as `null`). SignalR ignores C# default values, so a short arg list (e.g. just `message`) fails binding → "cannot invoke AskAI"
- [ ] `marked.js` CDN added for markdown rendering — version pinned + `crossorigin="anonymous"`; `rawText` accumulator used (not `bubble.textContent`)
- [ ] `fmt()` coerces its argument to a string first and wraps `marked.parse` in `try/catch` (plain-text fallback)
- [ ] One `endTurn()` is the only busy reset — `onComplete`/`onError` (`finally`), invoke rejection, `hub.onclose`, idle watchdog (re-armed per chunk), New chat
- [ ] `renderHistory()` and `initHub()` are `try/catch`-guarded so `wireUI()`/`setSend()` always run; persisted history is shape-validated after `JSON.parse`
- [ ] `connect()` always attempts `hub.start()` — **no gate-first / no token pre-check**; the login gate is shown by `handleConnectError`, only when the connection fails
- [ ] Auth-failure detection gates on a real auth signal — `statusCode === 401` (primary) **or** an HTML-login redirect (`DOCTYPE` / parse error); network / 500 / proxy errors show a generic error, not the login gate
- [ ] Sign-in renders as a full-cover gate overlaying the whole drawer (covers messages + input), hidden on successful connect/login — not an inline bubble
- [ ] Suggestion button click handlers call `setSend()` explicitly after setting `input.value`
- [ ] `window.beforeunload` → `hub.stop()` to clean up the connection
- [ ] `onComplete` checks `vm.success !== false` before rendering — errors shown as text, not HTML
- [ ] `loadHistory()` runs **before** `initHub()` on `DOMContentLoaded` so the persisted `sid` is reused
- [ ] `persistHistory()` is called **only** after user `send` and after `onComplete` success — never inside `onChunk`
- [ ] Persisted assistant entries store the **final** text (`rawText || fallback`), not partial streaming chunks
- [ ] History is capped at 50 messages with FIFO trim before each persist; quota-exceeded path drops oldest half
- [ ] "New chat" and sign-out flows both call `clearHistory()` — wipes localStorage AND invokes `hub.invoke('ClearHistory', oldSid)` to delete server-side conversation
- [ ] UI structure (drawer HTML, overlay, trigger button) implemented via the mixcore:mix-mcp-cms skill

---

## Critical don'ts

- Never put CSS or JS in the `styles` or `scripts` parameters of `CreateTemplate` for widget templates
- Never use `bubble.textContent` to recover streamed text — use a separate `rawText` accumulator
- Never force login before connecting (no gate-first / token pre-check) — always attempt `hub.start()` and let `handleConnectError` reveal the gate only when the connection fails
- Never treat a network error or server 500 as auth — only a `statusCode === 401` or an HTML-login redirect (`DOCTYPE` / JSON parse error from a redirected `negotiate`) means sign-in is required; everything else shows a generic error, not the login gate
- Never look for `res.data.accessToken` in the login response — the field is `res.result.AccessToken`
- Never render the sign-in form as an inline chat bubble in the message list — use a full-cover gate (`position:absolute; inset:0`) that overlays the whole drawer, so the input row is blocked while logged out
- Never set `input.value` programmatically without calling `setSend()` — the `input` event does not fire
- Never hardcode `provider` or `model` unless the user requests a specific provider — pass `null`
- Never read the token from a cookie — always from `localStorage['mix_access_token']`
- Never connect to `/hubs/llm` for site-knowledge chat — that hub uses a different agent pipeline
- Never skip `window.beforeunload → hub.stop()` — dangling WebSocket connections accumulate
- Never render `ReceiveComplete` content when `vm.success === false` — always check first and show the error field instead
- Never reset the busy flag anywhere but `endTurn()`, and never put the reset after render calls without a `finally`
- Never pass a possibly-`null` value straight to `marked.parse` — `fmt()` coerces first
- Never trust `JSON.parse(localStorage…)` output's shape — filter to `{role: 'user'|'assistant', text: string}`
- Never persist inside `onChunk` — you'll write to localStorage on every token and may save half-streamed text if the user reloads mid-stream
- Never persist the streaming bubble's `innerHTML` — store the raw markdown source (`rawText || fallback`), and re-render with `fmt()` on load
- Never call `initHub()` before `loadHistory()` — the persisted `sid` must be in place so the server treats the connection as a continuation
- Never persist auth tokens, plan IDs, or PII alongside chat text in `mix_chat_history` — keep the schema to `{role, text, ts}` only
- Never leave the persisted history in place after sign-out — `localStorage` is per-origin and survives the session
- Never implement drawer CSS, overlay HTML, or trigger button HTML in this skill — delegate to mixcore:mix-mcp-cms

---

## MCP Tools

<!-- mcp-tools:auto (generated by docs-sync; canonical names from live tools/list) -->
This skill wires the browser chat widget to the **SiteKnowledge SignalR hub** (`AskAI` invocation + streaming events) — it does **not** call `/mcp` tools directly. The server-side agent that `AskAI` dispatches has the full tool catalog; see `mix-mcp-reference` for the complete list. No MCP tool belongs to this skill.
<!-- /mcp-tools:auto -->
