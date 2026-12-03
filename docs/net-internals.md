# net — internals

Maintainer reference for the `net` task. The [operator guide](net.md) covers the
config surface and the integration points; this document is for changing the
code without breaking it. Source: [src/net.cpp](../esp-idf/src/net.cpp),
[include/net.h](../esp-idf/include/net.h), [src/wget.cpp](../esp-idf/src/wget.cpp),
and the settings block in [straddle.yaml](../straddle.yaml), which the build lowers to both UI surfaces.

## 1. What this function provides

All of `net` is new platform code (no upstream baseline to diff against). It
adds:

- **A single WiFi task** owning the STA/AP state machine, the TCP socket relay,
  and the event bus — a 4-state machine (`ST_OFF` / `ST_SCANNING` /
  `ST_STA_CONNECTED` / `ST_AP`) driven from one loop.
- **The `NET_EV_*` event bus** with level-replay for the two UP edges, so
  registration order versus bring-up never matters.
- **An inbound TCP endpoint registry** (`NET_PORT_REG_PORT`): tasks register a
  port by `net_port_msg_t`; net binds, listens, accepts, and bridges each
  connection to the owner over ITS, optionally terminating TLS first.
- **Outbound dial-on-behalf-of** (`NET_PORT_TCP_DIAL`): DNS + non-blocking
  connect (AF_UNSPEC, so v6-only hosts are reachable), the accepted ITS handle
  becomes the byte stream.
- **Core-service exposure** — net registers the `cli` and `log` tasks' TCP
  endpoints on their behalf (they know nothing about TCP), both off by default.
- **The `/state/net_up` boot hook** on every upstream-up.
- **Per-device AP SSID** seeding and the WiFi-enable master switch.
- **The `net` / `ping` CLI**, raw-socket ICMP echo, and the `wget` download
  command.
- **Two front ends:** the browser WiFi panel (`browser/`) and the LVGL WiFi pane
  (`conditional/spangap-lcd/`).

## 2. The net task

One task, **`"net"`, core 0, prio 2, 8 KB stack**, spawned by `netInit()`, which
blocks on a ready semaphore until the task is running (not until WiFi connects).
The task owns:

- **WiFi state** — `wifiState` (`volatile`, also read by the CLI and ping). The
  loop's local `state` is the authority; `wifiState` is synced after each
  transition so observers and `publishWifiStatus()` see the new value.
- **The endpoint table** (`netEps`, ≤8) and the **client table** (`netClients`,
  ≤16) — every active relayed connection, inbound or dialed. Sixteen because a
  node serving one of its ports to a handful of peers holds that many sockets on
  its own, beside the web UI's and the CLI's.
- **The proxy buffer** (`netProxyBuf`, `SPANGAP_NET_RELAY_TXBUF` bytes),
  allocated in task context so heap accounting attributes it to net, plus a
  **per-client staging buffer** of the same size (`net_client_t::txBuf`)
  holding an ITS→socket remainder the kernel wouldn't accept. A slot holds its
  staging buffer only while it holds a connection: `netAcceptOne` and
  `netOnDialConnect` allocate it (refusing the connection when they cannot),
  and every close path frees it, so idle slots cost no heap.

`netInit()` runs on the auto-init dispatcher (main_task). Anything that must
outlive `app_main` — the storage subscriptions, the core-port registration — is
set up inside the task, not in `netInit()`. (The same self-deletion trap bites
ntp; see [ntp-internals.md](ntp-internals.md).)

### The single loop

`netTaskFn` blocks in exactly one place per state: `portMAX_DELAY` ITS poll when
`ST_OFF`, otherwise `netRelayWait()` inside `netPollOnce()`. Each link backend
defines that wait:

- **On a chip** it is lwIP's `select()` with a 10 ms timeout, or
  `vTaskDelay(10ms)` with no socket open. It is **timeout-driven, not
  notify-driven** — it wakes on socket activity or the 10 ms tick, never on a
  task notify, so `itsPoll`'s auto-boost count is never silently dropped, and
  ITS traffic toward a socket waits at most one period.
- **On the Linux host target** it is the board's `hwLinuxWait()` (a `select()`
  that also returns when the task is notified), so the task sleeps until a
  socket is ready or another task hands it ITS traffic, with no bound. A
  change under `s.net.` is ITS traffic too: the host backend's task
  subscribes to it, so the pass it wakes opens or closes the endpoint the
  change names. The one bound is a second while a client is held back for
  its owner (`held`, below): the owner makes room without telling the relay,
  and the probe of a held socket runs on that beat. A build without that
  board falls back to the chip's wait.

`pmBoostAuto(false)` is released right before the block so steady relaying
rides the DFS floor instead of pinning 240 MHz.

Command flags (`cmdUp` / `cmdDown` / `cmdConnect…`) are set by the aux handler
`netCmdHandler` on `NET_CMD_PORT` and consumed at the top of the loop; the public
`netUp()` / `netDown()` post those commands to net's own inbox rather than
touching state directly.

## 3. The TCP socket relay

Server fds join the read set only while a client slot
(`SPANGAP_NET_MAX_CLIENTS`) is free, and a TLS server fd only while the TLS
record-buffer pool (`SPANGAP_TLS_BUF_POOL`, spangap-core's `tlsBufPoolFree()`)
has a buffer free. Otherwise new connections wait in the kernel's listen
backlog and the next pass (the select timeout's beat) looks again, so no
handshake is paid for a session that could not be set up.

`netPollOnce()` does one unified `select()` over all server fds and all client
fds, then:

1. **Accept** on any readable server fd. For a TLS endpoint, if `tlsReady()` is
   false the connection is refused with a zero-linger RST so the browser backs
   off fast; otherwise `tlsAccept()` runs the handshake. `TCP_NODELAY` is set by
   default; `SO_KEEPALIVE` (10 s idle / 5 s × 3 probes) when the endpoint asked
   for it. A `net_connect_t` carries `ws=0, tls, clientAddr` to the owner.
2. **Relay** each client both ways, with backpressure in both directions.
   *socket→ITS* (through `netProxyBuf`): a client fd joins the read set only
   while the ITS stream toward the owner has space — a full stream leaves the
   socket unread so the kernel buffer fills and TCP flow control throttles the
   remote sender (skipping the `FD_SET`, not just the `recv`, keeps `select()`
   from returning instantly on the unread fd and spinning); the read is
   additionally clamped to the space left, so `itsSend` can never
   overflow-drop mid-stream and corrupt the owner's framing. *ITS→socket*
   (through the client's own `txBuf`, up to 4 rounds per poll): gated on
   `select()` write-readiness — the fd joins the write set only while data is
   pending, since a bare TCP socket is almost always writable — and a
   would-block mid-chunk parks the remainder in `[txOff, txLen)` to resume
   when the kernel drains, so one peer's full send buffer never stalls the
   whole net task. Dead-peer detection is asymmetric and load-bearing — see
   pitfalls.

   **A hangup is discovered even while the socket is out of the read set.** A
   peer that has closed is gone whether or not there is anywhere to put its
   bytes, and backpressure is exactly the case where nothing would ever read it
   again: the socket sits in `CLOSE-WAIT` holding a client slot for as long as
   the owning task stays backed up, and enough of them stop the endpoint
   accepting anyone at all. So a backpressured raw socket gets a probe of its
   own, on the `select()` timeout's beat — `recv(…, MSG_PEEK)`, which consumes
   nothing, so the data still arrives in order once there is room for it. The
   pass tells the backend's wait that it holds such a socket (`held`), so a
   wait that otherwise lasts for as long as nothing happens has a beat then.

`netRegisterCorePorts()` registers `cli`/`log` by resolving their tasks with
`xTaskGetHandle` (ITS names them `"cli"` / `"log"`); the dependency runs
net → core, never the reverse. Their port keys (`s.net.cli_port` /
`s.net.log_port`) default to 0.

An endpoint resolves its listen port one of two ways, chosen by `ownPort` in
its `net_port_msg_t`:

- **Config-driven** (`ownPort=0`, the default): `epOpenPort()` reads
  `s.net.<nvsKey>` live, falling back to `defaultPort`. The `s.net.` change
  subscription calls `epOpenAll()`, so editing a port key re-binds without a
  reboot. Net owns the `s.net.*` key; the service owns the listener. `cli`,
  `log`, `http`, `https`, `rtsp` all work this way.
- **Registrant-owned** (`ownPort=1`): net binds `tcpPort` directly and never
  touches `s.net.*` — for a service whose port lives in its own config tree
  (a TCP incoming port's number lives in its `s.tcp.servers` entry, not `s.net.*`).
  `tcpPort=0` means **close the socket**, so the registrant opens and closes its
  listener by re-registering as the service is enabled/disabled. `epOpenAll()`
  runs every poll, so a re-registration with a changed (or zeroed) `tcpPort`
  rebinds or closes on the next pass — no reboot, no config key.

Either kind may carry `publicFacing`, the registrant's statement that this
listener belongs on the internet. Net stores it on the endpoint and does nothing
else with it: `netPublicPorts()` reports the flagged endpoints that currently
have a socket open, and that is the whole surface a port mapper reads. The set
moves in three places — a socket opening, a socket closing, and a re-registration
that flips the flag — and each sets `netPortsDirty` rather than firing there and
then. `epOpenAll()` drains it into one `NET_EV_PORTS_CHANGED` **after** its walk
over `netEps`, because a handler is free to register an endpoint of its own and
that would move the table under the loop. `epCloseAll()` (link down) deliberately
does not fire: the set is unreadable and unusable while the link is gone, and
every listener is reopened — re-marking the flag — on the way back up.

**Outbound dial** (`netOnDialConnect`) runs `netDialSync` on the net task:
`getaddrinfo` with `AF_UNSPEC`, then a bounded non-blocking connect over each
candidate (8 s) — a slow DNS lookup briefly stalls the select loop, acceptable
at the RNS-reconnect cadence. The dial fd reuses a `netClients` slot with
`epIdx = -1` so the relay path treats it like any other client.

## 4. WiFi state machine

`wifiNetifInit()` opens with a `logRule("Password length matches WPA2 standards",
'I')`. `esp_wifi` emits that at `W` on every STA config write, and it is not a
warning: a WPA2-length passphrase raising the authmode threshold off OPEN is what
having a passphrase means. The line is kept, at the level it is worth.

`ST_SCANNING` calls `wifiScanRun(true)` (active scan, match against
`s.net.wifi.nets[]`); a match gets `WIFI_CONNECT_RETRIES` (3) attempts before AP
fallback, so one slow DHCP doesn't bump the user off their network. `ST_AP`
re-scans every `s.net.wifi.ap.retry` seconds via APSTA (keeping the AP up for
joined clients) and switches to STA on a hit. `doUp()` sets `s_linkUp` before
firing `NET_EV_UP` and `setUpstream()`; `doDown()` clears it before firing
`NET_EV_DOWN` — late-replay consistency depends on that ordering.

With `s.net.wifi.ap.timeout` > 0 the AP is a one-shot idle window: the
`ST_AP` loop tears the radio down (`doDown` → `ST_OFF`) once `lastActivityMs`
is that many minutes stale. `doUp()` stamps `lastActivityMs`, so an
untouched AP lives exactly the timeout, and any TCP traffic (the
relay's `netActivity()`) restarts the timer — an active browser session keeps
the AP alive for as long as it is used. The spent flag (`rtcApWindowUsed`)
lives in RTC RAM: preserved across deep sleep (cron wakes don't re-arm the
AP), reloaded to false by any real reset, and `startAP()` refuses while it is
set. `rtcWantUp` is deliberately left set, and `ST_OFF` with want-up + stored
networks runs the radio-down rescan: every `ap.retry` seconds one pass of
radio-up → `wifiScanRun(true)` → connect on a hit / `radioOff()` on a miss, so
walking back into range reconnects without a reboot — only the AP is spent.
The same rescan covers `s.net.wifi.ap.enable = 0` (AP disabled) after a fruitless
`ST_SCANNING` window. Clearing it while the AP is live (the settings toggle)
drops it on the next `ST_AP` iteration without spending the window —
`rtcApWindowUsed` stays clear, so re-enabling later can start it again. `radioOff()` (stop + deinit + PM-lock release) is also
what the `ST_SCANNING` → `ST_OFF` fallbacks use, so a radio in "OFF" is not
left initialized and drawing power.

`setUpstream(bool)` is idempotent (fires only on real transitions), writes the
ephemeral `net.up` storage key the rns boot barrier waits on, and fires
`NET_EV_UPSTREAM_{UP,DOWN}`. It's called both at each transition site and once
per loop against the resolved state, so no state-change site needs to remember to
instrument it.

**IPv6 is dual-stack on STA.** On `WIFI_EVENT_STA_CONNECTED` the task calls
`esp_netif_create_ip6_linklocal(sta_netif)`, and with SLAAC
(`CONFIG_LWIP_IPV6_AUTOCONFIG`) the station picks up a global v6 address from
router RAs; `IP_EVENT_GOT_IP6` just logs it. This is what makes the AF_UNSPEC
outbound dial (§3) able to reach v6-only hosts. No v6 address is published to the
`wifi.sta.*` telemetry — only the v4 lease is.

**The WiFi-enable master switch** (`s.net.wifi.enable`) gates *every* "should we
be up?" check. `rtcWantUp` (RTC RAM, survives deep sleep) is only a runtime
cache; `wantUp()` ANDs it with the persistent enable so a stale `rtcWantUp=1`
can't override an explicit `enable=0`. `netUp()` is a no-op while disabled.
`netInit()` re-seeds `rtcWantUp` from enable on cold boot, and forces it false on
any boot where enable is 0 (the change handler may not have run yet this boot).

## 5. Config / command key subscriptions

Set up inside the task. `s.net.` → re-open endpoints + `NET_EV_CFG_CHANGED`.
Specific prefixes are **re-broadcast** as `NET_EV_CFG_CHANGED` for module helpers
that have no task of their own — `s.wg.`, `secrets.wg.`, `wg.keygen`, `s.ntp.`,
`sys.time.set`. This is narrow on purpose: wildcarding `s.` floods the inbox
during burst writes (boot script, default install) and buys nothing, since
`wgOnCfg`/`ntpOnCfg` filter by key anyway. The `wifi.*` triggers
(`wifi.scan` / `wifi.connect` / `wifi.disconnect` / `wifi.cmd.add` /
`wifi.cmd.del`) forward to the net task over ITS so the array writes happen on a
safe context, not on the storage actor.

`net.want` is published once (1 iff `staNetCount() > 0`) so the rns barrier
doesn't wait for an IP that will never come on a WiFi-less node.

## 6. wget

`wgetWorker` runs on a temporary 24 KB **PSRAM-stack** task (`STACK_PSRAM`).
`onEvent` streams only the final 2xx body to disk (`is2xx` skips redirect-hop
bodies). The command blocks on a binary semaphore until the worker signals —
the worker always completes because `esp_http_client`'s 30 s timeout bounds it,
so the wait can't hang and `WgetJob` is never freed under the worker (no UAF).
A non-2xx status or a short write removes the partial file. There is no shared
HTTP-client wrapper on the platform; acme/duckdns/ota/viewer each call
`esp_http_client` the same way.

## 7. Maintainer pitfalls

- **Never re-post a WiFi lifecycle event** (`WIFI_EVENT_STA_START` /
  `AP_START` / `*_STOP`) as a notification. They look passive but
  `esp_netif_create_default_wifi_{sta,ap}()` installs default handlers that treat
  them as imperative: `*_START` → `esp_netif_action_start()` → `netif_add()`.
  Re-posting `AP_START` on an already-up AP double-adds the lwIP netif and trips
  the `netif_add: "netif already added"` assert (netif.c:420), even though net's
  own handler ignores the event. A consumer that missed a real start (registered
  late) must be driven through its own API instead — e.g. mdns via
  `mdns_netif_action(esp_netif_get_handle_from_ifkey("WIFI_AP_DEF"), …)`.
- **Dead-peer detection is asymmetric — keep it.** `tlsRead` maps real error/EOF
  to `<0` and no-data to `0`; raw `recv` is the opposite (`0` = EOF, `<0` =
  EAGAIN *or* a real error like ECONNRESET/ETIMEDOUT). The relay treats any
  non-EAGAIN negative as dead. Collapse the two and an errored fd stays
  select-readable forever, spinning the net task at ~100% CPU with no log.
- **`SO_SNDBUF` is silently ignored** — the TCP send buffer is compile-time
  (`CONFIG_LWIP_TCP_SND_BUF_DEFAULT`, 16384). Streaming throughput needs
  `TCP_NODELAY`, which the relay sets by default.
- **lwIP `O_NONBLOCK` / `MSG_DONTWAIT` can still briefly block** — the relay
  uses `select()` with a zero timeout before `accept`/`recv` rather than relying
  on the flag alone.
- **ISR contexts must not call `itsSend*`** (the ITS queues are PSRAM-backed).
  Use `vTaskNotifyGiveFromISR` plus a heap flag picked up by the target task's
  `itsPoll`.
- **The `net_up` script runs on its own spawned task**, because `cliRunFile`
  blocks until the script's commands drain — running it inline would stall the
  net loop.
- **AP SSID compile fallback vs seeded value.** `WIFI_AP_SSID` (in net.h)
  defaults to `CONFIG_SPANGAP_PROJECT_NAME` and is only the fallback used when
  `s.net.wifi.ap.ssid` is unset. The real per-device value is seeded once in
  `netInit()` as `<hostname>_<MAC[4]><MAC[5]>`, where `s.net.hostname` itself
  defaults to `CONFIG_SPANGAP_FW_HOSTNAME` — not the project name.
- **`s.net.version` is a config-version gate, not a feature.** `netInit()` only
  seeds defaults when the stored version is older. With zero users this gate is a
  candidate for code removal under the no-config-migrations policy; don't grow
  new migration branches in it.

## 8. Settings

There are no hand-written ones. The `settings:` block in `straddle.yaml`
describes WiFi, mDNS and System, and the build lowers each to the browser tree,
the on-device tree and the storage defaults.

The known networks are a **collection**, which is where the interesting part
lives. The UI never writes `s.net.wifi.nets`; it writes `wifi.net.add` / `.set`
/ `.remove` / `.order` / `.connect`, and the net task is the array's only writer.
That is what makes one description enough for both surfaces:

- **Identity.** Each entry carries a small opaque `id` handed out on add
  (`staNetNextId`) and kept across reorders and deletes, because the collection
  addresses items by it and every index is invalidated by the removals it would
  otherwise name. `staNetEnsureIds()` backfills a store written before ids
  existed. `wifi.connect` still takes an index — the command key translates.
- **Validation** is `staNetRejection()`, one function, and its verdict reaches
  the operator as text on `wifi.net.error`. A manual IP without a netmask is
  refused there rather than by a rule written twice in two UIs.
- **Order** is a preference permutation (`staNetOrder`): recognized ids move
  into the stated relative order, unknown ids are ignored, unmentioned ids keep
  their place. A drag is therefore idempotent and safe against a racing add,
  which is what lets the browser hold an optimistic order until the array
  re-publishes.
- **Status** is `staNetPublishStatus()`: one packed `"text|colour"` per known
  network under `wifi.netstat.<id>`. Which network is connected and which are
  merely in range is something only this task knows, so it says so in finished
  words instead of leaving each surface to cross-reference the scan cache.
- **Candidates** are `wifi.scanned`, which `wifiScanRun()` writes with a `name`
  and a `detail` line (bars, dBm, lock marker) already rendered — so no surface
  has to know that an empty SSID means hidden or which dBm deserves which bars.
  Every scan writes it, whatever asked for one, so it is always the radio's most
  recent look around. Leaving the pane clears `wifi.scan`, which is the whole
  "stop scanning on leave" contract.

`publishWifiStatus()` likewise publishes `wifi.sta.state_text`,
`wifi.sta.signal` and `wifi.traffic` — the state, the signal quality and the
byte counters as the sentences the rows show. `wifi.ap.enabled` is the plain
truthy gate for the access-point rows — published rather than derived, like
every other gate, so no settings surface reads a `s.` key to decide what to
draw.

The **timezone** is the one setting whose options are device data: the zone list
is a file the browser refreshes from upstream, far too large for a descriptor, so
the row is a form over `s.ntp.tz.set` and `ntpTzSentinel()` checks the name
resolves against the on-disk DB before storing it.
