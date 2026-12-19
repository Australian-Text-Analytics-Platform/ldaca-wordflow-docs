<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)

<h1 id="help-export-section">Export</h1>

Export saves Data Blocks as files on your computer, so you can open them in
Excel, send them to a colleague, or keep them with a publication. For example,
save the quotations you extracted as an Excel file for a co-author. Export can
also save [a whole Project as one file](#help-export-bundle).

![The Export tool, with the Export Data Blocks and Export Project cards](tutorials/assets/export.png)

## In short

1. Click **Add Data Block** and choose what to export. See [Step 1](#help-export-data-blocks).
2. Choose a **Format**: CSV or Excel suit most people. See [Step 2](#help-export-format).
3. Click **Export 1 Data Block**. The file goes to your Downloads folder. See [Step 3](#help-export-results).

<h2 id="help-export-parameters">Choose what to export</h2>

Export has two settings: the Data Blocks to save, and the kind of file.

<h3 id="help-export-data-blocks">Step 1: Add the Data Blocks</h3>

The **Data Blocks** box holds what will be exported, as many Data Blocks as
you like.

- **Add Data Block** adds them one at a time. **Add all** adds every Data
  Block not yet in the box.
- A Data Block's **+** button, in the Project Graph or the **Data Blocks**
  list, adds it too. So does dragging it onto the tool.
- The **×** on a card takes that Data Block out, and **Remove all** empties
  the box. Neither deletes anything from the Project.

![The Data Blocks box with two Data Blocks added, and CSV chosen under Format](tutorials/assets/export/export_data_blocks.png)

<h3 id="help-export-format">Step 2: Choose a format</h3>

The **Format** list sets the kind of file. Every Data Block in one export gets
the same format.

![The Format list: CSV, Excel, JSON and Parquet](tutorials/assets/export/format_menu.png)

| Format | File ending | Choose it when |
|---|---|---|
| CSV | .csv | You want a file that opens almost anywhere, in Excel or any spreadsheet program. It keeps long texts whole; when a text is longer than 32,767 characters, open the file in LibreOffice Calc or Numbers, not Excel (see [Excel's cell limit](#help-export-excel-limit)) |
| Excel | .xlsx | You will open or share the table in Microsoft Excel, and no text is very long (see [Excel's cell limit](#help-export-excel-limit)) |
| JSON | .json | Another program asks for JSON |
| Parquet | .parquet | The Data Block is very large, or you will bring it back into Wordflow. It keeps every column's data type exactly |

**Good to know**

- **Dates with times** are written in [UTC](./glossary.md#help-glossary-utc)
  (world standard time), as Wordflow shows them. CSV, JSON and Parquet mark
  each time as UTC: a CSV reads `2020-10-16T23:00:00.000000+0000`, where
  `+0000` is the mark. Excel has no time zones, so an Excel file holds the
  same time with no mark.
- **CSV files open correctly in Excel**, with curly quotes and non-English
  text intact (Wordflow saves them in the form Excel expects).
- **Columns that hold lists**, such as tokens, are written in one cell in CSV
  and Excel files, in square brackets, such as `["save","the","reef"]`.
  [Topic coverage](./glossary.md#help-glossary-topic-coverage) columns
  (`TOPIC_coverage`, from Topic Modelling) are written as text too. Parquet
  keeps both as they are.

<h3 id="help-export-excel-limit">Excel's cell limit</h3>

An Excel cell holds at most 32,767 characters, and a sheet 1,048,576 rows.
Long documents, such as interview transcripts or news articles, are often
longer than a cell. This matters for Excel files, and for CSV files opened in
Excel.

- **Excel files.** Wordflow will not write a text too long for a cell, because
  Excel would cut it short. It stops, names the column, and shows a suggestion
  beside **Format**. In Export, choose CSV or Parquet. In a Concordance or
  Quotation download, untick that column (usually the document column): the
  other columns are short and fit Excel.
- **CSV files keep the full text, but Excel cannot show it.** Excel splits the
  long text into extra rows, so the columns no longer line up, on Windows and
  on Mac. The file itself is correct.
- **Programs that open long texts correctly.** LibreOffice Calc (free, for
  Windows, Mac and Linux) and Numbers (Mac) show each document in one cell,
  and R and Python read the CSV in full. Google Sheets also limits long cells.

<h2 id="help-export-results">Step 3: Download</h2>

The button under **Format** saves the file, or files, to your Downloads
folder.

<h3 id="help-export-run">Export the Data Blocks</h3>

- **One Data Block:** click **Export 1 Data Block** for one file in the format
  you chose.
- **Two or more:** the button reads, for example, **Export 3 Data Blocks**.
  You get one ZIP (one file that holds many, compressed) with a file for each
  Data Block, in the order of the box.

Files in the ZIP are named after their Data Blocks. When names are the same
(capital letters aside), a number is added so no file replaces another: two
Data Blocks both called _notes_ give `notes` and `notes_2`.

**A shortcut for one Data Block.** Point to it in the Project Graph or the
**Data Blocks** list, open **More options** (the sliders icon), and choose
**Export**. Choose the format in the window and click **Export**.

![The Export window opened from a Data Block's menu: choose a format, then Export](tutorials/assets/export/node_export_dialog.png)

<h3 id="help-export-bundle">The whole Project as one file</h3>

**Export Project archive**, in the **Export Project** card, saves the whole
Project as one ZIP: its Data Blocks, its analysis tabs and their results. Use
it to back up, share or move a Project, and bring it back with **Import
Project** in the Data Loader. It is the same file as **Download** in the Data
Loader's [Project manager](./data-loader.md#help-data-loader-workspace-manager).

![The Export Project card, with the Export Project archive button](tutorials/assets/export/export_project.png)

<h2 id="help-export-troubleshooting">Troubleshooting</h2>

| What you see | Why | What to do |
|---|---|---|
| The button does nothing | Your web browser blocked the download | Allow downloads from Wordflow in the browser's settings |
| A file opens with strange characters | The program did not read it as UTF-8 | Excel reads Wordflow's CSV files correctly. Elsewhere, choose UTF-8 when opening the CSV, or export as Excel |
| The Excel export stops with a message | More than 1,048,576 rows, or a text longer than 32,767 characters | Export as CSV or Parquet; see [Excel's cell limit](#help-export-excel-limit) |
| A CSV opens in Excel with text in the wrong rows | Excel splits a text longer than 32,767 characters into extra rows | Open it in LibreOffice Calc or Numbers, or leave the long column out |
| Times are hours off from your local time | Wordflow keeps and exports times in UTC | Add or subtract your time zone's difference. CSV, JSON and Parquet files mark the times as UTC; Excel files hold the same times with no mark |
| A Parquet file will not open | The program does not read Parquet | Open it in Python or R, or add it to Wordflow again |

<h2 id="help-export-defaults">What each setting starts as</h2>

What Wordflow uses if you change nothing.

| Setting | Starts as | Notes |
|---|---|---|
| Format | CSV | CSV, Excel, JSON or Parquet |

## Practice exercise

1. Add one Data Block, choose **CSV**, and export it. Open the file.
2. Add a second Data Block and export again. The download is now a ZIP.
3. Open the ZIP and check that it holds one CSV for each Data Block.
4. Choose **Parquet**, use **Add all**, and export every Data Block together.

[← Back to Help home](./index.md)
