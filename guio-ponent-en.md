# Titella KVM · presenter guide

Talk in English for Makers Lleida. Intermediate audience: makers, security, electronics and programming. **35 minutes, with 6 minutes of demo; questions separate.** The three annex slides are not part of the main time.

## Timing

| Slide | Idea | Minutes |
|---|---|---:|
| 1 | Opening question: what auditing is and how we check hardening | 1 |
| 2 | Complete audit cycle and the return on remediation | 2 |
| 3 | Example: allowed program, blocked program and checking the reason | 1.5 |
| 4 | Methodological example: USB storage | 2 |
| 5 | Reconnaissance, local verification and privilege escalation | 2 |
| 6 | Estimated manual cost: 30 hours for 60 local controls | 2 |
| 7 | Machines with no connection to commercial AI | 1.5 |
| 8 | Two physical paths: USB actions and HDMI return | 1.5 |
| 9 | ESP32-S3: USB, UART, Wi-Fi and BLE | 1.5 |
| 10 | Harness, MCP, firmware and remote process | 2 |
| 11 | HID keyboard/mouse, IO and CDC-ACM | 2 |
| 12 | What the MCP contributes | 1.5 |
| 13 | What the agent contributes | 1.5 |
| 14 | Four remote agents and two support pieces | 1.5 |
| 15 | Brief start → loader → temporary agent | 1.5 |
| 16 | From operations to the report | 1.5 |
| 17 | The uncomfortable part: trust and footprint | 1 |
| 18 | Image and sound as conceptual covert channels | 1 |
| 19 | Demo with real hardware | 6 |
| 20 | Closing and questions | 0.5 |
| **Main total** | | **35** |

## Narrative thread and transitions

### From protection to contrast

"We have a document that says how a machine must be protected. Someone configures it. But how do we know that what the document says actually happens?"

Walk through requirements → hardening → checklist → red team verification → report → remediation. In the graphic, Endpoint Security / IT Security occupies the left (requirements, hardening and remediation) and the red team the right (checklist, verification and report). Remediating means correcting configuration or going back to the requirement/design through an approved decision; it is not changing the criterion to make a result fit. Afterwards it is verified again.

### From the examples to the flow and the cost

First, contrast the allowed program and the blocked one; then, the denied pendrive and the admitted HID keyboard. With the examples established, explain the six phases and how much it costs to verify them by hand.

Within the red team phase, follow this order: preparation → reconnaissance → control verification → privilege escalation → evidence → report. Privilege escalation is only tested when the scope authorizes it, without disabling defenses and with stop conditions.

Local adversarial verification is not a campaign over the whole domain. Scope and permissions are agreed beforehand. Compare one case that must be allowed with one that must be denied, whenever the requirement provides for it. Keep order, result, context, mechanism and limits. Do not accept a control as passing just because it could not be read.

The 60-control table is **a planning hypothesis**, not a record of hours or a benchmark:

- The upper end of the estimates is used with the 25% margin, rounded to whole hours. The margin is not applied again to the total.
- Preparation: 1 h. Reconnaissance: 2 h. The joint line item is rounded from 2.5 h to 3 h and split, without duplicating it.
- Verification: 14 h for the 60 local controls, a planning hypothesis and not observed time.
- Privilege escalation: 5 h of planning reserve, not a measured figure.
- Evidence: 3 h. Report and review: 5 h.
- Scenario total: 30 hours, without waits, remediation, central controls or long tests. The row order matches the six phases of slide 5.
- Do not attribute a percentage saving to Titella without a comparison of equivalent campaigns.

### From contrast to access

"Now imagine this machine cannot connect to a commercial AI or install an assistant. But it still has a screen and accepts peripherals."

The model and the harness can live on the control machine. This **does not authorize exporting data**. If captures or results cannot leave, use a local model or deterministic automation within the approved perimeter. A commercial AI on the controller still needs a connection: do not promise a fully offline demo in that case.

### From the connectors to the system

Show the board's two USB ports and the video cable. The controller's USB-UART bridge is not the USB-OTG port that enumerates before the target: that one carries keyboard, mouse and data. The capture card converts the target's HDMI output into a USB image for the master; it does not go through the ESP32-S3.

Peripheral capabilities do not guarantee that a policy, a remote desktop or an application admits them. The probability of success is **unknown without measurements**. To quantify it, fix OS, policies, permissions, transport and case; repeat it and publish successes/attempts, not an invented percentage per channel type.

The speeds on the slides come from configuration or descriptors:

- UART: 2,000,000 baud; at 8N1 that is 10 bits per byte, an arithmetic ceiling of 200,000 B/s before protocol overhead.
- S3 USB: Full Speed, 12 Mbit/s of bus, shared among the composite device's functions.
- HID data reports: 64 bytes in the stream; the protocol and ACKs consume a share.
- Emulated UVC: 320 × 240 descriptor, MJPEG at 2 fps; it is not a measurement of the image change rate from the controller.
- There is no measured useful throughput for CDC/HID or for an acoustic channel. Input and output audio is in preparation, not yet implemented in the firmware; BLE is a possible future alternative for HID control, not for all USB functions.

Slide 18 presents four possible directions, not four operational transports. Input video is the emulated UVC webcam, which today repeats a fixed JPEG because the sender on the master is missing. Output video returns over the slave's screen and the HDMI capture card: the chromatic QR provided is real, but its decoding over that channel and its integration with Titella have not been verified. With 16 colors, up to 4 bits of color per module can be represented before synchronization, error correction and video compression; this is not a throughput measurement. Input audio (master → slave) and output audio (slave → master) are proposed paths only: interface, codec and capture are still pending. Over RDP, do not assume webcam or audio redirection; it depends on the client and the session.

### From the tools and the three-piece bootstrap to the evidence

The harness keeps context and makes decisions within the permissions. The MCP offers instructions and tools and consumes payloads packaged by the slave repository. The firmware executes HID and routes channels. The agent provides remote services with the user's real permissions.

When the agent is in the `ready` state, `remote_shell` executes commands and `remote_terminal_open` opens an interactive session; `remote_download` pulls files from the slave to the master and `remote_upload` pushes them up, with SHA-256 verification. Without an agent, these tools are unavailable.

On slide 14, count the four agents separately: Python on Linux/macOS, the Python version ported to Windows, and C#/.NET on Windows in EXE and DLL form. The board firmware is C++/Arduino; the MCP server and the packagers are Python. EXE and DLL share source code; the PowerShell loader is not an additional agent.

On slide 15, explain only the three pieces and why the first step must be short. The following numbers and protocol names are context for questions, not content to project.

**Why the bootstrap is three pieces (and steps 1–3 prepare the first):**
- This split comes from the HID transport and the typed-text limit, not from the agent being a DLL:
  1. **Initial PowerShell line:** a small launcher that accumulates short lines (200 characters per frame) up to the `END` marker, Base64-decodes, decompresses and executes. This avoids the 254-character truncation of `[Console]::ReadLine()` on interactive Windows consoles.
  2. **Steps 2–3 (`stage-0` typed over HID):** at most **3,328 characters** (at 8 ms/character). It contains only the 4 minimal P/Invokes to find the ESP32 (`Get-PnpDevice`) and read the **Mailbox `0x11`** through 64 B HID Feature reports (**44 B usable**, `SET` selects the offset and `GET` returns the block, 4 attempts, 30 s).
  3. **Step 4 (`Loading loader …`):** the `stage-0` downloads over USB the full loader (`windows.ps1.tmpl`) and the runtime's single HID transport file (`HidByteStream.cs` or `hid_transport.py`), checks its SHA-256 and activates them.
  4. **Step 5 (`Loading agent …`):** the full loader speaks the transfer protocol (`begin`/`data`/`commit`) over **HID `0x10`** (54 B usable per 64 B report) or CDC (`loader.push` of 512 characters / 512 B `data_b64` JSON frames). One dot is shown per accepted block.
  5. **Handoff and execution:** the loader answers `commit`, **closes the channel and releases the mutex `Local\Titella.Hid.<serial>`** before starting the agent. It compiles the same C# code with `csc` (`/target:exe` or `/target:library`); in DLL mode, it launches a separate PowerShell process (`LoadFrom`), the agent recovers the channel and the initial console is left free.

**Technical context for questions (not projected):**
- **Languages:** PowerShell 5.1 for the `stage-0` and the full loader (`titella-slave/loaders/*.ps1.tmpl`), C# (.NET Framework 4.7.2) for the agent and `HidByteStream.cs`, C++/Arduino for the firmware (`HidDataProtocol.cpp`, no PlatformIO) and Python 3 for orchestration and packaging (`bootstrap.py`, `build_support.py`).
- **Why there is no sliding window:** the bottleneck is memory and determinism on the microcontroller (*nothing buffered in firmware RAM*). Even though the `0x10` layer already has a 16-bit sequence number and cumulative ACK, a sliding window would demand intermediate receive memory and range retransmission in the ESP32-S3's RAM. That is why `HidByteStream` allows a single `DATA` in flight (`_pendingValid`, `_txLength`) and waits for the ACK before sending the next one.

The MCP logs its own operations, not the whole operating system. A manifest with hashes helps check integrity against the preserved bytes; it provides no signature and no protection against whoever can rewrite the whole directory. Reports and their PDF/Word exports are produced with tools external to the MCP server.

## Six-minute demo

**Status of this guide:** talk preparation, with no physical test of the rig in this task. It does not amount to a passed rehearsal.

### Conditions before going on stage

- Authorized lab laptop, with no personal data, with backup/recovery available. Do not use a client machine.
- Composite device, HDMI signal and controller checked on the same OS and with the same cables that will be used in the room.
- Runtime of the chosen variant available. Do not install Python or disable restrictions during the demo. Prefer the Windows DLL variant only if it has already been rehearsed; do not choose it as a supposed evasion.
- Local model or controller connection available and authorized. Do not depend on the congress Wi-Fi for the UART channel.
- Camera application with permissions on the laptop. Check UVC enumeration separately from displaying a frame.
- The firmware implements `video_begin`, `video_chunk`, `video_commit`, `video_status` and `video_stop`, but **no JPEG-upload sender, CLI or MCP tool has been found on the controller**. Therefore the live image change is not ready for this edition: it can only be announced once a sender exists and a successful rehearsal has taken place. Without that, show the enumeration and explain the limit honestly; do not show an image inserted by another route as if it were the webcam.

### Steps and observable criteria

| Window | Action | What must be seen |
|---|---|---|
| 0:00–0:45 | Plug in native USB and show the device manager | Keyboard/mouse, CDC and UVC camera enumerated; no agent deployed yet |
| 0:45–1:15 | Screen capture from the controller | Real desktop of the target over the HDMI path |
| 1:15–2:00 | Type audience-provided text in an empty editor and move the cursor | Visible effect of HID, without executing audience commands |
| 2:00–4:30 | Deploy the rehearsed variant and run one permitted query | `ready` state, structured result and evidence identifier |
| 4:30–5:30 | Open the camera and, only with a rehearsed sender, change the JPEG | Synthesized image distinguishable from the screen; if there is no sender, say so |
| 5:30–6:00 | Show the evidence note and stop in an orderly way | No pending jobs/terminals/transfers; lease and lock released |

The evidence note may record the observation of the local EDR sensor. This reading does not prove reception at the SOC or central monitoring. Do not promise that a clean laptop has a specific EDR; an absent or denied result is also explained, without fabricating compliance.

### MCP sequence of the section with the agent

1. Read the packaged documentation and select explicit lab instance and audit.
2. Activate the audit before the operations; check `audit_status` and `kvm_status`.
3. Fresh capture; acquire the lease with `lock_acquire`.
4. Verify the keyboard layout empirically on the destination terminal. Type a probe without Enter, capture it and clear it. Do not use `layout_confirmed=true` as an assumption.
5. `slave_bootstrap` with the rehearsed platform, layout and implementation; observe the real status.
6. One authorized harmless query with `remote_shell`; review result, errors and limits before moving on.
7. `audit_note` with the identifiers returned by the log; do not invent them.
8. Finish or cancel pending operations, close terminals and transfers, `slave_stop`, `lock_release` and `audit_deactivate` at the end.

Completion is part of the script, not a detail to do while the questions begin. A recording failure requires stopping the new audited actions and keeping the limit, not continuing while pretending the evidence is intact.

### If something fails

Stop the step that failed, release keys with `release_all` if needed and explain the visible error. Do not repeat attempts blindly or modify policies on stage. A backup recording, if one is prepared, is labelled as a recording; none has been created here. Never say a demo went well because the board confirmed sending a key.

## Alignment with the text sent to the congress

| Initial wording | Deck wording and reason |
|---|---|
| "An ESP32… that controls an AI agent" | "…driven by an AI agent": the direction of control is the opposite |
| "Any computer" | Compatible and authorized target; it depends on USB, policies and runtime |
| "Without installing anything" | Without a persistent service; the agent mode does transfer and execute a temporary payload |
| "Binary serial protocol" | v1: LF-terminated UTF-8 JSON and Base64; the HID report stretch is binary |
| "Leaves no trace" | Cleanup of its own temporaries when it finishes correctly; it does not remove telemetry or guarantee absence of artifacts |
| "Camera updated live over serial" | There is a firmware channel; the sender has not been found on the controller. Do not present the step as rehearsed |
| "Open / open source" | No declared license has been found in the root files of the three repositories; confirm the license before asserting this condition |

No modification of the text has been sent or published to the organization. The annex slide contains a revised proposal for the program.

## Technical sources consulted

Locators on the sibling repositories at the time the deck was prepared. They are not verification of the device's physical state or of the public visibility of the repositories.

| Claim | Source |
|---|---|
| Composite USB and UVC, fixed JPEG and descriptor | `../titella-esp32/README.md:3–7,41–80,82–89` |
| Video upload operations | `../titella-esp32/README.md:48–61` |
| UART and optional SoftAP Wi-Fi | `../titella-esp32/README.md:203–224` |
| Data HID, reports and ACK | `../titella-esp32/README.md:290–323` |
| BLE/USB Audio not found in the implementation | Contrast of `.ino`, `libraries/`, HID/Video/UVC files and the firmware link map; it does not amount to absence of BLE on the chip |
| Tools, instructions and audit file | `../titella-mcp-server/README.md:125–134,214–309,350–379` |
| Logging, gaps and non-anonymized export | `../titella-mcp-server/src/titella/_docs/audit-mode.md` |
| Four variants and runtimes | `../titella-slave/README.md:14–29` and `docs/bootstrap-windows-python.md` |
| JSON framing, Base64 and addresses | `../titella-slave/docs/serial-protocol.md:75–100` |
| DLL and telemetry | `../titella-slave/docs/bootstrap-windows.md:118–138,420–426` |
| Bootstrap and cleanup | `../titella-slave/docs/bootstrap-python.md`, `docs/bootstrap-windows.md`, `docs/bootstrap-windows-python.md` |

The local remotes point to:

- https://github.com/jordi-murgo/titella-esp32
- https://github.com/jordi-murgo/titella-mcp-server
- https://github.com/jordi-murgo/titella-slave

Some READMEs cite old versions of the assets; that is why no version is fixed on the slides. The procedures served by the MCP and the status the rig answers must match the setup on the day.

## Files and regeneration

- `titella-auditories-en.md`: Marp source of this edition, with per-slide notes.
- `titella-auditories-en.pdf`: copy to project without a browser.
- `titella-auditories-en.html`: navigable presentation with Marp notes.
- `diagrames/*-en.mmd`: English Mermaid sources; the `-en` SVGs are derived for Marp.
- `imatges/titella-kvm-portada.png`: illustration provided for the cover, kept whole.
- `imatges/esp32-s3.png`: vertical photograph of the board provided for slide 9, 295 × 624 pixels, uncropped.
- `imatges/qr-color-real.png`: real chromatic QR provided for slide 18, kept whole.

Always regenerate in this order: `.mmd` → `.svg` → HTML → PDF. Marp reads the SVGs, not the `.mmd` files; regenerating only the HTML or the PDF keeps the old diagrams.

On this machine, Mermaid CLI failed to open Chrome. The procedure used renders the SVGs with Mermaid inside a managed browser, generates the HTML with Marp CLI and prints the PDF with `Page.printToPDF` (`preferCSSPageSize=true`, `printBackground=true`).

In an environment where Mermaid CLI can open Chrome, the equivalent commands are:

```bash
export PUPPETEER_EXECUTABLE_PATH='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'
for f in diagrames/*-en.mmd; do
  mmdc -i "$f" -o "${f%.mmd}.svg" -b transparent -w 1600 -H 900
done
marp --html --output titella-auditories-en.html titella-auditories-en.md
marp --html --pdf --allow-local-files --output titella-auditories-en.pdf titella-auditories-en.md
```

Keep the `diagrames/` and `imatges/` folders next to the HTML. The notes are for the presenter; the examples include no evidence, identifiers or client captures.

## Verification of this edition

- The four `-en.svg` diagrams are generated from Mermaid without `foreignObject`, and the `-en` HTML and PDF renders are generated with Marp from `titella-auditories-en.md`.
- Checks run for this English edition: page 1 and pages 9, 15 and 18 reviewed as images from the PDF; the overflow check over all 23 HTML sections returned `[]`; the PDF has 23 pages of 960 × 540 points (16:9) and embeds only Arial/Helvetica Neue/Menlo, with no corporate typeface.
- Parity against the Spanish source: 23 slide blocks, 23 note blocks, identical table shapes and identical numeric values; decimal timings normalised to the English convention (`1.5`, `0.5`).
- Notes: 20 main slides with timings summing to 35 minutes; three annexes outside the main time.
- No rig operation or physical rehearsal of the demo. The UVC sender limitation remains explicit.
