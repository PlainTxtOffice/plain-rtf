---
last_updated: 2026-12-19
version: 7.1.1
product_versions:
  windows: "0.5.0"
  ios: "1.4.0"
  android: "1.4.0"
generated_from: "dev-docs/specs/USER_MANUAL_SPEC.instructions.md"
---

# User Manual

## Overview

PlainRTF is an editor for people writing quick rich-text notes on Windows.
It supports text formatting, lists, simple tables, and embedded images through
a graphical interface. It is a desktop program, named **PlainRTF** in its
window from version 0.2.0 (**RTF Editor** in 0.1.0), which can also be
started from a terminal. This manual covers
installation and everyday use.
<!-- Verified from: platform/windows/pyproject.toml [project]; platform/windows/plain_rtf/gui/menus/help.py [ABOUT_TEXT]; platform/windows/plain_rtf/main.py [main] -->

The Android app returned to Google Play on 2026-12-05 and the iPhone app to
the App Store on 2026-12-06. This manual does not cover them yet.
<!-- Verified from: README.md [About] -->

Platform difference: from version 1.4.0, the Android app's alignment menu
offers Left, Center, Right, and Justify. Android can justify only a whole
document, so the Android app shows a justified paragraph left-aligned, as
Windows does. The file keeps `align=justify`, and the iPhone app shows the
paragraph justified. Versions 1.1.0 to 1.3.0 have no Justify choice.

From version 1.4.0, the iPhone and Android apps have the same toolbar above
the keyboard: **Undo**, **Redo**, **Bold**, **Italic**, **Underline**,
**Strikethrough**, **Font**, **Font Size**, **Text Color**, **Highlight**,
**Alignment**, **Bullet List**, **Numbered List**, **Insert Tab**,
**Insert Table**, and **Insert Image**. Swipe the toolbar sideways to reach
all of them.
<!-- Verified from: platform/ios/plain_rtf/FormatToolbar.swift [FormatToolbar]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainrtf/ui/editor/FormatToolbar.kt [ALIGNMENT_CHOICES, AlignmentMenu]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainrtf/ui/editor/RichTextSpans.kt [ParagraphAlignSpan] -->

Documents use the application's **Plain Text RTF** format. Although filenames
normally end in `.rtf`, these are UTF-8 text files beginning with `PTRTF/1`.
They are not Microsoft RTF documents. From version 0.4.0, PlainRTF for Windows
opens RTF files, such as those saved from Word, by converting them to a new
note, but it never saves Microsoft RTF.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/help.py [RTF_SUPPORT_TEXT]; platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [FORMAT_HEADER, parse_plain_text_rtf]; platform/windows/plain_rtf/adapters/files.py [read_document] -->

## Installation and Setup

| Requirements | Where to get it |
| --- | --- |
| An x64 (64-bit) Windows PC. | [Latest release](https://github.com/PlainTxtOffice/plain-rtf/releases/latest) |
<!-- Verified from: README.md [Download]; platform/windows/scripts/advanced_installer/build_installer.ps1 [Read-ExeArchitecture] -->

### Install on Windows

Get PlainRTF from the
[Microsoft Store](https://apps.microsoft.com/detail/9N35XQ7N3ZD1), or use the
installer from the latest release. Microsoft Store downloads update
automatically.

To use the installer:

1. Download `plain-rtf-setup.exe` from the latest release.
1. Run it and follow its prompts. It needs administrator permission, and it
   installs the program for every user of the computer under `Program Files`.
1. Find the program in the **PlainRTF** folder of the Start menu.

To update, run the newer installer. It replaces the old version and keeps
your settings.

If you used the portable copy of version 0.2.1 or earlier, move to the
installer:

1. Move any documents you saved inside the portable folder to another folder,
   such as `Documents`.
1. Install PlainRTF with the installer or from the Microsoft Store.
1. Delete the portable folder.
<!-- Verified from: README.md [Download]; dev-docs/store_listings/microsoft_store.md; platform/windows/scripts/advanced_installer/README.md [Persistent Installer Project]; platform/windows/packaging/advanced-installer/plain-rtf.aip [ALLUSERS, SET_APPDIR, SET_SHORTCUTDIR, Shortcut] -->

## Starting the Program

### Start on Windows

Open **PlainRTF** from the Start menu. The program opens an empty
document titled **Untitled - PlainRTF**. The status bar shows **New document**
and **0 characters**.
<!-- Verified from: platform/windows/packaging/advanced-installer/plain-rtf.aip [Shortcut]; platform/windows/plain_rtf/main.py [main]; platform/windows/plain_rtf/gui/views/root_window.py [__init__, _update_title, _set_saved_state, _update_char_count] -->

To open an existing document immediately, start the program from a terminal
and supply the document's path as the first argument. Run the command from the
folder that holds `plain-rtf.exe`; the installer's default is
`C:/Program Files/Plain Text Office/PlainRTF/`. Quote paths containing
spaces:

```powershell
./plain-rtf.exe "C:/Users/YourName/Documents/My notes.rtf"
```

Use an existing RTF file: a Plain Text RTF note opens as itself, and an RTF
file, such as one saved from Word, opens as a new unsaved note. Relative paths
are relative to the folder from which you launch the command. An unsuccessful
startup open shows **Open Failed** and leaves an empty document available.
<!-- Verified from: platform/windows/pyproject.toml [executable-name]; platform/windows/packaging/advanced-installer/plain-rtf.aip [SET_APPDIR, File plain-rtf.exe]; platform/windows/plain_rtf/main.py [_get_startup_path]; platform/windows/plain_rtf/adapters/files.py [read_rtf]; platform/windows/plain_rtf/gui/views/root_window.py [__init__, _open_path] -->

To quit, choose **File > Exit** or close the window. If prompted to save,
choose **Yes** to save first, **No** to discard unsaved changes, or **Cancel**
to keep working. Canceling the save dialog or failing to save also stops the
close operation.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/file.py [build_file_menu]; platform/windows/plain_rtf/gui/views/root_window.py [_on_close, _prompt_for_unsaved_changes, _save_document_as] -->

## Getting Around

PlainRTF holds one document at a time. Click in the main text area to
place the insertion cursor, type, or select text. Text wraps at word boundaries;
scroll to move through a longer document.
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_build_editor, _load_document] -->

The window has these areas:

| Area | What it tells you or lets you do |
| --- | --- |
| Title bar | Shows the current filename, or **Untitled**. A leading `*` marks unsaved changes. |
| **File** menu | Create, open, save, rename through **Save As...**, open **Settings...**, or exit. |
| **Edit** menu | Undo, redo, cut, copy, paste, or select all. |
| **Format** menu | Format selected text, change list markers, and insert tables or images. |
| **Help** menu | Open **Keyboard Shortcuts**, **RTF Support**, **Send Feedback...**, or **About PlainRTF**. |
| Status bar, left | Reports actions and hints, such as **Unsaved changes** or **Opened notes.rtf**. |
| Status bar, right | Counts document characters; each embedded image counts as one. |
<!-- Verified from: platform/windows/plain_rtf/gui/menus/file.py [build_file_menu]; platform/windows/plain_rtf/gui/menus/edit.py [EDIT_ITEMS, build_edit_menu]; platform/windows/plain_rtf/gui/menus/format.py [build_format_menu]; platform/windows/plain_rtf/gui/menus/help.py [build_help_menu]; platform/windows/plain_rtf/gui/menus/menu.py [build_menu_bar]; platform/windows/plain_rtf/gui/views/root_window.py [_update_title, _build_status_bar, _update_char_count] -->

## Everyday Tasks

### Create and edit a note

1. Choose **File > New**, or press **Ctrl+N**.
1. Resolve the save prompt if your current document has unsaved changes.
1. Type in the empty text area. Press **Enter** for a new line.
1. Select existing text to replace it by typing, or remove it with **Delete**.
1. Save the note with **File > Save**.

The title begins with `*` after an edit. Starting a new document
replaces the current document and clears its undo history. **Cancel** at the
unsaved-changes prompt keeps the current document open.
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_new_file, _build_editor, _handle_return, _handle_modified, _load_document, _prompt_for_unsaved_changes] -->

### Copy, move, or undo text

1. Select the text you want to copy or move.
1. Press **Ctrl+C** to copy it, or **Ctrl+X** to cut it.
1. Place the cursor at the destination and press **Ctrl+V**.
1. To undo a text edit, press **Ctrl+Z**. To redo it, press **Ctrl+Y**.

On Windows from version 0.4.0, the same commands are also on the **Edit**
menu.

On Android, formatting stays in place when the keyboard autocorrects or
capitalizes a word (from version 1.4.0), and **Undo** also restores
formatting, alignment, highlights, and pictures.

On iPhone from version 1.4.0, **Undo** and **Redo** are the first two
toolbar buttons. They take back and repeat typing, deleting, cutting,
pasting, formatting, lists, tables, and pictures with their sizes, and put
the cursor back where it was. Each button is gray when there is nothing to
undo or redo.
<!-- Verified from: platform/ios/plain_rtf/FormatToolbar.swift [FormatToolbar]; platform/ios/plain_rtf/EditorUndo.swift [EditorUndo.record] -->

Undo history lasts for the current document session and is cleared when you
create or open a document. On Windows from version 0.4.0, **Undo** and
**Redo** also take back and repeat formatting, alignment, highlights, lists,
tables, and pictures, and put the cursor back where it was. Undoing back to
the last save clears the unsaved mark.
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_build_editor, _load_document, _undo_edit, _redo_edit, _after_undo_or_redo]; platform/windows/plain_rtf/gui/views/edit_history.py [EditHistory] -->

### Open a saved document

1. Choose **File > Open...**, or press **Ctrl+O**.
1. Resolve any unsaved-changes prompt.
1. In **Open Document**, choose a Plain Text RTF file. The **RTF Documents**
   filter shows `.rtf` files; **All Files** lets you select other filenames.
1. Open the file and check the document and the **Opened filename** message.

The file must contain valid Plain Text RTF regardless of its extension, or be a
Microsoft RTF file, which opens as a new note (see
[Open RTF files from other apps](#open-rtf-files-from-other-apps)). Canceling
the file dialog leaves the current document open. An **Open Failed** dialog also
leaves the current document in place. A successful open replaces the text and
clears the previous document's undo history.
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_open_file, _open_path, _load_document]; platform/windows/plain_rtf/adapters/files.py [read_rtf] -->

### Open a file from File Explorer

PlainRTF for Windows is listed under **Open with** for `.rtf` files. It never
makes itself the default app for them, so double-clicking an `.rtf` file
still opens the app Windows already uses, such as Word.

1. In File Explorer, right-click an `.rtf` file.
1. Choose **Open with**, then **PlainRTF**. On Windows 11 you may need to
   choose **Show more options** first.
1. Check the title bar: a Plain Text RTF note shows its own name, and an RTF
   file, such as one saved from Word, opens as a new unsaved note.

To open a file in a window that is already open, drag one `.rtf` file from
File Explorer onto the PlainRTF window. If the open note has unsaved changes,
PlainRTF asks whether to save them first. Opening or dropping a file never
moves or changes it. To make PlainRTF the default app for `.rtf` files, choose
**Open with > Choose another app**, select **PlainRTF**, and choose
**Always**.
<!-- Verified from: platform/windows/scripts/msix/package_layout.ps1 [windows.fileTypeAssociation]; platform/windows/packaging/advanced-installer/plain-rtf.aip [OpenWith]; platform/windows/plain_rtf/gui/views/root_window.py [_handle_drop, _open_dropped_file, _open_path] -->

### Open RTF files from other apps

From version 0.4.0, PlainRTF for Windows converts RTF files, such as those
saved from Word, WordPad, or LibreOffice, into a new note. The original file
stays unchanged.

PlainRTF can't open Word's `.docx` or `.doc` format. In Word, choose
**File > Save As** and save the document as **Rich Text Format (.rtf)** first.

1. Choose **File > Open...**, or press **Ctrl+O**, and choose the `.rtf` file.
   **Converted from Microsoft RTF** opens and says what was left out.
1. Choose **OK**. The note opens as **Untitled**, with unsaved changes.
1. Choose **File > Save**. **Save Document** suggests the original name with
   **(PlainRTF)** added, in the original's folder.
1. Save, and check the new filename in the window title.

The conversion keeps text, fonts, sizes, text and highlight colors, bold,
italic, underline, strikethrough, paragraph alignment, and PNG and JPEG
pictures at their shown size. Table cells become tab-separated rows, and list
numbers and bullets stay as text. Headers, footers, footnotes, comments,
hidden text, page layout, and pictures in other formats, such as WMF or EMF,
are left out; links become plain text. A picture over the
[picture size limits](#about-picture-sizes) is made smaller to fit, and the
notice says so. PlainRTF never runs fields, links, or embedded objects in the
file.

You can't save over the original file: **Choose Another Name** opens, and the
original stays unchanged. A damaged file that ended early opens with what
could be read, and the notice says so.

On Android, tap **Open Another File** and choose the `.rtf` file. It opens as
a new unsaved note with a notice. From version 1.4.0, the Android app keeps
PNG and JPEG pictures at their shown size, as Windows does, and leaves out
WMF and EMF pictures. The Android file picker offers RTF files only, not
`.txt` files, and a Word `.docx` file shows a message to save it as Rich
Text Format first.

On iPhone, tap **Open Another File** and choose the `.rtf` file. It opens as
a new unsaved note with a notice. From version 1.4.0, the iPhone app keeps
PNG and JPEG pictures at their shown size, as Windows and Android do, and
leaves out WMF and EMF pictures; the notice says when pictures were left
out. Choosing a Word `.docx` file shows a message to save it in Word as
Rich Text Format (.rtf) first.
<!-- Verified from: platform/ios/plain_rtf/RTFDocument.swift [init(fileURL:), isWordDocument, wordDocumentMessage]; platform/ios/plain_rtf/MicrosoftRTFImport.swift; platform/ios/plain_rtf/HomeView.swift [fileImporter] -->
<!-- Verified from: platform/windows/plain_rtf/adapters/files.py [read_document, WORD_DOCUMENT_MESSAGE]; platform/windows/plain_rtf/gui/views/root_window.py [_open_path, _save_document_as]; platform/windows/plain_rtf/gui/views/conversion.py [conversion_notice, is_same_file]; platform/windows/plain_rtf/domains/documents/microsoft_rtf.py [import_microsoft_rtf] -->

### Save your changes

1. Choose **File > Save**, or press **Ctrl+S**.
1. For an untitled document, choose a folder and filename in **Save Document**.
   The default extension is `.rtf`.
1. Complete the dialog and check for **Saved filename** in the status bar.

Saving an existing document writes over its current file. A successful save
removes the leading `*` from the title. The document's file changes only when
you request a save. There is no automatic saving or recovery copy.

On iPhone, unsaved changes are kept in a recovery draft until you save or
discard them, and the home screen lists the drafts under
**Recovery Drafts**. From version 1.4.0, tap the trash button beside a draft
to delete it; **Delete This Draft?** asks first. A file you saved earlier is
not deleted.
<!-- Verified from: platform/ios/plain_rtf/HomeView.swift [deleteDraft, draftToDelete]; platform/ios/plain_rtf/SaveProtection.swift [DraftStore.remove] -->
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_save_document, _save_document_as, _set_saved_state]; platform/windows/plain_rtf/adapters/files.py [write_rtf] -->

### Save under a different name or folder

1. Choose **File > Save As...**, or press **Ctrl+Shift+S**.
1. Select the destination folder and enter the new filename.
1. Save and check the new filename in the window title.

Subsequent **Save** commands use the new path. Choose a different filename to
keep the original file. Writing to an existing destination replaces its
contents. Canceling makes no change; if saving fails, the previous document
path remains active.

On iPhone from version 1.4.0, tap **More** in the editor, then **Save As**,
and choose a name and folder. The file that was open stays as it was, and
the note goes on in the new file.
<!-- Verified from: platform/ios/plain_rtf/EditorView.swift [saveAs]; platform/ios/plain_rtf/DocumentPicker.swift [DocumentPicker.exportFile] -->
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_save_document_as, _save_document]; platform/windows/plain_rtf/adapters/files.py [write_rtf] -->

### Apply or remove inline formatting

On Windows, right-click selected text or press **Shift+F10** to open the
formatting menu. You can also cut, copy, paste, change paragraph alignment,
or make a list. Right-click outside the selection to move the cursor there.
With no selection, options that require selected text are dimmed.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/context.py [bind_context_menu] -->

1. Select the text you want to change.
1. Choose **Format > Bold**, **Italic**, **Underline**, or **Strikethrough**.
   The first three also have **Ctrl+B**, **Ctrl+I**, and **Ctrl+U** shortcuts.
1. Review the selected text and save when ready.

If all selected text already has that style, the command removes it.
Otherwise, it applies the style to the entire selection. Other formatting
remains in place. With no text selected, the status reads
**Select text to format it**, and the command makes no change.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/format.py [build_format_menu]; platform/windows/plain_rtf/gui/views/root_window.py [_toggle_style, _bind_shortcuts]; platform/windows/plain_rtf/gui/views/text_buffer.py [toggle_selection_style] -->

### Change the font, size, or colors

1. Select the text to change.

1. Choose the appropriate **Format** submenu, and then a value:

   | Submenu | Choices |
   | --- | --- |
   | **Font** | **Automatic**, followed by the font families available on your computer. |
   | **Font Size** | **Automatic**, **10 pt**, **11 pt**, **12 pt**, **14 pt**, **18 pt**. |
   | **Text Color** | **Automatic**, **Black**, **Red**, **Green**, **Blue**, **Orange**, **Purple**. |
   | **Highlight** | **None**, **Yellow**, **Green**, **Blue**. |

1. Review the selection. To reset that particular attribute, choose
   **Automatic** in the same submenu, or **None** under **Highlight**.

On Android from version 1.4.0, the toolbar's **Text Color** and **Highlight**
buttons offer the same colors, with **None** for no highlight.

On iPhone from version 1.4.0, the toolbar offers the same choices as
Android: **Font** has **Automatic**, **Sans Serif (Arial)**,
**Serif (Times New Roman)**, and **Monospace (Courier New)**; **Font Size**
has **Automatic**, 10, 11, 12, 14, 16, 18, 20, 24, 28, 32, 36, and 48;
**Text Color** and **Highlight** have the colors in the table above. A check
mark shows the current choice. Text colored with an earlier iPhone version
keeps its color, and no color in the menu is checked for it. With nothing
selected, a choice applies to what you type next.
<!-- Verified from: platform/ios/plain_rtf/FormatChoices.swift [FormatChoices]; platform/ios/plain_rtf/FormatToolbar.swift [FormatToolbar] -->

Automatic font and size are Segoe UI and 11 pt. **Automatic** text color and
**None** highlight remove the explicit color or highlight and use the editor's
defaults. Text with another saved color, such as one from another app, keeps
it until you choose a new one. These commands
affect selected text immediately and preserve its other formatting. They do
not set a formatting preference for future typing with no selection.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/format.py [build_format_menu]; platform/windows/plain_rtf/gui/views/root_window.py [_set_font_family, _set_font_size, _choose_text_color, _set_highlight]; platform/windows/plain_rtf/gui/views/text_buffer.py [apply_selection_font_family, apply_selection_font_size, _apply_selection_color_component]; platform/windows/plain_rtf/domains/documents/models.py [DEFAULT_FONT_FAMILY, DEFAULT_FONT_SIZE] -->

### Align paragraphs

From version 0.4.0, PlainRTF for Windows aligns paragraphs left, center,
right, or justified.

1. Place the cursor in a paragraph, or select several paragraphs.
1. Choose **Format > Alignment**, and then **Align Left**, **Center**,
   **Align Right**, or **Justify**. Or press **Ctrl+L**, **Ctrl+E**,
   **Ctrl+R**, or **Ctrl+J**.
1. Check the paragraphs. **Edit > Undo** undoes the change.

Alignment belongs to whole paragraphs, so the command changes every paragraph
the selection touches. A new paragraph started with **Enter** keeps the
alignment of the one before it.

Windows shows justified paragraphs aligned left, because its text control
can't spread words across a line. The file still saves them as justified, so
they show justified on an iPhone or iPad. The Android app (from version 1.4.0)
offers **Justify** in its alignment menu and shows justified paragraphs
left-aligned too. On iPhone, the toolbar's **Alignment** menu offers
**Left**, **Center**, **Right**, and **Justify**, and justified paragraphs
show justified.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/format.py [ALIGNMENT_ITEMS, build_format_menu]; platform/windows/plain_rtf/gui/views/root_window.py [_set_alignment, _align_from_key, _undo_edit]; platform/windows/plain_rtf/gui/views/paragraph_alignment.py [set_paragraph_alignment, selected_lines, _TK_JUSTIFY] -->

### Create, continue, or remove a list

1. Put the cursor on a line, or select several lines.
1. Choose **Format > Bullet List** or **Format > Numbered List**.
1. Type an item, then press **Enter** at its end to continue the list.
1. Press **Enter** on an empty list item to remove that marker and end the list.

Applying a list replaces existing bullet or number markers on the affected
lines. Newly applied numbering begins at `1.`. If every affected line already
uses the chosen kind of list, selecting that command removes its markers.
Selecting through the start of the next line excludes that next line.
<!-- Verified from: platform/windows/plain_rtf/gui/views/text_buffer.py [_get_affected_lines, toggle_bullet_list, toggle_numbered_list, handle_return_in_list]; platform/windows/plain_rtf/gui/views/root_window.py [_toggle_bullet_list, _toggle_numbered_list, _handle_return] -->

Lists are ordinary text prefixes. Automatic continuation recognizes `•`, `·`,
`-`, or `*`, or a number followed by `.` or `)`, followed by a space or tab at
the beginning of the line. Continuing a numbered item increases its number by
one. Renumbering later lines after edits is not automatic.

On iPhone from version 1.4.0, the toolbar has separate **Bullet List** and
**Numbered List** buttons, as on Android, and a new marker, such as `•` or `1.`,
is followed by a space. Lists from earlier iPhone versions, whose markers end in
a tab, keep their markers and still continue, end, and switch kind the same way.
<!-- Verified from: platform/ios/plain_rtf/EditorLists.swift [EditorLists]; platform/ios/plain_rtf/RichTextEditor.swift [continueList] -->
<!-- Verified from: platform/windows/plain_rtf/gui/views/text_buffer.py [_BULLET_RE, _NUMBER_RE, handle_return_in_list] -->

### Insert and edit a simple table

1. Put the cursor where the table should begin.
1. Choose **Format > Insert Table**.
1. Replace **Column 1**, **Column 2**, and the two **Cell** placeholders.
1. Keep tabs between columns and line breaks between rows. Add or remove text
   as you would elsewhere in the document.

The command inserts a two-column, two-row text template. If the cursor is
mid-line, the table starts on a new line. The cursor moves to the first header.

On Windows, two or more consecutive rows with tabs appear in a grid.
Columns grow to fit the widest cell. If a row wraps, its inside borders
disappear so they don't cross the text. The grid is for display only.
Your note still contains tabs and line breaks.
<!-- Verified from: platform/windows/plain_rtf/gui/views/table_grid.py [TableGrid]; platform/windows/plain_rtf/gui/views/table_layout.py [table_blocks, column_stops] -->

On iPhone from version 1.4.0, tap **Insert Table** on the toolbar, and
**Insert Tab** to add a tab between columns, since the on-screen keyboard has
no Tab key. Two or more lines in a row that contain tabs show as a table with
a grid, each column as wide as its widest cell. The grid and column widths
are not saved in the file.
<!-- Verified from: platform/ios/plain_rtf/EditorTables.swift [EditorTables]; platform/ios/plain_rtf/TableGridView.swift [TableGridView] -->
<!-- Verified from: platform/windows/plain_rtf/gui/menus/format.py [build_format_menu]; platform/windows/plain_rtf/gui/views/text_buffer.py [insert_table] -->

### Insert an image from a file

1. Place the insertion cursor where the image should appear.
1. Choose **Format > Insert Image...**.
1. In **Insert Image**, select an image and open it. The **Images** filter
   lists PNG, JPG, JPEG, GIF, BMP, and WebP files.
1. Check the inserted image and **Inserted filename** status, then save.

Canceling the dialog inserts nothing. Unreadable or unsupported images, and
pictures too large to make smaller safely, produce **Insert Image Failed**.
Images wider than the text area are displayed smaller while preserving their
proportions. PNG and JPEG bytes are retained; other readable formats are
converted to PNG for storage. A picture over the
[picture size limits](#about-picture-sizes) is made smaller to fit, and the
status reads **Inserted filename, made smaller to fit the picture size
limit**. Images are embedded in the document, so reopening it does not require
the original image file.
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [IMAGE_FILE_TYPES, _insert_image]; platform/windows/plain_rtf/gui/views/images.py [insert_image_at, insert_image_bytes_at_cursor]; platform/windows/plain_rtf/domains/documents/images.py [decode_image]; platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [_format_image] -->

### Paste an image or text

1. Copy text, a bitmap image, or image files to the Windows clipboard.
1. Click in the editor to set the insertion cursor.
1. Press **Ctrl+V** to paste.

A clipboard bitmap is inserted as PNG. When the clipboard contains file paths,
the first readable image is inserted. A successful image paste reports
**Pasted image**. If no usable image is available, ordinary text paste is used.
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_build_editor, _handle_paste]; platform/windows/plain_rtf/gui/views/images.py [look_clipboard_image_bytes] -->

### Drop image files into a note

1. Place the insertion cursor at the desired position in your document.
1. Drag one or more image files from Windows File Explorer onto the window.
1. Review the inserted images and save the document.

Files are inserted at the current insertion cursor. Unreadable or unsupported
files are skipped. If none can be inserted, **Can't Use This Drop** explains
which files PlainRTF accepts. Dropping one `.rtf` file opens it instead (see
[Open a file from File Explorer](#open-a-file-from-file-explorer)).
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_register_drop_target, _handle_drop]; platform/windows/plain_rtf/gui/views/images.py [insert_image_bytes_at_cursor] -->

### About picture sizes

From Windows 0.4.0 and iOS and Android 1.4.0, PlainRTF keeps each new picture
within 32 MB and 50 megapixels. A larger picture that you insert, paste, drop,
or import from an RTF file is made smaller to fit both limits. It keeps its
shape, rotation, and transparency, and PNG pictures stay PNG. PlainRTF tells
you when a picture was made smaller, and the original picture file is
unchanged.

Pictures already in a note are never made smaller or removed, whatever their
size, and saving keeps them exactly as they were. On Windows, a picture too
large to draw shows as a gray box of its size. From Windows 0.4.0, a damaged
picture also shows as a gray box, labeled **Damaged Picture**: the rest of the
note opens, **Damaged Pictures** says how many there are, and saving keeps
the picture's data unchanged.

On Android, **Insert Image** reports **Inserted image, made smaller to fit
PlainRTF's picture size limit** when it made a picture smaller. A phone with
little memory may make the copy smaller than the limits. The
**Converted from Microsoft RTF** notice says how many pictures were made
smaller, and how many were left out because they were damaged or too large to
make smaller. A picture in a note that is over 50 megapixels shows as a gray
box of its size. From Android 1.4.0, a damaged picture in a note also shows as
a gray box, labeled **Damaged Picture**: the rest of the note opens,
**Damaged Pictures** says how many there are, and saving keeps the picture's
data unchanged.

On Android (from version 1.4.0), a note opens if its file is 128 MB or
smaller. A larger file shows **This note is too large to open on this
device**, and a note too large for the phone's memory shows a memory message.
Either way the file stays unchanged.

On iPhone, inserting a picture that was made smaller shows **Picture Made
Smaller**. Photos are still scaled to 2560 pixels on the longest side, as
before. The **Converted from Microsoft RTF** notice says how many pictures
were made smaller, and how many were left out because they were damaged or too
large to make smaller. A picture in a note that is over 32 MB or 50 megapixels
shows as a gray box of its size. From iOS 1.4.0, a damaged picture in a note
also shows as a gray box, labeled **Damaged Picture**: the rest of the note
opens, **Damaged Pictures** says how many there are, and saving keeps the
picture's data unchanged.
<!-- Verified from: platform/windows/plain_rtf/domains/documents/images.py [MAX_PICTURE_BYTES, MAX_PICTURE_PIXELS, fit_picture, read_picture_header]; platform/windows/plain_rtf/gui/views/images.py [insert_image_at, draw_placeholder]; platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [_read_image]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainrtf/adapters/EmbeddedImages.kt [DecodingPictureShrinker, ImageImporter, EmbeddedBitmapCache.bitmapFor]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainrtf/domain/documents/MicrosoftRtf.kt [finishPicture]; platform/ios/plain_rtf/ImageImport.swift [maximumPictureBytes, maximumPicturePixels, prepared, shrunk]; platform/ios/plain_rtf/EditorView.swift [insertImage]; platform/ios/plain_rtf/RTFDocument.swift [conversionNotice, damagedPicturesNotice]; platform/ios/plain_rtf/PlainTextRTFText.swift [isTooLargeToDraw, OversizedPictureAttachment, DamagedPictureAttachment, damagedPictureLabel]; platform/ios/plain_rtf/EditorView.swift [showingDamagedPicturesNotice] -->

### Remove an embedded image

1. Select the image's position in the document along with any text you intend
   to remove.
1. Press **Delete**, then review the surrounding text.
1. Save to persist the removal.

Each image occupies one position in the document. Only images still present
in the text area are included when saving.
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_build_editor, _save_document]; platform/windows/plain_rtf/gui/views/text_buffer.py [read_document_from_text, _look_image_name_at] -->

### Look up help while working

1. Open **Help**.
1. Choose **Keyboard Shortcuts** (**Ctrl+/**) for the list of shortcuts,
   **RTF Support** for the supported document features, or
   **About PlainRTF** for the version and links to the website, Privacy
   Policy, Terms of Service, and this manual.
1. Close the window to resume editing.

On iPhone from version 1.4.0, tap **More** in the editor, then **Help**, or
tap **Help** in **Settings**. The same **More** menu has **Save As** and
**Send Feedback**.
<!-- Verified from: platform/ios/plain_rtf/HelpView.swift [HelpView]; platform/ios/plain_rtf/EditorView.swift [toolbar]; platform/ios/plain_rtf/SettingsView.swift [SettingsView] -->
<!-- Verified from: platform/windows/plain_rtf/gui/menus/help.py [build_help_menu, show_rtf_support]; platform/windows/plain_rtf/gui/shortcuts.py [shortcut_rows, ShortcutsDialog]; platform/windows/plain_rtf/gui/about.py [AboutDialog, LINKS] -->

## Settings and Preferences

Open **File > Settings...**, or press **Ctrl+,**. Settings take effect at
once and are kept for the next time you start PlainRTF.

| Setting | What it does | Values | Default |
| --- | --- | --- | --- |
| **Appearance** | Shows PlainRTF light or dark. | **System** follows the Windows app mode, **Light**, or **Dark**. | **System** |
<!-- Verified from: platform/windows/plain_rtf/gui/menus/file.py [build_file_menu]; platform/windows/plain_rtf/gui/settings_dialog.py [SettingsDialog]; platform/windows/plain_rtf/config/settings.py [APPEARANCES, AppSettings]; platform/windows/plain_rtf/gui/views/root_window.py [_set_appearance, _poll_system_theme] -->

Appearance changes only how PlainRTF looks on screen. Colors saved in a
document never change with it; see
[About Colors in Dark Mode](#about-colors-in-dark-mode). The **Settings**
window also has **Send Feedback...** and **About PlainRTF**.
<!-- Verified from: platform/windows/plain_rtf/gui/theme.py [apply_palette]; platform/windows/plain_rtf/gui/settings_dialog.py [SettingsDialog] -->

On iPhone and Android (from version 1.3.0), tap the gear button on the
home screen to open **Settings**. A change applies at once and is kept for
the next time you open PlainRTF.

| Setting | What it does | Values | Default |
| --- | --- | --- | --- |
| **Appearance** | Shows PlainRTF light or dark. | **System** follows the device's Light or Dark setting, **Light**, or **Dark**. | **System** |
<!-- Verified from: platform/ios/plain_rtf/Appearance.swift [AppearanceChoice, AppearancePicker]; platform/ios/plain_rtf/SettingsView.swift [SettingsView]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainrtf/ui/info/SettingsScreen.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainrtf/domain/session/AppearanceStore.kt -->

Platform difference: on Android 12 and later, the launch screen follows the
**Appearance** choice. On Android 9 to 11, it follows the device's setting.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plainrtf/MainActivity.kt -->

The **Format** choices change document content and are saved in that
document. They are not preferences for later documents.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/format.py [build_format_menu]; platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [_format_style_attributes] -->

### About Colors in Dark Mode

In Dark mode the page is dark, so some saved colors would be hard to read.
On Windows (from version 0.3.0), Android, and iPhone (from version 1.3.0),
PlainRTF draws such text in a readable color on screen only. Black text
shows as white, and light text on a yellow highlight shows as black. Colors
that are easy to read show exactly as saved.

On Windows from version 0.4.0, and on Android and iPhone from version
1.4.0, a hard-to-read color such as dark blue shows as a lighter shade of
the same color, so blue text still looks blue. Black and dark gray text
still show as white, and text on a light highlight works as before.

The file always keeps the colors you chose. Saving in Dark mode writes the
same colors as saving in Light mode, and copied text keeps the saved colors.
<!-- Verified from: platform/windows/plain_rtf/gui/readable_colors.py [readable_color, refresh_readable_colors]; platform/windows/plain_rtf/gui/views/text_buffer.py [read_document_from_text]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainrtf/ui/editor/TextAppearance.kt [readableColor]; platform/ios/plain_rtf/ReadableColor.swift [ReadableColor.readable, ReadableColor.apply] -->

## Importing and Exporting

Use **File > Open...**, **Save**, and **Save As...** for native documents.
**File > Open...** also converts Microsoft RTF files on Windows from version
0.4.0. There is no export to Microsoft RTF, and no import or export of DOCX,
PDF, or HTML. Plain text files without the required header do not open
as documents; paste their text into a new note instead.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/file.py [build_file_menu]; platform/windows/plain_rtf/gui/views/root_window.py [_open_file, _save_document, _save_document_as, _handle_paste]; platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [parse_plain_text_rtf] -->

| Input or output | How to use it | Rules |
| --- | --- | --- |
| Plain Text RTF | Open with **File > Open...**, File Explorer's **Open with**, or by dropping one file on the window; write with **Save** or **Save As...**. | UTF-8, `PTRTF/1` header, valid markers; normally `.rtf`. |
| Microsoft RTF | Open the same ways; it opens as a new note. | Begins with `{\rtf`; up to 128 MB; never saved back. |
| Image files | Insert, paste, or drop them using the tasks above. | Must decode as an image; stored inside the document as PNG or JPEG. |
| Clipboard text | Paste into the document. | Ordinary text paste is used when the clipboard supplies no usable image. |
<!-- Verified from: platform/windows/plain_rtf/adapters/files.py [read_rtf, write_rtf]; platform/windows/plain_rtf/gui/views/root_window.py [_insert_image, _handle_paste, _handle_drop]; platform/windows/plain_rtf/domains/documents/images.py [decode_image] -->

The destination is the path you select in **Save Document**, not an automatic
export folder. Repeated image insertions add more images; they do not replace
earlier copies. Saving overwrites the destination file. For the native file
layout and a complete text example, see [Your Data Files](#your-data-files).
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_save_document_as]; platform/windows/plain_rtf/gui/views/images.py [insert_image_at]; platform/windows/plain_rtf/adapters/files.py [write_rtf] -->

## Commands and Shortcuts

### Launch from a Windows terminal

Run the command from the folder that holds `plain-rtf.exe`.

| Command or argument | Accepted values | What it does |
| --- | --- | --- |
| `./plain-rtf.exe` | Optional document path. | Opens the desktop editor. |
| First argument | An existing RTF file path; quote spaces. | Opens that document at startup, as File Explorer's **Open with** does. |
| Additional arguments | Ignored. | No additional action. |
<!-- Verified from: platform/windows/pyproject.toml [executable-name]; platform/windows/plain_rtf/main.py [_get_startup_path, main] -->

No named command-line options are defined. For example, `--help` would be
treated as a filename; use the **Help** menu for assistance.
<!-- Verified from: platform/windows/plain_rtf/main.py [_get_startup_path]; platform/windows/plain_rtf/gui/menus/help.py [build_help_menu] -->

### Use Windows menus and keys

| Menu | Command | Shortcut | What it does |
| --- | --- | --- | --- |
| **File** | **New** | **Ctrl+N** | Replaces the current document with an empty one after any save prompt. |
| **File** | **Open...** | **Ctrl+O** | Opens a native document. |
| **File** | **Save** | **Ctrl+S** | Saves to the current path, asking for one if needed. |
| **File** | **Save As...** | **Ctrl+Shift+S** | Saves to a chosen path and makes it current. |
| **File** | **Settings...** | **Ctrl+,** | Opens the Settings window. |
| **File** | **Exit** | **Alt+F4** | Closes after any save prompt. |
| **Edit** | **Undo** | **Ctrl+Z** | Undoes the last change. |
| **Edit** | **Redo** | **Ctrl+Y** | Redoes the last undone change. |
| **Edit** | **Cut** | **Ctrl+X** | Moves the selected text to the clipboard. |
| **Edit** | **Copy** | **Ctrl+C** | Copies the selected text. |
| **Edit** | **Paste** | **Ctrl+V** | Pastes an image when the clipboard holds one, otherwise text. |
| **Edit** | **Select All** | **Ctrl+A** | Selects the whole document. |
| **Format** | **Bold** | **Ctrl+B** | Toggles bold on the selection. |
| **Format** | **Italic** | **Ctrl+I** | Toggles italics on the selection. |
| **Format** | **Underline** | **Ctrl+U** | Toggles underlining on the selection. |
| **Format** | **Strikethrough** | None assigned. | Toggles strikethrough on the selection. |
| **Format** | **Font**, **Font Size** | None assigned. | Changes the selected text's typeface or point size. |
| **Format** | **Text Color**, **Highlight** | None assigned. | Changes the selected text's color or highlight. |
| **Format** | **Bullet List**, **Numbered List** | None assigned. | Toggles markers on the current or selected lines. |
| **Format** | **Align Left** | **Ctrl+L** | Aligns the current or selected paragraphs left. |
| **Format** | **Center** | **Ctrl+E** | Centers the current or selected paragraphs. |
| **Format** | **Align Right** | **Ctrl+R** | Aligns the current or selected paragraphs right. |
| **Format** | **Justify** | **Ctrl+J** | Justifies the current or selected paragraphs; Windows shows them left. |
| **Format** | **Insert Table** | None assigned. | Inserts the tab-separated template. |
| **Format** | **Insert Image...** | None assigned. | Chooses an image file to insert. |
| **Help** | **Keyboard Shortcuts** | **Ctrl+/** | Lists every shortcut, read from the menus. |
| **Help** | **RTF Support** | None assigned. | Describes the native format and features. |
| **Help** | **Send Feedback...** | None assigned. | Opens the feedback dialog. |
| **Help** | **About PlainRTF** | None assigned. | Shows the version and links to the app's pages. |
<!-- Verified from: platform/windows/plain_rtf/gui/menus/file.py [build_file_menu]; platform/windows/plain_rtf/gui/menus/edit.py [EDIT_ITEMS, build_edit_menu]; platform/windows/plain_rtf/gui/menus/format.py [build_format_menu]; platform/windows/plain_rtf/gui/menus/help.py [build_help_menu]; platform/windows/plain_rtf/gui/views/root_window.py [_bind_shortcuts] -->

On Windows from version 0.4.0, you can also reach every menu from the
keyboard. Press **Alt** or **F10** to select the menu bar, then press a menu's
underlined letter, such as **Alt+F** for **File** or **Alt+O** for
**Format**. Inside a menu, press an item's underlined letter or use the arrow
keys and **Enter**. Press **Esc** to close a menu. The **Font** list has no
letters, so use the arrow keys there.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/access_keys.py [add_access_keys, access_key_positions]; platform/windows/plain_rtf/gui/menus/menu.py [build_menu_bar] -->

On Windows from version 0.4.0, an **Edit** item that can't be used at the
moment, such as **Cut** with nothing selected, is gray.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/edit.py [build_edit_menu]; platform/windows/plain_rtf/gui/views/root_window.py [_usable_edit_items, _handle_paste] -->

In the editing area, **Enter** continues a list or inserts an ordinary line
break. On an empty list item it removes the marker. **Ctrl+V** uses the image
or text paste behavior described above.
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_build_editor, _handle_return, _handle_paste]; platform/windows/plain_rtf/gui/views/text_buffer.py [handle_return_in_list] -->

## Your Data Files

### Locate documents and diagnostic logs

| File | Location | Purpose and editing guidance |
| --- | --- | --- |
| Your `.rtf` documents | The folder you choose when saving. | Stores text, formatting, and embedded images. May be edited as UTF-8 text using the rules below. |
| Original image files | Wherever you selected them. | Read when inserted; the document stores its own image content. |
| `data/settings.json` | Under `%LOCALAPPDATA%/plain-rtf/`. | Your **Settings** choices. Change them in the **Settings** window rather than by hand; a damaged file is ignored and the defaults are used. |
| `logs/rtf-editor.log` | Under `%LOCALAPPDATA%/plain-rtf/`. | Diagnostic output. Read it when investigating problems; it is not a document or preferences file. |
| `logs/rtf-editor.1.log` through `logs/rtf-editor.3.log` | Beside the main log. | Older diagnostic output retained as the log rotates at approximately 1,000,000 bytes. |
<!-- Verified from: platform/windows/plain_rtf/adapters/files.py [read_rtf, write_rtf]; platform/windows/plain_rtf/gui/views/root_window.py [_save_document_as]; platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [_format_image]; platform/windows/plain_rtf/gui/app.py [launch_app]; platform/windows/plain_rtf/config/path_handler.py [LOGS_DIR, APP_ROOT]; platform/windows/plain_rtf/config/logging/log_config.py [configure_logging, _rotating_handler_factory] -->

Windows keeps the Microsoft Store version's copies of these files in that
app's own package folder, and removes them when you uninstall it.
<!-- Verified from: platform/windows/scripts/msix/build_msix.ps1; platform/windows/plain_rtf/config/path_handler.py [STORAGE_MODE, ROOT_DIR] -->

Use **Save As...** to change a document's storage location. Save or close the
document before editing its file elsewhere, then reopen it to load those
changes. An already-open document does not refresh from external edits, and
its next save writes its current contents over the file.
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_open_path, _save_document, _save_document_as]; platform/windows/plain_rtf/adapters/files.py [write_rtf] -->

### Read or edit a native document by hand

1. Open a saved document in a text editor that supports UTF-8.
1. Keep `PTRTF/1` as the exact first line, with no leading spaces.
1. Edit the body using ordinary text and, if needed, the markers below.
1. Save as UTF-8, then open the file in PlainRTF to check it.

This is a complete valid example:

```text
PTRTF/1
Meeting notes
[[bold=true]]Decisions[[/]]
• Confirm the date.
• Share the agenda.
[[font=Segoe%20UI;size=14;color=#ff0000]]Follow up tomorrow.[[/]]
```
<!-- Verified from: platform/windows/plain_rtf/adapters/files.py [read_rtf, write_rtf]; platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [parse_plain_text_rtf, _read_attributes, _read_style, _BodyReader] -->

A style starts with `[[name=value]]` and ends with `[[/]]`. Combine attributes
inside the opening marker using semicolons. Do not nest style spans. Line
breaks and tabs in the body remain line breaks and tabs in the document.
<!-- Verified from: platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [_read_attributes, _BodyReader, parse_plain_text_rtf] -->

| Attribute | Accepted value | Default when omitted or invalid |
| --- | --- | --- |
| `font` | A percent-encoded family name, such as `Segoe%20UI`. | Segoe UI. |
| `size` | Positive integer points, such as `14`. | 11 pt. |
| `color` | Lowercase hex color, such as `#ff0000`. | Automatic text color. |
| `background` | Lowercase hex color, such as `#fff59d`. | No explicit highlight. |
| `bold`, `italic`, `underline`, `strikethrough` | `true` enables the attribute; `false` disables it. | Disabled; only exact `true` enables it. |
| `align` | `center`, `right`, or `justify`. The paragraph takes the value on its first character. | Left. |
<!-- Verified from: platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [_read_style, _look_positive_integer, _look_color, _look_font_family, _look_enabled]; platform/windows/plain_rtf/domains/documents/models.py [DEFAULT_FONT_FAMILY, DEFAULT_FONT_SIZE] -->

Attribute names must contain lowercase letters and cannot repeat within a
marker. Unknown attributes are ignored. Unavailable fonts retain their saved
names; their on-screen appearance depends on font availability on the computer.
<!-- Verified from: platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [_read_attributes, _read_style, _format_style_attributes]; platform/windows/plain_rtf/gui/views/text_buffer.py [_ensure_style_tag, _look_style] -->

Escape literal markup characters in text as follows:

| Character wanted | Write in the file |
| --- | --- |
| `[` | `\[` |
| `]` | `\]` |
| `\` | `\\` |
<!-- Verified from: platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [_escape_text, _read_escape] -->

Embedded images have a single marker with these required attributes and no
closing `[[/]]`:

| Attribute | Required content |
| --- | --- |
| `image` | `png` or `jpeg`, matching the actual image bytes. |
| `width` | Positive integer display width in pixels. |
| `height` | Positive integer display height in pixels. |
| `payload` | Complete standard Base64 image bytes on one unwrapped line. |

Use the editor's image insertion commands to produce these markers. Invalid
image dimensions or an unsupported format prevent the document from opening.
From Windows 0.4.0, Android 1.4.0, and iOS 1.4.0, invalid Base64 or a payload
that does not match its declared format makes a damaged picture: the note opens
with a gray box, and saving keeps the payload unchanged. An empty payload counts
as a missing one, so the note still doesn't open. Saved image bytes are
contained in the file, not referenced by a separate filename.
<!-- Verified from: platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [_format_image, _read_image]; platform/ios/plain_rtf/PlainTextRTF.swift [readImage, imageMarker]; platform/ios/plain_rtf/PlainTextRTF+PictureCheck.swift [decodesFully, isComplete] -->

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| **Open Failed** says **PlainRTF can't open Word documents (.docx or .doc).** | The file is in Word's own format, not RTF. | In Word, choose **File > Save As**, save the document as **Rich Text Format (.rtf)**, then open that file. |
| **Open Failed** says **This file is not a Plain Text RTF document.** | The first line is not exactly `PTRTF/1`, and the file is not Microsoft RTF. | Open a native or Microsoft RTF document. For ordinary text, paste into a new note. |
| On Android, **Open Failed** says **This note is too large to open on this device.** | The file is over 128 MB. | Open it on Windows or an iPhone, or remove large pictures there, then open it again. |
| **Open Failed** says **This Microsoft RTF file is too large to open**, **has too much text to open**, **is too complex to open**, or **nests too deeply to open**. | The Microsoft RTF file is over 128 MB, over 10 million characters, or damaged. | In Word, save a smaller copy or split the document, then open that. |
| **Converted from Microsoft RTF** says pictures were left out. | The pictures are WMF, EMF, or another format PlainRTF doesn't keep. | Save the pictures as PNG or JPEG, then insert them with **Insert Image...**. |
| **Choose Another Name** | Save As chose the Microsoft RTF file the note was converted from. | Choose another filename, so the original stays unchanged. |
| **Open Failed** reports an unclosed marker, unclosed style span, or nested style spans. | Hand-edited markup is incomplete or nested. | Correct the file using the native-format rules above and reopen it. |
| **Open Failed** says **Plain Text RTF contains an invalid image marker**. | An image marker has no usable format, width, height, or payload. | Correct the image marker or remove it in a text editor, then reinsert the original image through **Insert Image...**. |
| **Damaged Pictures** says pictures in the note are damaged and show as gray boxes. | A picture's data is damaged; the rest of the note opened normally. | Delete the gray box and insert the original image again through **Insert Image...**. Until then, saving keeps the damaged data unchanged. |
| **Open Failed** reports a file access or decoding error. | The path cannot be read, or the file is not UTF-8. | Choose a readable native document and ensure hand-edited files are saved as UTF-8. The current document remains open. |
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_open_path]; platform/windows/plain_rtf/adapters/files.py [read_rtf]; platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [parse_plain_text_rtf, _BodyReader, _read_image] -->

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| **Save Failed** | The selected destination cannot be written. | Read the error, then use **Save As...** to select an existing writable folder. Unsaved changes remain in the editor. |
| **Select text to format it**, **Select text to change its font**, **Select text to resize it**, or **Select text to color it** | No text is selected. | Select the text and repeat the command. |
| **Insert Image Failed** | The selected file is unreadable or cannot be decoded as an image. | Choose a readable supported image file. |
| **Can't Use This Drop** | The drop held several files including an `.rtf` file, or no file PlainRTF can use. | Drop one `.rtf` file to open it, or readable pictures to insert them. |
| Pasting copied files inserts only one image. | Clipboard file paste selects the first readable image. | Drop multiple files onto the editor to insert several images. |
| A list keeps adding markers when you press **Enter**. | The current line is a recognized list item. | Press **Enter** on an empty list item, or toggle the matching list command to remove markers. |
| A wide image appears smaller. | Image display is reduced to fit the text area. | This is expected; PNG and JPEG source bytes are preserved in the document. |
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_save_document, _set_font_family, _set_font_size, _choose_text_color, _set_highlight, _toggle_style, _insert_image, _handle_drop]; platform/windows/plain_rtf/gui/views/images.py [look_clipboard_image_bytes, insert_image_at]; platform/windows/plain_rtf/gui/views/text_buffer.py [handle_return_in_list]; platform/windows/plain_rtf/domains/documents/images.py [decode_image] -->

For file errors, use the dialog's message first. The diagnostic log location
is listed above, but open/save errors are shown in dialogs and are
not explicitly written to that log.
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_open_path, _save_document]; platform/windows/plain_rtf/config/logging/log_config.py [configure_logging] -->

## FAQ

### Can I open RTF files saved from Word?

Yes, on Windows from version 0.4.0. Word's `.docx` format must be saved as Rich
Text Format (.rtf) first. **File > Open...** converts the file into a new note
and leaves the original unchanged; see
[Open RTF files from other apps](#open-rtf-files-from-other-apps). PlainRTF
saves only Plain Text RTF, so Word can't open the saved copy as formatted text.
<!-- Verified from: platform/windows/plain_rtf/adapters/files.py [read_document]; platform/windows/plain_rtf/gui/views/root_window.py [_open_path]; platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [format_plain_text_rtf] -->

### Does the editor save automatically?

No. Use **Save** or **Save As...**. New, Open, and Exit prompt when there are
unsaved changes; **Cancel** lets you return to the current document. There is
no recovery copy.
<!-- Verified from: platform/windows/plain_rtf/gui/views/root_window.py [_save_document, _new_file, _open_file, _on_close, _prompt_for_unsaved_changes] -->

### Do I need to send image files with my document?

No. Inserted images are embedded in the saved document as PNG or JPEG data.
<!-- Verified from: platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [_format_image, _read_image] -->

### Can I choose a custom font size or color?

The menus offer the sizes and colors listed above. Hand-edited native files
can specify other positive integer point sizes and lowercase `#rrggbb`
colors. There is no custom size entry field or color picker in the menus.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/format.py [build_format_menu]; platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [_look_positive_integer, _look_color] -->

### Why does changing bold affect the whole selection?

The command enables bold across the selection unless every selected character
is already bold, in which case it removes bold. Italic, underline, and
strikethrough follow the same rule.
<!-- Verified from: platform/windows/plain_rtf/gui/views/text_buffer.py [toggle_selection_style] -->

### Are tables and lists special document objects?

No. Tables use tabs and line breaks; lists use visible text prefixes. You can
edit their text directly, and list commands help add or remove the prefixes.
<!-- Verified from: platform/windows/plain_rtf/gui/views/text_buffer.py [insert_table, toggle_bullet_list, toggle_numbered_list] -->

## Feedback

Send bug reports and feature requests to
[feedback@plaintxtoffice.com](mailto:feedback@plaintxtoffice.com) or through the
[feedback form](https://plaintxtoffice.com/feedback/).

| Platform | How to open feedback |
| --- | --- |
| Android | **Send Feedback** on the home screen, in **Settings**, and in **About PlainRTF**. From version 1.4.0, the screen asks you to include what you did, what happened, and what you expected, and to remove anything private from an attached document. |
| iPhone | **Send Feedback** on the home screen, in **Settings**, and in **About PlainRTF**, and from version 1.4.0 in the editor's **More** menu. |
| Windows | **Help > Send Feedback...** or **Send Feedback...** in the **Settings** and **About PlainRTF** windows. Version 0.1.0 has no feedback command. |
<!-- Verified from: platform/windows/pyproject.toml [project]; platform/windows/plain_rtf/gui/menus/help.py [build_help_menu]; platform/windows/plain_rtf/gui/settings_dialog.py [SettingsDialog]; platform/windows/plain_rtf/gui/about.py [AboutDialog]; platform/windows/plain_rtf/gui/feedback.py -->

### Send feedback on Windows

Version 0.2.0 adds a feedback dialog. In version 0.1.0, which has no feedback
command, write to `feedback@plaintxtoffice.com` or use the
[feedback form](https://plaintxtoffice.com/feedback/).

1. Choose **Help > Send Feedback...**.
1. Click **Report a Bug** or **Request a Feature**. Your email app opens a
   message to `feedback@plaintxtoffice.com` with the app version, your
   Windows version and build, the processor architecture and the Tk version
   filled in; your documents are not included.
1. Review or change it, then send it. Nothing is sent unless you send it.
1. To use the website instead, click **Use the Web Form**. It opens the
   feedback form in your browser.
<!-- Verified from: platform/windows/plain_rtf/gui/menus/help.py [build_help_menu]; platform/windows/plain_rtf/gui/feedback.py [system_summary, feedback_mailto, WEB_FORM_URL] -->

## Glossary

| Term | Meaning |
| --- | --- |
| Plain Text RTF | This editor's UTF-8 document format, identified by `PTRTF/1`. |
| Selection | Text highlighted for replacement, removal, or formatting. |
| Insertion cursor | The position where typing or an inserted image appears. |
| Inline formatting | Font, size, colors, bold, italic, underline, or strikethrough applied to text. |
| Embedded image | Image content stored inside the document file. |
| Marker | A `[[...]]` instruction in the native file that describes styling or an image. |
| Unsaved changes | Edits not yet written to the document's file, indicated by a leading `*` in the title. |
<!-- Verified from: platform/windows/plain_rtf/domains/documents/plain_text_rtf.py [FORMAT_HEADER, _format_styled_text, _format_image]; platform/windows/plain_rtf/gui/views/text_buffer.py [_look_selection_range]; platform/windows/plain_rtf/gui/views/images.py [insert_image_bytes_at_cursor]; platform/windows/plain_rtf/gui/views/root_window.py [_update_title] -->
