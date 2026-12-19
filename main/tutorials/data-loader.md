<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)

<h1 id="help-data-loader-section">Data Loader</h1>

The Data Loader is where you start. Here you make a **Project** (one piece of
research, kept together), bring in your files, and turn them into **Data
Blocks**: the tables every tool works on. For example, a folder of 40
interview transcripts becomes one Data Block with 40 rows.

Getting data in takes two steps:

1. **Upload** copies files into Wordflow's file list. Your originals are not
   changed, and nothing can be analysed yet.
2. **Add** turns a file in the list into a Data Block in the open Project.

![The Data Loader: the Project panels at the top, Files & uploads below, and the Project Graph on the right](tutorials/assets/data_loader.png)

## In short

1. Type a name and click **Create Project**. See [Create a Project](#help-data-loader-create-workspace-name).
2. Click **Upload files** or **Upload folder**, or try **Import sample data**. See [Upload files and folders](#help-data-loader-upload-button).
3. Click **Preview** on a file to check that Wordflow reads it as you expect.
4. Click **Add** on a file, or **+** on a folder, then **Add to Project**. See [Add a file to the Project](#help-data-loader-add-button).
5. Click the new Data Block in the Project Graph, at the top right, to see it as a table.

## On this page

- [Which files Wordflow can read](#help-data-loader-file-kinds)
- [Create a Project](#help-data-loader-create-workspace-name)
- [Project manager](#help-data-loader-workspace-manager)
- [Files & uploads](#help-data-loader-files-section)
- [Upload files and folders](#help-data-loader-upload-button)
- [Add a file to the Project](#help-data-loader-add-button)
- [Add a folder or a ZIP](#help-data-loader-add-folder)
- [JSON files](#help-data-loader-json)
- [Import sample data](#help-data-loader-import-sample-button)
- [Import LDaCA collections](#help-data-loader-import-ldaca-button)
- [Organising files](#help-data-loader-file-organisation)
- [Citation notices](#help-data-loader-citation-notice) and [Troubleshooting](#help-data-loader-troubleshooting)

<h2 id="help-data-loader-file-kinds">Which files Wordflow can read</h2>

Upload what you have, then add it as the table says.

| What you have | Click | What it becomes |
|---|---|---|
| A folder of plain text files (`.txt`), one text in each | **+** on the folder | One Data Block with one row for each file; the text is in the `document` column |
| A ZIP of plain text files (a ZIP is one file that holds many, compressed) | **Add** | The same as a folder |
| One plain text file | **Add** | One row for each line of the file, in a column named `text` |
| A spreadsheet: Excel (`.xlsx`, `.xls`, `.xlsm`, `.xlsb`) or `.ods` | **Add** | One Data Block for each sheet you tick, named after the file and sheet, such as _hansard_Speeches_ |
| A CSV or TSV file (a table saved as text, with commas or tabs between columns) | **Add** | One Data Block; each line is a row |
| Word (`.docx`) or PDF files | Not read | Save each as plain text (`.txt`) first, and upload those; see [Saving Word files as plain text](#help-data-loader-word-to-text) below |

**Good to know**

- **Plain text must be saved as UTF-8**, the usual way of saving text today.
  A text file saved another way is skipped, and a message says so.
- <span id="help-data-loader-word-to-text"></span>**Saving Word files as plain
  text.** In Word, choose *Save As* and the file type *Plain Text (.txt)*.
  Word then asks how to save the text: choose *Other encoding*, then
  *Unicode (UTF-8)*. Do this for each transcript, and put the `.txt` files in
  one folder.
- Wordflow also reads files that other programs write: JSON (`.json`,
  `.jsonl`, `.ndjson`; see [JSON files](#help-data-loader-json)), and the
  compact table files Parquet, Avro and Arrow (`.parquet`, `.avro`, `.arrow`,
  `.ipc`, `.feather`).
- **Files of any other kind are stored but not listed**, because they cannot
  become Data Blocks. Uploaded Word or PDF files do not show in the file list.

<h2 id="help-data-loader-create-workspace-name">Create a Project</h2>

A Project keeps your Data Blocks, analyses and results together. You need an
open Project before you can add files to it.

![The Create Project panel, with the name and description boxes](tutorials/assets/data_loader/create_workspace.png)

The **Create Project** panel shows when no Project is open.

1. Type a name in **Project name**, such as the title of your study.
2. If you like, type a note in **Optional description**.
3. Click **Create Project**.

Two Projects can have the same name. Give each its own, or you will not be
able to tell them apart.

<h3 id="help-data-loader-create-workspace-button">The Create Project button</h3>

**Create Project** makes the Project and opens it straight away. It is greyed
out until you type a name. If files are waiting to be added, a note above the
name says which, and their Add window opens once the Project is created.

<h2 id="help-data-loader-active-workspace">The open Project</h2>

The **Active Project** panel shows which Project is open, how many Data
Blocks it has, and when it was made and last changed.

![The Active Project panel, with Rename Project and Project description](tutorials/assets/data_loader/active_workspace.png)

Your work is saved as you go; there is no Save button.

<h3 id="help-data-loader-rename-workspace-input">Rename Project</h3>

To change the name of the open Project, type the new name under **Rename
Project** and click **Rename**. To change its note, type under **Project
description** and click **Update description**.

<h2 id="help-data-loader-workspace-manager">Project manager</h2>

The **Project manager** lists every Project you have saved.

![The Project manager, with the open Project listed first and highlighted](tutorials/assets/data_loader/workspace_manager.png)

- **Open** opens a Project. The open Project is listed first and highlighted.
- **The star** beside a name marks a favourite. Favourites are listed after
  the open Project, then the others, most recently changed first.
- **…** beside a name shows the Project's description.
- **Download** saves the whole Project as one ZIP file in your Downloads
  folder.
- **Import Project** adds a Project from such a ZIP file.
- **Delete** removes a Project for good, after you confirm.

![A Project's description, opened from the … beside its name](tutorials/assets/data_loader/project_description.png)

**Sharing or moving a Project.** Click **Download**, send the ZIP to a
colleague or copy it to another computer, and use **Import Project** there.
This also moves a Project between the desktop app and a Wordflow server.

**Good to know**

- The ZIP holds the Data Blocks, the analysis tabs and their finished results.
  An analysis that was waiting or running is left out, and its tab is empty.
- Results made by a newer version of Wordflow that this version cannot read
  stay in your saved Project but are left out of the ZIP. A warning says how
  many tabs and analyses were left out.
- Inside the ZIP, each Data Block is a
  [Parquet](https://parquet.apache.org/) file: an open format for tables,
  much smaller than CSV, that Python and R can open directly.

<h3 id="help-data-loader-unload-button">Close a Project</h3>

Click **Close** beside the open Project. Closing deletes nothing: the Project
stays in the list, and **Open** brings it back. To change to another Project,
you need not close first: click **Open** on the other one.

<h2 id="help-data-loader-files-section">Files & uploads</h2>

The **Files & uploads** panel is Wordflow's file list: every file you have
uploaded or imported. Files here belong to you, not to one Project, so you
can add the same file to several Projects.

![The Files & uploads panel, with the upload and import buttons above the file list](tutorials/assets/data_loader/files_section.png)

The buttons above the list bring files in, and the buttons on each row add
it to the Project. If a file you expect is missing, click the refresh button
at the top right of the panel.

<h2 id="help-data-loader-upload-button">Upload files and folders</h2>

Uploading copies files from your computer into the file list. There are three
ways:

- **Upload files**: choose one or more files.
- **Upload folder**: choose one folder. Its subfolders come with it.
- **Drag and drop**: drop files, folders, or both onto the file list. If your
  web browser does not accept a dropped folder, use **Upload folder**.

**While an upload runs**

- It shows in the **Tasks** panel as **L - Upload**, with how much has been
  sent, the speed and the time left. You can keep working in other tools.
- **Cancel** (in the Data Loader) or **Stop** (in Tasks) ends it at once. Files
  already sent are kept; a file only partly sent is not.
- Reloading or closing the page ends an upload, so Wordflow asks first.
- If nothing is sent for a minute, the upload stops and says so. Some
  networks, such as campus networks, hold back large uploads.

**Before an upload starts, Wordflow checks it**

- **Nothing is ever overwritten.** If a file of the same name is already in
  the same place, nothing is uploaded and a window lists every clash. Rename
  or move the files and try again.
- **More than 1,000 files:** Wordflow advises a ZIP, because files are sent
  one by one (about 26,000 small text files took more than an hour). Make a ZIP
  of the folder and upload that: **Add** makes the same Data Block from it. To
  make a ZIP, right-click the folder and choose *Compress* (Mac) or *Compress
  to ZIP file* (Windows). **Upload anyway** sends the files as they are.
- **More than 50 MB on a shared Wordflow server:** Wordflow reminds you that
  the server is for trying Wordflow out, and is slow with a large collection.
  Install the [desktop app](https://sih.tools/wordflow) for those, or choose
  **Upload anyway**.

**Good to know**

- Wordflow sets no limit on the size of one file. On a Wordflow server, uploads
  count towards your storage space, and one larger than the space you have
  left is refused.
- A ZIP shows as one file. Its texts cannot be previewed or added one by one.
- Files and folders whose names start with a dot, and `Thumbs.db` files, are
  skipped, and the closing message says so.
- A folder that is receiving an upload cannot be deleted or moved until the
  upload ends.

<h2 id="help-data-loader-add-button">Add a file to the Project</h2>

**Add** turns a file in the list into a Data Block in the open Project. Each
file row has four buttons. In a narrow window they show as icons without
words; point to one to see its name.

![A file row with its Preview, Add, Download and Delete buttons](tutorials/assets/data_loader/file_operations.png)

| Button | What it does |
|---|---|
| **Preview** | Shows the first rows of the file as a table, so you can check it before adding |
| **Add** | Opens the Add window. Check the preview there, then click **Add to Project** |
| **Download** | Saves the file to your computer |
| **Delete** (the bin) | Removes the file from the file list, after you confirm |

![The Add File window, with a preview of the first rows and the Add to Project button](tutorials/assets/data_loader/add_file_dialog.png)

After **Add to Project**, the new Data Block appears in the Project Graph and
in the **Data Blocks** list. Click it to see it as a table in the Data Editor.

- **A spreadsheet with several sheets** opens a list of its sheets instead.
  Tick the sheets you want, and click a sheet to preview it. Each ticked sheet
  becomes its own Data Block.
- **A folder** has a **+** button in place of **Add**. See
  [Add a folder or a ZIP](#help-data-loader-add-folder).

**Good to know**

- **Maximise preview**, beside the close button of the Preview and Add
  windows, gives the window the whole screen, and **Restore size** brings it
  back.
- **Dragging a file or folder row onto the Project Graph** does the same as
  **Add** or **+**. The graph shows **Drop to add to the Project**; where you
  drop does not matter. Dropping a row inside the file list moves it instead.
- **With no Project open**, **Add** and dragging still work: the files wait,
  and a note above **Create Project** names them. Create or open a Project and
  the Add window opens. The files stop waiting if you click **Cancel** in the
  note, add something else, or go to another tool. They stay in the file
  list.
- A Parquet file can mark a category column as ordered. Wordflow cannot read
  that order: it lists the values A to Z and names the column in a message. To
  set the order, click the column's type in the Data Editor and choose
  **Category**.

<h2 id="help-data-loader-add-folder">Add a folder or a ZIP</h2>

A folder or a ZIP can hold texts, tables, or both. Click a folder's **+**, or
**Add** on a ZIP, and the Add window asks how to read it.

| Choice | What you get |
|---|---|
| **Texts as one Data Block** | One Data Block, with one row for each text file. The window opens on this choice |
| **Tables as separate Data Blocks** | One Data Block for each table file you tick |
| **JSON records as one Data Block** | One Data Block from the JSON files you tick; shown only when there are some. See [JSON files](#help-data-loader-json) |

<h3 id="help-data-loader-add-folder-texts">Texts as one Data Block</h3>

Every text file in the folder and its subfolders, or in the ZIP, becomes one
row. The Data Block has four columns:

| Column | What it holds |
|---|---|
| `file_path` | Where the file is, inside the folder or ZIP |
| `base_name` | The file's name without its ending, such as *2021_01_17_SmithInterview* |
| `extension` | The file's ending, such as *.txt* |
| `document` | The whole text of the file |

![The Add Folder window on Texts as one Data Block, with a preview of the four columns](tutorials/assets/data_loader/folder_add_dialog.png)

**Good to know**

- Only `.txt`, `.text`, `.md`, `.rst` and `.log` files become rows. PDF,
  Word, spreadsheets, CSV tables, files with no ending, and text files not
  saved as UTF-8 are skipped.
- After adding, a message counts the skipped files by ending, for example
  *50 files skipped while loading: pdf - 30, xlsx - 10, docx - 5, csv - 4,
  exe - 1*.
- A folder can hold at most 100,000 files, and its texts about 1 GB together.
- A ZIP inside a folder or another ZIP is never opened. The window names it;
  add that ZIP on its own.

<h3 id="help-data-loader-add-folder-tables">Tables as separate Data Blocks</h3>

This choice lists every table file in the folder and its subfolders, or in
the ZIP: CSV, TSV, JSON, Parquet, Avro, Arrow and spreadsheets. A spreadsheet
with several sheets is listed once for each sheet, such as
_survey.xlsx › Responses_ and _survey.xlsx › Codes_.

1. Tick the tables you want, or use **Select all** or **Select none**. None
   is ticked at first.
2. Click a name to preview that table.
3. Click the button, which says how many Data Blocks will be added.

Each ticked table becomes its own Data Block, named after the file (and the
sheet).

![The Add Folder window on Tables as separate Data Blocks, listing two table files above a preview](tutorials/assets/data_loader/folder_add_tables.png)

A table that cannot be added, such as an empty sheet, is left out. The others
are added, and a window lists each one left out and why.

**Texts with a table of details beside them.** Many collections keep the
texts as files, and each text's date, speaker or source in a CSV. Add the
texts with **Texts as one Data Block** and the CSV with **Tables as separate
Data Blocks**, from the same folder or ZIP. Then use
[Join](./preprocessing.md#help-preprocessing-join-section) in the Data Builder
to bring them together: match `base_name` in the texts with the column of
your CSV that holds the file names. The names must be written the same way in
both, without the `.txt` ending.

<h2 id="help-data-loader-json">JSON files</h2>

JSON is a format programs use to pass data on, such as the file a text
scanning (OCR) tool or a social media download writes. Most researchers never
need this section.

A JSON file need not be a table: it can hold several lists, one inside
another. So the Preview and Add windows have a **Rows from** menu, where you
choose which list becomes the rows.

- Wordflow lists every place in the file that holds records, with the number
  of rows each gives, and starts on the one with the most text.
- For example, an OCR tool's file may hold its text blocks under
  _pages › parsing_res_list_ and its boxes under
  _pages › layout_det_res › boxes_.
- Each record becomes a row, and each of its fields a column.

**Good to know**

- A field keeps its type when all its values are whole numbers, decimals,
  true or false, or text. A field that mixes them becomes text.
- A list or a group of fields inside a record is kept as JSON text, such as
  `[1, 2, 3, 4]`. Empty values stay empty.
- Plain values from the levels above the records are copied onto every row
  and named after their place, such as _pages.width_; _pages.number_ says
  which page a row came from. If a record has a field of the same name, the
  copied column's name ends in _(parent)_.
- A JSON Lines file (`.jsonl`, `.ndjson`) holds one record on each line.

**Several JSON files as one Data Block.** In the Add window of a folder, a
ZIP or a selection, choose **JSON records as one Data Block**.

- All JSON files are ticked at first, and every ticked file is read from the
  place chosen under **Rows from**. It starts on the place that suits the
  first ticked file, and stays as you set it once you choose.
- The first column, _file_path_, names the file each row came from. A
  _file_path_ field of the records' own is kept as _file_path (record)_.
- A folder or ZIP with JSON files and no text files opens on this choice.
- A file that is not valid JSON, is not saved as UTF-8, or has no records at
  the chosen place is left out. The others are added, and a window lists each
  file left out and why, such as _p2.json — Not valid JSON (line 3)_.
- Clicking a file that would add no rows says so in place of its preview.
  Untick it, or choose a place under **Rows from** that it has.

**JSON files of different shapes.** Choose **Tables as separate Data Blocks**
instead. Each JSON file becomes its own Data Block, read from the place that
suits it, or the one you choose under **Rows from** while previewing it.

<h2 id="help-data-loader-import-sample-button">Import sample data</h2>

**Import sample data** brings in ready-made collections, so you can try each
tool before you load your own files.

1. Click **Import sample data**.
2. Tick one or more collections. Each shows its size and the tools it suits.
3. Click **Import selected**. The collections appear in the file list under
   the **sample_data** folder, and are marked **✓ Imported** in the window.
4. In the file list, open the **sample_data** folder and click **Add** on a
   file, then **Add to Project**. Importing only brings the files in; this
   step makes the Data Block.

![The Import sample content window: each collection with the tools it suits, its size and ✓ Imported](tutorials/assets/data_loader/sample_data_dialog.png)

All sample data is public: try it freely, and delete it when you have
finished. If you use it in a publication, cite it: the quote icon
<img alt="quote icon" src="references/assets/mark_ref.png" style="display: inline; height: 1em; vertical-align: middle;">
beside a collection shows how.

<h2 id="help-data-loader-import-ldaca-button">Import LDaCA collections</h2>

**Import LDaCA collections** brings in a collection from the Language Data
Commons of Australia ([LDaCA Data Portal](https://data.ldaca.edu.au)).

1. Click **Import LDaCA collections**. The window lists the portal's
   collections, each with its number of items (an item is one piece of a
   collection, such as one interview or one recording) and its licence.
2. Type in **Filter collections** to narrow the list by name or description.
3. Click **Import** on a collection.

![The Import LDaCA collections window, with the filter box above the list](tutorials/assets/data_loader/ldaca_dialog.png)

The import runs in the background and takes from 30 seconds to a few minutes.
The collection then appears in the file list under the **LDaCA** folder, as a
Parquet file to add like any other. If it does not appear, click the refresh
button at the top right of the panel.

**What you get.** A collection is made of items, such as one interview or
one recording, and many collections keep one text file for each item.
Wordflow reads each item's text file:

- A plain text file becomes one row, with the text in the **text** column.
- A table of text, such as a transcript saved as CSV, becomes one row for each
  line of the table, for example each turn of speech. Its columns are kept as
  text, and you choose in each tool which one holds the words.
- Every row also has its item's details in columns that start with **item_**,
  such as **item_id** and **item_name**; **item_file** names the file the row
  came from.
- An item with no text keeps one row with its details. Sound files and
  annotation formats such as ELAN are not read.

**Restricted collections.** Some collections are open only to people who have
been given access. One that your LDaCA access token cannot read is marked
**Restricted**, with the licence to apply for. The token is a code you get by
signing in to the portal; it tells LDaCA who you are.

![A restricted collection, with Import metadata only and Update access token](tutorials/assets/data_loader/ldaca_restricted.png)

For a restricted collection you can:

- **Import metadata only**: one row for each item (for example each
  interview) with its description and speaker details, such as gender, birth
  date and location, but no text. The file has "(metadata)" in its name.
- **Import collection metadata**: offered instead for a collection marked
  **Collection description only**, which publishes no details of its items.
  You get one row that describes the collection.
- **Update access token**: opens **Settings**, at
  [**Portal**](./settings.md#help-settings-portal), to enter or change your
  token. When you save it, the list checks your access again. Close Settings
  to return to the list.

<h2 id="help-data-loader-file-organisation">Organising files</h2>

Use folders to keep the file list tidy, and tick several files to work on
them together.

**Make a folder.** Click the folder icon with a <kbd>+</kbd> (**Add folder
inside**) beside a folder to make one inside it. The same icon at the top of
the list makes a top-level folder.

**Move files and folders.** Drag a row onto a folder, or onto any file inside
that folder, to move it there. Drop it on empty space in the panel to move it
to the top level.

- A folder moves with everything inside it. It cannot go into itself or a
  folder inside it.
- A move is refused when the target already has something of the same name.

**Delete a file or folder.** Click its bin icon, then confirm. Deleting a
folder deletes everything inside it. This cannot be undone.

**Select several items.** Tick the box beside a file or folder. The box
appears when you point to a row, and on every row once something is ticked.

- Shift-click ticks everything between two rows.
- Ctrl-click (Cmd-click on a Mac) ticks or unticks one row.
- **Select all at root**, at the top of the panel, ticks every top-level item.
- Each open folder shows **Select all in** *folder* while you are selecting.

![Two files ticked, with the selection bar above the file list](tutorials/assets/data_loader/selection_bar.png)

With items ticked, the bar at the top says how many, and offers:

| Button | What it does |
|---|---|
| **Move to…** | Moves the selection into a folder, or to the top level (**Root folder**). You can also drag any ticked row |
| **Add** | Adds the selection to the open Project. You can also drag any ticked row onto the Project Graph |
| **Download** | Saves the selection as one ZIP file |
| **Delete** | Deletes the selection, after a window counts the files and folders affected |
| **Clear** | Unticks everything. Esc does the same |

**Good to know**

- **Add** asks the same question as [adding a folder](#help-data-loader-add-folder),
  and takes every ticked file and every file in a ticked folder.
- To leave a few files out of a folder, tick **Select all in** the folder,
  untick those files, then choose **Add**.
- `file_path`, and the paths in a downloaded ZIP, start from the folder that
  holds the whole selection: ticking `speeches` and `one.csv` gives
  `speeches/…` and `one.csv`.
- Delete or Backspace opens the delete window for the selection. To clear out
  the top level, choose **Select all at root**, then **Delete**.

<h2 id="help-data-loader-citation-notice">Citation and licensing notices</h2>

Some folders show a small quote icon (<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="13" height="13" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="display:inline;vertical-align:text-bottom"><path d="M16 3a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2 1 1 0 0 1 1 1v1a2 2 0 0 1-2 2 1 1 0 0 0-1 1v2a1 1 0 0 0 1 1 6 6 0 0 0 6-6V5a2 2 0 0 0-2-2z"/><path d="M5 3a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2 1 1 0 0 1 1 1v1a2 2 0 0 1-2 2 1 1 0 0 0-1 1v2a1 1 0 0 0 1 1 6 6 0 0 0 6-6V5a2 2 0 0 0-2-2z"/></svg>)
beside their name, mostly sample data and LDaCA collections. It means the
people who made the collection left a note on how it may be used.

**Click the icon (View README) to read the note.** It may give the citation
the collection asks for, its licence (such as Creative Commons or restricted
use), and copyright or access conditions.

**If you use such a folder in research or a publication, read the note and
follow it before you share or publish your results.**

<h2 id="help-data-loader-troubleshooting">Troubleshooting</h2>

| What you see | Why | What to do |
|---|---|---|
| Uploaded files are not in the list | Wordflow cannot read that kind, such as Word or PDF | Save them as plain text (`.txt`) and upload again; see [Which files Wordflow can read](#help-data-loader-file-kinds) |
| A CSV preview shows everything in one column | Its columns are not separated by commas | Save it again with commas, or as Excel |
| Some files were not added from a folder or ZIP | They are not UTF-8 text files, or they are tables | Read the message about skipped files; add tables with **Tables as separate Data Blocks** |
| One text file became many rows | A text file added on its own gives one row for each line | Put it in a folder and add the folder: each file is then one row |
| An LDaCA collection does not appear | The import is still running | Wait a moment, then click the refresh button |
| A Project is missing from the Project manager | Wordflow is looking in another data folder | Check **Settings → Project → Data folder** |

<h2 id="help-data-loader-defaults">What each setting starts as</h2>

What Wordflow uses if you change nothing.

| Setting | Starts as | Notes |
|---|---|---|
| Data folder | The usual folder for your operating system | Change it under **Settings → Project → Data folder** |
| Adding a folder or ZIP | **Texts as one Data Block** | With JSON files and no text files: **JSON records as one Data Block** |

## Practice exercise

1. Create a Project named **Practice Corpus**.
2. Click **Import sample data** and import one collection.
3. Click **Preview** on one of its files and look at the columns.
4. Click **Add**, then **Add to Project**, and find the new Data Block in the
   Project Graph.
5. Close the Project and open it again from the Project manager.

[← Back to Help home](./index.md)
