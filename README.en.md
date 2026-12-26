# CloudPhone Go MCP Server

Control a cloud-hosted Android device from Claude Code, Claude Desktop, Codex,
Cursor, or any other MCP client.

Screenshots and control commands travel directly between your machine and the
device over a peer-to-peer WebRTC data channel. Only the initial connection
handshake touches CloudPhone Go servers.

---

## 1. Install (recommended: browser sign-in, no token to copy)

Requires **Node.js 18 or newer**.

### Claude Code

```bash
claude mcp add cloudphonego -- npx -y @zerohuman-ai/poc-mcp@latest
```

### Codex, Cursor, and other JSON-configured clients

```json
{
  "mcpServers": {
    "cloudphonego": {
      "command": "npx",
      "args": ["-y", "@zerohuman-ai/poc-mcp@latest"]
    }
  }
}
```

Codex reads `~/.codex/config.toml`:

```toml
[mcp_servers.cloudphonego]
command = "npx"
args = ["-y", "@zerohuman-ai/poc-mcp@latest"]
```

### Claude Desktop

Download `poc-mcp.mcpb` from the **AI / MCP** panel — or from the
[latest release](https://github.com/zerohuman-ai/poc-mcp/releases/latest) — and
double-click it. Leave the token field empty to use browser sign-in.

### First use: sign in

1. Ask the AI to do anything with the device (e.g. "take a screenshot").
2. It replies with a sign-in link such as
   `https://app.cloudphonego.com/mcp-link?code=BCDF-GHJK`, and opens your
   browser when the computer has one.
3. Sign in with your CloudPhone Go account, check the computer name and code
   under "Requested by", and press **Allow**.
4. Go back to the AI tool and ask it to try again.

This computer then stays signed in (saved under `~/.config/cloudphonego/`, or
`%APPDATA%\cloudphonego\` on Windows) for 90 days, and asks you to sign in again
when that runs out. The token the sign-in created is listed in the **AI / MCP**
panel, where you can revoke it at any time.

To sign in from a terminal instead: `npx -y @zerohuman-ai/poc-mcp@latest login`.
To sign this computer out: `npx -y @zerohuman-ai/poc-mcp@latest logout`.

### Updates

`@latest` makes npx check npm for a new version every time the server starts, so
restarting your AI tool (or reconnecting the MCP server) picks up new releases.
Without it, npx keeps reusing the copy it cached first. The Claude Desktop
`.mcpb` does not update itself; download it again.

---

## 2. Advanced: connect with a token

Use a token for CI, servers without a browser, or to limit the AI to certain
devices or to read-only.

1. Open <https://app.cloudphonego.com> and sign in.
2. On the device you want to control, open the **⋯** menu → **AI / MCP** →
   **Advanced: connect with a token**.
3. Fill in a name (e.g. `MacBook — Claude Code`), pick an expiry (30 days by
   default) and the permissions you want to grant.
4. Click **Create token**.

**The token is shown only once.** Copy it immediately. If you lose it, create a
new one — it cannot be recovered. Tokens start with `poc_mcp_`. Treat one like a
password: it grants whatever permissions you checked, on the devices you
selected, until it expires.

```bash
claude mcp add cloudphonego -- npx -y @zerohuman-ai/poc-mcp@latest --token poc_mcp_… --device <DEVICE_ID>
```

In JSON configs, append `"--token", "poc_mcp_…"` to `args`. You can also pass
the token as an environment variable (`POC_MCP_TOKEN`), which keeps it out of
your shell history and out of any config file you might commit. With a token,
the server never asks you to sign in.

---

## 3. Options

Every option is available as a flag or an environment variable. Flags win.

| Flag | Environment variable | Default | Meaning |
| :--- | :--- | :--- | :--- |
| `--token <TOKEN>` | `POC_MCP_TOKEN` | — | Omit to sign in through the browser. |
| `--device <ID>` | `POC_MCP_DEVICE_ID` | — | Default device. Optional if you have exactly one. |
| `--profile <full\|core>` | `POC_MCP_PROFILE` | `full` | `core` keeps only the 12 screenshot/input tools. |
| `--readonly` | `POC_MCP_READONLY` | off | Hides every tool that can change the device. |
| `--unsafe-raw` | `POC_MCP_UNSAFE_RAW` | off | Exposes `send_raw_message`. |
| `--idle-timeout <SECONDS>` | `POC_MCP_IDLE_TIMEOUT` | `1800` | Disconnect after this long with no tool call. `0` never disconnects. |
| `--screenshot-max-edge <PX>` | `POC_MCP_SCREENSHOT_MAX_EDGE` | `1024` | Downscale screenshots to this longest edge. `0` sends native resolution. |
| — | `POC_ENV` | `prod` | Which environment to connect to. Set `dev` only for the test site. |
| `--api-base <URL>` | `POC_MCP_API_BASE` | from `POC_ENV` | Override the backend endpoint. |
| `--inspector` | `POC_MCP_INSPECTOR` | off | Serve the local inspector page — see below. |
| `--inspector-port <PORT>` | `POC_MCP_INSPECTOR_PORT` | `7333` | Inspector port. Bound to 127.0.0.1 only. |

`--profile core` is worth trying if the agent seems to lose focus: a shorter tool
list measurably helps models pick the right action.

### The inspector

`--inspector` serves a page on `http://127.0.0.1:7333` that shows every
screenshot the agent received with its taps and swipes drawn on top, plus a live
log of what it called. You can also drive the device yourself from that page. The
URL is stable, so it is safe to bookmark.

It is off by default: a stdio server quietly binding a port is surprising, and
two MCP sessions would fight over it. The port listens on 127.0.0.1 only,
cross-origin requests are refused, and writes require a custom header that other
websites cannot set.

---

## 4. Tools

Coordinates are always **0–1000 proportional**, never device pixels: `(0,0)` is the
top-left corner, `(1000,1000)` the bottom-right, `(500,500)` dead centre. This holds
whatever the device's resolution is, and whether or not the screenshot was downscaled —
so there is nothing to scale. `x` and `y` are normalised independently, so on a tall
screen 100 units of vertical travel covers more of the screen than 100 horizontal.

> **Changed in 0.2.0.** Coordinates used to be device pixels. If you have prompts or
> `CLAUDE.md` notes with hardcoded pixel coordinates, they will now be read as
> proportions and land in the wrong place — update them.

### Screen

| Tool | What it does |
| :--- | :--- |
| `screenshot` | PNG of the current screen, plus its pixel dimensions. Optional `crop`, `max_edge`, `quality`. |
| `get_screen_size` | Device screen size in pixels. Informational only — not needed for coordinates. |
| `get_pixel_color` | RGB and hex of one pixel. Cheaper than a screenshot for checking a single change. |
| `review_last_screen_touch` | The screenshot the agent was looking at when it last touched the screen, with a crosshair on where the coordinate actually landed — for a swipe, the path and end point too — and how much time passed between that screenshot and the action. Answers "was my coordinate wrong, or had the screen already moved?" without a device round trip. **New in 0.2.1.** |

### Input

| Tool | What it does |
| :--- | :--- |
| `tap` | Tap at `x, y`. `hold_ms` turns it into a long press. |
| `swipe` | Drag from one point to another. The device interpolates the gesture locally, so slow drags survive network jitter. |
| `scroll` | Scroll-wheel events. Many Android apps ignore these — prefer `swipe` for lists. |
| `input_text` | Type into the focused field. |
| `press_key` | Press a key by name (`BACK`, `HOME`, `ENTER`, `VOLUME_UP`, …) or raw Android keycode. |
| `navigate` | `back`, `home`, or `recent`. |
| `rotate_screen` | Toggle portrait/landscape. The screen size changes — take a new screenshot. |
| `wake_screen` | Turn the screen on. |
| `batch_input` | Run up to 50 input actions in one round trip. |

### Files and apps

| Tool | What it does |
| :--- | :--- |
| `list_dir` | List a directory. Paths are absolute, e.g. `/sdcard`. |
| `read_file` | Read a file. Text is returned as text; binary as base64 with size and SHA-256. |
| `write_file` | Write a file, creating parent directories. Chunks large files automatically. |
| `rename_file` | Rename or move. |
| `delete_file` | Delete. Not undoable. |
| `install_apk` | Install an APK already on the device, or upload one from your machine first. Skips the upload when the device already has those exact bytes. |
| `adb_connect` | Make a phone reachable for the `adb` command line on the computer that runs the MCP server. Returns a local address, `127.0.0.1:5555` by default: run `adb connect` with it, then `adb devices`, `adb shell`, `adb install`, `adb logcat`… Pass `port` to choose another port. For several phones call it once per phone: each gets its own port (5555, 5556, …) and they work at the same time. `adb forward` and `adb reverse` reach any other TCP port. Needs adb installed there. Owner and admins of the phone only. An address closes after 30 minutes without adb traffic; call it again to reopen. |

### Automation and location

| Tool | What it does |
| :--- | :--- |
| `run_script` | Run ES5 JavaScript on the device: source (`content`, optional display `name`) or a saved `.js` on the device (`path`, e.g. `/sdcard/Scripts/walk.js`). Collects output for a few seconds. A running script keeps going after you disconnect and is re-run after a device restart. |
| `stop_script` | Stop the running script (it will not resume after a restart). |
| `get_script_status` | Is a script running, its name and start time, how the last one ended, and recent log lines (the device keeps 200). |
| `get_script_api` | The full script API reference (`poc-script-api.d.ts`): every module and function with examples, plus complete samples. |
| `set_location` | Set an absolute simulated GPS position. |
| `move_location` | Move the simulated position by metres or degrees. |

### Diagnostics

| Tool | What it does |
| :--- | :--- |
| `list_devices` | Devices this token can reach, with status and screen size. |
| `get_connection_status` | Connection state, RTT, idle timeout, token expiry. |
| `get_logs` | Recent script output, connection lifecycle events, and one line per tool call. |

---

## 5. Things worth knowing

**The first tool call can take up to 40 seconds.** Connecting starts the
device's screen-capture pipeline; later calls are fast. If the device already
has a browser session open, connecting is quick.

**Staying connected keeps the device busy.** The device runs its screen-capture
encoder for as long as an MCP session is open, even though the MCP server never
requests video — touch input travels over that same pipeline. The connection
closes automatically after 30 minutes idle, and reconnects on the next call.

**Automation scripts run in Otto, an ES5 engine.** Not Node. No arrow
functions, template literals, `Promise`, `async`/`await`, `Map`, `Set`, spread,
or destructuring — they fail to parse. Use `var`, `function () {}`, and string
concatenation.

**Revoking a token takes effect on the next connection.** An established
peer-to-peer data channel is not torn down by revocation. Stop the agent if you
need the session to end immediately.

---

## 6. Troubleshooting

Start with `get_connection_status`, then `get_logs`.

| Message | Meaning and fix |
| :--- | :--- |
| `CloudPhone Go sign-in required. … <link>` | Open the link, sign in, press Allow, then ask the AI to try again. |
| `The sign-in request was declined` / `sign-in link expired` | Call again for a new link. |
| `[token_expired] Your CloudPhone Go MCP token expired on …` | With `--token`: create a new token in the AI / MCP panel and update your MCP config. Browser sign-in renews itself. |
| `[token_revoked] This token was revoked.` | Someone revoked it. Create a new one. |
| `[token_invalid] Malformed token.` | The token was truncated when copied. It must start with `poc_mcp_` and contain two dots. |
| `[device_not_running] Device … is stop.` | Start the device from the dashboard first. |
| `[scope_denied] This token does not allow … operations.` | The token was created without that permission. Create a new one with it checked. |
| `[device_not_found] Device … does not exist or is not yours.` | Wrong device id, or the token is scoped to a different device. Run `list_devices`. |
| `[network] Cannot reach the CloudPhone Go backend` | No internet, or a proxy is blocking `*.cloudfunctions.net`. If the network only lets you out through a proxy, set it in the MCP server's `env`: an HTTP proxy needs Node 24, `HTTPS_PROXY=http://host:port` and `NODE_USE_ENV_PROXY=1`; a SOCKS5 proxy needs only `ALL_PROXY=socks5://host:port`. |
| `Handshake-ready timeout … scrcpy is still starting` | The device accepted the connection but its capture pipeline was still starting. Retry in a few seconds. |
| `could not establish a peer-to-peer connection` | A restrictive network (corporate VPN, strict firewall) is blocking WebRTC. Update to the latest version: it falls back to a relay over TCP 443 by itself. |
| `Relay unreachable at …:443` | The network blocks UDP and the relay too. Allow outbound TCP 443 to that host, or run the MCP server on another network. `wrong version number` means an HTTP proxy answered instead of the relay: set `HTTPS_PROXY=http://host:port` in the MCP server's `env` (or `ALL_PROXY=socks5://host:port` for SOCKS5; `NO_PROXY` is respected). A proxy is used to get out of the network, not to hide your address: a direct connection is made whenever one is possible. |
| `Multiple devices are available; pass device_id explicitly.` | Set `--device`, or pass `device_id` per call. |
| `Another client kept winning the connection handshake` | A browser tab is repeatedly connecting to the same device. Close it and retry. |

To see what the server itself is doing, look at stderr — MCP clients usually
surface it in their logs. Nothing but JSON-RPC goes to stdout.

---

## 7. Security

- A token grants exactly the permissions you checked, on the devices you
  selected, until it expires. Uncheck **Run automation scripts**, **Install
  apps** and **Read and write files** if the agent does not need them — those
  three amount to full control of the device.
- Use `--readonly` when you only want the agent to look.
- A browser sign-in is saved in `~/.config/cloudphonego/mcp-prod.json`, readable
  only by you. On the sign-in page, press Allow only when you just started the AI
  tool yourself and the code matches.
- With `--token`, the token is stored wherever your MCP client keeps its config. Claude Desktop
  uses the OS keychain; other clients may write plain text to a file inside a
  project. Prefer `POC_MCP_TOKEN` in your environment over a value committed to
  a repository.
- Revoke tokens you are no longer using in the AI / MCP panel.

---

## 8. Repository

Distribution and issue tracker: <https://github.com/zerohuman-ai/poc-mcp>

Chinese version of this guide: [繁體中文](./README.md).
