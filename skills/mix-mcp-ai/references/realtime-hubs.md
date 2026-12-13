---
title: "Realtime Hubs — LLM-Driven Game Engine with SignalR + MixDB"
category: "instructions"
sub_category: "overview"
tags: [realtime, signalr, hub, client-lobby, llm, ai-agent, ai-opponent, auto-start, hub-arguments, server-authoritative, client-owns-rules, mixdb, groups, action, state-machine, disconnect, javascript]
last_modified: 2026-06-27
summary: "Canonical reference for building realtime multi-user features with SignalR hubs and MixDB persistence. ClientLobbyHub is the reference implementation: a genre-agnostic group→action game engine where LLM agents join rooms as first-class participants alongside human players. The engine hardcodes NO game rules — all game-specific knowledge comes from the client (AddAiOpponent instructions + per-turn payload values + ignoreActions). Includes a one-call generic AI opponent (AddAiOpponent → per-room GameAiOpponent, any gameType), generic auto-start when all players are ready, host reassignment on disconnect, a generic state machine, roles (human/ai/spectator), in-room chat, and lobby browsing."
---

# Realtime Hubs — LLM-Driven Game Engine with SignalR + MixDB

> **Context:** Mixcore CMS > Overview > Realtime Hubs

Reference for realtime, multi-user features on Mixcore: SignalR hubs backed by MixDB for durable
state. **`ClientLobbyHub`** (`/hubs/client-lobby`, in `mix.ai`) is the canonical implementation —
a multiplayer game engine where **LLM agents connect as first-class participants** in the same
rooms as human players, built on a reusable **group → action** pattern that works for any
realtime game genre.

---

## 1. The Group → Action Pattern

```
Game = Set<Group> + Set<Action> + StateMachine
```

- **Group** — every room is a SignalR group (`game:{roomCode}`). Sub-groups scope coordination
  (`game:{roomCode}:ai` for LLM-only coordination, `lobby:browser` for the public room list).
- **Action** — every game event is a string-keyed action (`play_card`, `move_piece`,
  `submit_bid`, …) carried in a uniform envelope and broadcast to the room group.
- **State machine** — a generic gate decides which actions are valid in which state and what
  transitions they trigger.

Human players (browser SignalR clients) and LLM agents (via `GameLobbyHubClientService`) send and
receive the **same action shape** — there is no AI-specific code path.

```
Browser (JS)  ─┐
                ├─→  /hubs/client-lobby  ←→  in-memory room state (+ MixDB log)  ──→  group broadcast
LLM agent (.NET)┘
```

### Action envelope (`ActionReceived`)

```json
{
  "type": "game:action",
  "roomCode": "ABC123",
  "playerId": "Alice or llm-agent-001",
  "action": "play_card",
  "payload": "{\"cardId\":42,\"target\":\"player-2\"}",
  "timestamp": "2026-06-27T10:00:00.000Z"
}
```

> **`payload` is a JSON string**, not a nested object. SignalR uses the System.Text.Json hub
> protocol while the server pipeline is Newtonsoft — passing the payload as a string keeps it
> serializer-agnostic. JS does `JSON.parse(a.payload)`; the .NET client calls
> `action.PayloadAsJObject()`.

---

## 2. Hub API — `ClientLobbyHub : Hub`

Registered in `mix.ai/Startup.cs` (public, like a game lobby):

```csharp
endpoints.MapHub<ClientLobbyHub>("/hubs/client-lobby");
```

| Method (Client→Server) | Description |
|---|---|
| `CreateRoom(playerName, gameType?, maxPlayers=8, role="human")` | Create a room, join as host |
| `JoinRoom(roomCode, playerName, role="human")` | Join as `human` / `ai` / `spectator` |
| `JoinOrCreateRoom(roomCode, playerName, gameType?, role="human")` | Join a **named** room with a code YOU choose (3–32 letters/digits/`-`/`_`, case-insensitive), creating it on first use. Use this for a shared space every visitor enters, e.g. a site-wide hall `"PAGODA"`: `CreateRoom` only mints random codes and `JoinRoom` fails with "Room not found" for a code nobody created. Closes when the last human leaves; the next join recreates it. Refused if the code belongs to a `CreateRoom` game room. A shared space, not a game: capacity is fixed at 64, game-lifecycle actions (`start_game`, `end_round`, …) and `AddAiOpponent` are refused — use `Broadcast` for live state and `SendChat` for chat |
| `AddAiOpponent(roomCode, aiName?, difficulty?, instructions?, ignoreActions?, thinking?)` | Add a generic LLM-driven AI opponent (caller must be a member). The CLIENT supplies all game-specific knowledge: `instructions` (free-text guidance injected into the AI's system prompt), `ignoreActions` (control verbs the AI must not answer with a move), and `thinking` (`"off"`/`"on"`/`"auto"` per-call reasoning toggle — `"off"` disables a reasoning model's chain-of-thought so it can't burn its budget thinking and skip its move) |
| `LeaveRoom(roomCode)` | Leave; reassigns host if needed, closes the room only when no human remains |
| `SendAction(roomCode, action, payloadJson?)` | Validate + broadcast a game action |
| `SendChat(roomCode, message)` | In-room chat (persisted) |
| `Broadcast(roomCode, channel, json)` | **Transient** high-frequency state (movement/aim/projectiles) — NOT persisted, excludes sender |
| `WatchLobby()` / `UnwatchLobby()` | Subscribe to the public room list |
| `GetRoomState(roomCode)` | Full room snapshot (players + state) to the caller |

> 🚨 **Pass EVERY hub-method parameter from JS.** SignalR binds arguments positionally and does NOT
> honor C# default values. Calling `SendAction(roomCode, "ready_toggle")` (2 args) against
> `SendAction(roomCode, action, payloadJson?)` (3 params) fails with *"Failed to invoke 'SendAction'
> due to an error on the server."* — the method body never runs (so you get no `Error`/CallerError,
> just the generic invoke failure). Always supply the optional argument as `null`:
> `hub.invoke("SendAction", roomCode, "ready_toggle", null)`. Same for `start_game`, `resign`,
> `offer_draw`, etc. (`SendChat`, `JoinRoom`, `CreateRoom`, `LeaveRoom`, `WatchLobby` already take a
> fixed arg count.) The in-process .NET client passes the optional arg explicitly too.

> **Ready toggle** is a control action: `SendAction(roomCode, "ready_toggle", null)` flips the
> caller's server-tracked ready flag and re-broadcasts the player list.

> **Generic auto-start.** A `Waiting` room transitions to `Playing` automatically once **every
> active (non-spectator) player is ready and there are at least 2 of them** — no one needs to send
> an explicit `start_game`. A human + an AI opponent both readying starts the game just like two
> humans. (`GameStateMachine.ShouldAutoStart`.)

> **One-call AI opponent.** `AddAiOpponent` is the canonical way to add an AI: it spawns a
> per-room, LLM-driven opponent (see §3) that joins as role `ai`, readies itself, and plays the
> room's `gameType`. It is genre-agnostic and supports concurrent rooms — prefer it over wiring
> `GameLobbyHubClientService` by hand.

> 🚨 **The engine hardcodes NO game rules — all game-specific knowledge comes from the CLIENT.**
> `mix.ai` provides a generic group→action engine and a generic AI system prompt. The game client
> supplies the specifics through three channels: **instructions** (the `AddAiOpponent` arg → injected
> as a labelled guidance block in the AI prompt: rules, coordinate format, "pick one entry from the
> payload's `legalMoves`"), **per-turn values** (the move payload carries whatever state the AI needs
> — e.g. a `board` snapshot + a `legalMoves` list the client computes), and **`ignoreActions`**
> (app control verbs like `offer_draw`/`resign` the AI must ignore). Keep new game logic in the
> client templates, never in `GameAiOpponent`/`BuildSystemPrompt`.

> **Host resilience.** A host disconnect (e.g. navigating from a lobby page to the game page, or a
> refresh) no longer tears down the room: the host is reassigned to a remaining human and the room
> closes only when **no human remains** (an AI-only room is pointless; the AI self-disposes on
> `RoomClosed`).

| Event (Server→Client) | Description |
|---|---|
| `RoomJoined(info)` | Entered a room (`{ roomCode, gameType, isHost, state, playerName }`) — `playerName` is the server-assigned, de-duplicated name (a colliding name gets a " 2"/" 3" suffix; clients should use this value, not the one they requested) |
| `PlayerListUpdated({ roomCode, players })` | Player join/leave/ready change |
| `ActionReceived(GameAction)` | Any game action broadcast to the room |
| `ChatReceived(msg)` | Chat message |
| `RoomStateChanged({ roomCode, state })` | State machine transition |
| `RoomClosed({ roomCode, reason })` | Room terminated |
| `RoomListUpdated(rooms)` | Public room list changed (lobby watchers) |
| `RoomState(snapshot)` | Response to `GetRoomState` |
| `Live({ roomCode, channel, playerId, json })` | Transient high-frequency state from `Broadcast` |
| `Error({ detail })` | Validation/authorization error to the caller |

> **Realtime movement layer (shooters).** `SendAction` validates against the state machine and
> **persists every call** — perfect for discrete, loggable events (shot fired, hit, death, pickup,
> score) but wrong for ~60 Hz position/aim streams. For those use **`Broadcast(roomCode, channel,
> json)`**: it is fire-and-forget (no DB write, no state-machine gate) and fans out to
> `OthersInGroup` via the `Live` event. The `GameLobbyHubClientService` mirror is
> `Broadcast(...)` / `OnLive(...)`. Rule of thumb: **events that belong in the kill-feed/replay →
> `SendAction`; per-frame interpolation state → `Broadcast`.**

### Roles

| Role | Who | Can act? |
|---|---|---|
| `human` | Browser SignalR client | ✅ |
| `ai` | LLM agent via `GameLobbyHubClientService` (also joins `game:{code}:ai`) | ✅ |
| `spectator` | Read-only observer | ❌ (chat only) |

### Generic state machine (`GameStateMachine`)

| State | Allowed actions | Transitions |
|---|---|---|
| `Waiting` | `chat`, `ready_toggle`, `select_role`, `start_game` | `start_game` → `Playing`; **also auto-starts → `Playing` when all active players are ready (≥2)** |
| `Playing` | **any** gameplay verb + `chat`, `pass_turn`, `end_round` | `end_round` → `RoundEnd` |
| `RoundEnd` | `chat`, `next_round`, `end_game` | `next_round` → `Playing`, `end_game` → `Closed` |
| `Closed` | none | — |

`Playing` allows **any** action string so the hub stays genre-agnostic — the concrete game
defines its own verbs. `SendAction` validates: caller is in the room, role can act, and the
action is allowed in the current state, before persisting + broadcasting.

> **Authoritative state is in-process** (single-instance, like the AI hubs' rate limiter). MixDB
> is a **best-effort** durable log — when the `client_game_*` tables are absent the hub still
> works, it just skips persistence.

---

## 3. LLM Agent Integration

### 3a. Canonical path — `AddAiOpponent` + `GameAiOpponentService` (generic, multi-room)

The one-call way to put an AI in a room: a member invokes the hub method `AddAiOpponent(roomCode,
aiName?, difficulty?, instructions?, ignoreActions?)`. The hub asks the singleton
**`GameAiOpponentService`** to spawn a per-room **`GameAiOpponent`** — its own SignalR connection
that joins as role `ai`, marks itself ready (so the generic auto-start can begin the game), and
then plays:

- It observes the room's action stream and, on an **opponent's** gameplay verb
  (`GameStateMachine.ShouldAiRespond` — a non-control action from a different participant), it asks
  the configured LLM (`GenerationService.GenerateTextAsync`) for the next action given the generic
  system prompt + the client-supplied `instructions` + the action history (whose payloads carry any
  per-turn state the client included), then emits the returned `{ action, payload }`.
- It is **genre-agnostic** (no game-specific code or prompt text in `mix.ai` — see the client-owns-
  game-knowledge rule in §2) and supports **concurrent rooms** (one connection per opponent, tracked
  by room code; self-disposes on `RoomClosed`).

```
Browser: CreateRoom → (RoomJoined) → AddAiOpponent(code)
   → AI joins as `ai` + readies → human clicks Ready → auto-start → Playing
   → human moves (SendAction) → AI observes → LLM picks move → AI SendAction → …
```

> **Move legality / reliability are the client's job, kept generic in the engine.** The engine does
> not know any game's rules, so it can't validate moves server-side. Instead the client sends a
> `legalMoves` list (and a `board`) in the move payload for the AI to choose from, and validates
> applied moves itself. The AI's "no usable action" runaway (a reasoning model spending all output on
> chain-of-thought) is handled GENERICALLY: the system prompt requires "output the JSON action ONLY,
> no reasoning" — there is **no MaxTokens cap** (other games may need larger action payloads). Prefer
> `AddAiOpponent` over hand-wiring `GameLobbyHubClientService` unless you need full manual control.

### 3b. Low-level client — `GameLobbyHubClientService`

For full manual control (e.g. multi-LLM coordination, custom turn logic), an LLM agent can join a
room and play using the same hub methods as a human. Resolve the singleton from DI:

```csharp
public class MyGameAgent(GameLobbyHubClientService lobby, /* IChatClient … */)
{
    public async Task PlayAsync(string roomCode)
    {
        // 1. Observe — feed every broadcast action to the model as context
        lobby.OnAction(async action =>
        {
            if (action.PlayerId == "llm-agent-001") return;          // ignore our own echoes
            var move = await DecideNextMoveAsync(action);            // call the LLM
            if (move is not null)
                await lobby.SendAction(roomCode, move.Action, move.Payload);
        });

        // 2. Join as an AI player (also subscribes to game:{roomCode}:ai)
        await lobby.JoinAsAi(roomCode, aiName: "llm-agent-001");
    }
}
```

| Member | Purpose |
|---|---|
| `JoinAsAi(roomCode, aiName, role="ai")` | Connect + wire handlers + join as AI |
| `OnAction(Func<GameAction,Task>)` | Handler for every action in the room |
| `OnChat(Func<GameChatMessage,Task>)` | Handler for every chat message |
| `OnLive(Func<LiveState,Task>)` | Handler for transient high-frequency state (movement/aim/projectiles) |
| `SendAction(roomCode, action, payload?)` | Broadcast a move (`payload` is JSON-serialized) |
| `Broadcast(roomCode, channel, payload)` | **Transient** fire-and-forget state — NOT persisted, excludes sender (mirror of the hub's `Broadcast`) |
| `SendChat(roomCode, message)` | Speak in the room |
| `LeaveRoom(roomCode)` | Leave on game end |

**Agent loop:** `JoinAsAi` → `OnAction` (action → LLM context) → model decides → `SendAction` →
hub validates + broadcasts to everyone (humans + other LLMs) → repeat → `LeaveRoom` on game end.
Multiple AI agents can share one room and coordinate over `game:{roomCode}:ai`.

---

## 4. MixDB Tables (durable log — best-effort)

Create these per-tenant via MCP (`create_mix_db_table` / `create_column` + `migrate`) to enable
persistence. The hub functions without them; they add replay, analytics, and LLM-training data.

| Table | Columns | Purpose |
|---|---|---|
| `client_game_rooms` | `room_code`, `host_connection_id`, `status`, `game_type`, `max_players` | Room registry |
| `client_game_players` | `room_id`, `connection_id`, `player_name`, `role`, `is_ready` | Player slots |
| `client_game_actions` | `room_id`, `player_name`, `action`, `payload`, `created_date` | Action log |
| `client_game_chat` | `room_id`, `player_name`, `message`, `sent_at` | Chat history |

**MixDB API notes for hub authors** (`IMixDbDataService`):
- `CreateRowAsync(null, table, jsonString, createdBy)` — `null` dataSourceName for internal tables
- `UpdateRowAsync(null, table, id, jsonString, modifiedBy)` — always 5 args
- `DeleteRowAsync(null, table, id)` — always 3 args
- Build the row with a Newtonsoft `JObject` → `.ToString(Formatting.None)`
- Wrap every call in try/catch — persistence must never break the realtime flow

---

## 5. JS Client Quickstart

```html
<script src="https://unpkg.com/@@microsoft/signalr@@8.0.7/dist/browser/signalr.min.js"></script>
<script>
var hub = new signalR.HubConnectionBuilder()
    .withUrl('/hubs/client-lobby')
    .withAutomaticReconnect()
    .build();

hub.on('RoomListUpdated',   function (rooms)   { /* render lobby cards */ });
hub.on('RoomJoined',        function (info)    { /* show game UI */ });
hub.on('PlayerListUpdated', function (p)       { /* re-render player slots */ });
hub.on('ActionReceived',    function (a)       { var payload = a.payload ? JSON.parse(a.payload) : null; /* apply move */ });
hub.on('RoomStateChanged',  function (s)       { /* Waiting → Playing → … */ });
hub.on('ChatReceived',      function (m)       { /* append chat bubble */ });
hub.on('RoomClosed',        function (r)       { /* back to lobby */ });
hub.on('Error',             function (e)       { /* show e.detail */ });

hub.start().then(function () {
    hub.invoke('WatchLobby');
    hub.invoke('CreateRoom', 'Alice', 'card-game', 4, 'human');
    // hub.invoke('JoinRoom', 'ABC123', 'Alice', 'human');
    // Shared space every visitor enters (a site-wide hall, a live map): pick the code yourself.
    // Created on first join; JoinRoom('HALL', …) would fail with "Room not found".
    // hub.invoke('JoinOrCreateRoom', 'HALL', 'Alice', 'hall', 'human');
    // hub.onreconnected(function () { hub.invoke('JoinOrCreateRoom', 'HALL', 'Alice', 'hall', 'human'); }); // new connection → join again
    // hub.invoke('Broadcast', 'HALL', 'pose', JSON.stringify({ x: 1.2, z: 3.4 }));   // live state to everyone else
    // hub.invoke('SendAction', 'ABC123', 'play_card', JSON.stringify({ cardId: 42 }));
    // Control actions take the SAME 3 args — pass null when there is no payload:
    // hub.invoke('SendAction', 'ABC123', 'ready_toggle', null);
});
</script>
```

**Razor escaping:** `@@microsoft/signalr@@8.0.7` in `.cshtml` files.

**Hub-arg rule:** pass every parameter (see §2) — `hub.invoke('SendAction', code, 'ready_toggle', null)`, never a 2-arg call; SignalR ignores C# defaults and the invoke fails server-side.

**Apply moves authoritatively:** mutate the board only inside the `ActionReceived` handler, never optimistically on click. The server echoes every action to the whole group **including the sender**, so a client that also moves locally double-applies its own move (and a server-rejected move never half-updates the board).

---

## 6. When to Use This Pattern

| Scenario | ClientLobbyHub pattern |
|---|---|
| Multiplayer rooms with humans **and** LLM agents | ✅ Role `ai` joins like any player |
| Genre-agnostic game state (cards, board, trivia, RPG) | ✅ Action strings + generic state machine |
| Multi-LLM coordination in one room | ✅ `game:{roomCode}:ai` sub-group |
| Realtime chat with history | ✅ Persist + group broadcast |
| Public room browser / lobby | ✅ `lobby:browser` group + broadcast |
| Connection lifecycle cleanup | ✅ `OnDisconnectedAsync` removes the player, reassigns host, closes the room only when no human remains |
| Add an AI opponent in one call | ✅ `AddAiOpponent` → per-room LLM-driven `GameAiOpponent` (any `gameType`) |
| Replay / analytics / training data | ✅ Every action persisted to `client_game_actions` |

For **AI chat specifically** (streaming assistant, not a game), use the `SiteWikiHub`
pattern — it has token streaming, session management, and JWT auth.

---

## 7. Source

- Hub: `src/modules/ai/mix.ai/Application/Hubs/ClientLobbyHub.cs`
- Contracts (events, roles, state machine, `GameAction`): `…/Application/Hubs/ClientLobbyContracts.cs`
- AI opponent (canonical): `src/modules/ai/mix.ai/Application/HubClients/GameAiOpponentService.cs` (`GameAiOpponentService` + per-room `GameAiOpponent`)
- LLM client (low-level): `src/modules/ai/mix.ai/Application/HubClients/GameLobbyHubClientService.cs`
- Route: `/hubs/client-lobby` (`endpoints.MapHub<ClientLobbyHub>("/hubs/client-lobby")` in `mix.ai/Startup.cs`)
- Tests: `src/tests/mix.ai.tests/Hubs/ClientLobbyContractsTests.cs`
