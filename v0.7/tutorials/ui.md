<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)

<h1 id="help-ui-overview">User Interface Overview</h1>

The Wordflow window has three columns. In the sidebar on the left you choose a tool and see your data. The tool you are using fills the middle. On the right is your Project: a picture of your data above, and a table of it below.

![The Wordflow main window with its parts numbered 1 to 9: the sidebar on the left, a tool (here Concordance) in the middle, and the Project Graph above the Data Editor on the right](tutorials/assets/ldaca_main.png)

The numbers on the picture are the numbers in the table under **On this page**, below.

A **Data Block** is a table of your data: one row for each text, with columns for the text and for information about it, such as its date or author. A **Project** keeps the Data Blocks and results of one piece of research together. The [Glossary](./glossary.md) explains these and other words.

## In short

1. In [Views](#help-ui-tool-choice), open the **Loader**, create a Project, upload your files and add them to the Project. Each file you add becomes a Data Block.
2. Click a Data Block in [Data Blocks](#help-ui-data-selection) to read it in the [Data Editor](#help-ui-data-viewer).
3. Open a tool in **Views** and [drag the Data Block onto it](#help-ui-data-selection).
4. Choose the tool's settings, then [**Preview** to check and **Run** for the whole result](#help-ui-preview-run-clear).
5. Choose **Add to Project** to keep a result as a new Data Block, or download it.

## On this page

| | Part | Where it is | What it is for |
|---|---|---|---|
| 1 | [Views](#help-ui-tool-choice) | Top of the sidebar | Choose a tool |
| 2 | [Data Blocks](#help-ui-data-selection) | Sidebar, below Views | See and select your data |
| 3 | [Tasks](#help-ui-task-centre) | Sidebar, below Data Blocks | Follow work that takes time |
| 4 | [Project Graph](#help-ui-workspace-graph-view) | Top right | See which Data Block was made from which |
| 5 | [Data Editor](#help-ui-data-viewer) | Bottom right | Read and change a Data Block as a table |
| 6 | [Tool Interface](#help-ui-tool-interface) | Middle | The settings and results of the tool you chose |
| 7 | [Data folder](#help-ui-working-directory) | In **Settings** | Where Wordflow keeps your work |
| 8 | [Appearance](#help-ui-appearance) | In **Settings** | Light or dark colours |
| 9 | [Help and Feedback](#help-ui-help-feedback) | Bottom of the sidebar | Read Help or write to the team |

Also on this page: [Switch Project](#help-ui-change-project), [column tools](#help-ui-data-editor-column-tools), [data types](#help-ui-data-types), [Basic and Advanced](#help-ui-tool-mode), [Preview, Run and Clear](#help-ui-preview-run-clear) and [regular expressions](#help-ui-regular-expressions).

<h2 id="help-ui-tool-choice">1. Views</h2>

The **Views** list at the top of the sidebar holds Wordflow's tools. Click a name to open that tool in the middle of the window.

- [**Data Loader**](./data-loader.md): create or open Projects, upload your files and add them to a Project.
- [**Data Builder**](./preprocessing.md): make new Data Blocks from the ones you have, for example by filtering rows, splitting them into groups or joining two tables.
- [**Frequency**](./token-frequency.md): count the most common words, and compare two collections of texts.
- [**Concordance**](./concordance.md): find a word or phrase and read every place it occurs, with the words around it.
- [**Trends**](./sequential-analysis.md): count texts over time, or by a number or category, such as age or party.
- [**Topic Modelling**](./topic-modeling.md): find recurring themes by grouping passages that are similar in meaning.
- [**Quotation**](./quotation.md): find what people are reported to have said, with who said it and the verb used, such as *said*.
- [**Annotation**](./annotation.md): code texts by hand, or with the help of an AI model.
- [**Export**](./export.md): download Data Blocks or a whole Project.

To save space, the sidebar shows three of these with shorter names: **Loader** (Data Loader), **Builder** (Data Builder) and **Topics** (Topic Modelling). The tools themselves, and Help, use the full names.

![The Views list in the sidebar](tutorials/assets/ui/views_list.png)

**Hiding tools you don't use.** The pencil icon beside the heading (**Edit visible views**) opens a list of the tools with a tick beside each. Untick a tool to hide it from the sidebar. Tick it again to bring it back. The Data Loader is always shown.

![The Edit visible views list, with every tool ticked](tutorials/assets/ui/edit_visible_views.png)

**Good to know**

- The list is as tall as its entries, and grows or shrinks when you show or hide a tool.
- Drag the line below the list to choose a height yourself. That height stays until Wordflow is started again.
- In a short window the list leaves room for the other sections and scrolls.

<h2 id="help-ui-data-selection">2. Data Blocks</h2>

The **Data Blocks** list shows every Data Block in the open Project. Click one to select it and open it in the [Data Editor](#help-ui-data-viewer).

### Selecting

- Click a Data Block to select it. Click it again to deselect it. Click several in turn to select several.
- Each selected Data Block opens as a tab in the Data Editor.
- This list and the [Project Graph](#help-ui-workspace-graph-view) always show the same selection, so you can select here when the right column is hidden.
- The heading shows how many are selected out of the total, for example **2/12** (only the total when none is selected).
- **Clear selection** beside the heading (a crossed-out circle) deselects them all.

### How the list reads

- **Colour.** Each Data Block has its own colour, the same in the Project Graph and in charts. It stays grey until a tool first analyses it, so the colour also shows which Data Blocks you have used.
- **Outline and pin.** A selected Data Block has a dark outline. A pinned one shows a blue pin at its start.
- **Order.** Pinned Data Blocks come first, then selected ones, then the others.
- **Long names.** A long name keeps its end and fades at its start. Rest the pointer on it to read it in full, or drag the right edge of the sidebar to widen it.

![The Data Blocks list: candidate_info is pinned, and the two outlined Data Blocks are selected](tutorials/assets/ui/data_blocks_list.png)

### Buttons on a Data Block

Point to a Data Block to show its three buttons.

- **The pin** keeps it at the top of this list. Click it again to unpin.
- **More options** (the sliders icon) has **Rename**, **Make a copy**, **Export** and **Delete**. **Export** opens the same window as in the Project Graph, with every export format.
- **+** (**Add to tool**) adds the Data Block to the tool you are using.

![More options open on a Data Block in the list](tutorials/assets/ui/data_block_menu.png)

### Adding a Data Block to a tool

Selecting a Data Block only opens it in the Data Editor. A tool works only on the Data Blocks in its own Data Blocks box. There are three ways to put one there:

- Drag it onto the tool, from this list or from the Project Graph. On a touch screen, drag sideways from the list; an up or down swipe scrolls it.
- Click its **+** button.
- Click **Add Data Block** in the tool's Data Blocks box.

Some tools have several boxes, such as Annotation's Annotation, Codebook and Example Data Blocks. There, **+** makes the Data Block follow the pointer until you click the box you want. Press Esc or right-click to cancel.

**Good to know**

- Most tools take a limited number of Data Blocks. The box heading shows it, for example **Data Blocks (1/2)**.
- **Remove all** in the box heading takes every Data Block out of the tool. It does not delete them from the Project.

<h2 id="help-ui-task-centre">3. Tasks</h2>

The **Tasks** list shows work that takes time: the analyses of the open Project, and files being imported or uploaded. You can keep working while they run.

### How tasks are named

Each analysis task is named after its tab and starts with the tool's letter.

The letters are **F** for Frequency, **C** for Concordance, **T** for Trends, **TM** for Topic Modelling, **Q** for Quotation, **A** for Annotation, and **L** for the Data Loader's imports and uploads.

- A new tab is named with the letter and a number, such as **F-1**. Numbering continues from the highest number used.
- A tab you renamed "JP vs AUS" shows as **TM - JP vs AUS**. The task name follows the tab when you rename it.
- A Concordance opened from a word in Frequency reads, for example, **C - yeah**.
- A file import reads, for example, **L - Sample data import**.

### Reading a task

- Click a row to show or hide its details.
- The finished steps of one tab share a row. Its details list each step, such as **Preview** and **Run**, the Data Blocks it used and when it finished.
- A step that failed or is still running has its own row, for example **C-2 · Run**.
- A **Run** on two Data Blocks shows as one task. Its details say how each Data Block went, with the reason if one failed.
- The arrow at the right end of a row opens that task's tab. For a file import it opens the Data Loader. Once the import has finished, it opens the folder the files went to, and the details say what was imported, for example "Imported 12 files (48 MB) to sample_data/ADO/reddit".
- Failed and cancelled tasks are listed first, then running ones, then finished ones.
- A long name keeps its beginning and end and fades in the middle. Rest the pointer on it to read it in full.

![The Tasks list with the C-1 row open to show its Preview and Run steps](tutorials/assets/ui/tasks_panel.png)

### Stopping and clearing

- **Analyses.** Tasks only shows their progress. To stop, clear or rerun one, go to its tab.
- **Imports and uploads.** One that is waiting or running shows **Stop**. If stopping fails, the row stays so you can try again.
- A successful import or upload leaves the list by itself 10 minutes after it finishes, and dims in its last minute.
- Failed and cancelled ones stay until you click **Clear** in their details, so you don't miss an error.
- The brush button beside the **Tasks** heading clears every finished import and upload at once. Running ones stay.
- Clearing a task removes only its line in Tasks, never the files it imported.

**Good to know**

- Failed and cancelled imports that you have not cleared also go when you start Wordflow again on your own computer, and when you sign out of a [Wordflow server](./glossary.md#help-glossary-server). A Wordflow server also clears any that are older than a week.
- The green dot beside the heading shows that the list is receiving live updates. If the connection drops, a message and a **Retry** button appear instead.
- To give Tasks more room, click the **Views** or **Data Blocks** heading to fold that section away, or drag the line between the sections.

<h2 id="help-ui-workspace-graph-view">4. Project Graph</h2>

The **Project Graph**, at the top right, is a picture of your Project. Each Data Block is a box, and a line runs from it to every Data Block made from it. Changing a Data Block in the Data Editor does not add a box.

### The title bar

- **Collapse**, at the left end of the title bar, hides the whole right column (the Project Graph and the Data Editor). A small button at the top right edge of the window brings it back. In a narrow window the right column sits below the tool.
- **Rename**, beside the Project's name, renames the open Project.
- <span id="help-ui-change-project"></span>**Switch Project**, at the right end, opens another Project without going to the Data Loader.
  - Wordflow asks you to confirm, then closes the current Project and opens the one you chose. Your work is saved as you go.
  - While a task is still running, the Projects in the list cannot be chosen and a note says so. Wait for the task, or stop it in its tab, then switch.

![The Switch Project menu in the Project Graph title bar](tutorials/assets/ui/change_project.png)

### Selecting Data Blocks

- Click a Data Block to select it. Click it again to deselect it. Selected Data Blocks are outlined, here and in the [Data Blocks](#help-ui-data-selection) list.
- To select several at once, hold Shift and drag a box around them. Every Data Block the box touches is selected.
- Each Data Block shows its name. Zoomed in far enough, it also shows its size, for example **2,380 rows × 7 columns**.

### A Data Block's menu

Point to a Data Block. Two buttons appear below it.

- **More options** (the sliders icon) has **Rename**, **Make a copy**, **Export**, **Undo**, **Redo** and **Delete**. A copy is named after the original with `_copy` added, for example `speeches_copy`.
- **+** adds the Data Block to the tool you are using.

![A Data Block in the Project Graph, zoomed in, with More options open](tutorials/assets/ui/graph_node_menu.png)

### Moving around and zooming

- To move the graph, drag its empty background, or scroll with two fingers on a trackpad or with the mouse wheel.
- To zoom, pinch on a trackpad, or hold Ctrl (⌘ on a Mac) while scrolling.
- Data Blocks stay where Wordflow places them. They cannot be moved by hand.
- To see more of the graph, drag the left edge of the right column, or the line between the graph and the Data Editor.

### The control panel

A narrow panel of buttons sits at the top left of the graph. At its top is the number of selected Data Blocks out of the total, for example **0/2**. Rest the pointer on a button to see its name.

![The Project Graph control panel, with the pointer on the Drag to pan button](tutorials/assets/ui/graph_controls.png)

- <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" width="13" height="13" style="display:inline;vertical-align:text-bottom"><path d="M32 18.133H18.133V32h-4.266V18.133H0v-4.266h13.867V0h4.266v13.867H32z"/></svg> **Zoom in** and <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 5" width="13" height="2" style="display:inline;vertical-align:middle"><path d="M0 0h32v4.2H0z"/></svg> **Zoom out** make the Data Blocks larger or smaller.
- <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 30" width="13" height="12" style="display:inline;vertical-align:text-bottom"><path d="M3.692 4.63c0-.53.4-.938.939-.938h5.215V0H4.631A4.63 4.63 0 0 0 0 4.63v5.216h3.692V4.631zM27.354 0h-5.2v3.692h5.215c.53 0 .938.4.938.939v5.215H32V4.631A4.63 4.63 0 0 0 27.354 0zm.954 24.746c0 .53-.4.938-.939.938h-5.215V29.338h5.215A4.63 4.63 0 0 0 32 24.708v-5.215h-3.692v5.253zm-23.677.938a.939.939 0 0 1-.939-.938v-5.253H0v5.215A4.63 4.63 0 0 0 4.631 30h5.215v-3.692H4.631v.376z"/></svg> **Fit view** shows the whole graph if its names can still be read. A large graph is shown from its first Data Blocks instead; scroll to see the rest. When zoomed out, Data Blocks show only their names and sit closer together.
- **Drag to pan / Drag to select** chooses what dragging the empty background does. Click the button to switch.
  - **Drag to pan** (a hand icon) moves the graph. The graph starts in this mode.
  - **Drag to select** (a dashed box) draws a selection box without holding Shift. In this mode, drag with the right mouse button to move the graph.
- **⊘ Clear selection** deselects every Data Block. Tabs pinned in the Data Editor stay open.
- **Delete (n)** deletes the selected Data Blocks after you confirm.
  - The confirmation lists them with a tick each. Untick any you selected by mistake to keep them, then click **Delete**.
  - Analysis tabs that use a deleted Data Block close too, with their results. Data Blocks made from it stay.
  - A Data Block that is open in a pinned tab but not selected is not deleted.

**Clear selection** and **Delete** are greyed out when nothing is selected.

### Dragging to and from the graph

- **A Data Block onto a tool.** Drag a Data Block from the graph, or from the **Data Blocks** list, onto a tool. The Data Block itself stays where it is. A small label follows the pointer and says where it will go, and the tool's boxes are highlighted.
  - Release it on a box, such as **Data Blocks (1/2)** or Annotation's **Codebook**, to add it after the ones already there. A box that is full says so and refuses it.
  - If the tool has only one box, release it anywhere on the tool.
  - Releasing it anywhere else, or pressing Esc, cancels.
  - This works with a mouse, a trackpad or a touch screen.
- **A Data Block onto the Data Editor.** Drag a Data Block from the graph onto the Data Editor to open it there as a [pinned tab](#help-ui-data-editor-pinned-tabs), shown but not selected. The Data Editor has a dashed outline while you drag, and the label says **Open as a pinned tab** once the pointer is over it. Data Blocks dragged from the **Data Blocks** list go onto tools only.
- **A file onto the graph.** Drag a file or folder from the Data Loader's file list onto the graph to add it to the Project. A ticked row brings the whole selection. The same Add window opens as for the file's **Add** button (see [Add file to Project](./data-loader.md#help-data-loader-add-button)).

<h2 id="help-ui-data-viewer">5. Data Editor</h2>

The **Data Editor**, at the bottom right, shows a Data Block as a table. Here you read your data and change a Data Block's columns and their values, without making a new Data Block. Tools that make a new Data Block, or change which rows are present, are in the [Data Builder](./preprocessing.md).

### Tabs

Each selected Data Block has a tab in the Data Editor's title bar, and so does each one you pin there.

- Click a tab to show that Data Block.
- Each tab has the colour of its Data Block, stronger on the tab that is showing.
- The **×** on a tab closes it. The Data Block is deselected, and unpinned if it was pinned.
- Drag tabs to change their order. When they do not all fit, scroll the row of tabs or use the arrows at its ends.
- To rename a Data Block, click its tab, then double-click the name, type the new one and press Enter. Analysis tabs are renamed the same way.

![The Data Editor's title bar and tools: two tabs, the first one pinned](tutorials/assets/ui/data_editor_header.png)

<h4 id="help-ui-data-editor-pinned-tabs">Pinned tabs</h4>

A tab normally goes when you deselect its Data Block. Pin a tab to keep it open, for example to look at one Data Block while you select and work on others.

- Click the pin at the start of a tab to pin it. The pin is hollow on an unpinned tab and filled on a pinned one. Click it again to unpin.
- A pinned tab stays when its Data Block is deselected, when you use **Clear selection**, and when the Data Builder's Join or Stack selects the Data Block it has just made.
- A Data Block dragged from the Project Graph onto the Data Editor opens as a pinned tab. Dropping one that is already open pins its tab. This works on an empty Data Editor too.

**Good to know**

- A pinned Data Block need not be selected. It is then not outlined in the Project Graph, and the graph's **Delete** leaves it alone.
- Unpinning a tab whose Data Block is not selected closes it, since nothing else keeps it open. Its pin then reads **Unpin and close tab**.
- Pins last while the Project is open. They are not kept when you close the Project, switch to another or reopen Wordflow.
- Deleting a Data Block closes its tab, pinned or not.
- This pin is separate from the pin in the [Data Blocks](#help-ui-data-selection) list, which keeps a Data Block at the top of that list.

### Buttons in the title bar and tools row

- **Maximise Data Editor**, at the right end of the title bar, gives the table the whole window and hides the sidebar, the tool and the Project Graph. **Restore layout** in the same place, or Esc, goes back with every size you set as it was. The layout also comes back when the last tab is closed, or when you go to another tool.
- **The arrow** at the right end of the title bar lists every tab in alphabetical order. Choose one to show it. Each name has its pin at the end of the row: click it to pin or unpin that tab. The list stays open so you can pin several. A very long name shows its start and end, with the middle faded.
- **Overview** shows the Data Block's rows and columns and a short summary of one text column: documents, empty documents, duplicate documents (identical to an earlier one), the total number of words, and the shortest document, the middle one (median), the average (mean) and the longest.
  - Words are counted between spaces. Text with few spaces, such as Chinese or Japanese, is counted in characters instead.
  - The figures are worked out when you open it, so they always match the current data.
- **The download icon** beside **Overview** saves the Data Block shown as CSV or Excel, without going through the Export view.

![The list of Data Editor tabs with their pins, opened from the arrow at the right end of the title bar](tutorials/assets/ui/data_editor_tab_list.png)

### Renaming

Every name you can change (tabs, columns, the Project, Data Blocks) is edited the same way.

- Enter saves and Esc cancels. Clicking elsewhere saves an edited name.
- If a name cannot be used, for example because it is taken, a message says why. The box stays open with the name selected so you can fix it.
- Press Enter to try again, or click elsewhere without changing it to keep the original name.

<h3 id="help-ui-data-editor-column-tools">Column tools</h3>

The column tools (**Add column**, **Find & replace** and **Clean text**) are in the row under the title bar. They change the columns of the Data Block shown, whether or not it is selected. They never add, remove or reorder rows, and never make a new Data Block.

![The Data Editor's column tools, with the Add column menu open](tutorials/assets/ui/data_editor_tools.png)

#### Add column

- **Combine columns** makes one text column from several. Write the column names in curly brackets, with any text you want between them: `{title}: {body}` gives each row its title, a colon and a space, then its body.
  - Type `{` to pick a column from a list that narrows as you type, or use **Insert column**.
  - Any other text, such as separators or labels, is kept as written. Columns of any type are joined as text.
  - Under **When a value is missing**, choose whether it counts as blank text or leaves the combined value empty.
  - A template with no column, such as `Hansard`, gives every row that same value.
- **Count words, characters, or matches** adds a number for each row: its words, its characters with or without spaces, or the matches of a text or pattern. Words are runs of text between spaces or line breaks. The new column goes to the right of the one counted.
- **Copy column.** The copy goes to the right of the original and is named like a copied file: `text copy`, then `text copy 2`.
- **Extract text.** Copies the matches of a text or pattern into a new column.
- **Split column** makes several columns from one. Choose the **Number of columns**. Then type what separates the parts, such as a comma, a space or several characters, and press Enter. You can add more than one.
  - Tick **Also split at each new line** for line breaks.
  - Split from the left so the last column keeps the rest, or from the right so the first column keeps the rest. With two columns and `_`, the file name `2021_01_17_Smith` gives `2021` and `01_17_Smith` from the left, or `2021_01_17` and `Smith` from the right.
- **Map values…** gives each value of a column a new value. See [Map values](#help-ui-map-values) below.

<h4 id="help-ui-map-values">Map values</h4>

**Map values** makes a new column in which you give each value of a column a new value, for example to group parties into sides or to fix spelling variants. Open it from **Add column**, or from a column's settings menu.

- Each value is listed with its number of rows, 50 to a page, most common first. Choose **A to Z, ignoring case** to bring variants such as *greens* and *Greens* together.
- Type the new value beside each one. Values you have typed are suggested in the other boxes, so several values can share one group.
- A blank box leaves the cell empty, and a warning says how many rows will be empty. **Fill the rest** copies the original value into every blank box, so you need only type the changes.

**Good to know**

- At most the 500 most common values are listed. A note says how many more there are, and whether they keep their value or become empty.
- Empty cells have their own **(empty)** row.
- Numbers and dates are listed and matched as shown. The new column is text.

#### Find & replace and Clean text

- **Find & replace** replaces a text, in the same column or in a new one.
- **Clean text** tidies a text column, in the same column or in a new one. It can:
  - trim spaces and collapse repeated spaces;
  - change case: lowercase, UPPERCASE or Title Case;
  - remove punctuation, digits or web links, or the tags left in text copied from web pages (HTML) or XML files, such as `<p>` or `<speaker>`. With XML, the other markup goes too, and codes such as `&amp;` become the characters they stand for (`&`).

**Text or pattern.** Find & replace, Extract text and Count look for plain text as you write it. Tick **Use regular expression** to look for a pattern instead. A plain `.` finds only full stops, while the pattern `.` finds any character. See [Regular expressions](#help-ui-regular-expressions).

#### How a column tool works

1. Choose the tool from the tools row, or from a column's settings menu, where that column is already chosen.
2. The tool opens in a panel above the table, in place of the Project Graph.
3. Choose its settings. The table previews the result with the affected columns highlighted, and the panel says how many rows change in the whole Data Block.
4. Click **Apply**. Nothing is saved until you do. The change is one step, so **Undo** reverses it.
5. The tool stays open on the same column, ready for the next change. **Cancel** discards settings you have not applied. **Close**, or the **×**, closes the tool.

![Clean text open above the table: the text column is highlighted and the panel reports 1,779 rows changed](tutorials/assets/ui/column_tool_panel.png)

**Good to know**

- **Seeing the graph.** **Show Project Graph** shows the graph while a tool is open, and **Back to** *tool* returns. With the Data Editor maximised, the tool still opens above the table, without **Show Project Graph**.
- **Where the table scrolls.** The table scrolls so the column you are editing is at the left edge, with any new column beside it. For **Combine columns**, whose column is added at the end, it scrolls to the end. Scrolling or clicking in the table yourself stops this for the current preview.
- **New columns.** A column the preview adds is marked **Preview** in its header. Its type, sorting and menu wait until you apply.
- **Suggested names.** With **A new column, right of it**, the new column gets a suggested name, such as `text replaced`, `text cleaned` or `text matches`, so the preview appears at once. Press Tab to accept the grey suggestion and edit it, or type your own.
- **Copy column** previews the copy as soon as it opens, and the panel says to choose **Apply** to add it. **New column name** shows in grey the name the copy will get. Type another name there to save renaming it afterwards.
- **A column can become text.** When **Find & replace** or **Clean text** saves to the same column of a category, number or date column, that column becomes a text column. The panel says so before you apply, and **Undo** restores its type and values together.
- **Changing Data Block.** If you show another Data Block while a tool has unfinished settings, Wordflow asks whether to **Keep editing** or **Discard** them.
- **Column names** are used exactly as written, with any spaces at the start or end. A CSV heading `ID, text` names the second column ` text`.
- **Long column lists** can be narrowed by typing, in every tool.

### Delete columns

**Delete columns** opens a list of the Data Block's columns. Each is followed by its first value as an example, or *(empty)* when it has none.

1. Tick the columns to remove. You can filter the list, or use **Select all** and **Select none**.
2. Confirm. They are removed in one step, so a single **Undo** brings them all back.

At least one column must remain.

![The Delete columns window with three columns ticked](tutorials/assets/ui/delete_columns.png)

### Undo and Redo

**Undo** and **Redo**, at the right end of the tools row, step back and forward through the changes made to the Data Block shown. They are also in the Data Block's menu in the Project Graph.

- Each Data Block has its own history, of up to 50 changes.
- The history lasts while the Project is open. After you close and reopen it, your data is as you left it, but there is nothing to undo.

### Column headers

Each column header shows the column's name and a symbol for its data type, the kind of value it holds. Point to the symbol to see the type's name.

| Symbol | Data type |
|---|---|
| `Aa` | Text |
| tag | Category |
| `123` | Whole number |
| `1.2` | Decimal |
| calendar | Date (a calendar date with no time of day, such as a publication date) |
| clock | Date and time |
| timer | Elapsed time (time into a recording, such as a transcript's `7:58.5`) |
| tick box | True / false |
| list | List (of text, or of other values) |
| pie chart | Topic coverage |

![A column header: pin, name, sort, data type and settings](tutorials/assets/ui/column_header.png)

The buttons in a header, from left to right:

- **Pin** keeps the column at the left edge. Pinned columns take at most half the Data Editor's width. When they need more, they scroll sideways on their own while the other columns scroll in the rest, and rows stay aligned.
- **Sort** (the up and down arrows) sorts the table by that column. Empty cells stay at the bottom either way.
- **The data type symbol** converts the column to another type. See [Changing a column's data type](#help-ui-data-types).
- **Expand** appears on a column whose values are longer than about 45 characters, such as a text column or a column of web addresses. Such a column is shown narrow with its values cut short. Expand shows more, and resting the pointer on a cell shows the whole value.
- **Settings** (the sliders) has that column's tools (**Find & replace**, **Clean text**, **Extract text**, **Split**, **Count**, **Map values**, **Copy column**) and **Rename** and **Delete**.

You can also double-click a column's name to rename it.

![A column's settings menu](tutorials/assets/ui/column_menu.png)

**Good to know**

- The same symbols stand before column names wherever you choose columns: in every tool, in the **Show metadata** and **Compare to** menus above result tables, and in the **Add to Project** and download windows. A few short lists, such as Topic Modelling's **Colour by**, and the Data Loader's file previews show names alone.
- A topic coverage column (`TOPIC_coverage`, added by Topic Modelling's **Add to Project**) holds, for each row, how much of its text belongs to each topic ([topic coverage](./glossary.md#help-glossary-topic-coverage)), not one value. It cannot be sorted or converted, and its settings menu offers only **Copy column**, **Rename** and **Delete**.
- A column that is empty in every row is a text column, since nothing in it says what type it is. Convert it once it has values.
- Cells with no value, blank text (nothing, or only spaces) and numbers that could not be worked out are all shown as [empty cells](./glossary.md#help-glossary-empty), in the table, in previews and in Row Details.

<h3 id="help-ui-data-types">Changing a column's data type</h3>

A column's data type is the kind of value it holds: text, a number, a date and so on. Change it when Wordflow has read a column the wrong way, for example dates that came in as text, so that tools such as Trends can use them. To change it, click the data type symbol in the column header and choose a type. The menu lists the types by name, with the current one ticked.

![The data type menu of a column](tutorials/assets/ui/column_type_menu.png)

A type change never stops because of messy data. A value that cannot be converted, such as the typo `5OO` in a column changed to whole number, becomes empty. A warning says how many there were and gives the row and value of the first, so you can find and fix it. **Undo** restores them while the Project is open.

#### The conversion window

Some conversions open a window first: text or a category to a date, text to a number, and a date to text.

- It says how the values are written and shows a few rows with what they become.
- It checks the whole column first, for example *2,380 of 2,400 values convert; 20 would become empty*.
- **Convert** is available once the check has run.

**When some values don't convert**

- The window lists each one once, most frequent first, with its number of rows and the row where it first appears (up to 200 different values).
- To fix them, close the window, use **Find & replace** or **Map values** on the column, and convert again. Your file is not changed.
- **Add these rows as a Data Block** puts those rows in a new Data Block, named for example `tweets_created_at_not_converted`, so you can read them in full. It is for looking: fix the values in the column you are converting. The button is not shown with more than 200 different values, or when a value is too long to list whole.
- To convert without fixing them, tick **Keep** *the column* **as it is and put the converted values in a new column**. The new column, named for example `created_at_date`, appears to the right. Values that don't convert are empty there and still readable in the column you kept. **Undo** removes the new column.

#### Category

A category column holds a small set of values in a fixed order, such as parties or age groups. Choosing **Category** opens a window that lists the column's values in order. That order is used wherever the values appear: table sorting, Filter's value list, Group, the Trends axis and groups, and the Topic Map colour legend.

- **Ready-made orders.** Text starts **A to Z**, where numbers inside values count as numbers, so *Q9* comes before *Q10*. Numbers and dates start **Smallest first**. You can also choose **Z to A**, **Largest first**, **Most rows first** or **Fewest rows first**.
- **Your own order.** Drag the values. With the keyboard, move to a value, press Space, move it with the arrow keys and press Space again.
- **Changing it later.** Choose **Category** again on the column.

**Good to know**

- Empty values are not a [category](./glossary.md#help-glossary-category) and are always last. Blank text (nothing, or only spaces) becomes empty.
- A column with more than 150 different values asks before listing them, because the list will be long to arrange.
- For a long column, or the Data Block's [document column](./glossary.md#help-glossary-document-column), Wordflow reads the first 10,000 rows and asks before reading the rest. So choosing **Category** on a column of long texts by mistake does no harm: cancel when Wordflow asks.
- The window lists at most 300 values. With more, it says how many are not shown; the order buttons still order every value, and only the listed ones can be dragged. Such a column is usually better kept as text.
- A column with more than 10,000 different values cannot be a category.

#### Text to a date, or a date and time

Wordflow reads the column's first values and lists the **Formats that fit**, with how many values each reads and an example. Most columns need nothing more: choose the format, check the result and convert.

- It knows the common ways of writing dates, dates with times and time zones, Twitter dates (`Thu Oct 01 23:59:59 +0000 2020`) and email dates.
- Converting to a date keeps the date and leaves out the time, as the example beside each format shows.
- **Day or month first.** Dates such as `03/01/2020` can be read both ways. When every value can, Wordflow reads them day first and says so. **Read month first** switches.
- **Two-digit years** (`30/01/20`) need a century, and Wordflow never guesses it. Choose **1900s**, **2000s**, or **Split at** a year: with 50, `00` to `49` are 2000s and `50` to `99` are 1900s.

**Making your own format.** Turn on **Advanced** at the top right of the window. It stays as you leave it on this computer.

- Under **What each part of** *a value* **is**, each part of one value (`30`, `01`, `2020`) has a menu saying what it is: Day, Month, Year, Hour, Month name, Time zone and so on.
- **Format code** below shows the same format as a code (`%d/%m/%Y`), for anyone who prefers to type it. The full list is in [Python's date format codes](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes).
- A format you make is listed with the formats that fit as **Your own format**, so it stays in view when **Advanced** is off.
- When no format fits, the menus show without **Advanced**.

**A date inside longer text.** A date in a file name such as `2021_01_17_SmithInterview` is found too, and the rest is ignored.

- If Wordflow doesn't find it, name the date's parts and choose **Ignore (not part of the date)** for the text before or after it. **Ignore the rest** does this for every part you have not named. A part in the middle of the date can't be ignored.
- Ignoring a part ticks **Find the date inside longer text**, below the format code. So does typing a format code that reads only part of the value shown.
- Tick it yourself when the value shown is only a date but other values have words around the date, such as `about 2020-10-17`. Without it, those values don't convert.

#### Numbers to a date

A column of numbers can be one of two things.

- **Unix time**: a count of seconds (or milliseconds, microseconds or nanoseconds) since 1 January 1970, which many programs use. Wordflow suggests the unit that fits.
- **Excel day number**: days since 30 December 1899, as Excel stores dates. `43831` is 1 January 2020. It is listed but never chosen for you, because ordinary counts can look like one.

#### Text to a number

- Choose the **Decimal mark** (point or comma) and the **Thousands separator** (comma, point, space, apostrophe or none).
- Tick **Ignore currency signs, % and other symbols** so that `$1,234.50` becomes `1234.5`.
- With a thousands separator, digits must be in groups of three: `1,234` converts and `1,23` does not.
- Converting text or decimals to a whole number rounds to the nearest, with halves away from zero: `2.5` becomes `3` and `-2.5` becomes `-3`.
- Whole numbers written as text keep every digit, so long identifiers such as `9007199254740993` stay distinct. A number too large for a whole-number column (beyond about 9.2 quintillion) becomes empty and is counted in the warning.

#### A date to text

Choose how the dates are written, from examples such as `30/01/2020`, `30 January 2020` or `Thursday 30 January 2020`, or build your own from the parts (Day, Month name, Year and so on).

#### Elapsed time

Elapsed time is time into a recording, such as the start of each line of a transcript. It shows as minutes and seconds, `7:58.5`, or with hours from an hour on, `1:23:20.25`. The fraction of a second appears only when it is not zero.

To make elapsed time from another column:

- **Text** such as `7:58`, `07:58.5`, `1:23:20` or `00:07:58,542` (as in subtitle files): choose **Elapsed time**. A time with two parts, such as `7:58`, is minutes and seconds unless you choose **hours and minutes**.
- **Numbers**: choose what they count: milliseconds, seconds, minutes, hours, or days (as Excel stores times, so `0.25` is 6 hours).
- **A date and time**: its time of day becomes the elapsed time.

Elapsed time can become **Text** (written like `7:58.542`, `0:07:58` or `07:58`), or a **Decimal** or **Whole number** of milliseconds, seconds, minutes or hours. `7:58.5` is `478.5` seconds; whole numbers round to the nearest.

**Good to know**

- A spreadsheet column of times without a date loads as elapsed time, and a message says so.
- Sorting, Filter (type times like `7:58`), Group, Aggregate (sum, mean, smallest and largest) and Trends all work with elapsed time.
- Exports keep it: CSV writes it as text such as `7:58.5`, and Excel as a time in Excel's `[h]:mm:ss` format.

#### How dates and times are shown

- Dates and times show year first, for example `2020-01-30 14:05`. Seconds appear only when they are not zero.
- Wordflow keeps and shows every time in [UTC](./glossary.md#help-glossary-utc), the world's standard time, not in your local time. A time written with a time zone is converted: 9:00 in Sydney (`09:00 +1000`) shows as `23:00` on the day before. A time written with no time zone is kept as written.
- To type a date, for example in the Data Builder's Filter, write it year first, such as `2020-12-31`, or `2020-12-31 14:05` for a date and time.
- Charts write dates for reading instead, for example *18 Oct 2020* or *Oct 2020*, the same for every user.

### Row Details

Click any row to open **Row Details**, which shows everything in that row.

- **Document** shows the full text of the Data Block's [document column](./glossary.md#help-glossary-document-column): the text column you chose for it in an analysis tool, such as Frequency or Concordance. A Data Block made from it keeps the same one. The heading names the column, for example *Document: text*. A Data Block with no document column yet has no such part.
- **Metadata** lists every other column with its value, such as speaker, date or source.
- **Previous row** and **Next row**, at the bottom, step through the rows in the table's order. The table changes page with you when you pass the first or last row of a page.
- **The Left and Right arrow keys** do the same, in every window with such buttons: Row Details, Topic Modelling's **Previous passage** and **Next passage**, and the Concordance, Quotation and Annotation row views. While you type in a box or use a menu, the arrow keys stay with it.
- **Pin a field** to check the same columns in row after row. Click the pin beside a field's name. Pinned fields move to a **Pinned** list at the top and stay there as you step through rows, in every tool's Row Details. Click the pin again to unpin. Pins are cleared when the window closes.

![The Row Details window](tutorials/assets/ui/row_details.png)

### Pages and scrolling

- The table is shown a page at a time. Use the controls at the bottom to choose how many rows a page shows and to move between pages.
- Scroll up and down with the mouse wheel. Hold **Shift** to scroll sideways.

![The page controls below the table](tutorials/assets/ui/pagination.png)

<h2 id="help-ui-tool-interface">6. Tool Interface</h2>

The middle column shows the tool you chose in [Views](#help-ui-tool-choice). Every tool is laid out the same way: its name and a short description at the top, then its settings, then its results.

Most tools work in three steps: choose the settings, check a preview, then make the result.

### Tabs

- **Tabs inside a tool.** Some tools have several parts, such as Filter, Group, Join and Stack in the Data Builder. Click a tab to move between them.
- **Analysis tabs.** Each analysis tool can hold several analyses side by side, each in its own tab. **+** in the row of tabs opens another.
- To keep one tab in each tool, turn off **Enable multi-tab** under **Settings → General**. The note on the **+** button says so too, and a hint at **+** offers **Turn off tabs…**, which shows the way there step by step.

<h3 id="help-ui-analysis-layout">Settings above, results below</h3>

In the analysis tools (Frequency, Concordance, Trends, Topic Modelling, Quotation and Annotation), the settings sit above the results, and each part scrolls on its own.

- Once there are results, drag the bar between the two parts to give either more height. With the keyboard, move to the bar and use the arrow keys.
- Double-click the bar to go back to the usual heights. Each tool remembers its own.
- The results (tables, lists and charts) share the space below the bar.
- To size one result on its own, drag its bottom-right corner, as with the Stop words box. The others share what is left. Double-click the corner to let it fill the space again. In Topic Modelling, for example, make the bubble chart shorter to give the topic lists more room.
- A word cloud keeps a height that follows its width until you resize it.

<h3 id="help-ui-maximise">Maximise results</h3>

**Maximise results**, at the right end of the bar between the settings and the results, gives the results the whole window, for a small screen or for concentrated reading.

- The sidebar, the Project Graph, the Data Editor, the tabs and the settings are hidden. A line at the top names the tool and the tab.
- Everything in the results works as before, including resizing each result.
- Click **Restore layout**, or press Esc, to go back. Your settings, your selections and every size you set are as you left them.
- The layout also comes back when you go to another tool or Project, or when the results are cleared.

**Good to know**

- Contextual Hints wait until the layout is restored. A suggestion that points at a setting offers **Show settings**, which restores the layout.
- Maximising is not remembered when Wordflow is reopened.

<h3 id="help-ui-tool-mode">Basic and Advanced</h3>

Some tools have an **Advanced** switch at the top right of their settings. With it off, the tool is in its Basic mode: it shows the settings a first analysis needs and uses its standard values for the rest.

- Turn **Advanced** on to see and change the other settings, listed together under **Advanced settings**.
- Turning it off hides them again, and the next run uses their standard values. Wordflow remembers what you had set and brings it back when you turn **Advanced** on.
- A result already on screen stays as it was run.
- Each tab remembers its mode on this computer. A new tab starts in the mode you last chose for that tool.

**Good to know**

- In [Trends](./sequential-analysis.md), **Advanced** shows **Normalise against**, which sets the Data Block your counts are compared with.
- In the Data Builder, [Group](./preprocessing.md#help-preprocessing-split-group-section) has the switch too. Turning it on adds two choices: where the date or number ranges start, and grouping by a second column.
- While **Advanced** is off, a small blue line beside the switch reminds you that more settings are there. Choose **Got it** to hide it for that tool on this computer until Wordflow is next updated. It also hides when [Suggestions](./settings.md#help-settings-suggestions) are off.

### Help icons and moving between tools

- A **?** icon sits beside many controls. Point to it for a short reminder of what the control does. Click it to open the matching Help section.
- A blue **i** opens the **About** page for a tool. A quote mark opens a reference: how to cite, or a source and its licence.
- The arrows at the top of the window go back and forward between the tools you have visited.
- The search box beside them (**Open quick access**) lists the analysis tabs of the open Project, for example **Frequency: F-1**. Type to narrow the list, and choose a tab to open it.

![The quick access list of analysis tabs](tutorials/assets/ui/quick_access.png)

<h3 id="help-ui-preview-run-clear">How Preview, Run and Clear work</h3>

The analysis tools share three buttons.

- **Preview** works out a first few pages of results so you can check your
  settings quickly. Where a tool offers it, use Preview before a long Run.
- **Run** works through all of your data. Use it for the final result, for
  sorting on every column, for charts of the whole result, and before
  **Add to Project**.
- **Clear results** removes this tab's Preview and Run results so you can start
  again. It does not remove Data Blocks you have already added to the Project.
  It does not undo changes written to a Data Block either: use **Undo** in the
  Data Editor for that.

What to expect:

- **Results keep the data they were made from.** Preview and Run each take a
  copy of the settings and the data at the moment you choose them. If you later
  edit the Data Block or change a setting, the results on screen do not change.
  To see the effect, choose Preview or Run again.
- **A button is greyed out when its result is already on screen.** After a
  Preview or Run finishes, its button is greyed out, because the result
  matches your settings. It becomes available again when you change a setting
  that affects it, and greys out once more if you change the setting back.
- **Settings are locked while a task runs.** Use **Stop** to cancel it. The
  running task also appears in **Tasks**.
- **Preview results say so.** In Concordance and Quotation, **Add to Project**
  and the download icon for the result table stay greyed out until Run
  finishes. Point to one to see why. Concordance also adds **(Preview)** to
  each Data Block's title and to the dispersion chart's title, including the
  title of a downloaded chart, because a Preview chart covers only the
  documents on the current page.
- **After a failure or a stop**, you can change the settings again, but Preview
  and Run stay off until you choose **Clear results**. Annotation is the
  exception: its Preview and Run replace the tab's earlier results, so they
  turn on again without **Clear results**. The message explains what went
  wrong. **Details** has the technical text for a feedback report.
- **Results stay with the tab.** They are still there when you move to another
  tool, or close and reopen the Project.

<h2 id="help-ui-working-directory">7. Data folder</h2>

The data folder is where Wordflow keeps your Projects, your imported files and your settings, and the language models some tools download the first time you use them.

- On first start, Wordflow uses the usual place for your computer and remembers it. There is nothing to choose.
- If that folder cannot be used, for example because Wordflow is not allowed to save there, a setup screen says so and lets you choose another.
- The desktop app opens your computer's folder window. In a browser, type the full location (path) of a folder on the computer that runs Wordflow.
- To change it later, open **Settings → Project → Data folder**. Wordflow reloads after the change. Your Projects and files stay in the old folder: Wordflow does not copy them, and shows them again only when you choose the old folder again.
- On a Wordflow server, the person who runs it sets the data folder, and **Settings** says so.

<h3 id="help-ui-tool-caches">Tool caches</h3>

Some steps are slow, so Wordflow keeps their results (a cache) and reuses them
when you run a tool on the same text. **Topic Modelling** keeps the text
it has read into its model. The **Tokeniser** keeps text it has already split
into tokens, the units Wordflow counts. The caches grow with every collection
you analyse and are not cleared by themselves.

**Settings → Project → Tool caches** shows how much space each cache uses.
**Clear** removes one cache after you confirm. Nothing in your Projects changes;
the next run of that tool on the same text is slower while the cache fills
again. If an analysis is using the cache, Wordflow asks you to try again when it
finishes.

<h2 id="help-ui-appearance">8. Appearance</h2>

Open **Settings** (the gear icon at the top right) **→ General → Appearance**, and use the switch to change between **Light 2026** and **Dark 2026**. The window changes at once, and your choice is saved with your account.

Charts and Data Block colours are the same in both. Downloaded chart images keep a white background.

![The Appearance setting](tutorials/assets/ui/appearance.png)

<h2 id="help-ui-help-feedback">9. Help and Feedback</h2>

The **Help** and **Feedback** buttons are at the bottom of the sidebar.

### Help

- **Help** opens these pages in a window of their own. Clicking any **?** icon opens Help at the matching section.
- The **−** and **+** buttons at the top right of Help make the text smaller or larger. The number between them returns it to 100%.
- Click a picture to open it in a larger window. There, **+** enlarges it up to four times, **Fit** shows the whole picture again, and an enlarged picture can be scrolled or dragged. **Close** or Esc returns to Help.

### Feedback and error messages

- **Feedback** opens a form for reporting a problem, asking for a feature or asking a question. It goes straight to the developers. Please do not include confidential information.
- When something goes wrong, the message says what happened in plain words. Many messages also have **Details**: technical text that helps the developers find the problem.
- To report an error, use **Copy details**, then **Send feedback**, and paste the details into the form. Please do this if the same error keeps happening.

### The title bar

The icons beside the **Wordflow** name open **About Wordflow** (i) and **Cite Wordflow** (quote mark). Click the **Wordflow** name to open the [Wordflow website](https://sih.tools/wordflow), where the desktop app can be downloaded, or the LDaCA logo to open the [LDaCA website](https://www.ldaca.edu.au/). Both open in a new tab, or in your web browser from the desktop app.

![The Wordflow name, the About and Cite icons, and the LDaCA logo in the title bar](tutorials/assets/ui/title_bar.png)

<h3 id="help-ui-hint-system">Contextual Hints</h3>

A **Contextual Hint** is a short tip that points out the next control to use when you first reach a step in a tool.

- A hint never dims or blocks the page. It outlines what it points at, pulsing when that is a button to click, and you can keep working while it shows.
- Doing what it shows counts as **Got it**: clicking the button, or a button in the area it outlines. So does choosing **Got it** or pressing Enter.
- The next hint waits for your next click or key press, so you can first do what this one showed.
- Choose **Not now**, or press Esc, to pause hints without marking any as seen. They stay paused while you remain in that tool, even if you change tab. Leave the tool and come back to see the hint again.
- A hint you have marked as seen does not appear again until you choose **Reset Contextual Hint history** under **Settings → Guidance**. See [Bringing acknowledged hints back](./settings.md#help-settings-reset-hints).

**Turning hints off.** Untick **Show contextual hints** under **Settings → Guidance**. A hint's **Turn off hints…** shows the way: it points at the Settings gear, then at **Guidance** and at the option, which you untick yourself.

<h3 id="help-ui-suggestions">Suggestions</h3>

A **Suggestion** appears, with a lightbulb, when a result or a run looks unusual. While it shows, a pulsing border marks the settings that may help.

- For example, one appears when a Concordance **Preview** finds no matches on the page it checked, or when Topic Modelling puts most passages in one topic. [Suggestions](./settings.md#help-settings-suggestions) on the Settings page lists every case and what each suggests.
- A suggestion never stops you and needs no closing. It fades once you carry on with other things (typing in a box does not count). **Dismiss** closes it at once. Either way it comes back when the same thing happens again.
- A suggestion never puts its pulsing border on a button that would throw away results, such as **Clear results** or **Stop**. It only names the button, so you do not click it by accident.
- Clicking a **Run** button that is greyed out outlines what it is waiting for, such as an empty **Tokeniser model** in Frequency.

**Turning suggestions off.** Untick **Show suggestions** under **Settings → Guidance**. A suggestion's **Turn off suggestions…** shows the way there, as **Turn off hints…** does.

<h2 id="help-ui-regular-expressions">Regular expressions</h2>

A regular expression is a short pattern that describes the text you are looking for, instead of the exact text. One pattern can find both *colour* and *color*, every year written as four digits, or every tweet that starts as a retweet.

Wordflow uses patterns in these places:

- wherever you see **Use regular expression**: Find & replace, Extract text and Count in the Data Editor;
- Concordance, when **Regular expression** is ticked;
- the Data Builder's Filter, when **regular expression** is ticked on a *contains* condition;
- Segment's **A pattern** choice.

When the box is not ticked, the text is matched exactly as written.

| Pattern | What it matches |
|---|---|
| `colou?r` | *colour* or *color* (`?` makes the letter before it optional) |
| `labou?r(er)?s?` | *labour*, *labor*, *labourer*, *labourers*, *labours*, and so on |
| `^RT @` | Texts that start with *RT @*, such as retweets (`^` means the very start; in Segment it means the start of each line) |
| `[0-9]{4}` | Any four digits in a row, such as a year like *1901* |
| `\bjob(s)?\b` | The whole word *job* or *jobs*, but not *jobless* (`\b` marks the edge of a word) |
| `tax\|budget\|welfare` | Any one of the three words (`\|` means "or") |

Some characters have a special meaning: `. ? * + ( ) [ ] { } ^ $ | \`. To match one of them as an ordinary character, put a backslash before it, for example `\.` for a full stop or `\?` for a question mark.

**Good to know**

- Wordflow's patterns follow the [Rust regular expression syntax](https://docs.rs/regex/latest/regex/#syntax). It covers everyday patterns, but not look-ahead or look-behind, such as `(?=...)` or `(?<=...)`.
- For a quick list of the symbols, see the [MDN regular expressions cheat sheet](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Cheatsheet).
- To try a pattern on your own text first, paste both into [regex101.com](https://regex101.com/) and choose the **Rust** flavour.

[← Back to Help home](./index.md)
