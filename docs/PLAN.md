# MyOwnConstellation — Implementation & Porting Plan

## Goal

Create a new repository **`MyOwnConstellation`** that ports **all** existing Omauchu (`omaseiza`) capabilities—3D Constellation visualization, Tailscale mesh discovery, embedded SSH/Gliff/VNC sessions, Genesis VM lifecycle, and full Kubernetes cluster management—and elevates them into a **unified frontend for managing [MyOwnDataCenter (`MyOwnDataCenter/server`)](https://github.com/MyOwnDataCenter/server)** alongside Kubernetes and Tailscale fleets.

> [!IMPORTANT]
> ### Key Design Decisions to Confirm Before Execution
> 1. **Frontend Stack (Recommended: Native C++20 + Qt6 Quick):** Port Omauchu's native Qt6/QML desktop app directly (adding `Qt6::WebSockets` + `QNetworkAccessManager` for MODC's `:7780` HTTP/WS API). This preserves **native Wayland Gliff compositing**, **`libvterm` PTYs**, **live Omarchy theming**, **zero-overhead 3D Constellation rendering**, and **direct QEMU/VNC sockets**—avoiding a ground-up rewrite in React/WebGL. *(Alternative: a React/TypeScript web frontend replacing MODC's `web/`, which would require dropping native Wayland Gliff & `libvterm` and rebuilding the entire UI from scratch.)*
> 2. **Repository Location & Remote:** Default local path `/home/gabriel/Projects/MyOwnConstellation` (sibling to `/home/gabriel/Projects/omaseiza`) with an optional new GitHub repository (`gbenselum/MyOwnConstellation`).
> 3. **MODC Contract Verification:** Because `MyOwnDataCenter/server` is actively evolving in alpha, **Phase 0** will inspect the live `MyOwnDataCenter/server` source (shallow read-only clone) to lock down exact `/api/*` REST routes, cookie/2FA auth headers, and WebSocket ticket protocols before writing the C++ client.

---

## Design System & Visual Language (Adopting MyOwnDataCenter)

We are **explicitly retiring** Omauchu's old Dieter Rams / Braun hardware-instrument aesthetic (`RamsButton.qml`, sharp `3px` borders, exposed hairline grids, uppercase monospace buttons, Braun Dark/Light fallback palettes) and adopting **MyOwnDataCenter's visual language and desktop design rules** natively in Qt6 Quick:

| Design Dimension | Retired (Omauchu / Dieter Rams) | Adopted (`MyOwnConstellation` / MODC Style) |
| :--- | :--- | :--- |
| **Theme & Backdrop** | Flat opaque matte chassis (`chassisBg`) + Braun Dark/Light fallbacks | **"Your look, everywhere"** — live sync with MODC's `omarchyd/omarchy-theme.mjs` tokens (`colors.toml`, `theme.json`, accent, mode) + **active Omarchy/MODC wallpaper** rendered as an ambient blurred/tinted backdrop behind the 3D Constellation and glass surfaces. |
| **Surfaces & Elevation** | Sharp `radius: 3`, opaque stacked rectangles, `1px` exposed hairlines everywhere | **Translucent frosted glass & soft elevation:** `radius: 12–16px` windows/cards, `radius: 8px` controls, `radius: 999px` status pills, subtle luminous top/edge glass borders, layered depth instead of hard grid dividers. |
| **Navigation & Chrome** | Fixed top instrument bar + static left rail + bottom inspector deck | **MODC Desktop Workspace Grammar:** slim translucent **Top Bar** (server switcher, live health pulse, search, theme/account pill, window controls) + customizable **Floating Dock** (bottom/left/right, auto-hide, icon lift/bounce) launching **Constellation**, **Machines**, **Kubernetes**, **App Store**, **Files & Storage**, **Terminal**, and **Remote Desktop** in clean workspace panes or draggable/snappable floating windows. |
| **Cards & Telemetry** | Dense oscilloscope micro-readouts (`TelemetryGauge.qml`) | **MODC Machine Summary & Overview Cards:** breathable glass cards with clear progress rings/bars for CPU, Memory, Disk/ZFS, Temperature, Listening Ports, Cluster Nodes, and Pod health. |
| **Typography** | Uppercase `JetBrains Mono` with wide tracking (`0.9–2.0`) on buttons, headers, and tabs | **Modern UI Sans (`Inter` / Omarchy UI font) in clean Sentence Case** for all navigation, headings, buttons, and cards. Reserve `JetBrains Mono` strictly for technical data (IPs, CIDRs, pod names, logs, terminal output). |
| **Iconography** | Unicode glyphs (`✦`, `⬢`, `↻`, `−`, `□`) | **Crisp themed SVG icons** (Lucide-style UI chrome icons + **MODC dashboard app icons** dynamically tinted/framed with the active Omarchy theme). |
| **Motion** | Fast linear 90ms color swaps | **Fluid desktop motion:** smooth eased hover lift on dock icons and cards, gentle focus glow, fluid drawer/window transitions matching MODC's desktop feel. |

### Native MODC Component Kit (`qml/components/`)
Replace `RamsButton.qml` and bespoke inline rectangles with a consistent reusable kit driven by a 1:1 token mapping from MODC's `theme.css` / `omarchy-theme.mjs`:
* `ModcTopBar.qml` — slim glass top bar with server selector, activities/view switcher, quick command/search trigger, live telemetry pills, and account/theme indicators.
* `ModcDock.qml` — floating glass dock with configurable edge placement, icon sizing, hover lift/magnification, active running dots, and app-launch bounce.
* `ModcCard.qml` — standard elevated translucent surface card with header, status pill, and metric slot (used across Host Summary, Machine Cards, K8s Node Cards, ZFS Pool Cards, and App Store tiles).
* `ModcButton.qml` — primary accent pill/rounded button, ghost/glass secondary button, icon button, and destructive danger button (sentence-case sans, icon + label support).
* `ModcPillBadge.qml` — rounded status/namespace/runtime pills (`Online`, `DERP`, `Running`, `Control-Plane`, `ZFS Healthy`).
* `ModcWindowPane.qml` — optional draggable/snappable floating window or split-pane container for multi-tasking (e.g., watching the 3D Constellation or Kubernetes Pods side-by-side with a live Terminal or App Store window).

---

## Target Architecture

`MyOwnConstellation` acts as a **hybrid control-plane frontend**:
* **MODC Nodes** (primary server + Local Swarm computers) are driven through MODC's HTTP/HTTPS API (`server/` on `:7780` -> `omarchyd` on `:2021`) and WebSocket streams (apps, libvirt VMs, ZFS storage, files, stats, wayvnc, persistent terminals, power, backups).
* **Mesh, K8s & Native Ops** retain Omauchu's agentless Tailscale/SSH/kubectl/Gliff/Genesis stack so non-MODC peers, Kubernetes clusters, and native Omarchy desktops stay first-class citizens in the same 3D Constellation.

```mermaid
flowchart TB
    subgraph UI["MyOwnConstellation Frontend (C++20 / Qt6 Quick)"]
        C3D["3D Constellation Stage (ConstellationItem)"]
        INSP["Host & Node Inspector (HostInspector)"]
        K8SUI["Kubernetes Manager (KubernetesView + K8s Provisioning)"]
        MODC_APPS["MODC App Store & Compose View"]
        MODC_FILES["MODC Files & ZFS Storage View"]
        MODC_MACH["MODC Machines, Swarm & Backups View"]
        SESS["Embedded Sessions (libvterm PTY/WS · Gliff Wayland · RFB/VNC UNIX+WS)"]
    end

    subgraph CORE["Unified Core Services"]
        FLEET["Unified FleetModel (Correlates MODC + Tailscale + VMs + K8s)"]
        MODC_CLIENT["ModcApiClient + ModcAuthManager (HTTP/TLS + Cookies/2FA + WebSockets)"]
        TS["TailscaleProvider + SshKeyAdvisor"]
        CONT["ContainerService (Podman/MODC + Docker + containerd + kubectl)"]
        GEN["GenesisService (QEMU + libvirt/MODC + Talos/k3s K8s)"]
        CFG["ConfigManager (~/.config/myownconstellation/*.toml) + ThemeManager"]
    end

    subgraph BACKENDS["Managed Infrastructure"]
        MODC_SRV["MyOwnDataCenter Server (:7780 -> omarchyd :2021)"]
        SWARM["MODC Local Swarm Nodes (connector/agent.py)"]
        K8S_CL["Kubernetes Clusters (Talos / k3s / External kubeconfig)"]
        MESH["Tailscale Mesh Peers (Omarchy / Linux / macOS / Android)"]
    end

    UI --> CORE
    MODC_CLIENT <-->|"REST /api/* + WS Tickets"| MODC_SRV
    MODC_SRV <--> SWARM
    TS <-->|"tailscale status + SSH"| MESH
    CONT <-->|"kubectl / podman / docker"| K8S_CL
    CONT <-->|"MODC Apps API"| MODC_SRV
    GEN <-->|"QEMU / libvirt / genesis-k8s.sh"| K8S_CL
    GEN <-->|"libvirt Machines API"| MODC_SRV
```

---

## Complete Porting & Feature Mapping (Zero Omissions)

Every existing file and feature from `omaseiza` is accounted for alongside the new MODC frontend modules:

| Existing `omaseiza` Module | Destination in `MyOwnConstellation` | Adaptation / Enhancement |
| :--- | :--- | :--- |
| [ConfigManager.h](file:///home/gabriel/Projects/omaseiza/src/config/ConfigManager.h), [SimpleToml.h](file:///home/gabriel/Projects/omaseiza/src/config/SimpleToml.h) | `src/config/` | Port `~/.config/myownconstellation/` (`config.toml`, `hosts.toml`, `actions.toml`, `genesis.toml`) + add **`modc.toml`** (server profiles, URLs, TLS fingerprint trust, default server, poll intervals). Preserve `--print-schema`, `--validate-config`, `--dump-hosts`, `--demo`, add `--modc-url` & `--dump-modc`. |
| [ThemeManager.h](file:///home/gabriel/Projects/omaseiza/src/theme/ThemeManager.h) | `src/theme/ModcThemeManager.{h,cpp}` | Refactor away from Braun palettes; consume **MODC `omarchy-theme.mjs` remote theme/wallpaper payload** + local Omarchy `colors.toml` / `theme.json`, exposing glass surface alpha, blur strength, corner radii, wallpaper URL, accent tokens, and themed icon palette. |
| [HostModel.h](file:///home/gabriel/Projects/omaseiza/src/tailscale/HostModel.h) | `src/fleet/FleetModel.{h,cpp}` | Evolve `HostEntry` into unified `NodeEntry` merging **MODC Primary**, **MODC Swarm Agents**, **Tailscale Peers**, **MODC/Genesis VMs**, and **K8s Clusters** with automatic IP/hostname correlation so hosts never duplicate. |
| [TailscaleProvider.h](file:///home/gabriel/Projects/omaseiza/src/tailscale/TailscaleProvider.h), [SshKeyAdvisor.h](file:///home/gabriel/Projects/omaseiza/src/tailscale/SshKeyAdvisor.h) | `src/fleet/` | Direct port; enriches MODC nodes with real-time Tailscale RTT/DERP status and keeps agentless SSH/Taildrop working for non-MODC nodes. |
| [FastfetchService.h](file:///home/gabriel/Projects/omaseiza/src/telemetry/FastfetchService.h) | `src/telemetry/` | Keep diff-cached fastfetch for SSH hosts; bind live MODC CPU/RAM/disk/temp/battery/port telemetry on MODC hosts into the same `TelemetryGauge` schema. |
| [ContainerService.h](file:///home/gabriel/Projects/omaseiza/src/telemetry/ContainerService.h) | `src/telemetry/` | Direct port of Docker, Podman, containerd, and full Kubernetes parsers (`parseKubectlJson`, `parseKubectlNodesJson`, `parseKubectlServicesJson`, `describePod`) + ingest MODC App Store Podman apps with OIDC/web URLs. |
| [GenesisService.h](file:///home/gabriel/Projects/omaseiza/src/genesis/GenesisService.h), [genesis-k8s.sh](file:///home/gabriel/Projects/omaseiza/scripts/genesis-k8s.sh) | `src/genesis/` + `scripts/genesis-k8s.sh` | Port Big Bang, Genesis, Eclipse, Phantom Zone, Supernova + Talos/k3s K8s cluster scripts; add **MODC `libvirt` VM backend** and **one-click MODC bootstrap** for newly provisioned Omarchy VMs. |
| [SessionManager.h](file:///home/gabriel/Projects/omaseiza/src/sessions/SessionManager.h), [EmbeddedTerminalItem.h](file:///home/gabriel/Projects/omaseiza/src/sessions/EmbeddedTerminalItem.h), [VmConsoleItem.h](file:///home/gabriel/Projects/omaseiza/src/sessions/VmConsoleItem.h), [InputReleaseGuard.h](file:///home/gabriel/Projects/omaseiza/src/sessions/InputReleaseGuard.h) | `src/sessions/` | Port all session types; extend `EmbeddedTerminalItem` to attach to **MODC WebSocket persistent terminals** (in addition to local PTY/SSH) and extend `VmConsoleItem` (RFB 3.8) to connect over **MODC WebSocket VNC tickets** (for both MODC VMs and `wayvnc` remote desktops) in addition to local UNIX sockets. |
| [ConstellationItem.h](file:///home/gabriel/Projects/omaseiza/src/constellation/ConstellationItem.h) | `src/constellation/` | Port 3D projection (`radial_latency`, `constellation_clusters`, `orbital_rings`, Supernova & Genesis animations); add visual distinction for **MODC Core**, **MODC Swarm satellites**, **MODC App moons**, **libvirt VM moons**, and **K8s 2nd-orbit namespace rings**. |
| [Main.qml](file:///home/gabriel/Projects/omaseiza/qml/Main.qml), [HostInspector.qml](file:///home/gabriel/Projects/omaseiza/qml/components/HostInspector.qml), [KubernetesView.qml](file:///home/gabriel/Projects/omaseiza/qml/components/KubernetesView.qml) & all dialogs | `qml/` | Port all workflows and **re-skin completely to the MODC design system** (Top Bar + Floating Dock + translucent glass cards/windows + sentence-case sans + SVG/dashboard icons), retiring `RamsButton.qml` in favor of the `Modc*` component kit. |
| *(New)* MODC Backend Adapter | `src/modc/` | `ModcAuthManager`, `ModcApiClient`, `ModcAppsModel`, `ModcMachinesModel`, `ModcStorageModel`, `ModcFilesModel`, `ModcSystemStatsModel`. |

---

## Phased Execution Plan

### Phase 0 — Repository Bootstrap & MODC API Contract Discovery
1. **Create Repository:** Initialize `/home/gabriel/Projects/MyOwnConstellation` with git, MIT license, `README.md`, `AGENT_CONFIG.md`, `CMakeLists.txt` (Qt6 Core/Gui/Network/WebSockets/Quick/QuickControls2/Svg/WaylandCompositor/Test + `libvterm`), pre-commit hooks, and `packaging/myownconstellation.{desktop,svg}`.
2. **MODC Protocol & Design System Audit:** Shallow-clone `https://github.com/MyOwnDataCenter/server` into a temporary inspection directory (not committed) to document two concrete reference specs:
   * **`docs/MODC_API_CONTRACT.md`**: exact `/api/*` REST routes, auth/TOTP 2FA cookie/header lifecycle, system stats & power endpoints, App Store & compose endpoints, libvirt VMs & Local Swarm endpoints, ZFS storage & files endpoints, and Terminal/`wayvnc` WebSocket ticket protocols.
   * **`docs/MODC_DESIGN_SPEC.md`**: exact design tokens extracted from `omarchyd/omarchy-theme.mjs` and `web/` CSS/components—color variables, glass/backdrop blur opacities, border radii, spacing scale, typography weights/sizes, dock behavior settings, window chrome dimensions, and dashboard icon conventions.

### Phase 1 — Clean Port of Omauchu Core, MODC Design Kit & Demo Parity
1. Port all C++ core sources from `omaseiza` into `MyOwnConstellation`, rebranding namespaces (`omauchu` -> `moc`), QML module URI (`Omauchu` -> `MyOwnConstellation`), config/cache dirs (`~/.config/myownconstellation`, `~/.cache/myownconstellation`), and binary target (`myownconstellation`).
2. Build `ModcThemeManager` + the `qml/components/` MODC UI Kit (`ModcTopBar`, `ModcDock`, `ModcCard`, `ModcButton`, `ModcPillBadge`, `ModcWindowPane`) directly from `docs/MODC_DESIGN_SPEC.md`, replacing `RamsButton.qml` and all Braun palette/typography styling across `Main.qml`, `HostInspector.qml`, `KubernetesView.qml`, and dialogs.
3. Add `Qt6::WebSockets` dependency in `CMakeLists.txt`.
4. Port and pass the entire existing unit test suite (`tests/test_core.cpp`) under `QT_QPA_PLATFORM=offscreen` and verify `--demo`, `--print-schema`, `--validate-config`, and `--dump-hosts` work cleanly before layering live MODC endpoints.

### Phase 2 — MODC Client Layer, Auth & Unified Fleet Correlation
1. Implement `src/modc/ModcAuthManager.{h,cpp}`:
   * Multi-server profile support (connect to 1 or more MODC servers over LAN or Tailscale IP `:7780`).
   * TLS self-signed cert pinning/trust-on-first-use (TOFU) dialog for LAN HTTPS servers.
   * Login + TOTP 2FA flow via `ModcLoginDialog.qml`; store session cookies/tokens in OS keyring (libsecret) or memory-only mode (never plaintext passwords in TOML).
2. Implement `src/modc/ModcApiClient.{h,cpp}`:
   * Typed async REST calls + automatic 401 re-auth handling + WebSocket ticket negotiation + capability/version detection (gracefully degrades if an endpoint changes across MODC alpha releases).
3. Evolve `HostModel` -> `FleetModel` (`src/fleet/FleetModel.{h,cpp}`):
   * Merge MODC Primary Server + MODC Swarm Nodes + MODC libvirt VMs + Tailscale Peers + Local QEMU VMs into one deduplicated constellation graph.
   * Update `ConstellationItem` to render MODC Core halos, Swarm tether filaments, live MODC CPU/RAM telemetry arcs, and MODC app/VM satellites.

### Phase 3 — Native MODC Management Workspaces (QML + Models)
Build dedicated dock-launched workspaces (opening as full-stage views or draggable/snappable `ModcWindowPane` panels over the ambient Constellation backdrop) following `docs/MODC_DESIGN_SPEC.md`:
1. **MODC App Store & Apps (`ModcAppsView.qml` + `ModcAppsModel`):**
   * Search/filter the ~580-app Umbrel-compatible catalog by category/status.
   * Install, configure env/ports, start/stop/restart, uninstall, and import custom `docker-compose.yml`.
   * One-click open web UI (with optional SSH/Tailscale tunnel) and stream container logs in an embedded terminal tab.
2. **MODC Machines, Swarm & Power (`ModcMachinesView.qml` + `ModcMachinesModel`):**
   * Manage MODC `libvirt` VMs (create from OS templates, start/stop/pause/delete, open native `VmConsoleItem` via MODC WebSocket VNC ticket).
   * Manage MODC Local Swarm nodes (health, join instructions/token, scheduled backups, Wake-on-LAN, reboot, shutdown).
   * Unify with `GenesisService` so Omarchy Genesis VMs and MODC libvirt VMs share one lifecycle UI (including optional "Bootstrap MODC on VM" checkbox in `GenesisDialog.qml`).
3. **MODC Files & ZFS Storage (`ModcStorageFilesView.qml` + `ModcStorageModel` + `ModcFilesModel`):**
   * View ZFS pools, drives, capacity, health, mounts, and SMB shares.
   * Browse remote home/mounted directories, drag-and-drop upload/download, preview text/images, generate temporary share links, and manage trash.
4. **Native Transport Upgrades (`src/sessions/`):**
   * Extend `EmbeddedTerminalItem` with a WebSocket transport mode so MODC persistent terminals render inside native `libvterm` (zero browser needed).
   * Extend `VmConsoleItem` with a WebSocket-tunneled RFB 3.8 transport (`QWebSocket` -> RFB state machine) so both **MODC VM consoles** and **MODC `wayvnc` remote desktops** render natively in-app alongside Gliff Wayland sessions.

### Phase 4 — First-Class Kubernetes Management for MyOwnDataCenter
Port [KubernetesView.qml](file:///home/gabriel/Projects/omaseiza/qml/components/KubernetesView.qml) + [ContainerService.cpp](file:///home/gabriel/Projects/omaseiza/src/telemetry/ContainerService.cpp) + [genesis-k8s.sh](file:///home/gabriel/Projects/omaseiza/scripts/genesis-k8s.sh) and upgrade K8s into a full management pillar alongside MODC:
1. **Multi-Source Cluster Discovery:**
   * Auto-discover clusters from local `~/.kube/config` & `~/.kube/myownconstellation/*.yaml`, SSH-accessible MODC/Tailscale hosts (`k3s`, `kubeadm`, `talos`), and clusters spawned by Genesis K8s.
   * Represent every K8s cluster as a hexagonal cluster formation in the 3D Constellation with 2nd-orbit namespace rings.
2. **Full Cluster Operations in `KubernetesView.qml`:**
   * Keep existing **Pods**, **Nodes**, **Services**, **Namespace Rail**, `kubectl describe`, `SH` exec, `LOGS`, and port-tunneling.
   * Add **Deployments / Workloads** subtab (scale replicas, rollout restart, YAML inspect), **Pod actions** (delete/restart pod, previous-container logs), **Events** feed, and **Kubeconfig export/context switch**.
3. **GUI Cluster Provisioning (`K8sClusterDialog.qml` + `K8sProvisionService`):**
   * Wrap `scripts/genesis-k8s.sh` in a clean MODC-styled modal wizard (`ModcCard` + step pills) supporting **Talos Linux** (immutable) and **k3s-minimal**, node sizing (`nano`/`small`/`medium`), control-plane/worker counts, CNI (`flannel`/`cilium`), Tailscale mesh join, and lifecycle controls (`up`, `status`, `pause`, `resume`, `destroy`).
   * Allow deploying these K8s VM clusters either **locally** or **onto a remote MODC server** (over SSH or via MODC's libvirt host resources), turning any MODC box into a managed Kubernetes host!

### Phase 5 — Mock MODC Test Harness, Polish & Packaging
1. Build a lightweight local **Mock MODC Server** (Python/Qt test fixture matching `docs/MODC_API_CONTRACT.md`) so the entire REST + WebSocket + 2FA + Apps + Machines + Storage + Files stack is tested automatically in CI without needing a live MODC host.
2. Add comprehensive unit & integration tests (`tests/test_fleet_merge.cpp`, `tests/test_modc_client.cpp`, `tests/test_rfb_ws.cpp`, `tests/test_k8s_parsers.cpp`).
3. Polish packaging: `packaging/PKGBUILD` (Arch/Omarchy), `.desktop` file, custom constellation SVG icon, and updated `AGENT_CONFIG.md` with JSON schema for `modc.toml`.

---

## Verification Plan

| Layer | Automated / Manual Verification |
| :--- | :--- |
| **Build & Core Unit Tests** | `cmake --build build && ctest --test-dir build --output-on-failure` (runs under `QT_QPA_PLATFORM=offscreen`) covering TOML config, FleetModel deduplication, K8s/Podman/Docker parsers, RFB/WS framing, and Genesis script generation. |
| **MODC API & WS Integration** | Run automated tests against the mock MODC server verifying login, TOTP 2FA, session expiry/re-auth, catalog search/install, VM power + WS-VNC ticket, ZFS/file listing, and WS terminal I/O. |
| **CLI & Headless Checks** | Verify `myownconstellation --print-schema`, `--validate-config`, `--dump-hosts`, `--dump-modc`, and `--demo` exit cleanly with valid JSON. |
| **Live Smoke & Visual Parity Test** | Launch `myownconstellation` against a live (or VM-bootstrapped) `MyOwnDataCenter/server` instance + a `genesis-k8s.sh` k3s/Talos cluster, verifying visual parity with MODC's theme/wallpaper/glass/dock style, 3D Constellation rendering, App Store install, VM console, K8s pod exec/logs, and live Omarchy theme switching. |
