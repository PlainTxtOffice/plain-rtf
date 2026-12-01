<!-- last_updated: 2026-12-01 -->
<!-- Authoring guidance: dev-docs/specs/README_SPEC.instructions.md -->
<!-- rumdl-disable MD033 MD041 -->
<p align="center">
  <img src="assets/icons/icon-github-readme.svg" alt="Plain RTF icon showing a diamond inside a blue speech bubble" width="96">
</p>

<h1 align="center">Plain RTF</h1>

<p align="center">
  A lightweight editor for formatted notes, saved as plain text you can still
  read in any editor.
</p>

<p align="center">
  <a href="https://github.com/PlainTxtOffice/plain-rtf/releases/latest"><img src="https://img.shields.io/github/v/release/PlainTxtOffice/plain-rtf?label=release" alt="Latest release"></a>
  <a href="#download"><img src="https://img.shields.io/badge/platform-Windows-informational" alt="Platform: Windows"></a>
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="docs/USER_MANUAL.md">User manual</a> ·
  <a href="docs/PLAIN_RTF_SPEC.md">Format specification</a> ·
  <a href="https://plaintxtoffice.com/apps/">Website</a>
</p>
<!-- rumdl-enable MD033 MD041 -->

---

## About

Plain RTF is a Windows app for quick notes with text formatting and embedded
images. Notes are saved wherever you choose, in a documented plain-text
format.

**Development status:** Since 2026-12-01, Plain RTF is developed as a desktop
app. The Android app and the iOS app were withdrawn from Google Play and the
App Store on 2026-12-01. They stay usable where they are already installed and
get no further updates.

Documents use the app's own UTF-8 **Plain Text RTF** format, identified by
`PTRTF/1`. They normally have an `.rtf` extension, but they are **not Microsoft
RTF files**. See the [format specification](docs/PLAIN_RTF_SPEC.md) for the
full syntax.

## Features

- Bold, italic, underline, and strikethrough.
- Font families, font sizes, text colors, and background highlighting.
- Bulleted and numbered lists, plus simple text tables.
- Embedded PNG and JPEG images. Paste an image, insert one with a command, or
  drag one in.
- Familiar keyboard shortcuts.

## App Screenshot

Click a screenshot to view it full size.

<!-- rumdl-disable MD033 -->
<table>
  <tr>
    <th>Windows</th>
  </tr>
  <tr>
    <td valign="top"><a href="docs/images/plain-rtf-screenshot.jpg"><img src="docs/images/plain-rtf-screenshot.jpg" alt="Plain RTF on Windows displaying formatted text, a list, and an embedded image" width="400"></a></td>
  </tr>
</table>
<!-- rumdl-enable MD033 -->

## Download

| Platform | Download | Notes |
| --- | --- | --- |
| Windows (portable) | [plain-rtf.exe](https://github.com/PlainTxtOffice/plain-rtf/releases/latest/download/plain-rtf.exe) | Runs without installation. |
| Windows (installer) | [plain-rtf-setup.exe](https://github.com/PlainTxtOffice/plain-rtf/releases/latest/download/plain-rtf-setup.exe) | |

The Windows builds are for x64 (64-bit) and do not need Python installed.

## User Manual

See the [User Manual](docs/USER_MANUAL.md) for installation, usage, keyboard
shortcuts, file-format details, and troubleshooting.

## Feedback

Send bug reports and feature requests to
[feedback@plaintxtoffice.com](mailto:feedback@plaintxtoffice.com) or through the
[contact page](https://plaintxtoffice.com/contact/). Version 0.1.0 has no
feedback command in the app.

## License

Plain RTF is proprietary software. Copyright (c) 2026 Plain Text Office LLC.
All rights reserved. See [LICENSE](LICENSE) for terms and permission requests.
