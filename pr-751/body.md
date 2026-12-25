<!-- yv:agent -->
Replaces #739 and contains all of it. Now on the monorepo and the new code rules, merged with `main` at 9bc54eca.

## What was wrong

- Agents had no browser or screen, and signing a self-hosted Crew in to GitHub took a terminal.
- A dev server started on a remote Crew could not be opened from the reader's own computer.
- There was no Windows app.
- Settings sent you from page to page, a login could not be signed out, and voice asked you to pick from a dozen models.
- Headers cut titles short, actions were scattered, and menus and panels appeared without motion.

## What changed

**A computer for agents.** One Linux desktop per host (browser, files, terminal), live on **Computer** or beside a conversation. The owner can take control, to sign in to a site; agents are refused until it is given back. Sessions reach it through `crew-computer` and `crew-browser`, under their permission mode; mates and automations only when it is ticked.

**Dev servers in your own browser.** With `YARD_PREVIEW_URL=https://crew-{port}.example.com`, a second listener passes each name on to that port on loopback, hot reload included. A browser it does not know goes round by Crew's own page for a one-time key, so whatever guards Crew guards the dev servers. A **Tunnels** tab lists, opens and closes them; closing cuts live connections. Off unless configured (`docs/web.md`).

**Crew for Windows.** `Crew-Setup.exe` asks where Crew runs. **This PC** sets up the Linux build inside WSL with `scripts/remote-install.sh`, since yardd needs Unix; **A server** opens its address. **File → Where Crew Runs…** changes it. Only the app's own page can reach the app's commands. `release.yml` builds the installer and adds it to `latest.json`. See `docs/windows.md`.

**GitHub and logins.** Connect GitHub with a device code. Sign out of Claude and Codex, the default login included. The bottom bar, Subscriptions and Connectors list only what is connected.

**Settings and layout.** Settings is one place, and voice asks for Fast, Balanced or Accurate. Titles have their own line, rare actions are in a "…" menu, the workspace slides over on tablets, and menus and panels animate, or not with reduced motion.

New dependencies: `@novnc/novnc` (loaded only for the computer); `hyper` and `hyper-util` as direct dependencies of yardd, already in the build through axum; `tauri-plugin-single-instance`, on Windows only. The Docker image gains the desktop packages, Chromium and `@playwright/mcp`.

## Before and after

| | Mobile, before | Mobile, after | Desktop, before | Desktop, after |
|---|---|---|---|---|
| New session | ![before new mobile](./before-new-mobile.png) | ![after new mobile](./after-new-mobile.png) | ![before new desktop](./before-new-desktop.png) | ![after new desktop](./after-new-desktop.png) |
| A session | ![before session mobile](./before-session-mobile.png) | ![after session mobile](./after-session-mobile.png) | ![before session desktop](./before-session-desktop.png) | ![after session desktop](./after-session-desktop.png) |
| Settings | ![before settings mobile](./before-settings-mobile.png) | ![after settings mobile](./after-settings-mobile.png) | ![before settings desktop](./before-settings-desktop.png) | ![after settings desktop](./after-settings-desktop.png) |
| Hosts | ![before hosts mobile](./before-hosts-mobile.png) | ![after hosts mobile](./after-hosts-mobile.png) | ![before hosts desktop](./before-hosts-desktop.png) | ![after hosts desktop](./after-hosts-desktop.png) |
| Subscriptions | ![before subscriptions mobile](./before-subscriptions-mobile.png) | ![after subscriptions mobile](./after-subscriptions-mobile.png) | ![before subscriptions desktop](./before-subscriptions-desktop.png) | ![after subscriptions desktop](./after-subscriptions-desktop.png) |
| Connectors | ![before connectors mobile](./before-connectors-mobile.png) | ![after connectors mobile](./after-connectors-mobile.png) | ![before connectors desktop](./before-connectors-desktop.png) | ![after connectors desktop](./after-connectors-desktop.png) |

| New | Mobile | Desktop |
|---|---|---|
| Computer | ![after computer mobile](./after-computer-mobile.png) | ![after computer desktop](./after-computer-desktop.png) |
| Tunnels | ![after tunnels mobile](./after-tunnels-mobile.png) | ![after tunnels desktop](./after-tunnels-desktop.png) |
| Voice | ![after voice mobile](./after-voice-mobile.png) | ![after voice desktop](./after-voice-desktop.png) |
| Delete a session | ![after delete mobile](./after-delete-mobile.png) | ![after delete desktop](./after-delete-desktop.png) |

| Windows: the first window | Windows: Crew on this PC |
|---|---|
| ![windows choose](./windows-choose.png) | ![windows this pc](./windows-this-pc.png) |

The second Windows picture shows the old layout because the app installs the latest published Crew in Linux, which is 0.36.10.

## Test plan

- `bun run check`, web tests (708), `cargo test -p yardd`, sidecar, quality and `yv selftest` pass.
- `windows-app.yml` installs the app on `windows-2025`, runs Crew in WSL, reopens it, then connects to a server by address. It passed on the fork.
- Feature map, run on Linux with scripted engines: accounts, settings, voice, agents, navigation, layout, connectors, hosts, focused-pages, usage, dropdowns and import pass, manual recipes aside.
- Failing recipes: 19 in `slack`, which fail the same way on `main` at 9bc54eca on this machine; `slack/one-icon-per-picture` and `slack/opening-a-mate-shows-its-conversation` (on a phone, a row's menu closed because the list scrolled under it); `sidebar/hover-shows-archive` and `sidebar/pin-and-unpin`; and two in `logins` that need `ss`, missing here.

Not verified:

- A real model turn using the computer.
- The signed Windows build and its updates, which need the release key; the **Install Linux** button; and changing the choice from the File menu.
- The Windows installer has no Windows certificate, so SmartScreen warns about it.
- Tunnels to another host's sessions are not supported; their links stay plain.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
