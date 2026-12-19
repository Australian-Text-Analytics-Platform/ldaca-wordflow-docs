<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)

<h1 id="help-concordance-section">Concordance</h1>

Concordance finds every place a word or phrase is used in your texts and shows each one with the words around it. You can read how the word is used, see where in the documents it falls, and pull the passages out as a new Data Block. For example: every mention of *housing* in a set of speeches, each with the ten words before and after.

A list like this is called a [concordance](./glossary.md#help-glossary-concordance), or key word in context (KWIC).

**In short**

1. [Add one or two Data Blocks](#help-concordance-data-block) and check the text column of each.
2. Type a word or phrase in [**Search word or phrase**](#help-concordance-search-term).
3. Choose [**Preview**](#help-concordance-run) to check the first matches.
4. Choose [**Run**](#help-concordance-run-all) to find every match.
5. Read the matches in [Table view](#help-concordance-table-view), or see where they fall in [Dispersion view](#help-concordance-dispersion-view).
6. Choose [**Add to Project**](#help-concordance-run-all) to keep the matches as a Data Block, or download them.

**On this page**

- [Settings](#help-concordance-parameters): [your data](#help-concordance-data-block), [the search](#help-concordance-search-term), [search options](#help-concordance-regex-toggle), [context](#help-concordance-context), [Search mode](#help-concordance-search-mode)
- [Preview and Run](#help-concordance-run)
- [Results](#help-concordance-results): [Table view](#help-concordance-table-view), [Dispersion view](#help-concordance-dispersion-view), [the chart](#help-concordance-summary-plot), [Show metadata](#help-concordance-metadata), [two Data Blocks](#help-concordance-display-mode)
- [After Run: sort, download and Add to Project](#help-concordance-run-all)
- [When something looks wrong](#help-concordance-troubleshooting) and [what each setting starts as](#help-concordance-defaults)

<h2 id="help-concordance-parameters">Settings</h2>

The settings are in the **Concordance Search** box at the top. They say which texts to search, what to look for, and how much text to show around each match.

<h3 id="help-concordance-data-block">Step 1: Select your data</h3>

Add the [Data Blocks](./glossary.md#help-glossary-data-block) you want to search: one, or two to compare.

1. Choose **Add Data Block**, drag a Data Block onto Concordance, or use its **+** button.
2. Under **Text column**, choose the column that holds the texts.

Wordflow remembers each Data Block's text column and fills it in the next time you add it.

<h3 id="help-concordance-search-term">Step 2: Enter a search term</h3>

Type the word or phrase to find in **Search word or phrase**. Each match is shown with the text before it, the text found and the text after it.

![The search term, the context boxes and the search options](tutorials/assets/concordance/search_options.png)

<h4 id="help-concordance-regex-toggle">Case sensitive, Whole word and Regular expression</h4>

Three tick boxes under the search term say how exactly the text must match.

| Option | Starts | What it does |
|---|---|---|
| **Case sensitive** | Off | If you tick it, the results for *students* will only show you instances of *students* but not *Students*. Leave it unticked to include all instances; tick it if you want results for *Apple* but not *apple*, for example |
| **Whole word** | On | Searches for whole words: a search for *student* will retrieve *student* but not *students*. If you untick it, results will show all words that contain the search expression, which may include irrelevant results |
| **Regular expression** | Off | Reads the term as a pattern instead of exact text |

**Regular expression.** A [regular expression](./glossary.md#help-glossary-regular-expression) is a short pattern that describes the text you are looking for. One pattern can find several word forms, or several terms at once.

For example, if you tick the **Regular expression** box and input `child\w*`, it will retrieve any word starting with the string *child* (followed by **zero** or more characters), such as *child*, *children*, *childhood*. If you want to retrieve all the hashtags in your data, you can use the regular expression `#\w+`. This will retrieve anything starting with a hashtag followed by **one** or more characters. Here are some examples of regular expression patterns:

| Pattern | What it finds |
|---|---|
| `child\w*` | Any word starting with the string *child* followed by zero or more characters |
| `child(ren)?` | *child* or *children* |
| `tax\|budget\|welfare` | Any one of the three words |
| `#\w+` | Any hashtag |
| `\w{2}-\d{4,6}` | IDs such as *SA-3988* or *id-4589* |

[Regular expressions](./ui.md#help-ui-regular-expressions) explains patterns, with more examples and a cheat sheet. To try a pattern first, use [regex101.com](https://regex101.com/) and choose the **Rust** flavour. You can also ask a generative AI tool to write a pattern for you, but carefully review and test it before relying on the results.

**Good to know**

- **Whole word** turns off while **Regular expression** is ticked.
- **Whole word** also works for a term that starts or ends with punctuation, such as *C++* or *#reef*. It is found only where no letter or digit touches it: *C++* in *I write C++ today*, but not in *C++17*.
- **Whole word** relies on spaces between words. In Japanese, Chinese, Thai and other text written without them, it finds the term anywhere, as if it were off.
- **Case sensitive** also decides how the words just before and after a match (L1 and R1) are counted and sorted. With it off, *The* and *the* count as one word and sort together.

<h4 id="help-concordance-unspaced-text">Japanese, Chinese, and other text without spaces</h4>

To find an expression in all its spellings and forms, tick **Regular expression** and list the variants with `|` between them. For example, `せていただ|せて頂|していただ|して頂` finds the expression written in kana or with kanji, including the して variant. Check a few results by hand to make sure the pattern finds nothing unrelated.

**Good to know**

- In [Tokens mode](#help-concordance-search-mode), a tokeniser such as UniDic splits an expression into short pieces: *発表させていただきます* becomes 発表 / さ / せ / て / いただき / ます. So *させていただく* typed as one term finds nothing, and *いただく* does not find *いただき*.
- In Text mode, the context is counted in stretches of text between spaces or punctuation. Without spaces, one stretch can be a whole clause. For context counted in words, use Tokens mode.

<h3 id="help-concordance-context">Step 3: Set the context window</h3>

**Left context (tokens)** and **Right context (tokens)** set how much text to show before and after each match. Both start at 10 and take 0 to 50.

The context is counted in [tokens](./glossary.md#help-glossary-token): here, roughly words. Punctuation marks are shown but not counted, unless you turn off **Ignore punctuation** (see below).

<h3 id="help-concordance-search-mode">Advanced: Search mode</h3>

**Search mode** says what the search looks through: the text as written, or the text split into tokens. It is an advanced setting: turn on [**Advanced**](./ui.md#help-ui-tool-mode) at the top right of the settings to see it. Most searches never need it.

- **Text** searches the text as written. **Whole word**, **Case sensitive** and **Regular expression** belong to this mode. A new tab always starts here.
- **Tokens** finds each term as one whole token, as the [tokeniser](./glossary.md#help-glossary-tokeniser) split it.

Using **Tokens**:

- A space, a comma or `|` between terms means *any of them*, not a phrase: `cat dog` finds every *cat* and every *dog*.
- A different word form is a different token: *went* does not find *go*. For a phrase or several word forms, use Text mode with a regular expression.
- Capital letters and punctuation are ignored: *apple* also finds *Apple*.
- Each Data Block needs a tokeniser. Choose **Tokens**, then choose or check the **Tokeniser model** on each card. The list is the same as in [Frequency](./token-frequency.md#help-token-frequency-data-block).
- **Tokens** can be chosen once every Data Block has a text column.

**Ignore punctuation** is beside **Search mode**, in Text mode, and starts on. Punctuation marks then do not use up the context count, and are never the word before or after a match. They are still shown, and the search finds the same matches either way.

**Good to know**

- With **Advanced** off, Concordance searches in Text mode with **Ignore punctuation** on, and keeps two Data Blocks in separate tables. What you set under **Advanced settings** comes back when you turn **Advanced** on again.
- A result keeps the settings it was made with, even if you change a Data Block's tokeniser afterwards.

<h2 id="help-concordance-run">Step 4: Preview and Run</h2>

Two buttons start a search, and a third removes its results.

- **Preview** searches your documents a page at a time, starting from the first, so you can check the search quickly.
- **Run** finds every match in every document. See [After Run](#help-concordance-run-all).
- **Clear results** removes this tab's results. See [Clear results](#help-concordance-clear-results).

[How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear) explains these buttons for every tool.

**A Preview says it is a Preview.** While its results are showing:

- Each Data Block's title ends in **(Preview)**, for example **ACE-Text (Preview)**, in both views.
- The download icon and **Add to Project** are greyed out. Point to one to see why. They turn on when **Run** finishes.
- Only the columns of your own data can be sorted. The columns Concordance adds read **Run to enable sorting**.

<h3 id="help-concordance-batch-size">Documents per page</h3>

A Preview works through your documents a page at a time. **Documents per page**, below the results, sets how many documents each page checks: 10, 20, 50, 100, 200, 400 or 800.

![Preview footer: the matches found on this page of documents, and Documents per page](tutorials/assets/concordance/documents_per_page.png)

- A page can show fewer rows than documents, because a document without a match has no row. It can show more, because a document with several matches has several.
- The line above it says what the page found, for example "after checking 20 of 26,163 documents. Choose Run to check all 26,163 documents."
- No matches on a page does not mean the word is absent. Go to the next page, or choose **Run**.
- Each page is worked out when you open it, from the data as it was when you chose **Preview**.

<h2 id="help-concordance-results">Results</h2>

The results appear in the **Concordance Results** box, with a part for each Data Block. **Table view** and **Dispersion view**, at the top left, are two ways of looking at the same matches.

<h3 id="help-concordance-views">Table and dispersion views</h3>

**Table view** lists the matches one to a row. **Dispersion view** shows where in each document they fall.

<h4 id="help-concordance-table-view">Table view</h4>

Table view shows one row for each match, with the text found in the middle so that the matches line up.

![Table view after Run: the text found is highlighted, and the words before and after it are in the Data Block's colour](tutorials/assets/concordance/table_view.png)

Each column heading has the column's name, with a few words in grey saying what it holds. Point to it for more.

| Column | What it holds |
|---|---|
| `CONC_left_context` | Text before the match |
| `CONC_matched_text` | Text found, as written in the document |
| `CONC_right_context` | Text after the match |
| `CONC_l1`, `CONC_r1` | **L1** and **R1**: the word just before and the word just after the match |
| `CONC_l1_freq`, `CONC_r1_freq` | How often that L1 or R1 word occurs beside the matches, across the whole result after **Run** |

**Read a match in full.** Click a row to open **Row Details**: the whole document, scrolled to the match, with the match in bold and its context highlighted, then the document's other columns. **Previous row** and **Next row** follow the table.

**Highlight L1/R1 for sorting** starts ticked. It does two things:

- The L1 word and the R1 word are shown in bold, in the Data Block's colour.
- Clicking the heading of the text before sorts by L1, and the heading of the text after sorts by R1. This is the usual way to read a concordance: the same neighbouring words come together.

Untick it to show the context as plain text. Sorting then goes by the first word of each context as shown, which for the text before a match is the word farthest from it.

**Good to know**

- With **Ignore punctuation** off, L1 or R1 can be a punctuation mark. Marks sort before letters, except curly apostrophes (’), which come after.
- The table leaves out where each match starts and ends in the document (`CONC_start_idx` and `CONC_end_idx`, counted in characters). A Data Block made with **Add to Project** still has both.
- **Highlight L1/R1 for sorting** is not saved with the tab: it is ticked again when you come back to Concordance.

<h4 id="help-concordance-dispersion-view">Dispersion view</h4>

Dispersion view shows where in each document the matches fall. Each document is a bar from its start to its end, with a mark at each match. [Dispersion](./glossary.md#help-glossary-dispersion) is the name for this spread.

![Dispersion view: one bar for each document, with a mark at each match](tutorials/assets/concordance/dispersion_view.png)

- **Bar length proportional to text length** makes longer documents longer bars. Untick it to give every bar the same length, which makes positions easier to compare. The [chart](#help-concordance-summary-plot) shows only while it is unticked.
- Click a document to open **Match Details**. It shows the document one match at a time: the current match in bold with its context highlighted, and the document's other matches in a lighter tint.
- The top of that window says which match you are on, for example 3 of 9, with its L1 and R1. **Previous match** and **Next match** step through the document, then go on to the previous or next document.
- Each mark takes the colour its term has in the legend.

<h4 id="help-concordance-tooltip">Point to a mark</h4>

Point to a mark to see the text before it, the text found and the text after it.

![The note that appears when you point to a mark on a document's bar](tutorials/assets/concordance/dispersion_tooltip.png)

<h3 id="help-concordance-summary-plot">The chart: where matches occur</h3>

The chart **Where matches occur in the documents** adds up the bars: it shows whether the matches come early, late or throughout. It is in Dispersion view, while **Bar length proportional to text length** is unticked.

- **Position in document (%)** runs along the bottom, from the start of a document (0%) to its end (100%). **Matches** runs up the side.
- There is one line for each different text found, exactly as written. *jobs* and *Jobs* are two lines unless you tick **Ignore capitals**.
- In a Preview, the chart covers only the documents on the current page. After **Run**, it covers the whole result and stays the same from page to page.

<h4 id="help-concordance-chart-type">Chart type</h4>

The **Chart** menu offers **Line**, **Bars**, **Area** and **Running total**.

![The Chart menu](tutorials/assets/concordance/chart_type_menu.png)

- **Running total** adds up the matches from the start of the document to each position. The side then reads **Matches so far**.
- **Bars** stand side by side with 4, 5 or 10 sections. With 20 or more, they stack into one bar for each section so they stay wide enough to see.

<h4 id="help-concordance-bin-count">Sections</h4>

**Sections** divides each document, from start to end, into 4, 5, 10, 20, 25, 50 or 100 equal parts. The chart counts the matches in each part. Changing the number clears any sections you had selected, because the old ones no longer line up.

<h4 id="help-concordance-bin-selection">Selecting sections and terms</h4>

After **Run**, you can keep only the documents that have a match in a chosen part of the document, such as the first quarter, or a match of one chosen term. A term is each different text the search found, such as *jobs* and *Jobs*.

![Two sections selected: the legend shows selected and total matches for each term](tutorials/assets/concordance/dispersion_summary.png)

**Sections**

- Click a section of the chart to select it. Click it again to deselect it.
- Shift-click another section to select every section in between. A reminder sits under the chart.
- Selected sections are shaded on the chart and on each document's bar.
- **Clear selection** removes them.

**Terms, in the legend**

- Click a term's name to hide it or show it again.
- Click the line or square before a name to choose its colour. The term's matches in the rows and in Match Details take the same colour, and the choice is saved with the tab.
- Tick **Ignore capitals** to treat *jobs* and *Jobs* as one term: `jobs (35)` and `Jobs (2)` become `jobs/Jobs (37)`. It applies to every chart. Changing it brings hidden terms back and keeps your selected sections.

**What changes.** The list keeps only the documents that have a match, of a term you have not hidden, inside a section you selected. The marks and the legend counts (selected / total) change to match, and [**Add to Project**](#help-concordance-run-all) from Dispersion view saves only those documents.

**Good to know**

- To zoom, use the zoom buttons beside the chart, or hold ⌘ on a Mac (Ctrl elsewhere) while scrolling over it. A plain scroll moves the page.
- A Preview has a fixed legend, and nothing can be selected or hidden.
- The chart type and the number of sections are not saved with the tab.

<h4 id="help-concordance-download">Download the chart</h4>

The download button on the chart saves it as PNG, SVG, JPEG or **Interactive HTML**.

![The chart download window](tutorials/assets/concordance/download_dialog.png)

- A picture shows the lines on screen, the whole legend with hidden terms marked, and a note of the sections and terms you selected.
- **Interactive HTML** is one web page that opens in any browser, offline. It shows the chart as it is on screen, and you can still point to it for figures, hide terms in the legend and zoom. It cannot change the search or add anything to a Project.

**A Preview chart is not the whole Data Block.** It shows only the matches in the documents on the current page, and says so:

- On screen its title is **Where matches occur in the documents (Preview)**.
- A downloaded title reads, for example, **ACE-Text (Preview): matches in the documents on this page**, and the file is named `ACE-Text_concordance_dispersion_preview.png`.
- To describe the whole Data Block, choose **Run** first, then download again. The title then reads **all matches in the Result**.

<h3 id="help-concordance-metadata">Show metadata</h3>

**Show metadata** adds other columns of your Data Block beside the matches. [Metadata](./glossary.md#help-glossary-metadata) is information about each text, such as its date or author.

![The Show metadata list with party and gender ticked](tutorials/assets/concordance/show_metadata.png)

- Open **Show metadata** and tick the columns to show. The number in brackets counts them.
- In a long list, type in the box at the top to find a column by name.
- The text column you searched is in the list too, unticked at first.
- To move a column, drag the grip at the left of its heading. A column can go anywhere, for example between L1 and R1. Clicking the rest of a heading still sorts.

**Good to know**

- The tab remembers the columns shown and their order. **Add to Project** and downloads of the matches keep the same order.
- With the keyboard: go to the grip, press Space, move with the arrow keys and press Space again.
- With two Data Blocks, the columns both have and the columns only one has are in separate, colour-coded groups.

<h3 id="help-concordance-display-mode">Separated and combined display</h3>

With two Data Blocks, **Separated** gives each one its own table, with its own sorting. With **Advanced** on, the results header also offers **Combined**, which shows the rows of both together, coloured by Data Block. A combined table cannot be sorted.

<h4 id="help-concordance-sources-mode">Combined filters</h4>

With two Data Blocks, hiding a term or selecting sections works on one Data Block at a time in **Separated** view, and on both at once in **Combined** view.

The combined chart still has one line for each term, counting that term in both Data Blocks together. A note under the chart title names the Data Blocks, and downloads list them as combined. For one chart for each Data Block, choose **Separated**.

<h3 id="help-concordance-run-all">After Run: sort, download and Add to Project</h3>

**Run** finds every match in each Data Block and keeps the whole result with the tab. You can choose it before or after **Preview**. It does not add anything to the Project: that is what **Add to Project** is for.

![Concordance Results footer after Run: Matches per page and the count for the whole result](tutorials/assets/concordance/review_footer.png)

After **Run**:

- Table view has **Matches per page**. Dispersion view has **Documents per page**, counting only documents with a match.
- A line under each table gives the totals, for example "Found 542 matches in 481 documents out of 2,380 documents."
- The chart covers the whole result.
- The download icon and **Add to Project** turn on.

**Sorting**

- Click a heading to sort the whole result by it, and click again to reverse. **Original order** returns to the order of the Data Block.
- You can sort by the metadata columns, the text before and after (by L1 and R1 while **Highlight L1/R1 for sorting** is ticked), the text found, L1, R1 and their frequencies. The [document column](./glossary.md#help-glossary-document-column) (the text column you searched, which holds each whole document) and the combined table do not sort.
- The text found, L1 and R1 ignore capitals, so *The* and *the* sort together, unless **Case sensitive** was ticked for the search. Other columns sort capital letters before small ones.
- Empty values come last. Rows with equal values keep the order of the Data Block: by document, then by position in it.
- Rows are shaded in bands by document, so the matches of one document read as a group.

**Download the table**

The download icon beside **Add to Project** saves the table as CSV or Excel, in the order shown, without adding anything to the Project. It opens the same window as **Add to Project**, with the same choice of columns. With two Data Blocks you get a ZIP.

- The document column (the text column you searched) starts ticked, so you can check each match against the original text later. **Select none** leaves it ticked; untick it yourself to leave it out.
- An Excel cell holds at most 32,767 characters, so a long document cannot go in an Excel file. Untick the document column to download the rest as Excel. `CONC_start_idx` and `CONC_end_idx` are left out with it.
- Excel also breaks a CSV with such long text into extra rows when it opens it. The file itself is correct and opens properly in LibreOffice Calc or Numbers. See [Excel's cell limit](./export.md#help-export-excel-limit).

**Add to Project**

**Add to Project** makes a new Data Block from the result. What each row is depends on the view you are in, and the first line of the window says which.

| From | Window title | Each row is | Columns |
|---|---|---|---|
| Table view | **Add Concordance Matches to Project** | One match, in the order the table shows | The ones you tick; the document column starts ticked |
| Dispersion view | **Add Concordance Documents to Project** | One document with a match. Documents left out by hiding terms or selecting sections are not included | The document and `CONC_extraction` always; others start unticked |

![Add Concordance Documents to Project, from Dispersion view](tutorials/assets/concordance/add_to_project.png)

- The new Data Block is named after the Data Block and the search, for example *speeches_concordance_climate* from Table view or *speeches_concordance_documents_climate* from Dispersion view, so several searches can be told apart. You can change the name.
- Two columns are often confused. `CONC_matched_text` is the text found. `CONC_extraction` is the same match inside the text around it, as one passage. From Dispersion view, it holds all the document's matches, one to a line.
- With two Data Blocks, each has a tick: untick one to leave it out (one always stays). **Sync columns** ticks the same columns for both, from the columns with the same name in each.
- A Data Block with no matches is still added, with its columns and no rows.
- From Combined view and from Dispersion view, rows keep the order of the Data Block.

**Searching a result again.** You can search a Data Block made this way. The new search replaces the columns Concordance added before (`CONC_left_context`, `CONC_matched_text` and the rest) with its own, so the Data Block keeps one set however often you repeat this. If the text you search is itself one of them, such as `CONC_extraction`, the result keeps it as `CONC_source` (or `CONC_source_2` if that name is taken).

![Add to Project after searching the CONC_extraction text of an earlier result: the searched text is kept as CONC_source, with one new set of Concordance columns](tutorials/assets/concordance/search_again.png)

<h3 id="help-concordance-clear-results">Clear results</h3>

**Clear results** removes this tab's Preview and Run results. It does not remove Data Blocks you have added to the Project.

The settings are locked while **Preview** or **Run** is working, and **Stop** cancels it. After a failure or a stop, **Preview** and **Run** stay off until you choose **Clear results**. See [How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear).

<h2 id="help-concordance-troubleshooting">When something looks wrong</h2>

| What you see | Why | What to do |
|---|---|---|
| A Preview page has no results | The documents on this page have no match | Go to the next page, or choose **Run** to search every document |
| **Run** is greyed out | A Data Block, a text column or the search term is missing, or a Run is working | Fill in what is missing, or wait for the Run to finish |
| Too many matches inside longer words | **Whole word** is off | Tick **Whole word** (it has no effect in Japanese or Chinese, which have no spaces between words) |
| A term such as *C++* is also found inside *C++17* | **Whole word** is off | Tick **Whole word** |
| A regular expression fails | The pattern has a mistake | Try it on regex101.com with the **Rust** flavour |
| A heading reads **Run to enable sorting** | Sorting these columns needs every match | Choose **Run**, then sort |
| A Preview does not show a later change to the Data Block | A Preview keeps the data as it was when you chose it | Choose **Preview** again |
| **Tokens** cannot be chosen | A Data Block has no text column | Choose a **Text column** on every card |
| Tokens mode finds nothing for a phrase, or finds unrelated matches | Tokens mode finds one token at a time, and a space means *any of them* | Use Text mode with a regular expression; see [text without spaces](#help-concordance-unspaced-text) |

<h2 id="help-concordance-defaults">What each setting starts as</h2>

| Setting | Starts as | Notes |
|---|---|---|
| Left / Right context | 10 tokens each | 0 to 50 |
| Whole word | On | Text mode; off while **Regular expression** is ticked |
| Case sensitive | Off | Text mode; also decides whether L1 and R1 counts and sorting ignore capitals |
| Regular expression | Off | Text mode |
| Search mode | Text | Advanced; choose **Tokens** to use a tokeniser |
| Ignore punctuation | On | Advanced, Text mode; punctuation is shown but not counted as context, L1 or R1 |
| Documents per page | 20 | How many documents a Preview page checks |
| View | Table view | Again each time you come back to Concordance |
| Highlight L1/R1 for sorting | On | Off: plain context, sorted by its own text |
| Sections | 20 | 4, 5, 10, 20, 25, 50 or 100 |
| Chart | Line | Line, Bars, Area or Running total |

## Practice exercise

1. Add a Data Block, type a word and choose **Preview**.
2. Click a row and read the match in its document. Step through a few with **Next row**.
3. Choose **Run**, then click the heading of the text after the match to sort by R1. Which words most often follow yours?
4. Open **Show metadata** and add a column, such as the author or the date.
5. Switch to Dispersion view. Hide a term in the legend and select a range of sections.
6. Compare **Add to Project** from Table view (one row for each match) with Dispersion view (one row for each document).

[← Back to Help home](./index.md)
