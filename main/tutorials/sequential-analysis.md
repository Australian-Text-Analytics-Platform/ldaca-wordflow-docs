<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)

<h1 id="help-sequential-section">Trends</h1>

Trends counts how many texts fall in each period of time and draws the counts
as a chart. Use it to see when your texts were written, or when a word
appears, and how that differs between groups. For example: how many speeches
each party gave in each month, or whether *housing* is mentioned more from one
year to the next.

Time is the usual choice, but the chart can run along any ordered column: a
chapter number, the time into a recording, or a category such as the question
an answer belongs to.

![The Trends tool: settings at the top, and below them a line chart of tweets per day for two groups](tutorials/assets/sequential_analysis.png)

## In short

1. [Add one Data Block](#help-sequential-data-block) and
   [choose the column that runs along the bottom of the chart](#help-sequential-time-column),
   usually a date.
2. [Choose the **Period**](#help-sequential-frequency), such as **Monthly**.
3. Optionally, [**Add group**](#help-sequential-group-by) to draw one line for
   each party, speaker or other group.
4. Choose [**Run**](#help-sequential-run).
5. Read the [chart](#help-sequential-results), and change **Chart** or
   **Show as** to see it another way.
6. Click periods to select them, then
   [**Add to Project**](#help-sequential-add-to-workspace) to keep their texts
   as a new Data Block.

## On this page

- [Settings](#help-sequential-parameters) and [Run](#help-sequential-run)
- [Results](#help-sequential-results): the chart, **Show as**, the legend,
  selecting periods, downloads and **Add to Project**
- [Follow a word over time](#help-sequential-word-over-time)
- [If something looks wrong](#help-sequential-troubleshooting)
- [What each setting starts as](#help-sequential-defaults)

**What Trends counts.** Trends counts rows. In most
[Data Blocks](./glossary.md#help-glossary-data-block) one row is one text, so
the chart shows texts in each period. In a Data Block made by Concordance one
row is one match, so the chart shows matches.

<h2 id="help-sequential-parameters">Settings</h2>

The settings are at the top of the tool, under **Trends Analysis**.

<h3 id="help-sequential-data-block">Step 1: Select your data</h3>

Choose **Add Data Block** and pick the one you want to count. You can also
drag a Data Block onto Trends, or use its **+** button. Trends takes one Data
Block at a time.

**Colour**, beside the column list, shows the Data Block's colour. Click it to
choose another.

- When nothing is grouped, the chart is drawn in this colour.
- The Data Block keeps the colour in the Project Graph and in the other tools.
- A Data Block with no colour shows the one it gets when you choose **Run**.

<h3 id="help-sequential-time-column">Step 2: Choose a time, number or category column</h3>

**Time, number or category column** chooses the column whose values run along
the bottom of the chart, usually a date. Trends counts how many rows fall at
each value. The settings below it change to suit the column you choose.

![A Data Block with its column chosen, and the Period setting below it](tutorials/assets/sequential_analysis/parameters.png)

| The column holds | What Trends does |
|---|---|
| A date, or a date and time | Counts by calendar period, such as each day or month. See [Period](#help-sequential-frequency). A date with no time of day offers **Daily** and longer periods only. |
| Elapsed time (time into a recording, such as a transcript's start times) | Counts per second, per minute, hourly, or every so many seconds, minutes or hours, from `0:00`. The chart reads `7:00`, `8:00`, and `1:00:00` from an hour on. |
| A whole number or a decimal | Counts in ranges of equal width. See [Start and Step](#help-sequential-numeric). |
| A [category](./glossary.md#help-glossary-category) | Draws one bar for each value, in the column's own order. Only **Bars** and **Stacked bars** are offered, and every bar has the same width. |

**Good to know**

- A date column that is missing from the list is probably stored as text.
  Convert it in the [Data Editor](./ui.md#help-ui-data-viewer): click the
  symbol in the column's header and choose a date type.
- To change the order of a category column's values, click the column's type
  in the Data Editor.
- Rows with an empty value are left out for date, elapsed time and number
  columns. For a category column they form the last bar, **(empty)**.

<h3 id="help-sequential-frequency">Step 3: Set the period (date and time columns)</h3>

**Period** sets how long each step of the chart is. With **Monthly**, all the
texts of one month are counted together and shown as one point.

The periods are **Per second**, **Per minute**, **Hourly**, **Daily**,
**Weekly** (Monday to Sunday), **Monthly**, **Quarterly**, **Yearly** and
**Customised**.

![The Period list](tutorials/assets/sequential_analysis/frequency_menu.png)

- A shorter period shows more detail, but many periods may hold only a few
  texts.
- A longer period gives a smoother line and hides short rises and falls.

**Customised** counts in periods of a length you choose. Enter a whole number
after **Every** and choose a unit: seconds, minutes, hours, days or weeks. For
example, *Every 30 minutes* counts the texts of each half hour together.

![Customised period: Every 1 minutes](tutorials/assets/sequential_analysis/custom_interval.png)

<h3 id="help-sequential-numeric">Step 3: Set the start and step (number columns)</h3>

For a number column, Trends counts the rows in ranges of equal width:

- **Step** is the width of each range, and is required. A step of 10 gives
  ranges from 0 up to (not including) 10, from 10 up to 20, and so on. The
  chart labels them `[0, 10)`, `[10, 20)`: a square bracket means the value is
  included, a round one that it is not.
- **Start** is where the first range begins. Leave it blank to start at the
  smallest value in the data.

**Good to know**

- Each range includes its first value and stops just short of the next range.
  With a start of 1.2 and a step of 0.1, the value 1.4 is in the range
  labelled `[1.4, 1.5)`, not in `[1.3, 1.4)`.
- Labels show both ends in full, so even a very small step gives each range
  its own label.

<h3 id="help-sequential-group-by">Step 4: Group By Columns (optional)</h3>

A group column splits the count into one line for each value of that column.
With a `party` column, each party gets its own line.

1. Click **Add group**.
2. Choose a column. Each one shows the symbol of its type and its number of
   different values, such as *speaker (12 values)*.
3. To split by a second or third column too, click **Add group** again. You
   can add up to three. **Remove** takes a column out.

![Group By Columns with one column chosen, gender, which has 2 different values](tutorials/assets/sequential_analysis/group_by.png)

**Good to know**

- **Only columns with 16 or fewer different values are listed.** More lines
  than that cannot be told apart in a chart. Empty values are not counted.
- **If no column has so few values**, a line under the heading says so and
  **Add group** cannot be used. Make a column with fewer values first, for
  example with **Map values** in the Data Editor.
- **The badge beside a chosen column** repeats its number of different values,
  such as *2 unique*, and adds *+ null* when some rows are empty.
- **Several group columns multiply.** Three platforms and four genres give
  twelve lines, and too many lines are hard to read. Trends draws at most
  1,000 groups: with more, the run stops straight away and says so.
- **Order.** Groups are in A to Z order for text, and in the column's own
  order for a category column. Rows with an empty value form the last group.
- **Capital letters.** *Jobs* and *jobs* are two groups. To show them as one,
  tick **Ignore capitals** beside the [legend](#help-sequential-legend) after
  the run.
- **Settings saved in an earlier version** may hold a group column with more
  than 16 different values. Its badge turns red, and **Run** waits until you
  choose another column. A result saved with more than 1,000 groups is not
  drawn: the tab says so, and **Clear results** removes it.

<h3 id="help-sequential-reference">Step 5: Normalise against a reference Data Block (optional)</h3>

Normalising turns counts into rates, so that periods with different amounts of
text can be compared fairly. You need it mainly when you
[follow a word over time](#help-sequential-word-over-time).

**Why.** A word can look more frequent in 2000 than in 1980 only because your
collection has more texts, or longer ones, from 2000. The fair measure is the
rate: the matches in a period divided by all the words written in that period,
in texts with a match and without. Corpus linguists give it for each million
words and call it
[normalised frequency](./glossary.md#help-glossary-frequency).

A Data Block made by Concordance cannot supply that total: it leaves out every
text without a match, and repeats a text once for each match. So Trends needs
the Data Block the matches were made from, the **reference Data Block**.

**To show rates:**

1. Turn on [**Advanced**](./ui.md#help-ui-tool-mode) at the top right of the
   settings.
2. Under **Normalise against (optional)**, keep the Data Block marked **made
   from this**. It starts selected.
3. Under **Count words in**, keep the reference's text column, and the
   **Tokeniser model** beside it. A
   [tokeniser](./glossary.md#help-glossary-tokeniser) is the rule that splits
   text into words for counting.
4. Choose **Run**.
5. In [**Show as**](#help-sequential-show-as), choose **Per million words**.

The result still counts rows. The rate appears when you choose it in **Show
as**.

**The choices**

- **Normalise against** lists first the Data Blocks yours was made from,
  marked **made from this**. Then come the other Data Blocks that have the
  same time column, of the same kind (a date for a date, a number for a
  number). **None: show counts only** turns rates off.
- **Count words in** also offers **Rows only (no word counts)**, which counts
  only the reference's rows: its documents, posts or speakers' turns. **Show
  as** then offers **% of reference rows** but not **Per million words**.
- Words are counted the same way as in Frequency. The
  tokeniser saved for the reference starts selected, or the one recommended for
  its language.

**Good to know**

- With **Advanced** off, Trends counts rows only and uses no reference.
- **A Data Block that is not marked shows a warning.** A rate only means
  something when the reference holds every text your rows came from, such as
  the whole collection for a filtered part of it.
- **Groups.** If you group by a column the reference also has, such as
  `party`, each party's matches are divided by that party's own words in the
  period. If you group by a column only your Data Block has, usually
  `CONC_matched_text` (the search term), each term's matches are divided by
  all the words of the period. A note under the chart names such a
  column in bold, and with
  [Suggestions](./settings.md#help-settings-suggestions) on, a suggestion
  points to the note.
- **The first run can be slow** for a large collection with a tokeniser other
  than **Plain words**.
  Later runs reuse the counted words.
- **Run refuses a reference that cannot be right**, and says why:
  - it has no such time column, or one of another kind;
  - it has no rows in a period and group where your Data Block has some, so it
    is not the Data Block your rows were made from;
  - it has fewer words in a period than your rows there, which points to the
    wrong Data Block or text column.

<h2 id="help-sequential-run">Step 6: Run the analysis</h2>

Choose **Run** to count the rows and draw the chart.

- The settings are locked while Trends works.
- When it finishes, **Run** turns on again only after you change a setting
  that affects the counts. The controls in the results only change what is
  shown, so they never need a new run.
- **Clear results**, at the end of the same row, removes this tab's result.
  See [Clear results](#help-sequential-clear-results) and
  [How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear).

<h2 id="help-sequential-results">Results</h2>

**Trends Results** shows the chart and, under it, the legend: the list of
groups with their colours and counts.

![Trends Results: the chart controls above a line chart, and the legend below it](tutorials/assets/sequential_analysis/trends_results.png)

- The controls above the chart change how it is drawn: **Chart**, **Spacing**,
  **Show as**, the download button and the zoom buttons. In a narrow window
  they wrap onto further lines.
- The box below the chart holds the legend, **Ignore capitals**, **Minimum
  group count** and **Clear selection**.
- **Add to Project** is at the top right.

![The controls above the chart](tutorials/assets/sequential_analysis/chart_toolbar.png)

<h3 id="help-sequential-chart-type">Chart type</h3>

**Chart** sets how the counts are drawn.

| Chart | Best for |
|---|---|
| **Line** | Change over time, especially when groups cross or you compare how fast they rise. |
| **Bars** | Comparing the groups within each period. They stand side by side, and every other period has a light background so its bars read as one set. |
| **Stacked bars** | The total of each period and what it is made of. Each period is one bar, so many more periods fit than with **Bars**. |
| **Area** | The total and its make-up together, with the groups stacked. Good when groups appear or disappear over time. |

**Good to know**

- In **Stacked bars**, the first group in the legend is at the top of each
  bar.
- When there are too many periods to draw bars at a readable width, the chart
  shows as many as fit and says so. Drag the slider under the chart to move
  through the rest, or choose **Line** or **Area** to see every period at once.

**Orientation** appears beside **Chart** for a category column.

- **Vertical** stands the bars up. This is how it starts.
- **Horizontal** lays the bars on their side, with the column's values down
  the left. Choose it when the values are long, such as coded survey answers,
  which vertical bars can only show at a slant.
- In **Horizontal**, each label takes up to two lines. A longer one ends with
  …, and pointing to it shows it in full. In **Stacked bars** the first group
  in the legend is at the left of each bar, and the zoom slider stands at the
  right-hand side.
- Date, elapsed time and number columns are always vertical.

**Show values** appears with **Bars**. Tick it to write each bar's value at its
end.

- Row counts are written in full (*1,143*), percentages as whole numbers
  (*10%*, or *0.1%* below 1%), and rates with one decimal place.
- A value that would overlap its neighbour is left out. Zoom in to see it.
- **Stacked bars** have no values written on them.

**Chart**, **Orientation** and **Show values** are kept for the tab, and
downloads show the chart the same way.

<h3 id="help-sequential-x-axis">Spacing: Even or To scale</h3>

**Spacing** sets how the periods are placed from left to right. It is not
shown for a category column.

- **Even (hide empty periods)**: every period with texts gets the same width,
  and periods with none are left out. This is how it starts.
- **To scale (show gaps)**: periods are placed by their real time or value, so
  a period with no texts shows as a gap.

**Which to choose.** Start with **Even** to read the shape of the data. Switch
to **To scale** when the time between periods matters.

Take monthly posts in January, February and June. **Even** shows
three equal steps, so the four quiet months vanish. **To scale** leaves room
for March to May, so the June posts appear after a visible pause. With a
number column, such as a chapter number, **To scale** spaces 1, 2 and 10 by
their size.

Spacing changes only the drawing. The counts, the legend and **Add to
Project** are the same in both.

**Good to know**

- **A group with no rows** in a period that is shown counts as zero, so its
  line dips to zero and does not break: no texts is a real zero, not a missing
  value.
- **Dates on the chart** read the same in both spacings: *18 Oct 2020* for
  days (a week shows its Monday), *18 Oct 2020 14:05* for hours and minutes,
  *Oct 2020* for months, *2020 Q4* for quarters and *2020* for years. They use
  the time zone of the time column. Tables and downloads keep the year-first
  form, such as 2020-10-18.
- **Labels.** When the chart is too narrow for every label, some are left out.
  In **Even**, the first and last periods are always labelled.
- **The scale up the side** is titled **Rows**. **Show as** changes its values
  and its title.

<h3 id="help-sequential-show-as">Show as</h3>

**Show as** sets what the chart's values are: counts, percentages or rates.
Use it when periods or groups differ a lot in size, as when an election week
holds far more tweets than the month before.

| Show as | Each value is | Offered when |
|---|---|---|
| **Row count** | The rows of a group in a period | Always. This is how it starts. |
| **Composition (% of period)** | The group's share of all rows in the same period. The groups of a period add up to 100%. | At least two groups meet the [Minimum group count](#help-sequential-minimum-group-count) |
| **% of group** | The group's rows in a period as a share of all that group's rows. Each group adds up to 100% across the periods. | The result is grouped and **Chart** is **Bars** |
| **% of all rows** | The period's share of all rows in the result. The periods add up to 100%. | Nothing is grouped |
| **Per million words** | The group's rows for each million words of the [reference Data Block](#help-sequential-reference) in the same period and group | The run had a reference with a text column |
| **% of reference rows** | The group's rows as a percentage of the reference's rows in the same period and group | The run had a reference |

**Composition or % of group?** Take a survey charted by answer and grouped by
gender: 949 men and 323 women replied, and 96 men and 74 women chose one
answer. The row counts look alike. **Composition** shows who chose it: 56%
men and 44% women. **% of group** shows how common it is within each gender:
10.1% of the men and 22.9% of the women.

**Composition (% of period)**

- A period's total counts every group in the legend, hidden ones too. Hiding a
  group does not change the other percentages.
- Groups below the Minimum group count are not counted, so changing that
  number can change the percentages.
- A period where the listed groups have no rows has no percentage: the line
  breaks and no bar is drawn.
- Pointing to a value shows the count with its percentage, such as
  *412 (37.5%)*.
- This was called *Normalise to 100%* in earlier versions.

**% of group**

- A group's total is its count in the legend. With **Ignore capitals** on, its
  spellings are added together.
- Zooming and hiding groups change no value. A period where a group has no
  rows reads 0%.
- With a chart other than **Bars**, it is listed, marked *with Bars only*, and
  cannot be chosen. The chart shows row counts until you choose **Bars**
  again.
- For a category column, rows with no value form the **(empty)** bar and count
  in each group's total.
- Pointing to a value shows, for example, *96 of 949 rows (10.1%)*.

**% of all rows**

- When nothing is grouped, **% of group** is replaced by **% of all rows**,
  and it works with every chart type. A bar or point holding 4,725 of the result's
  87,212 rows reads 5.4%.

**Per million words** and **% of reference rows**

- **Per million words** is the normalised frequency of corpus linguistics. It
  shows whether a word is really used more or less over time. For a rate for
  each 100,000 words, divide by ten.
- **% of reference rows** suits a Data Block with one row for each document
  (**Add Concordance Documents to Project**): it gives, for example, the share
  of a year's posts that mention a word. With one row for each match the value
  can pass 100%, since a document can hold several matches.
- A period that has reference words but none of your rows reads zero, which is
  a real finding. A group with no reference total in a period, for example no
  texts by women that year, is left blank.
- A sentence under the chart says what the rates are divided by.
- Pointing to a value shows the count and the rate, such as
  *124 (413.3 per million of 300,000 words)*.

**Good to know**

- **Show as** changes only the chart's values. The legend, the slider under
  the chart, selected periods and **Add to Project** still use counts of rows.
- The choice is kept for the tab while the Project is open.

<h3 id="help-sequential-download">Download chart</h3>

The download button, above the chart beside **Show as**, saves the chart as a
file. Choose **SVG**, **PNG**, **JPEG** or **Interactive HTML**.

- **An image** (SVG, PNG or JPEG) has a legend and a heading that names the
  Data Block, the time column, the period, the groups and the reference Data
  Block. When **Show as** is not **Row count**, it also says what the values
  are.
- **Interactive HTML** saves the chart as one web page that opens in any
  browser, without an internet connection. It shows the chart as it is on
  screen: the same groups, selected periods, zoom and colours.

In the web page you can still point to a value to read it, click a legend
entry to hide or show a group, and zoom. It is a chart you can explore, not a
copy of Wordflow: it cannot change the period or the groups, or add anything
to a Project.

<h3 id="help-sequential-legend">Legend and group visibility</h3>

The legend, below the chart, lists each group with its colour, its number of
rows, and its share of all the listed groups: for example
*Speeches (40 · 30.1%)*.

- **Hide or show a group**: click its name. A hidden group is struck through,
  marked **Hidden**, and not drawn.
- **Change a group's colour**: click the line or square before its name and
  choose a colour. The colour is saved with the tab, for that group under the
  same group columns, and is used in downloads too.
- **Ignore capitals**: tick it to show values that differ only in capital
  letters as one group, without a new run. `jobs` and `Jobs` become
  `jobs/Jobs`, with their counts added together everywhere. Changing it shows
  every hidden group again; selected periods, zoom and chart settings stay.

**Reading an entry.** Say the legend lists three groups with 40, 80 and 13
rows: 133 rows in all.

- *Speeches (40 · 30.1%)* means 40 of those rows are speeches, 30.1% of the
  133.
- The counts come from the whole result, so zooming does not change them.
- Hiding *Speeches* keeps it at 40 and 30.1%, and the other shares stay the
  same.
- Raising **Minimum group count** above 13 removes the smallest group. The
  shares are then counted from the 120 rows that remain.
- Selecting periods adds their rows before a slash: *(12/40 · 30.1%)* means 12
  of the 40 speeches fall in the selected periods.

**Good to know**

- **Without groups**, the one line, area or set of bars is the Data Block
  itself, drawn in the Data Block's colour. Changing that colour in the legend,
  or with **Colour** in [Step 1](#help-sequential-data-block), changes the Data
  Block's colour in the Project Graph and the other tools too.
- **In a downloaded chart**, hidden groups are not drawn and are marked as
  hidden in its legend.

<h3 id="help-sequential-minimum-group-count">Minimum group count</h3>

**Minimum group count** hides the small groups of a grouped result. A group is
hidden when its number of rows in the whole result, the first figure beside
its name in the legend, is below the number you enter.

- It starts at **10**. Enter **1** to show every group.
- A group whose count equals the number stays.

**When to use it.** Two or three group columns together can give many groups
with only a few rows each, and every one adds a line and a legend entry. A
higher number leaves the larger groups.

![The box below the chart: the legend, Ignore capitals, Minimum group count and Clear selection](tutorials/assets/sequential_analysis/legend.png)

**Good to know**

- **The number holds for the whole Project.** Every later run and every Trends
  tab in the Project uses it until you change it, and **Clear results** keeps
  it. It is kept on this computer, so on another computer the Project starts
  again at 10.
- **Hidden small groups are left out everywhere**: the chart, the legend,
  downloads, the counts shown, and **Add to Project**.
- A group you hid by clicking its name stays hidden when a lower number brings
  it back.
- Selected periods do not change which groups are shown.
- With **Ignore capitals** on, spellings are added together before the total
  is compared with the number.

<h3 id="help-sequential-zoom">Zoom and navigation</h3>

Zoom to look closely at part of the chart. Zooming changes only what you see:
the result and your selected periods stay as they are.

- **The slider under the chart**: drag its ends to zoom, or its middle to move
  along.
- **Zoom in**, **Zoom out** and **Reset zoom**: the buttons above the chart.
- **Scrolling**: hold ⌘ on a Mac (Ctrl elsewhere) while scrolling over the
  chart. A plain scroll moves the page, even over the chart.

The shape inside the slider is an overview of the whole result: the total of
the groups shown, for each period. It always shows counts, whatever **Show
as** is set to.

<h3 id="help-sequential-period-selection">Period selection</h3>

Select periods to see how many of each group's rows they hold, and to add
only those rows to the Project.

- **Select one period**: click anywhere in the chart. The period nearest the
  pointer is selected; you do not need to hit a point or a bar.
- **Select a range**: click one period, then **Shift-click** another. Every
  period between them is selected. A reminder sits under the chart.
- **Deselect**: click a selected period again, or choose **Clear selection**
  to deselect them all. Nothing else changes.

Selected periods are shaded with a soft band. In line and area charts their
points become large solid dots, and in bar charts the other bars are dimmed.

![Three selected periods shaded, with selected / total counts in the legend](tutorials/assets/sequential_analysis/period_selection.png)

**With the keyboard**, after you click the chart or reach it with the Tab
key: **Left Arrow**, **Right
Arrow**, **Home** and **End** move between points. **Enter** or **Space**
selects the point, and **Shift+Enter** selects every period between it and the
last one you selected.

<h3 id="help-sequential-add-to-workspace">Add to Project</h3>

**Add to Project** makes a new Data Block from the original rows behind the
chart, so you can read or analyse the texts of a peak, or of one group.

1. Select the periods you want. With none selected, every period is included.
2. Hide any group you do not want by clicking its name in the legend.
3. Click **Add to Project**, tick the columns to keep, and confirm.

![The Add Trends selection to Project window, with the name of the new Data Block and the columns to keep](tutorials/assets/sequential_analysis/add_to_project.png)

**Good to know**

- Groups hidden in the legend, and groups below the Minimum group count, are
  always left out. With **Ignore capitals** on, hiding a legend entry leaves
  out every spelling it stands for.
- Zoom never changes which rows are added.
- The column along the bottom of the chart is always kept. The group columns
  start ticked. So does the text column, when Wordflow knows which column holds
  the Data Block's [main text](./glossary.md#help-glossary-document-column).
  The others start unticked, so tick any you want to keep.
- The new Data Block is named after the original with `_trends` added; you can
  change the name. The line under the title says how many rows will be added,
  and from how many periods.

<h3 id="help-sequential-clear-results">Clear results</h3>

**Clear results** removes this tab's result so you can start again.

- The tab keeps its result when you move to another tool or reopen the
  Project, until you clear it.
- After a failure or a stop, you can change the settings, but **Run** stays
  off until you choose **Clear results**.
- Clearing, or running again, shows every hidden group again. **Minimum group
  count** stays as it is, since it holds for the whole Project.

See [How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear).

<h2 id="help-sequential-word-over-time">Follow a word over time</h2>

Trends does not search text itself. To chart a word, search for it in
Concordance first, then count the matches here.

1. In [Concordance](./concordance.md), search for the word and choose **Run**.
2. In **Table view**, choose **Add to Project**. Keep the date column, and any
   column you want to group by, such as the party.
3. In Trends, add the new Data Block and choose its date column.
4. To compare several search terms, click **Add group** and choose
   `CONC_matched_text`, the column that holds the text each match found.
5. For a fair comparison between periods, turn on **Advanced** and keep the
   Data Block marked **made from this** under **Normalise against** (see
   [Step 5](#help-sequential-reference)).
6. Choose **Run**.
7. Set **Show as** to **Per million words**, and tick **Ignore capitals** to
   count *Jobs* and *jobs* together.

<h2 id="help-sequential-troubleshooting">If something looks wrong</h2>

| What you see | Why | What to do |
|---|---|---|
| Your date column is not in the list | It is stored as text | Convert it to a date in the Data Editor: click the symbol in its column header |
| **Add group** cannot be clicked | No column has 16 or fewer different values | Make one, for example with **Map values** in the Data Editor |
| The chart has only one bar or point | The period is longer than the time your texts cover | Choose a shorter period, such as **Daily** in place of **Yearly** |
| Too many lines to read | The group columns have too many values | Remove a group column, or raise **Minimum group count** |
| "No groups meet the minimum group count" | Every group has fewer rows than the number entered | Lower **Minimum group count**, or enter 1 to show every group |
| "No Trends data available" | The column has no values Trends can count, or the step is not above 0 | Check that the column holds dates or numbers and that **Step** is above 0 |
| **% of group** cannot be chosen | It needs side-by-side bars | Set **Chart** to **Bars** |
| **Per million words** is not offered | The run had no reference with a text column | Follow [Step 5](#help-sequential-reference) and run again |

<h2 id="help-sequential-defaults">What each setting starts as</h2>

| Setting | Starts as | Notes |
|---|---|---|
| Period | Monthly | Date and time columns |
| Customised | Every 1 minutes | |
| Start | Blank: the smallest value | Number columns |
| Step | 1 | Required; must be above 0 |
| Group By Columns | None | Up to 3 columns |
| Normalise against | The Data Block yours was made from | Used only with **Advanced** on |
| Chart | Line | Bars for a category column |
| Orientation | Vertical | Category columns only |
| Show values | Off | With **Bars** |
| Spacing | Even (hide empty periods) | |
| Show as | Row count | |
| Ignore capitals | Off | |
| Minimum group count | 10 | Held for the whole Project |

## Practice exercise

1. Add a Data Block that has a date column and choose that column.
2. Run with the **Monthly** period, then with **Weekly**, and compare.
3. Click **Add group**, choose a column such as the author or party, and run
   again.
4. Zoom into a busy stretch, click one period, then **Shift-click** another to
   select every period between them.
5. Set **Show as** to **Composition (% of period)** and see how the mix of
   groups changes.
6. Download the chart.

[← Back to Help home](./index.md)
