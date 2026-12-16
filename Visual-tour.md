# Visual tour

These lossless **320 × 170** images come from PM0 0.1.25's actual renderer, using the Cardputer's DejaVu fonts. They show the application layout, not photographs or proof of hardware acceptance. The renderer uses an isolated workspace: no private connections, card data, credentials, or live device sessions are included. Console and diagnostic examples are explicitly labelled sample content.

## Home and the tools page

| Home | Tools on the last page |
| --- | --- |
| ![PM0 home menu in Terminal Green, with Offline status](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/home.png) | ![Last Home page showing Themes, raw capture, System check and Help and controls](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/home-tools.png) |

1. Open **PM-Zero** from APPLaunch. The header shows the app version and selected connection, or **Offline**.
2. Use Up/Down to select one item. Left/Right moves one page; Home/End jumps to the start/end.
3. Press Enter to open an item. Esc returns; Esc on Home exits PM0.
4. Open **Help & controls** for the local keyboard reference. The list scroll indicator shows your position.

Home includes more entries than fit on one screen. A feature being on the next page does not mean it is missing. [Controls](Controls) explains the physical Fn combinations and menu shortcuts.

## Command search and complete help

| Search results | Selected command help |
| --- | --- |
| ![Command catalog filtered by hw, showing hardware command names](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/commands.png) | ![Saved hw version command help and its device requirement](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/command-help.png) |

The catalog images use actual saved help from the reviewed RRG bundle. The result count is the current search result count, not a count of all commands. The image provenance file records the catalog checksum.

1. Open **All commands**, press **S**, and enter part of a name or help phrase.
2. Move through results one entry or page at a time.
3. Press Enter to read the installed client's full help. Scroll to inspect arguments and device requirements.
4. For a runnable entry, Enter prepares an editable command. Review it before sending it to the client.

The console remains available for exact upstream commands. Some script entries are libraries and have no direct-run action. See [Commands and catalog](Commands-and-catalog) for the measured inventory, script distinctions, and repeatable coverage audit.

## Console and local help

| Console layout, with illustrative text | Built-in controls |
| --- | --- |
| ![Console preview explicitly stating that no live client or device session is running](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/console.png) | ![Help overlay explaining menus, paging and question-mark help](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/controls.png) |

Type Proxmark commands in **Console**, not at the Cardputer's Linux shell prompt. In a real offline session, `help` is a useful first check. Fn+Up/Down scrolls output; PageUp/PageDown moves eight lines. End returns to live output when scrollback is active. Ctrl+P/N accesses command history; Tab requests upstream completion.

Esc returns to Home while retaining the console session. `?` opens contextual help on supported menus but stays ordinary text inside Console or a text-entry form. The console image above is an illustration, not captured upstream output.

## Connections

![Connection menu with Connect Bluetooth, Refresh USB, Scan Bluetooth, Add endpoint and Use offline console](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/connections.png)

This image deliberately contains no discovered or remembered devices. On your Cardputer, candidates appear above the actions. **C** starts automatic Bluetooth setup; the real Fn+Right key still pages. PM0 verifies a live hardware response before remembering an automatically selected wireless connection. Esc during setup cancels after the active scan/check returns.

Read [Connections](Connections) for USB access, BlueShark Classic versus PM5/BWM BLE, multiple-device selection, manual endpoints, and the current wireless acceptance limits. A connection-menu image is not evidence that pairing succeeded.

## Updates and local import

| Upstream update controls | Empty local import folder |
| --- | --- |
| ![Updates menu with master channel, staging, local import, activation and rollback](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/updates.png) | ![Local bundle picker explaining the archive and checksum locations](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/local-bundles.png) |

**Updates** manages client bundles. Stage first, then activate deliberately. Changing the active client does not flash a Proxmark. Put a complete matching bundle archive and its `.sha256` sidecar in a supported import folder before going offline. An empty picker displays where to copy them; R refreshes the list.

Follow [Offline use and updates](Offline-use-and-updates) for preparation, channel behavior, activation, and rollback. [Firmware and recovery](Firmware-and-recovery) covers the separate device-write process and its prerequisites.

## Files and diagnostics

| Harmless example workspace | Illustrative System check |
| --- | --- |
| ![File browser containing one example notes file](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/files.png) | ![System check sample with missing client and bundle, explicitly labelled documentation sample](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/system-check.png) |

The file image contains a generated example text file. Enter opens a supported preview; L switches to upstream logs and W returns to the PM0 workspace. See [Files and privacy](Files-and-privacy) before exporting or sharing data.

The diagnostic image is intentionally a **sample**, not the health of an installed Cardputer. Run **System check** for actual results. `pm0-doctor --verify-bundle` also checks all declared local bundle hashes. A readable client, valid hashes, or an accessible USB port is not a physical command test. [Troubleshooting](Troubleshooting) explains each result and next step.

## Five color themes

Open **Themes**, select a palette, and press Enter. The choice persists. The black and gold crown remains the PM0 mark across themes.

| Theme | Preview |
| --- | --- |
| **Terminal Green**, default | ![Terminal Green home: green accents on a black background](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/theme-terminal-green.png) |
| **Amber CRT** | ![Amber CRT home with warm gold text and dark brown panels](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/theme-amber.png) |
| **Cyan Slate** | ![Cyan Slate home with cyan accents and dark blue panels](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/theme-cyan.png) |
| **Violet Night** | ![Violet Night home with lavender accents and dark purple panels](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/theme-violet.png) |
| **Daylight** | ![Daylight home with dark text on a light background](https://raw.githubusercontent.com/valleytechsolutions/PM0/feature/field-workflows/screenshots/theme-daylight.png) |

## Image sources and reproduction

The [image inventory](https://github.com/valleytechsolutions/PM0/blob/feature/field-workflows/screenshots/README.md) describes every asset, its source, and regeneration. [previews.json](https://github.com/valleytechsolutions/PM0/blob/feature/field-workflows/screenshots/previews.json) records image SHA-256 values, PM0 version, dimensions, and the catalog checksum. The [SVG crown](https://github.com/valleytechsolutions/PM0/blob/feature/field-workflows/packaging/icon.svg) is scalable; a [4096-pixel PNG](https://github.com/valleytechsolutions/PM0/blob/feature/field-workflows/packaging/icon-4096.png) is also available. These are PM0 assets, independent of RRG artwork. See [Credits](Credits).
