<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)

<h1 id="help-glossary-section">Glossary</h1>

Wordflow uses some words of its own, and some technical words that text
analysis cannot do without. This page says what each one means in a sentence or
two and links to the Help page that explains it in full.

<h2 id="help-glossary-a-z">Every word, A to Z</h2>

[Access token](#help-glossary-access-token) · [Aggregate](#help-glossary-group-aggregate) · [AI provider](#help-glossary-ai-provider) · [Alpha](#help-glossary-reliability) · [Analysis tab](#help-glossary-analysis-tab) · [Annotation](#help-glossary-annotation) · [API key](#help-glossary-ai-provider) · [Basic and Advanced](#help-glossary-basic-advanced) · [Blank text](#help-glossary-empty) · [Brief](#help-glossary-brief) · [Cache](#help-glossary-cache) · [Category](#help-glossary-category) · [Code and coding](#help-glossary-annotation) · [Codebook](#help-glossary-codebook) · [Column](#help-glossary-column-row) · [Concordance](#help-glossary-concordance) · [Confusion matrix](#help-glossary-confusion-matrix) · [Context window](#help-glossary-context-window) · [Contextual Hint](#help-glossary-contextual-hint) · [Corpus](#help-glossary-corpus) · [Correction column](#help-glossary-correction-column) · [CSV](#help-glossary-file-formats) · [Custom provider](#help-glossary-ai-provider) · [Data Block](#help-glossary-data-block) · [Data Builder](#help-glossary-data-editor-builder) · [Data Editor](#help-glossary-data-editor-builder) · [Data type](#help-glossary-data-type) · [Desktop app](#help-glossary-server) · [Dispersion](#help-glossary-dispersion) · [Document](#help-glossary-document) · [Document column](#help-glossary-document-column) · [Duplicate](#help-glossary-duplicate) · [Embedding model](#help-glossary-embedding) · [Empty cell](#help-glossary-empty) · [Example Data Block](#help-glossary-correction-column) · [Excel](#help-glossary-file-formats) · [Filter](#help-glossary-group-aggregate) · [Frequency](#help-glossary-frequency) · [GPU](#help-glossary-gpu) · [Group](#help-glossary-group-aggregate) · [Join](#help-glossary-join) · [Joined](#help-glossary-ungrouped) · [JSON](#help-glossary-file-formats) · [Juxtorpus](#help-glossary-juxtorpus) · [Kappa](#help-glossary-reliability) · [Keyword analysis](#help-glossary-keyword) · [L1 and R1](#help-glossary-l1-r1) · [Log-likelihood](#help-glossary-keyword) · [Main topic](#help-glossary-main-topic) · [Metadata](#help-glossary-metadata) · [Model](#help-glossary-ai-provider) · [Normalised frequency](#help-glossary-frequency) · [Ordered scale](#help-glossary-ordered-scale) · [p](#help-glossary-significance) · [Parquet](#help-glossary-file-formats) · [Passage](#help-glossary-passage) · [Period](#help-glossary-period) · [Preview](#help-glossary-preview-run-result) · [Project](#help-glossary-project) · [Project Graph](#help-glossary-project-graph) · [Prompt](#help-glossary-prompt) · [Quotation](#help-glossary-quotation) · [Reference corpus](#help-glossary-study-reference) · [Reference Data Block](#help-glossary-reference-data-block) · [Regular expression](#help-glossary-regular-expression) · [Reliability](#help-glossary-reliability) · [Remote GPU](#help-glossary-gpu) · [Result](#help-glossary-preview-run-result) · [Row](#help-glossary-column-row) · [Run](#help-glossary-preview-run-result) · [Sample](#help-glossary-sample-seed) · [Section](#help-glossary-dispersion) · [Seed](#help-glossary-sample-seed) · [Segment](#help-glossary-segment) · [Significance](#help-glossary-significance) · [Speaker and speech verb](#help-glossary-quotation) · [Stack](#help-glossary-join) · [Stop words](#help-glossary-stop-words) · [Study corpus](#help-glossary-study-reference) · [Suggestion](#help-glossary-suggestion) · [Task context](#help-glossary-brief) · [Temperature](#help-glossary-temperature) · [Thinking](#help-glossary-prompt) · [Token](#help-glossary-token) · [Tokeniser](#help-glossary-tokeniser) · [Topic](#help-glossary-topic) · [Topic coverage](#help-glossary-topic-coverage) · [Topic modelling](#help-glossary-topic-modelling) · [Ungrouped](#help-glossary-ungrouped) · [UTC](#help-glossary-utc) · [UTF-8](#help-glossary-file-formats) · [View](#help-glossary-view) · [Word cloud](#help-glossary-word-cloud) · [Wordflow server](#help-glossary-server) · [ZIP](#help-glossary-file-formats)

<h2 id="help-glossary-groups">The same words, in groups</h2>

The entries below are in four groups, each in alphabetical order:

- [Wordflow's own words](#help-glossary-wordflow): names Wordflow gives to its
  own parts, such as **Data Block** and **passage**.
- [Words from text analysis](#help-glossary-text-analysis): terms researchers
  in corpus linguistics and related fields use, such as **token** and
  **concordance**.
- [Words about tables and files](#help-glossary-tables): terms for the tables
  your texts are kept in and the files they come from, such as **data type**
  and **CSV**.
- [Words from AI and computing](#help-glossary-computing): terms you meet when
  a tool uses an AI model or another computer, such as **API key**.

<h2 id="help-glossary-wordflow">Wordflow's own words</h2>

<h3 id="help-glossary-analysis-tab">Analysis tab</h3>

One analysis inside a tool, with its own Data Blocks, settings and results. A
tool can hold several, named with the tool's letter and a number, such as
**F-1** in Frequency, so you can keep several analyses side by side.
See [Tool Interface](./ui.md#help-ui-tool-interface).

<h3 id="help-glossary-basic-advanced">Basic and Advanced</h3>

Some tools have an **Advanced** switch at the top right of their settings. With
it off (Basic), you see only the settings a first run needs, and every hidden
setting uses its standard value. See
[Basic and Advanced](./ui.md#help-ui-tool-mode).

<h3 id="help-glossary-brief">Brief and Task context</h3>

Two short texts you can write for Annotation. The **Brief** tells the
AI Code Designer what your coding is for, so it can draft codes; it is not sent
when texts are annotated. **Task context** says what the texts are and what the
codes are for; it is saved with the Codebook and sent with every AI annotation.
See [AI Code Designer](./annotation.md#help-annotation-code-designer) and
[Set up your texts and Codebook](./annotation.md#help-annotation-setup).

<h3 id="help-glossary-codebook">Codebook</h3>

The list of codes you want to apply in Annotation, each with a description
that says when it applies. In Wordflow a Codebook is a Data Block with a column
of codes and a column of descriptions, so it can be edited, exported and
reused. Its codes are either categories, with no order, or the levels of an
[ordered scale](#help-glossary-ordered-scale). See
[Set up your texts and Codebook](./annotation.md#help-annotation-setup) and
[Categories](./annotation.md#help-annotation-categories).

<h3 id="help-glossary-contextual-hint">Contextual Hint</h3>

A short tip that shows you the next control to use as you reach a step for the
first time. Once you acknowledge it, it does not appear again until you reset
the hint history. See
[Contextual Hints](./settings.md#help-settings-contextual-hints).

<h3 id="help-glossary-correction-column">Correction column and Example Data Block</h3>

Two parts of Annotation that let you teach and check an AI model. A
**correction column** is a second column of codes beside the annotation
column: where you disagree with a code, you choose the right one there, and
the original stays as it was. An **Example Data Block** holds texts with codes
you have checked; a few of them are sent with each request to show the model
how you code. See [The table toolbar](./annotation.md#help-annotation-table-toolbar)
and [Coding with AI](./annotation.md#help-annotation-ai).

<h3 id="help-glossary-data-block">Data Block</h3>

A table of data inside a Project. Each row is one text, such as a document, a
post, a comment or a speech, and each column holds the text or a piece of
information about it, such as its date or author. Every tool works on Data
Blocks, and its results can become new Data Blocks, so the result of one tool
can be the starting point of another.

A Data Block comes about in one of three ways:

- **From your files.** The Data Loader makes one from the files you upload or
  import, for example a folder of texts or a spreadsheet. See
  [Add a file to the Project](./data-loader.md#help-data-loader-add-button).
- **From another Data Block.** The Data Builder makes a new one, for example
  from the rows that pass a filter or by adding columns from a second table,
  and leaves the one it came from unchanged. See [Data Builder](./preprocessing.md).
- **From a result.** **Add to Project** in an analysis tool turns a result into
  one, for example one row for each Concordance match or each quotation. See
  [How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear).

A Codebook is a Data Block too. See also [Data Blocks](./ui.md#help-ui-data-selection).

<h3 id="help-glossary-data-editor-builder">Data Editor and Data Builder</h3>

Two places to prepare data. The **Data Editor** shows a Data Block as a table
and changes the columns of that Data Block itself, for example cleaning text or
reading a column as dates. The **Data Builder** makes a new Data Block and never changes the one it came
from.
See [Data Editor](./ui.md#help-ui-data-viewer) and
[Data Builder](./preprocessing.md).

<h3 id="help-glossary-document-column">Document column</h3>

The column of a Data Block that holds each whole text. Wordflow remembers it
for the Data Block, so a tool you open next starts with that column chosen. In
a Data Block made from Concordance or Quotation results, it is the column with
the full document, beside the columns for each match or quotation.

<h3 id="help-glossary-juxtorpus">Juxtorpus</h3>

The word cloud that compares two Data Blocks in Frequency. It shows the words
that each one uses much more than the other. See
[Juxtorpus](./token-frequency.md#help-token-frequency-unified-word-cloud).

<h3 id="help-glossary-main-topic">Main topic</h3>

In Topic Modelling, the topic that covers most of a document's text. It is
saved in the `TOPIC_top1` column when you add a result to the Project. A
document can touch several topics and still has one main topic, which can be
Ungrouped. See [Ungrouped](./topic-modeling.md#help-topic-modeling-ungrouped).

<h3 id="help-glossary-ordered-scale">Ordered scale</h3>

A Codebook setting for codes that are levels from low to high, such as a
rating, rather than separate categories. The first code is the lowest; a code
such as **Not applicable** can sit outside the scale. AI annotation then rates
each text on the scale, and Compare to uses weighted Kappa and ordinal Alpha
(see [Intercoder reliability](#help-glossary-reliability)).
See [Ordered scales](./annotation.md#help-annotation-scale).

<h3 id="help-glossary-passage">Passage</h3>

A piece of a document that Topic Modelling reads as one unit: a paragraph, a
few short paragraphs together, or a sentence, depending on the **Passages**
setting, and never longer than **Max tokens**. Topics are groups of similar
passages, not of whole documents, so a long document can belong to several
topics. See
[Passages](./topic-modeling.md#help-topic-modeling-segmentation-method).

<h3 id="help-glossary-period">Period and group</h3>

Two settings in Trends. The **Period** is the length of each step of the
chart: with **Monthly**, all the texts of one month are counted together. A
**group** column splits the count into one line for each of its values, such
as one line for each party. See [Period](./sequential-analysis.md#help-sequential-frequency)
and [Group By Columns](./sequential-analysis.md#help-sequential-group-by).

<h3 id="help-glossary-preview-run-result">Preview, Run and Result</h3>

**Preview** works on the first part of your data, a page at a time, so you can
check your settings quickly. **Run** works through all of your data. The **Result** is what a Run
produces; it stays with its tab until you choose **Clear results**, and
**Add to Project** makes a Data Block from it. See
[How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear).

<h3 id="help-glossary-project">Project</h3>

One piece of research, kept together: your Data Blocks, analysis tabs and
results. Think of it as a project folder inside Wordflow, saved as you work. See
[Project manager](./data-loader.md#help-data-loader-workspace-manager).

<h3 id="help-glossary-project-graph">Project Graph</h3>

The picture of a Project at the top right: each Data Block is a box, and lines
show which Data Block was made from which. See
[Project Graph](./ui.md#help-ui-workspace-graph-view).

<h3 id="help-glossary-reference-data-block">Reference Data Block</h3>

In Trends, a second Data Block that your counts are divided by, so that the
chart shows a rate in place of a raw count. To follow a word over time fairly,
the reference is the Data Block the matches were found in: each period's
matches are divided by all the words written in that period. See
[Normalise against a reference Data Block](./sequential-analysis.md#help-sequential-reference).
It is not the same as Frequency's
[Reference corpus](#help-glossary-study-reference).

<h3 id="help-glossary-study-reference">Study corpus and Reference corpus</h3>

The two sides of a comparison in Frequency. The **Study corpus** is the
collection whose key words you want to find; the **Reference corpus** is a
second collection you compare it with. See
[Study and Reference corpora](./token-frequency.md#help-token-frequency-reference).

<h3 id="help-glossary-suggestion">Suggestion</h3>

A reminder, marked with a lightbulb, that appears when a result or a run looks
unusual, and points to the settings that may help. See
[Suggestions](./settings.md#help-settings-suggestions).

<h3 id="help-glossary-topic">Topic</h3>

In Topic Modelling, a group of passages that are similar in meaning, shown as a
bubble with the words that set it apart. You read its passages, decide what it
is about, and can give it a name. See
[Topic Modelling](./topic-modeling.md#help-topic-modeling-section).

<h3 id="help-glossary-topic-coverage">Topic coverage</h3>

How much of a document's text belongs to each topic, for example 60% in one
topic, 25% in another and 15% Ungrouped. Topic Modelling's **Add to Project**
saves it in a column named `TOPIC_coverage`, shown with a pie chart symbol.
See [Add to Project](./topic-modeling.md#help-topic-modeling-add-to-project).

<h3 id="help-glossary-ungrouped">Ungrouped and Joined</h3>

A passage is **Ungrouped** when it is not close enough to any group of similar
passages to belong to a Topic. A **Joined** passage was Ungrouped at first and
was then added to the topic it fits, because the **Ungrouped passages** setting
allowed it. See [Ungrouped](./topic-modeling.md#help-topic-modeling-ungrouped)
and
[Ungrouped passages](./topic-modeling.md#help-topic-modeling-ungrouped-passages).

<h3 id="help-glossary-view">View</h3>

One of the tools in the left sidebar, such as Frequency or the Data Builder.
See [Views](./ui.md#help-ui-tool-choice).

<h2 id="help-glossary-text-analysis">Words from text analysis</h2>

<h3 id="help-glossary-annotation">Annotation, code and coding</h3>

**Annotation** (also called coding) gives each text one **code**: a label from
your Codebook, such as *positive* or *about housing*. You can code by hand, or
let an AI model suggest the codes for you to review. See
[Annotation](./annotation.md#help-annotation-section).

<h3 id="help-glossary-concordance">Concordance</h3>

A list of every place a word or phrase occurs, each shown with the words before
and after it (its **context**), so you can read how the term is used. Also
called key word in context (KWIC). The context is counted in tokens. See
[Concordance](./concordance.md#help-concordance-section).

<h3 id="help-glossary-confusion-matrix">Confusion matrix</h3>

A small table that shows how two sets of codes for the same texts compare:
how often both chose the same code, and which codes were given in place of
which. Annotation shows one when you point to a reliability score. See
[Reliability statistics](./annotation.md#help-annotation-reliability).

<h3 id="help-glossary-corpus">Corpus</h3>

A collection of texts gathered for study; the plural is *corpora*. In Wordflow
a corpus is a Data Block with a text column.

<h3 id="help-glossary-dispersion">Dispersion</h3>

Where in each document the matches of a search fall: near the start, spread
throughout, or bunched together. The chart divides every document into equal
**sections** from its start to its end and counts the matches in each. See
[Dispersion view](./concordance.md#help-concordance-dispersion-view).

<h3 id="help-glossary-document">Document</h3>

One text in a corpus: an article, a post, a transcript, a speech. In a Data
Block, one document is one row.

<h3 id="help-glossary-duplicate">Duplicate and near-duplicate</h3>

Rows are **duplicates** when they match in the columns you choose to compare.
With **Match near-duplicate text**, texts also match when they differ only in
capital letters, spacing or punctuation, and optionally in web links and
@mentions. Deduplicate keeps the first row of each set and saves every matched
row in a second Data Block, so you can check what was treated as the same. See
[Deduplicate](./preprocessing.md#help-preprocessing-dedupe-section).

<h3 id="help-glossary-frequency">Frequency and normalised frequency</h3>

**Frequency** is how often a token occurs. **Normalised frequency** is that
count for each million tokens (or words) of text, so collections of different
sizes can be compared fairly. A word used 50 times in 100,000 tokens has a
normalised frequency of 500 per million. See
[List view](./token-frequency.md#help-token-frequency-list-view) and, for
change over time, [Show as](./sequential-analysis.md#help-sequential-show-as).

<h3 id="help-glossary-reliability">Intercoder reliability: Kappa and Alpha</h3>

How far two coders, or a coder and an AI model, give the same texts the same
codes. **Percent Agreement** counts exact matches. **Cohen's Kappa** and
**Krippendorff's Alpha** also allow for the fact that two coders choosing at
random would still agree some of the time: 1 means they always agree, and 0
means they agree no more often than chance would. On an
[ordered scale](#help-glossary-ordered-scale), **weighted Kappa** and
**ordinal Alpha** count a near miss, such as Medium against High, as a smaller
disagreement than a far one. With three or more coders, Alpha can also be
calculated across all of them at once. See
[Reliability statistics](./annotation.md#help-annotation-reliability).

<h3 id="help-glossary-keyword">Keyword analysis and log-likelihood</h3>

**Keyword analysis** finds the words that are unusually frequent in one
collection (the Study corpus) compared with another (the Reference corpus).
**Log-likelihood** (LL) says how sure we can be that such a difference is not
chance: the higher the score, the less likely it is an accident. Above 3.84 the
difference is called [significant](#help-glossary-significance). **Overuse**
says which side uses the word more often for its size. See
[Keyword Analysis](./token-frequency.md#help-token-frequency-statistical-measures).

<h3 id="help-glossary-l1-r1">L1 and R1</h3>

In Concordance, **L1** is the word just before a match and **R1** the word
just after it. Sorting by them brings together the matches that are used in
the same way, such as *affordable housing* and *public housing*. See
[Table view](./concordance.md#help-concordance-table-view).

<h3 id="help-glossary-metadata">Metadata</h3>

Information about each text rather than the text itself, such as its date,
author, source or speaker. In a Data Block, metadata are the columns beside the
text column. You can filter and group by them, or follow them over time in
Trends.

<h3 id="help-glossary-quotation">Quotation, speaker and speech verb</h3>

A **quotation** is what someone is reported to have said, in quotation marks or
as reported speech. Quotation Extraction finds each one with its **speaker**
and the **speech verb** that introduces it (*said*, *claimed*). The **quote
type** records the order of these parts in the sentence. See
[Quote types](./quotation.md#help-quotation-quote-types).

<h3 id="help-glossary-regular-expression">Regular expression</h3>

A short pattern that describes the text you are looking for, rather than the
exact text. One pattern can find both *colour* and *color*, or every year
written as four digits. See
[Regular expressions](./ui.md#help-ui-regular-expressions).

<h3 id="help-glossary-sample-seed">Sample and seed</h3>

A **sample** is a part of your data picked at random, used when the whole is
too large or too slow to work with. The **seed** is a number that fixes the
random choice: the same seed picks the same sample again, so a result can be
repeated. See [Sample](./preprocessing.md#help-preprocessing-slice-section) and
[Seed](./topic-modeling.md#help-topic-modeling-random-seed).

<h3 id="help-glossary-significance">Significance and p</h3>

A difference is called **significant** when it is too large to be a likely
accident of which texts you happened to collect. **p** is the chance of seeing
a difference this large if the two collections really used the word equally:
p < 0.05 means fewer than 5 times in 100. Significant does not mean large or
important; **LogRatio** in Keyword Analysis says how large a difference is.
See [Keyword Analysis](./token-frequency.md#help-token-frequency-statistical-measures).

<h3 id="help-glossary-stop-words">Stop words</h3>

Words you choose to hide from results because they are very common and carry
little meaning for your question, such as *the* and *and*. They are still
counted; the list only changes what is shown. See
[Stop words](./token-frequency.md#help-token-frequency-stop-words).

<h3 id="help-glossary-token">Token</h3>

One unit that a text is split into for counting: usually a word, sometimes a
part of a word, a number or a symbol. The number of tokens in a text is usually
close to its number of words, but not the same. Frequency counts, the context
in Concordance and limits such as **Max tokens** are given in tokens.

<h3 id="help-glossary-tokeniser">Tokeniser</h3>

The rule or model that splits text into tokens. Different tokenisers split the
same text differently, so the tokeniser you choose changes the counts.

**Plain words**, Wordflow's standard choice for languages that put spaces
between words, splits at spaces and punctuation and ignores capital letters:
*high-school* becomes **high** and **school**, *don't* becomes **don** and
**t**, *father's* becomes **father** and **s**, *#climate* becomes **climate**,
and punctuation marks are not counted. The other tokenisers were made by other
groups: one is a model trained on English, and the others use dictionaries for
Chinese, Japanese and Korean. Each splits text in its own way, and the link
icon beside the tokeniser list opens its makers' web page. See
[Select your data](./token-frequency.md#help-token-frequency-data-block).

<h3 id="help-glossary-topic-modelling">Topic modelling</h3>

A way of finding recurring themes in a collection without deciding the themes
in advance: the computer groups pieces of text that are similar in meaning, and
you interpret and name the groups. See
[Topic Modelling](./topic-modeling.md#help-topic-modeling-section).

<h3 id="help-glossary-word-cloud">Word cloud</h3>

A picture of the most frequent tokens, with larger words for higher counts. It
gives a quick impression; use the frequency list when you need exact figures.
See [Cloud view](./token-frequency.md#help-token-frequency-cloud-view).

<h2 id="help-glossary-tables">Words about tables and files</h2>

<h3 id="help-glossary-category">Category</h3>

A [data type](#help-glossary-data-type) for a column whose values come from a
short list, such as a party, a gender or a code. A category column keeps its
values in an order you set, and sorting, charts and lists follow that order,
where a text column sorts A to Z. To turn a text column into a category, click
the type symbol in its header in the Data Editor and choose **Category**. See
[Changing a column's data type](./ui.md#help-ui-data-types).

<h3 id="help-glossary-column-row">Column and row</h3>

A Data Block is a table. Each **row** is one text, or one match or quotation
in a Data Block made from a result. Each **column** holds one kind of
information for every row, such as the text itself, its date or its author.

<h3 id="help-glossary-data-type">Data type</h3>

What kind of values a column holds: text, a [category](#help-glossary-category),
a whole number, a decimal, a date, a date and time, elapsed time, or true or false. The type
decides what you can do with the column. Trends can count by month only when
the column is a date, and a number stored as text sorts like text, so 10 comes before 9. A symbol in
each column's header shows its type, and clicking the symbol changes it. See
[Changing a column's data type](./ui.md#help-ui-data-types).

<h3 id="help-glossary-empty">Empty cell and blank text</h3>

An **empty** cell has no value at all. **Blank text** is a text value with
nothing in it, or only spaces, as when a spreadsheet cell held a space.
Wordflow shows both as empty cells, and sorting and **is empty** in Filter
treat them alike. Filter's list of values names them apart, as **(empty)** and
**(blank text)**, so you can keep or leave out either.

<h3 id="help-glossary-file-formats">File formats: plain text, CSV, Excel, JSON, Parquet and ZIP</h3>

The kinds of file Wordflow reads and writes.

- **Plain text** (`.txt`) holds words only, with no layout. Save it as
  **UTF-8**, the usual way of saving text today, so that every letter and
  symbol is read correctly.
- **CSV** is a table saved as text, with a comma between columns. **Excel**
  (`.xlsx`) is a spreadsheet file. Both open in Excel and similar programs.
- **JSON** is a format other programs write, for example when you download
  posts from a social media service.
- **Parquet** is a compact table file that keeps every column's data type. It
  suits large tables and moving data between Wordflow and other analysis
  programs.
- A **ZIP** is one file that holds many files, compressed.

See [Which files Wordflow can read](./data-loader.md#help-data-loader-file-kinds)
and [Export](./export.md).

<h3 id="help-glossary-group-aggregate">Filter, Group and Aggregate</h3>

Three Data Builder tools. **Filter** keeps only the rows that pass a test,
such as the speeches from 2020. **Group** makes several Data Blocks, one for
each value of a column, such as one for each party. **Aggregate** makes one
Data Block with one row for each group, for example everything one speaker
said as a single text. See [Data Builder](./preprocessing.md).

<h3 id="help-glossary-join">Join and Stack</h3>

Two ways to bring Data Blocks together in the Data Builder. **Join** adds
columns from a second table by matching rows, for example each speaker's party
from a table of speakers. **Stack** puts tables with the same columns one
under the other, such as two sets of interviews. See
[Join](./preprocessing.md#help-preprocessing-join-section) and
[Stack](./preprocessing.md#help-preprocessing-concat-section).

<h3 id="help-glossary-segment">Segment</h3>

A Data Builder tool that cuts long texts into smaller pieces, such as
paragraphs or speaker turns, with one row for each piece. See
[Segment](./preprocessing.md#help-preprocessing-segment-section).

<h3 id="help-glossary-utc">UTC</h3>

Coordinated Universal Time, the world's standard time, which has no summer
time. Wordflow keeps a date with a time of day in UTC, not in your local time:
a post made at 9:00 in Sydney reads 23:00 the day before, or 22:00 during
summer time. See [Changing a column's data type](./ui.md#help-ui-data-types).

<h2 id="help-glossary-computing">Words from AI and computing</h2>

<h3 id="help-glossary-access-token">Access token</h3>

A code from the LDaCA Data Portal that tells it who you are, so that Wordflow
can import the restricted collections you have been given access to. You
paste it into **Settings → Portal** once, and Wordflow sends it only when you
list or import LDaCA collections. See [Portal](./settings.md#help-settings-portal).

<h3 id="help-glossary-ai-provider">AI provider, model and API key</h3>

An **AI provider** is a service, or a server of your own, that runs AI language
**models**. A **Custom** provider is one you add by its web address, such as a
model running on your own computer or your university's server. An **API key** is the password that service gives you so that
Wordflow can use it on your behalf; use of a paid service is charged to that
key's owner. The texts you annotate with a provider are sent to it, with your
codes and their descriptions, so use one only with texts you may share with
it. See
[Generative AI](./settings.md#help-settings-servers-ai).

<h3 id="help-glossary-cache">Cache</h3>

Results of slow steps that Wordflow keeps so later runs on the same text are
faster. Clearing a cache frees disk space and changes nothing in your Projects.
See [Tool caches](./ui.md#help-ui-tool-caches).

<h3 id="help-glossary-context-window">Context window</h3>

The most text an AI model can read in one request, counted in tokens. A text
longer than the model's context window cannot be coded by that model. See
[Long texts](./annotation.md#help-annotation-long-texts).

<h3 id="help-glossary-server">Desktop app and Wordflow server</h3>

Wordflow runs either as a **desktop app**, where your files and Projects stay
on your computer, or on a **Wordflow server** that you open in a web browser,
where they are kept on that server under your account. A few settings differ
between the two; the [Settings](./settings.md) page says which.

<h3 id="help-glossary-embedding">Embedding model</h3>

The model Topic Modelling uses to read each passage. It turns the passage
into a list of numbers that stands for its meaning. Passages about the same
subject get similar numbers, so they can be grouped. See
[Model](./topic-modeling.md#help-topic-modeling-embedding-model).

<h3 id="help-glossary-gpu">GPU and Remote GPU</h3>

A **GPU** is a kind of processor that runs AI models much faster than an
ordinary one. **Remote GPU** lets Topic Modelling read your text on a server
that has one, if you have access to such a server; most people do not, and
Topic Modelling works without it. See
[Remote GPU](./topic-modeling.md#help-topic-modeling-remote-gpu).

<h3 id="help-glossary-prompt">Prompt and thinking</h3>

The **prompt** is the instruction sent to an AI model with each request, such
as how to choose a code. **Thinking** lets a model reason step by step before
it answers, which helps with subtle codes and makes each request slower and
more costly. See [Coding with AI](./annotation.md#help-annotation-ai) and
[Thinking](./annotation.md#help-annotation-thinking).

<h3 id="help-glossary-temperature">Temperature</h3>

A setting some AI models have for how much they vary their answers. A lower
number gives the same text the same code more reliably. Some models ignore
it. See [Coding with AI](./annotation.md#help-annotation-ai).
