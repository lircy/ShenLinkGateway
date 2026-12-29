<p align="center">
  <img src="assets/logo.png" alt="ShenLink logo" width="110">
</p>

# ShenLink Gateway

**ShenLink Gateway** is an install-free Windows industrial protocol gateway. It collects tag data from major PLC brands (Omron, Rockwell Automation, Inovance, Siemens, CODESYS-based controllers and Beckhoff) over native industrial protocols and makes the data immediately available to SCADA, MES, IT and cloud applications through **OPC UA**, **MQTT**, **Modbus TCP** and **WebSocket / WebSocket Secure**.

- **Product**: ShenLink industrial protocol gateway v1.0.1
- **Interface language**: English and Simplified Chinese, switchable live from the top bar
- **Runtime**: .NET Framework 4.7.2 (offline installer included in the release package)
- **License**: Trial out of the box; full license certificate (`App.license`) bound to your PC unlocks the limits

---

## Download and package contents

Go to the [Releases](../../releases/latest) page and download the all-in-one archive:

- `ShenLinkGateway_v1.0.1_Win_x64.zip` — **complete package**: gateway program + English and Chinese help documents (CHM and PDF) + .NET Framework 4.7.2 runtime installer + Beckhoff TwinCAT 3 ADS routing component installer.

Individual help files are also attached on the Releases page if you only need to read the documentation.

After extracting the ZIP, keep the folder structure intact. Layout:

| Path | Purpose |
| --- | --- |
| `ShenLink.GUI.exe` (+ `.config`) | Graphical management console (start here) |
| `*.dll`, `TcAdsNative\x86\TcAdsDll.dll`, `TcAdsNative\x64\TcAdsDll.dll` | Protocol drivers and runtime libraries — keep next to the EXE, do not move or delete them |
| `Help\ShenLink_Help_V1.0_en.chm` | English context help (CHM) |
| `Help\ShenLink_帮助文档_V1.0_zh-CN.chm` | Chinese context help (CHM) |
| `Help\ShenLink_Product_User_Handbook_V1.0_en.pdf` | English user manual (PDF) |
| `Help\ShenLink_用户宣传手册_V1.0_zh-CN.pdf` | Chinese user manual (PDF) |
| `Runtime\NDP472-KB4054530-x86-x64-AllOS-ENU.exe` | Microsoft .NET Framework 4.7.2 offline installer (x86/x64) |
| `Runtime\TC31-ADS-Setup.3.1.4024.71.exe` | Beckhoff TwinCAT 3 ADS routing component installer — required on PCs without TwinCAT runtime installed to communicate with TwinCAT controllers over ADS |
| `THIRD-PARTY-NOTICES.txt` | Third-party component licenses and notices |

> **Note**: The package ships `ShenLink.GUI.exe` as the host program. A license certificate `App.license` is **not** bundled — the gateway runs in trial mode until you import your own certificate.

---

## Deployment and installation

### 1. System requirements

- **OS**: Windows 7 SP1 / 8.1 / 10 / 11 or Windows Server 2012 and later (64-bit recommended).
- **.NET Framework**: **4.7.2** or later. Windows 10/11 normally includes it already. If your system does not have it, run `Runtime\NDP472-KB4054530-x86-x64-AllOS-ENU.exe` first.
- **Privileges**: An ordinary Windows user account is enough. Administrator rights are only needed if you bind northbound services to ports below 1024, or install the .NET runtime.
- **Network**: Outbound reachability to the PLC ports you use; firewall access to the northbound ports if SCADA/MES clients run on other machines.

### 2. Install (unpack) the gateway

1. Extract `ShenLinkGateway_v1.0.1_Win_x64.zip` to a local folder, for example `D:\ShenLinkGateway`.
   - Avoid extracting into `C:\Program Files` directly: importing a license on the License page saves `App.license` next to the EXE, which requires write permission on that folder. Extracting to a data folder avoids permission prompts.
2. Do **not** run the program from inside the ZIP archive — extract everything first.
3. Double-click **`ShenLink.GUI.exe`**.
4. If the program fails to start or shows a .NET runtime prompt, run `Runtime\NDP472-KB4054530-x86-x64-AllOS-ENU.exe`, finish the runtime installation and start the gateway again.
5. Configuration (device settings, northbound protocols, OPC UA security) is saved automatically under `%APPDATA%\ShenLink\`.

> **Opening CHM help downloaded from the internet**: Windows marks internet downloads as untrusted, which can cause CHM files to open with a blank "Navigation to the webpage was canceled" page. To fix it: right-click the `.chm` file in Explorer -> **Properties** -> check **Unblock** near the bottom of the General tab -> **OK**, then double-click it again. Always open CHM files from a local folder (not inside a ZIP or on a network share).

### 3. Beckhoff TwinCAT 3 (ADS) prerequisite: routing component and route

If you connect to **Beckhoff TwinCAT 3** PLCs:

- The gateway folder already ships Beckhoff's ADS libraries (`TwinCAT.Ads.dll` and bitness-matched `TcAdsNative\x86` / `TcAdsNative\x64` `TcAdsDll.dll`).
- **PCs without TwinCAT runtime installed**: ADS communication cannot work until you install the Beckhoff ADS routing component. Run **`Runtime\TC31-ADS-Setup.3.1.4024.71.exe`** and restart the PC if the installer asks you to. (PCs that already have TwinCAT runtime installed already have the router.) Beckhoff components are used under Beckhoff's own license terms.
- **Add an AMS route**: after the routing component is installed, configure an AMS route from this gateway PC to the target TwinCAT controller (and allow the corresponding route on the PLC side, as in standard TwinCAT ADS configuration) so ADS requests and replies can be routed between the local AMS NetId and the target AMS NetId. If the route is missing, connecting by target AMS NetId fails even when TCP port `851` is reachable.
- On **Devices**, select **Beckhoff TwinCAT 3**, enter the **target AMS NetId** (for example `192.168.0.10.1.1`, not just the plain IP) in **Address**, leave **Port** at `851`, and click **Connect**.

### 4. Ports to open on the firewall (for remote clients)

By default the four northbound services listen on **`127.0.0.1` (loopback only)** so local clients work out of the box. To accept connections from other computers on the network, open **Protocols**, pick the **concrete IP address of the host network card** in "Listen Endpoint" (do not use `127.0.0.1` or `0.0.0.0` for external access), and allow the port in Windows Firewall.

| Direction | Protocol | Default port |
| --- | --- | --- |
| Southbound (PLC) | EtherNet/IP / CIP (Omron NJ/NX, Rockwell ControlLogix, Inovance iFA Evolution) | `44818` |
| Southbound (PLC) | Siemens S7comm / S7comm+ (S7-300/400 and S7-1200/1500) | `102` |
| Southbound (PLC) | CODESYS V3 (TCP / UDP) | `11740` / UDP `1740` |
| Southbound (PLC) | Omron Sysmac Simulator (NexSocket) | `7000` |
| Southbound (PLC) | Beckhoff TwinCAT 3 ADS | `851` |
| Northbound (host) | OPC UA server | `4840` (endpoint `opc.tcp://<listen-ip>:4840/ShenLink`) |
| Northbound (host) | MQTT broker (embedded in gateway, MQTT 3.1 / 3.1.1 / 5.0) | `1883` |
| Northbound (host) | Modbus TCP slave (Unit ID `1` by default) | `5020` |
| Northbound (host) | WebSocket (`/ws`) and WebSocket Secure (`wss`) | `8085` and `8443` (TLS) |

---

## Quick start and usage

Getting from unpacking to the first tag value on a host system takes five steps.

### Step 1 — Start the console and switch language

Run `ShenLink.GUI.exe`. The language drop-down in the top-right corner switches between **简体中文** and **English** immediately. The left navigation has six pages: **Overview**, **Devices**, **Tags**, **Protocols**, **Logs** and **License**.

Before importing a certificate, the License page shows **Trial**: up to 10 tags per driver instance, 30 minutes of run time, 1 simultaneous instance and no IO table export. If you already have an `App.license` file for this PC, you can place it next to `ShenLink.GUI.exe` or import it on the License page (see [Licensing](#licensing)).

### Step 2 — Connect to the PLC (Devices page)

1. Open **Devices** on the left.
2. Choose the **Device Brand**, enter the PLC IP address in **Address** and leave **Port** at its brand default (or `0` / blank for default). For Beckhoff ADS, the address field takes the target **AMS NetId**.
3. Adjust **Poll Interval (ms)** if needed (default `100` ms) and click **Connect**.
4. Configure the symbol source for brands that need offline project files:

| Brand | Default port | Symbol source / special parameters |
| --- | --- | --- |
| Omron NJ/NX (EtherNet/IP) | `44818` | Online symbol browsing, or offline `.smc2` project |
| Rockwell ControlLogix / CompactLogix (EtherNet/IP) | `44818` | Online symbol browsing, or offline `.acd` project; slot number parameter |
| Inovance iFA Evolution (EtherNet/IP) | `44818` | Requires the symbol table XML exported from the iFA project (no online upload) |
| Siemens S7-300/400 (S7comm) | `102` | Offline `.s7p` project or manual absolute address list; rack/slot |
| Siemens S7-1200/1500 (S7comm+) | `102` | Online symbol browsing, optional user/password and TLS; offline `.ap1*`/`.ap2*`/`.zap1*`/`.zap2*` project |
| CODESYS V3 (TCP / UDP) | `11740` / `1740` | Online symbol browsing, or offline symbol XML; TCP or UDP transport |
| Omron Sysmac Simulator (NexSocket) | `7000` | Requires offline `.smc2` project to build the tag tree |
| Beckhoff TwinCAT 3 (ADS) | `851` | Address = target AMS NetId; requires ADS routing component and AMS route (see above); optional offline `.tpy` for fast tree building, or online scan |

![Devices page: connection parameters and brand selection](assets/en_devices.png)

*Devices page: choose a brand, enter address and port, connect and scan tags.*

> **One PLC per instance**: One gateway instance connects to one southbound PLC at a time. Connecting several PLCs requires deploying one gateway instance per PLC and a full license with a higher simultaneous-instance allowance.

### Step 3 — Scan and pick the tags to acquire

Click **Scan Tags**. The gateway fetches only the root of the PLC symbol tree first and opens the **variable selection window**:

- Tick the nodes you need in the left tree. Only ticked subtrees are expanded in the background, and their variables appear in the right table. Unticking removes them completely.
- You can untick individual child nodes under a ticked parent, or use the search box to find tags quickly.
- Click **Apply** in the selection window and then **Apply** on the Devices page to put the points into the acquisition plan.

![Variable selection window](assets/en_tagfilter_picked.png)

*Variable selection window: tick nodes on the left to resolve only the subtrees you actually need.*

### Step 4 — Configure northbound forwarding (Protocols page)

Open **Protocols**, tick the protocols you want and click **Apply**:

| Protocol | How host systems connect | Notes |
| --- | --- | --- |
| **OPC UA Server** | `opc.tcp://<listen-ip>:4840/ShenLink`, namespace `ns=2` (`urn:shenlink:gateway`) | Anonymous, username/password or certificate tokens; Sign & Encrypt security policies configurable under **Certificates and security**. Supports read/write and subscriptions |
| **MQTT Server** | Connect as MQTT client to `<listen-ip>:1883`; default topic `shenlink/{device}/{tag}` | The gateway **is** the MQTT broker — no external broker required. UTF-8 JSON payload with value, quality, timestamps and sequence number; QoS 0/1/2 and username/password supported |
| **Modbus TCP Slave** | Connect Modbus master to `<listen-ip>:5020`, Unit ID `1` by default | Booleans map to coils/discrete inputs; numeric tags map to holding/input registers (big-endian). Supports read and write function codes `0x01`–`0x06`, `0x0F`, `0x10` |
| **WebSocket** | `ws://<listen-ip>:8085/ws` (or `wss://<listen-ip>:8443/ws` after TLS setup) | JSON text commands `subscribe`, `unsubscribe`, `read`, `write`, `paths`, `ping`; server pushes `change` frames with value, quality and timestamp |

![Protocols page](assets/en_protocols.png)

*Protocols page: enable OPC UA, MQTT, Modbus TCP and WebSocket and apply listen settings.*

> **MQTT note**: MQTT is a publish channel from the gateway to subscribers (publishing back to the same topic is counted, not written to the PLC). For downstream write-back from host systems, use OPC UA, Modbus TCP or WebSocket.

### Step 5 — Start acquisition and verify on Overview and Tags

1. Click **Start** on the top-right bar.
2. On **Overview**, check that **Device State** is `Connected` and **Acquisition Cycles** and **Published Changes** keep increasing.

![Overview page](assets/en_overview.png)

*Overview page: live device state, tag count, acquisition cycles and northbound statistics.*

3. Open **Tags** to inspect live values, quality and timestamps, filter tags, tune per-tag acquisition mode/period/deadband, or write values back to the PLC.

![Tags page](assets/en_tags.png)

*Tags page: live values with per-tag acquisition tuning and value writing.*

4. Use **Logs** to check connection, tag scan and protocol status. If a northbound listener fails to bind (for example port `4840` or `1883` is occupied by another vendor's service), an `ERROR` line with the reason appears here.

![Logs page](assets/en_logs.png)

*Logs page: filterable runtime log stream for diagnosing connection and port issues.*

---

## Licensing

- **Trial mode** (no valid `App.license` for this PC): up to **10 tags per driver**, **30 minutes** of run time, **1 simultaneous instance**, **no IO table export**.
- **Full license (`App.license`)**: issued per machine and bound to that PC's motherboard, CPU and network adapter MAC. Tag limit, run minutes and simultaneous instance count are defined by the certificate parameters (`0` means unlimited); copying `App.license` to another computer falls back to trial.
- **How to get a full license**:
  1. On the **License** page, click **Copy machine code**.
  2. Email the machine code to **<shenxiaosong@outlook.com>** together with your required parameters: max tags per driver, run minutes (`0` = unlimited), simultaneous instances (`0` = unlimited), and whether IO table export is allowed.
  3. When you receive `App.license`, either click **Import license file...** on the License page and select it (it takes effect immediately), or close the program, place `App.license` next to `ShenLink.GUI.exe` and start again.

![License page](assets/en_license.png)

*License page: license mode, machine code and import entry point (machine code is a sample value; the limits shown in the screenshot come from an example test certificate).*

---

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| `ShenLink.GUI.exe` does not start / runtime prompt appears | Run `Runtime\NDP472-KB4054530-x86-x64-AllOS-ENU.exe` to install .NET Framework 4.7.2. |
| CHM opens with "Navigation to the webpage was canceled" | Right-click CHM -> Properties -> tick **Unblock** -> OK; open it from a local extracted folder. |
| PLC connection fails | Verify network reachability to the PLC port (e.g. `44818` / `102`), check port and credentials (or AMS NetId and route for Beckhoff ADS), and inspect **Logs**. |
| Beckhoff ADS fails on a PC without TwinCAT | Run `Runtime\TC31-ADS-Setup.3.1.4024.71.exe` to install the ADS routing component, add an AMS route between this PC and the PLC, and enter the target AMS NetId (not only the IP) in Address. |
| Northbound status shows start failure | Port is occupied by another service on this PC (common for `4840` and `1883`). Change the listen port on the Protocols page, click Apply, and check Logs. |
| Remote OPC UA / MQTT / Modbus / WebSocket client cannot connect | Northbound listen endpoint defaults to `127.0.0.1`. On Protocols, set Listen Endpoint to the host's concrete network-card IP, click Apply, and open the port in Windows Firewall. |
| Modbus client times out with no exception response | Check Unit ID (default `1`); requests with a mismatched Unit ID are ignored. Also use `0x10` (write multiple registers) for tags wider than 16 bits. |
| Second gateway window pops up "ShenLink License Notice" and closes | Trial allows 1 simultaneous instance. Close the other instance or use a license with a higher instance allowance. |
| "Import failed: this license is bound to a different computer" | `App.license` must be issued for this PC's machine code. Request a certificate for the machine code shown on this PC. |
| Import succeeded for this session, but not saved after restart | The program folder is not writable (for example under `Program Files`). Move the gateway folder to a writable directory or copy `App.license` next to the EXE manually. |
| Settings are not kept after restart | Ensure `%APPDATA%\ShenLink\` is writable by the current user. |
| Startup reports program integrity check failure | Core program files were replaced or damaged. Re-extract the full official release ZIP into a clean folder instead of mixing individual DLLs from different packages. |
| Trial run time expired | Acquisition stops automatically and connected PLCs are disconnected. Import a full license for this PC on the License page to resume. |

Known limits of this version: one PLC per gateway instance; OPC UA has no history/event/method support and a 100-session cap; MQTT has no TLS; only S7comm+ supports native subscription (other brands acquire by polling).

---

## Third-party notices and support

Third-party open-source and proprietary runtime components are listed in `THIRD-PARTY-NOTICES.txt` in the release package (also available in this repository as [`THIRD-PARTY-NOTICES`](THIRD-PARTY-NOTICES)).

For full parameter reference, protocol details and advanced configuration, read the PDF manuals or open the CHM help files included in `Help\` of the release package.

License requests and technical support: **<shenxiaosong@outlook.com>**
