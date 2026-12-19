<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)

<h1 id="help-quotation-section">Quotation Extraction</h1>

Quotation Extraction finds what people are reported to have said in English
news-style text. For each
[quotation](./glossary.md#help-glossary-quotation) it records the words quoted,
who said them (the **speaker**), and the verb that introduces them, such as
*said* or *claimed*. Use it to study whose voices are quoted: for example, how
often women and men are quoted in coverage of an issue, or which verbs
introduce a minister's words.

**Check before you rely on it.** The rules were written for Canadian news.
Results may be less accurate for social media, fiction, historical documents
or other varieties of English. Read a sample of the results against the
original texts first.

## In short

1. [Add one Data Block](#help-quotation-data-block) and choose its text
   column.
2. Choose [**Preview**](#help-quotation-run) to check the first pages.
3. Choose **Run** to find every quotation.
4. [Read the table](#help-quotation-results), and click a row to see the
   whole text.
5. Choose [**Add to Project**](#help-quotation-run-all), or download the
   table.

## On this page

- [Settings](#help-quotation-parameters) and
  [Preview and Run](#help-quotation-run)
- [Results](#help-quotation-results): the table, stopping and resuming a Run,
  downloads and **Add to Project**
- [Quote types](#help-quotation-quote-types) and the columns Quotation writes
- [If something looks wrong](#help-quotation-troubleshooting)

<h2 id="help-quotation-parameters">Settings</h2>

Quotation has one thing to set: the Data Block and its text column.

<h3 id="help-quotation-data-block">Step 1: Select your data</h3>

Choose **Add Data Block** and pick one, or drag a Data Block onto Quotation,
or use its **+** button. Then choose the column that holds the text. If
Wordflow already knows the Data Block's main text column, it is selected for
you.

<h3 id="help-quotation-engine">The quotation engine</h3>

Quotation uses Wordflow's built-in rules, so there is nothing to set up or
choose.

<h2 id="help-quotation-run">Step 2: Preview and Run</h2>

- **Preview** shows the first pages of quotations, so you can check that the
  tool suits your texts.
- **Run** finds every quotation in the Data Block. See
  [Run and Quotation Results](#help-quotation-run-all).
- **Clear results**, at the end of the same row, removes this tab's results.
  See [Clear results](#help-quotation-clear-results).

**Good to know**

- Quotation will be slow to run the first time, because it needs to download
  the necessary model files. This needs an internet connection, and
  happens only once.
- Preview and Run use your data as it was when you chose them. Later changes
  to the Data Block do not change a result on screen.
- While a Preview is showing, the download icon and **Add to Project** are
  greyed out. Point to one to see why. They turn on when Run finishes.
- A Data Block with no colour gets one on its first Preview or Run, so the
  Project Graph shows it has been analysed.

See [How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear).

<h2 id="help-quotation-results">Results</h2>

**Quotation Results** shows each quotation in the text around it, with its
three parts marked.

![Quotation Results after a Preview: each row marks the speaker, verb and quote, with its quote type at the end](tutorials/assets/quotation/results.png)

| Colour | Part | Meaning |
|---|---|---|
| Blue | Speaker | The person or group the words are attributed to |
| Green | Quote | The words quoted |
| Violet | Verb | The speech verb, such as *said* or *argued* |

- **In a Preview**, the table goes through your documents a page at a time and
  leaves out documents with no quotation. One document can give several rows.
  **Documents per page** sets how many documents each page checks.
- **After Run**, each row is one quotation, and **Quotes per page** sets how
  many rows a page shows.
- **Click a row** to open **Row Details**: the quote type, speaker, verb and
  quote, then the whole document, scrolled to the quotation.
- **To see more rows at once**, drag the table's bottom-right corner down.
  Double-click the corner to undo that.

![Row Details for a quotation: quote type, speaker, verb and quote, and the document scrolled to the quote](tutorials/assets/quotation/row_details.png)

<h3 id="help-quotation-context-length">Context: words shown around each quotation</h3>

**Context** (words per side), above the table, sets how much of the text is
shown before and after each quotation.

- It starts at 5 words per side and takes 0 to 2000.
- Use 0 to show only the speaker, verb and quote.
- It changes only what is shown, so it never needs a new Preview or Run.

### Columns and sorting

**Show metadata**, beside **Context**, adds columns to the table: your own
columns, such as the date or the source, and the columns Quotation writes,
such as the speaker on its own.

- **Move a column**: drag the grip at the left of its header.
- **Sort**: click a header, and click it again to reverse the order.
  **Original order**, above the table, returns to the order of the Data Block.
- The first column, `QUOTE_extraction`, is the text with its quotes marked.
  Sorting it puts the rows in A to Z order of their documents.
- In a Preview, the columns Quotation writes cannot be sorted, because a
  Preview finds quotations one page at a time. Run first.
- The tab keeps the columns and their order. **Add to Project** and downloads
  write the columns and the rows in the order the table shows.

<h3 id="help-quotation-run-all">Run and Quotation Results</h3>

**Run** checks every document and keeps the complete result with the tab. It
adds nothing to the Project until you choose **Add to Project**.

While Run works, **Quotation Results so far** lists the quotations found and
updates every few seconds. Sorting, downloads and **Add to Project** wait until
the Run finishes or is stopped.

**Stopping a Run**

- **Stop** keeps what the Run has found. It finishes the few documents it is
  checking, which takes a few seconds, then shows the result marked *Stopped
  early* with the number of documents checked. You can download or add it.
- **Stop** a second time ends the Run straight away.
- When a Run is ended that way, fails, or Wordflow restarts, the quotations
  found are kept in a Data Block named after yours and the text
  column, ending in *quotations in progress*. If you run Quotation on two text
  columns of one Data Block, each has its own.

**Resuming**

- While quotations are kept for the Data Block and text column you have
  chosen, the **Run** button reads **Resume**. It carries on where the last
  Run stopped, and you do not need **Clear results** first.
- To check every document again, choose **Remove** on the note about the kept
  quotations. The button then reads **Run**.
- A complete Run removes the kept quotations.

**Download the table**

The download icon beside **Add to Project** saves the table as a CSV or Excel
file, with the columns you tick. Nothing is added to the Project.

- The [document column](./glossary.md#help-glossary-document-column) (the
  text column you ran Quotation on, which holds each whole document) starts
  ticked, so you can check each quotation against the original text later. **Select none** leaves it ticked; untick it yourself
  to leave it out.
- An Excel cell holds at most 32,767 characters, so a long document cannot go
  in an Excel file. Untick the document column to download the rest as Excel.
  See [Excel's cell limit](./export.md#help-export-excel-limit).
- Excel also splits a CSV with very long text into extra rows when it opens
  it. The CSV itself is correct, and opens properly in LibreOffice Calc,
  Numbers and other programs.

**Add to Project**

**Add to Project** makes a new Data Block with one row for each quotation and
the columns you tick.

- The document column and the columns Quotation writes start ticked; your
  other columns start unticked.
- Unticking the document column also leaves out the columns that say where
  each part starts and ends, which only make sense with the document.
- `QUOTE_extraction` is not offered: in a Data Block or a file it would only
  repeat the document.
- **You can run Quotation on the new Data Block again.** The new run replaces
  the `QUOTE_` columns with its own, so the Data Block keeps one set. A column
  of yours with one of these names is replaced too.
- If the text you search is itself a `QUOTE_` column, the result keeps it as
  `QUOTE_source` (or `QUOTE_source_2` if that name is taken).

![Add Quotation Results to Project after a second run: the searched text is kept as QUOTE_source, with one fresh set of Quotation columns](tutorials/assets/quotation/run_again.png)

<h3 id="help-quotation-quote-types">Quote types</h3>

Each quotation has a **Quote type** (`QUOTE_quote_type`) that says how the
sentence is built. Row Details explains it in words. Most types are letters
that list the parts in the order they appear: **Q** a quotation mark, **C**
the words quoted, **V** the verb, and **S** the speaker.

| Quote type | Example | Meaning |
|---|---|---|
| QCQVS | "We will act," said the minister. | Quote in quotation marks, then verb, then speaker |
| QCQSV | "We will act," the minister said. | Quote in quotation marks, then speaker, then verb |
| SVQCQ | The minister said, "We will act." | Speaker, then verb, then quote in quotation marks |
| SVC | The minister said the government would act. | Reported speech, with no quotation marks: speaker, verb, quote |
| CSV, CVS | The government would act, the minister said. | Reported speech with the quote first |
| QCQ | A quoted sentence straight after another quote | It continues the previous quote and takes its speaker, so it has no verb |
| AccordingTo | According to the minister, the government will act. | The speaker is introduced with "according to" |
| Heuristic | Any other text in quotation marks | Found by a looser rule; the nearest verb and speaker are used and may be missing |

Other orders of the same letters follow the same pattern.

**The columns Quotation writes**

| Column | Holds |
|---|---|
| `QUOTE_speaker`, `QUOTE_verb`, `QUOTE_quote` | The text of each part |
| `QUOTE_..._start_idx`, `QUOTE_..._end_idx` | Where each part starts and ends in the document, counted in characters, so it can be found or marked up in other software |
| `QUOTE_quote_token_count` | The number of words in the quote |
| `QUOTE_is_floating_quote` | Whether the quote continues the previous one |
| `QUOTE_quote_row_idx` | The quote's number within its document |

<h3 id="help-quotation-clear-results">Clear results</h3>

**Clear results** removes this tab's Preview and Run results.

- The tab keeps its results when you move to another tool or reopen the
  Project, until you clear them.
- After a failure, or a Run ended with a second **Stop**, Preview and Run stay
  off until you choose **Clear results**, unless **Resume** is offered.

See [How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear).

## For your methods section

Wordflow's quotation rules are based on the
[Gender Gap Tracker](https://github.com/sfu-discourse-lab/GenderGapTracker)
of Simon Fraser University's Discourse Processing Lab. See this
[open access article](https://doi.org/10.1515/cllt-2023-0104).

<h2 id="help-quotation-troubleshooting">If something looks wrong</h2>

| What you see | Why | What to do |
|---|---|---|
| No quotations on a page of a Preview | The documents that page checked have none | Go to the next page, or choose **Run** |
| Many quotations are wrong or missed | The texts are unlike the news writing the rules were made for | Check a sample by hand before using the results |
| A header does not sort in a Preview | A Preview finds quotations one page at a time | Choose **Run**, or sort by one of your own columns |
| A Preview does not show a change to the Data Block | A Preview uses the data as it was when you chose it | Choose **Preview** again |

<h2 id="help-quotation-defaults">What each setting starts as</h2>

| Setting | Starts as | Notes |
|---|---|---|
| Context | 5 words per side | Changes only what is shown; 0 to 2000 |

## Practice exercise

1. Add a Data Block of news texts and choose **Preview**.
2. Read the marked speaker, quote and verb in several rows, and click one to
   open Row Details.
3. Change **Context** to see more of the text around each quotation.
4. Choose **Run**, then **Add to Project** to keep the quotations as a new
   Data Block.

[← Back to Help home](./index.md)
