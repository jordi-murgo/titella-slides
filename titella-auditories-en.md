---
marp: true
theme: default
size: 16:9
paginate: true
title: Titella KVM · when your keyboard is software
description: Makers Lleida talk about ESP32-S3, USB and automating authorized audits.
lang: en
footer: Titella KVM · Makers Lleida
---

<style>
:root {
  --color-background: #F4F6F9;
  --color-surface: #FFFFFF;
  --color-foreground: #465462;
  --color-heading: #001326;
  --color-accent: #006BD6;
  --color-accent-mid: #5199E2;
  --color-border: #DDE0E5;
  --color-muted: #465462;
  --color-soft-blue: #DDE9F6;
  --color-soft-orange: #F5EBE7;
  --color-soft-turquoise: #DDF4F6;
}
section {
  background: var(--color-background);
  color: var(--color-foreground);
  font-family: "Inter", "Helvetica Neue", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  font-weight: 400;
  font-size: 25px;
  line-height: 1.36;
  padding: 46px 56px 56px;
  align-content: start;
}
h1, h2, h3 {
  color: var(--color-heading);
  font-weight: 600;
  letter-spacing: -0.015em;
}
h1 { font-size: 62px; line-height: 1.1; margin: 0 0 22px; }
h2 { font-size: 38px; line-height: 1.16; margin: 0 0 24px; padding-bottom: 12px; border-bottom: 1.5px solid var(--color-border); }
h3 { font-size: 27px; line-height: 1.24; }
p { margin: 12px 0; }
strong { color: var(--color-heading); font-weight: 600; }
em { font-style: normal; font-weight: 600; color: var(--color-heading); }
code { color: var(--color-heading); background: var(--color-soft-blue); padding: 2px 7px; font-size: .86em; border-radius: 2px; }
ul { list-style: none; padding-left: 26px; margin: 12px 0; }
ul > li { position: relative; margin: 12px 0; }
ul > li::before {
  content: "";
  position: absolute;
  left: -22px;
  top: 0.48em;
  width: 8px;
  height: 8px;
  background: var(--color-accent);
}
ol { padding-left: 28px; margin: 12px 0; }
ol > li { margin: 12px 0; }
ol > li::marker { color: var(--color-heading); font-weight: 600; }
footer, section::after {
  color: var(--color-muted);
  font-size: 14px;
  font-weight: 400;
}
.kicker {
  font-size: 15px !important;
  font-weight: 600;
  color: var(--color-accent);
  letter-spacing: .06em;
  text-transform: uppercase;
  margin: 0 0 6px !important;
  display: flex;
  align-items: center;
  gap: 8px;
}
.kicker::before {
  content: "";
  display: inline-block;
  width: 9px;
  height: 9px;
  background: var(--color-accent);
}
section.lead {
  background: linear-gradient(135deg, #001326 0%, #00264d 65%, #213E7F 100%);
  color: #FFFFFF;
  align-content: safe center;
}
section.lead h1 { color: #FFFFFF; }
section.lead p { max-width: 980px; font-size: 29px; color: #DDE9F6; }
section.lead strong { color: #74EDE9; }
section.lead code { background: rgba(221, 233, 246, 0.14); color: #FFFFFF; border: 1px solid rgba(163, 200, 237, 0.35); }
section.lead footer, section.lead::after { color: #AEB5BD; }
section.cover {
  background: #04243D;
  color: #FFFFFF;
  padding: 48px 46px 58px 56px;
  align-content: safe center;
  text-align: left;
}
section.cover h1 { color: #FFFFFF; font-size: 62px; }
section.cover p { font-size: 27px; color: #DDE9F6; }
section.cover strong, section.cover .eyebrow { color: #74EDE9; }
section.cover footer { color: #AEB5BD; }
.eyebrow { font-size: 16px !important; font-weight: 600; color: #74EDE9; letter-spacing: .1em; text-transform: uppercase; }
.small {
  color: var(--color-foreground);
  background: var(--color-soft-blue);
  padding: 10px 16px;
  font-size: 19px;
  line-height: 1.32;
  margin-top: 16px !important;
  border-left: 4px solid var(--color-accent);
}
.callout { border-left: 4px solid var(--color-accent); padding: 10px 18px; background: var(--color-soft-blue); margin-top: 18px; font-size: 21px; color: var(--color-heading); }
table {
  display: table;
  width: 100%;
  font-size: 21px;
  border-collapse: collapse;
  background: var(--color-surface);
}
th, td {
  padding: 10px 14px;
  border: 1.5px solid #FFFFFF;
  color: var(--color-foreground);
}
th {
  background: var(--color-soft-blue);
  color: var(--color-heading);
  font-weight: 600;
}
tbody tr:nth-child(odd) td { background: var(--color-surface); }
tbody tr:nth-child(even) td { background: #F8FAFC; }
tbody tr:has(> td:first-child > strong:first-child) td { background: var(--color-soft-turquoise); color: var(--color-heading); }
section.compact { font-size: 23px; }
section.compact table { font-size: 20px; }
section.diagram p:has(img) {
  text-align: center;
  margin: 6px 0;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  padding: 12px 16px;
}
section.diagram img { max-width: 100%; max-height: 360px; object-fit: contain; }
section.hardware { display: grid; grid-template-columns: minmax(0, 1fr) 220px; column-gap: 36px; }
section.hardware .kicker, section.hardware h2, section.hardware .small { grid-column: 1 / -1; }
section.hardware > ul { grid-column: 1; grid-row: 3; margin: 0; }
section.hardware > p:has(img) {
  grid-column: 2;
  grid-row: 3;
  align-self: center;
  justify-self: center;
  margin: 0;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  padding: 10px;
}
section.hardware img { display: block; object-fit: contain; }
section.qr-channel { font-size: 21px; line-height: 1.23; padding: 32px 42px 42px; }
section.qr-channel h2 { font-size: 33px; margin-bottom: 12px; padding-bottom: 8px; }
section.qr-channel ul { padding-left: 23px; margin: 8px 0; }
section.qr-channel ul > li { margin: 9px 0; }
section.qr-channel .small { font-size: 16px; padding: 8px 12px; margin-top: 12px !important; }
section.annex { font-size: 23px; }
</style>

<!-- _class: lead cover -->
<!-- _paginate: false -->
<!-- _backgroundColor: '#04243D' -->

![bg right:56% contain](imatges/titella-kvm-portada.png)

<p class="eyebrow">Makers Lleida · hardware + security + AI</p>

# Titella KVM

An ESP32-S3 over USB that acts as a keyboard, a mouse and a data link, **driven by an AI agent**.

<!--
01 · 1 min. Open with the question: what does auditing a machine mean, and how do we prove its hardening actually works?
The cover shows the board up front; explain its role after the examples, the flow and the cost.
Full script and sources in guio-ponent-en.md. The last three slides are annexes.
-->

---

<!-- _class: diagram -->

<p class="kicker">01 · Audit methodology</p>

## Auditing is not running a scanner

![w:1150 h:390](diagrames/cicle-auditoria-en.svg)

The report does not close the loop: every finding goes back to the requirement or the hardening, and is then tested again.

<!--
02 · 2 min. On the left, Endpoint Security / IT Security: requirements,
hardening and remediation. On the right, red team: checklist, verification and report.
Hardening is challenged; findings go back to the team that must remediate them.
If a requirement is unworkable or ambiguous, it is reviewed formally; it is never lowered to make a control pass.
-->

---

<p class="kicker">01 · Audit methodology</p>

## Example 1: application execution control

The requirement says a standard user may only run authorized binaries and libraries (AppLocker / WDAC).

1. **Positive case:** we run a permitted application and confirm it starts normally.
2. **Negative case:** we try an `.exe` or a `.dll` that is not on the list (compiled for the test) and confirm both are blocked.
3. **Log attribution:** we check the block event in Event Viewer to confirm which rule acted.

<p class="small">If the binary fails because a dependency is missing or the runtime does not match, the test does not prove that the policy blocked it.</p>

<!--
03 · 1.5 min. A conceptual example, not a client result. Compare an authorized program
with an unauthorized one, within the agreed scope. Explain how the log
lets you attribute the block to the policy. A startup error is not a passed test.

If someone asks what these are: AppLocker is the classic Windows application control,
with rules by path, publisher or hash, enforced by the AppIDSvc service in user mode; if
that service is not running, the policy is not applied. WDAC builds code control into
the kernel: Code Integrity enforces the policy, there is no service to stop, and it supports
audit mode. The logs are Microsoft-Windows-AppLocker/EXE and DLL (8003
block, 8004 allow) and Microsoft-Windows-CodeIntegrity/Operational (3077 block,
3076 audit).
-->

---

<p class="kicker">01 · Audit methodology</p>

## Example 2: blocking USB storage (but not the keyboard)

- **Requirement:** prevent reading from and writing to removable USB storage (`USBSTOR`).
- **Test:** we plug in a USB stick, read the applied policy from the registry and try to read a file on it.
- **Evidence:** the device enumerates on the USB bus, the system refuses to mount it, and the event is recorded.
- **The key nuance:** the policy blocks the *Mass Storage* class, yet the machine still accepts a **USB keyboard (HID)**.

<p class="small">That separation by USB class is what lets an ESP32-S3 drive the machine from the outside.</p>

<!--
04 · 2 min. A method example, with no output or real data from any client.
A disk that fails to appear does not prove a block; a read denied by policy
does not either. Separate USB storage from a HID keyboard: blocking a stick does not
mean blocking every USB class. Bring this contrast back when presenting the ESP32-S3.
-->

---

<p class="kicker">01 · Audit methodology</p>

## How we work in the red team phase

1. **Preparation** — scope, test account and stop conditions.
2. **Reconnaissance** — users, permissions and configuration we can see from the machine.
3. **Verification** — we prove each control behaves as the policy says.
4. **Privilege escalation** — we check whether permissions can be gained inside the authorized scope.
5. **Evidence** — we keep commands, output, screenshots and exact timestamps.
6. **Report** — what fails, why it fails and how to fix it.

<p class="small">Here “red team” means verifying the machine's hardening from the inside, not attacking the whole organization.</p>

<!--
05 · 2 min. After reconnaissance, verify the controls and then test
privilege escalation. Authorized tests only, with stop conditions, and never disable defenses.
Keep failed attempts and errors. A denied query does not prove a protection.
-->

---

<!-- _class: compact -->

<p class="kicker">01 · Audit methodology</p>

## What does doing it by hand cost?

| Phase (example with 60 local controls) | Hours | What automation does |
|---|---:|---|
| Preparation | 1 | Load already validated test scripts |
| Reconnaissance | 2 | List users, groups, services and policies |
| Verification | 14 | Run the checks and collect the answers |
| Privilege escalation | 5 | Run the authorized escalation tests |
| Evidence | 3 | Store screenshots, output and hashes with one ID each |
| Report | 5 | Draft the report with a reference per test |
| **Estimated total** | **30** | **Less mechanical work; judgement stays human** |

<p class="small">Planning estimate (includes a +25% margin). It does not count waiting time, remediation or network tests.</p>

<!--
06 · 2 min. A planning scenario of 60 controls with a 25% margin, not measured hours.
Preparation and reconnaissance: 3 h in total, split into 1 h and 2 h.
Verification: 14 h; privilege escalation: 5 h; evidence: 3 h; report: 5 h.
Total: 30 h. From here, raise how to automate the work without losing human judgement.
-->

---

<p class="kicker">02 · Isolation and the physical bridge</p>

## What if the audited machine has no access to an AI?

- On a hardened machine we cannot install our own tools or open connections to a cloud AI.
- But the machine always has **video output** and **USB ports**.
- We put the AI agent and the MCP server on **the master machine**, outside the audited one.
- If the captures contain sensitive data, the master uses a **local model** inside the authorized perimeter.

<!--
07 · 1.5 min. USB is not an exception to the information policy. A commercial model is
allowed only if the processing is authorized. “No network at the target”
does not mean “no network anywhere”: the controller may need one. The demo
can be local, but never promise offline operation of a remote model.
-->

---

<!-- _class: diagram -->

<p class="kicker">02 · Isolation and the physical bridge</p>

## Connecting without installing anything: video + USB

![w:1090 h:360](diagrames/camins-fisics-en.svg)

Commands go in over USB through the ESP32-S3; the screen image comes back to the master through an HDMI capture device.

<!--
08 · 1.5 min. Follow the real cable path. UART on the controller
side, native USB at the target for keyboard, mouse and data. HDMI leaves the target
and enters an HDMI-to-USB capture device attached to the master. In this setup
pre-OS video must not be taken for granted.
-->

---

<!-- _class: hardware -->

<p class="kicker">03 · Hardware and architecture</p>

## Why an ESP32-S3?

![h:380 ESP32-S3 development board](imatges/esp32-s3.png)

- **Xtensa LX7 CPU:** 2 × 32-bit cores at 240 MHz, 512 KB of SRAM and 8 MB of PSRAM.
- **Native USB-OTG (TinyUSB):** keyboard and mouse (HID), serial port (CDC) and webcam (UVC) are live; **audio in and out are in preparation**.
- **Two USB-C ports on the board:** one for the master's UART (2 Mbaud) and one for the slave-facing native USB.
- **Built-in Wi-Fi:** optional SoftAP/TCP mode in the firmware; the demo uses a UART cable.
- **Bluetooth Low Energy (BLE):** a future alternative to the USB cable for HID control; it requires pairing.

<p class="small">The ESP32-S3 USB is Full Speed (12 Mbit/s): enough for control and data, but it cannot capture HDMI.</p>

<!--
09 · 1.5 min. Distinguish the fixed USB-Serial/JTAG from the programmable USB-OTG.
In the current firmware HID, CDC and UVC work; audio in and out
are in preparation, not an available USB Audio interface. Wi-Fi provides
SoftAP/TCP; BLE would be a future HID control path, not a replacement for CDC or UVC.
-->

---

<!-- _class: diagram -->

<p class="kicker">03 · Hardware and architecture</p>

## Architecture: from the AI model to the audited machine

![w:1150 h:390](diagrames/arquitectura-en.svg)

<p class="small">Three independent repositories: <code>titella-mcp-server</code> (master), <code>titella-esp32</code> (firmware) and <code>titella-slave</code> (agents).</p>

<!--
10 · 2 min. Harness: context, model, permissions and the tool loop. MCP: procedures,
tools and distribution of the payloads produced by the slave repo. Firmware: runs
HID locally and routes the other channels. Agent: services in the target's runtime.
HDMI capture is a separate return path already explained; it goes through neither the agent nor the ESP32.
-->

---

<!-- _class: compact -->

<p class="kicker">03 · Hardware and architecture</p>

## USB channels between master and slave

| Channel | Direction | What it is for | What to watch out for |
|---|---|---|---|
| HID keyboard | Master → Slave | Typing text and shortcuts | Active layout (`es_ES` / `en_US`), focus and speed |
| HID mouse | Master → Slave | Moving the cursor and clicking | Screen resolution and coordinates |
| HID data (IO) | Master ⇄ Slave | Exchanging frames with the agent | 64 B packets, ACK and runtime support |
| CDC-ACM (serial) | Master ⇄ Slave | Sending the payload and running commands | Free COM port and system policies |

<p class="small">The physical link between the master and the ESP32-S3 is a UART at 2 Mbaud (200 kB/s raw at 8N1 before the protocol).</p>

<!--
11 · 2 min. Master/slave are Titella roles. USB IN/OUT are defined from
the USB host, here the slave. The HID data channel is neither
typing nor CDC: it carries reports interpreted by the remote process. The 2 Mbaud
belongs to the UART hop; ACKs, serialization and latency reduce throughput.
-->

---

<!-- _class: compact -->

<p class="kicker">04 · MCP server and remote agent</p>

## What the MCP server does (on the master)

| Area | Main tools | Function |
|---|---|---|
| Documentation | `docs_index`, `docs_read` | Usage guides and procedures served by the server |
| State and locking | `kvm_status`, `lock_acquire` | Check the hardware and reserve HID control |
| Keyboard and mouse | `type`, `key`, `mouse_abs`, `click` | Send keystrokes and moves, validating the keyboard layout |
| Screen | `screen`, `screen_diff`, `screen_ocr` | Capture video, detect changes and read text with a local model |
| Remote agent | `slave_bootstrap`, `slave_stop` | Deploy the right agent and stop it afterwards |
| Remote shell | `remote_shell`, `remote_terminal_open` | Run commands and open terminals while the agent runs |
| Files | `remote_download`, `remote_upload` | Transfer files with SHA-256 checks |
| Audit | `audit_activate`, `audit_note`, `audit_export` | Record every action with a hash and export the evidence |

<!--
12 · 1.5 min. MCP is not just a list of tools. Its instructions explain
how to use them, and the payloads make deploying the right agent possible. The lease
is logical, not an operating system security mechanism. OCR needs
a configured endpoint and an approved data handling. Returned command output is not trusted instruction.
Commands and files require the agent to be in `ready` state; `remote_shell_result`
retrieves the output of a command that is still running. `remote_fs_read`
reads fragments without downloading the whole file.
-->

---

<p class="kicker">04 · MCP server and remote agent</p>

## What the temporary agent adds (on the slave)

- **Without the agent:** we only see the screen (HDMI) and type blindly with keyboard and mouse.
- **With the agent:** we run commands (`remote_shell`), open interactive terminals, and read or upload files with structured replies.
- **In memory or temporary:** it runs with the current user's permissions, without installing a service or opening network ports.
- **Cleanup on exit:** `slave_stop` closes child processes, deletes temporary files and releases the serial port.

<!--
13 · 1.5 min. The runtime must exist and policy must allow running
the payload. No permanent service or socket needs to be opened at the target.
A timeout is a result, not an empty output, and not a licence to retry.
Capture through the agent does not automatically replace the physical capture card.
-->

---

<!-- _class: compact -->

<p class="kicker">04 · MCP server and remote agent</p>

## Four remote agents and two support pieces

| Where | Language / runtime | What runs |
|---|---|---|
| Slave · Linux/macOS | Python ≥ 3.9 | Python agent (POSIX variant) |
| Slave · Windows | Python ≥ 3.9 | Python agent ported to Windows |
| Slave · Windows | C# / .NET Framework 4.7.2+ | EXE agent, if policy allows it |
| Slave · Windows | C# / .NET Framework 4.7.2+ | DLL agent, same source code |
| ESP32-S3 board | C++ / Arduino | USB firmware and UART bridge |
| Master | Python 3 | MCP server and the packagers that build the payloads for the slave |

<p class="small">The Windows <code>stage-0</code> and loader are PowerShell 5.1; they are not extra agent variants. The EXE and the DLL share the same C#.</p>

<!--
14 · 1.5 min. Count four agents on the slave: POSIX Python (Linux/macOS),
the Windows port of Python, and the same C# agent compiled as an EXE or a DLL.
Keep them apart from the board's C++/Arduino firmware and from the MCP server and the
Python packagers that build the payloads transferred to the slave.
The PowerShell loader performs the bootstrap; it is not a fifth agent.
-->

---

<!-- _class: diagram compact -->

<p class="kicker">04 · MCP server and remote agent</p>

## How does the agent reach the audited machine?

![w:1150 h:280](diagrames/bootstrap-en.svg)

<p class="callout">We do not type the whole agent: only the start is short. The large pieces arrive over USB and their integrity is checked before they run.</p>

<!--
15 · 1.5 min. Explain three pieces: a short typed start, a transferred
loader and the temporary agent. The reason is to avoid typing the whole payload;
the loader checks integrity before starting the agent.
Keep frame sizes, report names and handover details for the questions.
-->

---

<p class="kicker">05 · Evidence, limits and demo</p>

## How evidence is recorded for the report

1. **Explicit activation (`audit_activate`):** an audit archive is opened before the tests begin.
2. **Automatic capture:** every command, terminal output and screenshot is stored with a UTC timestamp and a SHA-256 hash.
3. **Operator notes (`audit_note`):** we link evidence IDs to the control being verified.
4. **Export (`audit_export`):** we package the selected evidence to write the report and produce the PDF/Word file.

<p class="small">If an operation fails or a control cannot be read, the error is recorded as evidence too.</p>

<!--
16 · 1.5 min. Originals may hold sensitive information and an export
does not anonymize them automatically. The manifest provides hashes and completeness, but not
a signature that protects the whole archive from being rewritten. The report and the
PDF/Word conversion use external tools; they are not a native MCP feature.
-->

---

<p class="kicker">05 · Evidence, limits and demo</p>

## Real limits and security considerations

- **For the defender:** a USB port open to keyboards (HID) and serial ports (CDC) is a programmable input surface.
- **Forensic footprint:** an ephemeral agent that deletes its own files is still visible to an EDR and to system logs.
- **Cleartext protocol:** data between the master and the slave travels unencrypted.
- **Authorized use:** the tool does not bypass permissions on its own; it reproduces tests inside an agreed audit.

<!--
17 · 1 min. Restate the programme sentence precisely: HID/capture do not
need the agent; shell and files do. Cleanup removes our own temporaries when
it works, not the system logs or every forensic trace. Safe stop,
temporary cleanup, release the lease and deactivate recording at the end.
-->

---

<!-- _class: qr-channel -->

![bg right:40% contain](imatges/qr-color-real.png)

<p class="kicker">05 · Evidence, limits and demo</p>

## Covert channels: image and sound

- **Video in · Master → Slave:** UVC webcam with generated frames; sender still pending.
- **Video out · Slave → Master:** chromatic QR on screen; HDMI capture works, decoding still pending.
- **Audio in · Master → Slave:** data in an input signal; interface and codec still pending.
- **Audio out · Slave → Master:** data in an output signal; capture and codec still pending.

<p class="small">Real chromatic QR: 16 colours = up to 4 colour bits per module. Transfer over the video channel has not been validated yet.</p>

<!--
18 · 1 min. The UVC webcam injects images towards the slave: it does not capture its screen.
The return path uses the screen and the HDMI capture device, not the webcam
in reverse. The chromatic QR supplied is real, but showing it as an image
does not prove transfer over the channel: integration and automatic reading
have not been validated. Up to 4 colour bits per module is not measured throughput.
Audio in/out are two further possible channels, not yet implemented in the firmware.
Do not promise either channel in the demo; UVC only enumerates and emits a
fixed frame until a sender exists and has been tested.
-->

---

<p class="kicker">05 · Evidence, limits and demo</p>

## Live demo (6 minutes)

1. **Physical connection:** we plug in the ESP32-S3 and confirm the machine detects a keyboard, a mouse, a serial port and a webcam.
2. **View and basic control:** we capture the screen over HDMI and type text over HID with no agent installed.
3. **Deployment (`slave_bootstrap`):** we confirm the keyboard layout, inject the agent over the serial channel and wait for the `ready` state.
4. **Verification with evidence:** we run a security query, record the proof with `audit_note` and stop the agent (`slave_stop`).

<p class="small">Run on a lab laptop, without elevating privileges and without touching the system's defenses.</p>

<!--
19 · 6 min. Detailed plan and pass criteria in guio-ponent-en.md. Show
HID without an agent first, then contrast the temporary deployment. Show one evidence ID
and its note. The webcam needs a prepared sender; this slide describes the script,
it does not certify that the rig has been rehearsed today.
-->

---

<!-- _class: lead -->

<!-- _backgroundColor: '#001326' -->

<p class="eyebrow">Makers Lleida · conclusion</p>

# When your keyboard<br>is software

An ESP32-S3, an HDMI capture device and an MCP server<br>to automate machine audits traceably.

`titella-esp32` · `titella-mcp-server` · `titella-slave`

**Questions?**

<!--
20 · 0.5 min. Close without a new feature list. Planned length of the main
section: 35 minutes, including 6 for the demo; questions afterwards. The next three
annex slides are supporting material and are not part of the talk time.
-->

---

<!-- _class: annex compact -->

<p class="kicker">Annex</p>

## Annex · Video and audio: what works and what is experimental

| Channel | Direction | Current state | Conditions of use |
|---|---|---|---|
| HDMI → capture device | Slave → Master | Works (capture on demand) | Active video signal on the slave |
| Emulated UVC webcam | Master → Slave | Works in the firmware (320×240 MJPEG, 2 fps) | The master-side sender is still missing |
| Audio to the slave | Master → Slave | In preparation (not implemented in firmware) | Useful for audible confirmations (beeps) |
| Audio from the slave | Slave → Master | In preparation (not implemented in firmware) | Would depend on microphone/loopback and permissions |

<p class="small">In remote sessions (RDP or Citrix), video and audio redirection depends on how the client is configured.</p>

<!--
Annex, outside the talk time. Conceptual audio uses: a beep as confirmation, or data
encoded with a specific codec. Neither the codec nor a USB Audio interface is
promised as a current Titella feature. RDP/Citrix may redirect channels
differently: do not promise a webcam or microphone at the final target. Do not invent percentages.
-->

---

<!-- _class: annex -->

<p class="kicker">Annex</p>

## Annex · summary for the programme

Titella is a KVM on an ESP32-S3 that identifies over USB as a keyboard, a mouse, a serial port and a webcam. Combined with an HDMI capture device and an MCP server, it lets an AI agent operate a computer during a security audit: it reads the screen, types through the keyboard, and deploys a temporary agent to run checks without installing a permanent service or opening network ports.

In the talk we look at how the tool fits the real audit cycle (requirements, hardening, checklist, red team verification and report), why the ESP32-S3 lets us separate the control machine from the audited one, how the two-phase bootstrap works, and which technical and detection limits this approach has.

<!--
Annex, outside the talk time. Adjusted version of the proposal: no universality,
no zero-trace claim, and no confusion between the input camera and the HDMI output capture.
-->

---

<!-- _class: annex -->

<p class="kicker">Annex</p>

## Annex · repositories and references

- **`titella-esp32`** — ESP32-S3 firmware (TinyUSB HID, CDC-ACM, UVC and a 2 Mbaud UART bridge).
- **`titella-mcp-server`** — Python MCP server: HID control, screen capture, local OCR and the evidence archive.
- **`titella-slave`** — Temporary agents in Python (POSIX / Windows) and C#/.NET (EXE and in-memory DLL).
- **Speaker script (`guio-ponent-en.md`)** — Detailed timing, demo sequence and source references.

<!--
Annex, outside the talk time. See guio-ponent-en.md for exact locators,
timing, demo script, verification limits and regeneration commands.
-->
