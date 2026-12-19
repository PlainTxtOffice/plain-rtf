<!-- last_updated: 2026-12-18 -->
<!-- Authoring guidance: dev-docs/specs/README_SPEC.instructions.md -->
<!-- rumdl-disable MD033 MD041 -->
<p align="center">
  <img src="assets/icons/icon-github-readme.svg" alt="PlainRTF icon showing a diamond inside a blue speech bubble" width="96">
</p>

<h1 align="center">PlainRTF</h1>

<p align="center">
  An editor for formatted notes, saved as plain text you can still read in any
  editor.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Proprietary-blue" alt="License: Proprietary"></a>
  <a href="https://github.com/PlainTxtOffice/plain-rtf/releases/latest"><img src="https://img.shields.io/github/v/release/PlainTxtOffice/plain-rtf?label=release" alt="Latest release"></a>
  <a href="#download"><img src="https://img.shields.io/badge/platform-Windows-005A9E" alt="Platform: Windows"></a>
  <a href="https://apps.apple.com/app/id6843523102"><img src="https://img.shields.io/badge/platform-iOS-0066CC" alt="Platform: iOS"></a>
  <a href="https://play.google.com/store/apps/details?id=com.plaintxtoffice.plainrtf"><img src="https://img.shields.io/badge/platform-Android-08783E" alt="Platform: Android"></a>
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

PlainRTF is for quick notes with text formatting and embedded images. Notes
are saved wherever you choose, in a documented plain-text format.

Documents use the app's own UTF-8 **Plain Text RTF** format, identified by
`PTRTF/1`. They normally have an `.rtf` extension, but they are **not Microsoft
RTF files**. See the [format specification](docs/PLAIN_RTF_SPEC.md) for the
full syntax.

## Features

- Bold, italic, underline, and strikethrough.
- Font families, font sizes, text colors, and highlights.
- Bulleted and numbered lists, plus simple text tables.
- Embedded PNG and JPEG images. Paste an image, insert one with a command, or
  drag one in. On iPhone and Android, insert one from the photo library; its
  location is removed.
- Paragraph alignment: left, center, right, or justified, on iPhone, on
  Android from version 1.4.0, and on Windows from version 0.4.0. Android and
  Windows show justified paragraphs aligned left.
- Opening an RTF file from another app, such as one saved from Word, WordPad, or
  TextEdit, converts it into a new unsaved note and leaves the original
  unchanged, on iPhone, Android, and Windows from version 0.4.0. Windows, and
  iPhone and Android from version 1.4.0, also keep PNG and JPEG pictures.
- On iPhone and Android, Recent Documents on the home screen, and a Default
  Folder in Settings whose notes the home screen lists.
- An Appearance setting of System, Light, or Dark, on Windows from version
  0.3.0 and on iPhone and Android from version 1.3.0.
- In Dark mode, text in a hard-to-read color, such as black, shows in a
  readable color on screen. The file keeps the saved color. Works on Android,
  on Windows from version 0.3.0, and on iPhone from version 1.3.0.
- The same toolbar on iPhone and Android from version 1.4.0, with Undo and
  Redo, fonts, highlights, lists, tables, and pictures.
- Familiar keyboard shortcuts on Windows.

## App Screenshot

Click a screenshot to view it full size.

<!-- rumdl-disable MD033 -->
<table>
  <tr>
    <th>Windows</th>
    <th>iOS</th>
  </tr>
  <tr>
    <td valign="top"><a href="docs/images/plain-rtf-screenshot.jpg"><img src="docs/images/plain-rtf-screenshot.jpg" alt="PlainRTF on Windows displaying formatted text, a list, and an embedded image" width="400"></a></td>
    <td valign="top"><a href="platform/ios/assets/screenshots/01-editor.png"><img src="platform/ios/assets/screenshots/01-editor.png" alt="PlainRTF on iPhone showing a garden plan note with headings, a picture, colored list items, and a numbered list" width="280"></a></td>
  </tr>
</table>
<!-- rumdl-enable MD033 -->

## Download

| Platform | Download | Notes |
| --- | --- | --- |
| Windows (Microsoft Store) | [Microsoft Store](https://apps.microsoft.com/detail/9N35XQ7N3ZD1) | Updates automatically. |
| Windows (installer) | [plain-rtf-setup.exe](https://github.com/PlainTxtOffice/plain-rtf/releases/latest/download/plain-rtf-setup.exe) | Signed installer. |
| iPhone | [App Store](https://apps.apple.com/app/id6843523102) | Needs iOS 26.4 or later. |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.plaintxtoffice.plainrtf) | Needs Android 9 or later. |

The Windows installer is for x64 (64-bit) and does not need Python installed.

## User Manual

See the [User Manual](docs/USER_MANUAL.md) for installation, usage, keyboard
shortcuts, file-format details, and troubleshooting.

## Feedback

Send bug reports and feature requests to
[feedback@plaintxtoffice.com](mailto:feedback@plaintxtoffice.com) or through the
[contact page](https://plaintxtoffice.com/contact/). On iPhone and Android,
**Send Feedback** on the Home screen prepares the email for you. On Windows,
**Help > Send Feedback...** does the same from version 0.2.0.

## License

PlainRTF is proprietary software. Copyright (c) 2026 Plain Text Office LLC.
All rights reserved. See [LICENSE](LICENSE) for terms and permission requests.
