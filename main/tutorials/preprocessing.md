<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)

<h1 id="help-preprocessing-section">Data Builder</h1>

The Data Builder makes new Data Blocks out of the ones you already have. A
[Data Block](./glossary.md#help-glossary-data-block) is one table in your
Project: a row for each text, with columns for the text and the information
about it. The Data Builder gets your data into the shape a question needs. You
can keep only the speeches from 2020, make one Data Block for each party, or
add each speaker's party from a second table.

On this page, a tool is one of the Data Builder's eight tabs, such as Filter
or Group. Each of them makes a new Data Block and never changes the one you
start from.

![The Data Builder open on its Filter tab](tutorials/assets/preprocessing.png)

## Which tool do I need?

| Tool | Use it when you want to… | Example |
|---|---|---|
| [Filter](#help-preprocessing-filter-section) | keep only some of the rows | Only the speeches from 2020 |
| [Group](#help-preprocessing-split-group-section) | compare groups, with one Data Block for each | One Data Block for each party, or each decade |
| [Join](#help-preprocessing-join-section) | add columns from a second table | Each speaker's party, from a table of speakers |
| [Segment](#help-preprocessing-segment-section) | cut long texts into smaller pieces | Transcripts cut into speaker turns |
| [Aggregate](#help-preprocessing-summarise-section) | bring many rows together, one row for each group | Everything one speaker said, as one text |
| [Sample](#help-preprocessing-slice-section) | work on a smaller part of the data | 500 posts picked at random |
| [Deduplicate](#help-preprocessing-dedupe-section) | remove rows that are repeated | Posts re-posted word for word |
| [Stack](#help-preprocessing-concat-section) | put tables with the same columns into one | Two sets of interviews in one table |

Group and Aggregate sound alike. **Group** makes several Data Blocks, one for
each group. **Aggregate** makes one Data Block with one row for each group.

To add or change columns of a Data Block itself, use the
[Data Editor](./ui.md#help-ui-data-viewer) below the Project Graph. Its column
tools, such as **Find & replace**, **Clean text** and **Split column**, make no new
Data Block and never add, remove or reorder rows.

## In short

1. Open **Builder** in the sidebar and choose a tool's tab, such as **Filter**.
2. [Add a Data Block](#help-preprocessing-common-node-selection) under **Data
   Blocks**.
3. Set up the tool.
4. Check the [preview table](#help-preprocessing-common-preview) below it.
5. Choose [**Add to Project**](#help-preprocessing-common-apply-button).

## On this page

- [Controls every Data Builder tool shares](#help-preprocessing-common-section)
- [Filter](#help-preprocessing-filter-section)
- [Group](#help-preprocessing-split-group-section)
- [Join](#help-preprocessing-join-section)
- [Segment](#help-preprocessing-segment-section)
- [Aggregate](#help-preprocessing-summarise-section)
- [Sample](#help-preprocessing-slice-section)
- [Deduplicate](#help-preprocessing-dedupe-section)
- [Stack](#help-preprocessing-concat-section)
- [When something looks wrong](#help-preprocessing-troubleshooting)
- [Practice](#help-preprocessing-practice)

<h2 id="help-preprocessing-common-section">Controls every Data Builder tool shares</h2>

These controls look and work the same on every tab of the Data Builder.

<h3 id="help-preprocessing-common-node-selection">Adding Data Blocks</h3>

The **Data Blocks** box at the top of each tool holds the Data Blocks the tool
works on.

- To add one, choose **Add Data Block**, drag a Data Block onto the tool, or
  use its **+** button in the Data Blocks list or the Project Graph.
- Join needs exactly two Data Blocks and Stack two to six. Every other tool
  takes one.
- The heading shows how many are added out of the most the tool takes, such as
  **1/1**. **Add Data Block** is greyed out when the tool is full.
- The **×** on a Data Block takes it out of the tool, and **Remove all** takes
  out every one. Neither deletes anything from the Project.
- Segment and Aggregate also need the **Text column**, and Deduplicate the
  **Deduplicating column**. Choose it under the Data Block's name.
- It starts on the Data Block's
  [main text column](./glossary.md#help-glossary-document-column). Without
  one, Wordflow picks the column with the longest texts in the first 100 rows,
  so check it before you go on. With no text column, it stays empty.

![The Data Blocks box with one Data Block and its text column](tutorials/assets/preprocessing/inputs_panel.png)

**Good to know.** Topic Modelling can add a topic coverage column
(`TOPIC_coverage`). Group, Join, Segment, Aggregate and Deduplicate cannot read
it yet, so they do not list it among the columns to choose. Every tool except
Segment and Aggregate still copies it into its results unchanged.

<h3 id="help-preprocessing-common-preview">Preview table</h3>

The table under each tool shows what the new Data Block will hold with the
settings as they are now, a page at a time. Check it before you add anything.
Nothing is made until you choose **Add to Project**.

<h3 id="help-preprocessing-common-apply-button">Add to Project</h3>

**Add to Project** makes the new Data Block and adds it to the Project.

- Filter, Join, Segment, Aggregate, Sample and Stack make one Data Block.
- Group makes one for each ticked group. Its button says how many, such as
  **Add 5 to Project**.
- Deduplicate makes two, and its button reads **Add 2 to Project**.

The Data Block you started from stays as it was. In the Project Graph, a line
runs from it to each new one.

<h2 id="help-preprocessing-filter-section">Filter</h2>

Filter keeps only the rows that match conditions you set, and puts them in a
new Data Block. Use it to study one part of your data: the speeches from one
year, the posts by women candidates, or the texts that mention *housing*.

![The Filter tool with one Data Block added](tutorials/assets/preprocessing/filter.png)

<h3 id="help-preprocessing-filter-conditions">Filter conditions</h3>

A condition is one test on one column, such as *gender is F* or *date is
between 2020-01-01 and 2020-12-31*. Filter keeps the rows that pass.

![One condition on the gender column, with the value F ticked](tutorials/assets/preprocessing/filter_conditions.png)

Choose a column, then how to compare it and a value. What you can test depends
on what the column holds:

| The column holds | Keep the rows where it… |
|---|---|
| Text | **contains**, **equals**, **starts with** or **ends with** what you type, or **is empty** |
| A category | has one of the values you tick in a list |
| A number | **equals** a value, is **greater than or equal** or **less than or equal** to it, is **between** two values, or **is empty** |
| A date, or a date and time | is **after or equal** or **before or equal** to a date, is **between** two dates, or **is empty** |
| Elapsed time | is **at or after** or **at or before** a time, is **between** two times, or **is empty** |
| True or false | **equals** true or false, or **is empty** |
| Topic coverage | has more, or less, than a share you set of its text in a topic you choose, for example more than 30% in topic 4 |

**More than one condition**

- **Add condition** adds another.
- With two or more, choose **AND** to keep rows that pass every condition, or
  **OR** to keep rows that pass at least one. You cannot mix the two.
- **negate** turns one condition round: it keeps the rows that do *not* match.

**Typing values**

- **between** includes both ends. Wordflow fills **From** and **To** with the
  column's smallest and largest values, so you only change the end you need.
  Leave one end empty for an open range, such as ages from 26.
- *or equal*, *at or after* and *at or before* include the value you type.
- Type dates as `2020-12-31`, or `2020-12-31 12:00` with a time. A range that
  ends on a date with no time includes the whole of that day.
- Type elapsed times as `7:58`, `7:58.5` or `1:23:20`. A time with two parts is
  minutes and seconds.
- With **contains**, tick **regular expression** to match a pattern instead of
  the exact text (see [Regular expressions](./ui.md#help-ui-regular-expressions)).
  Tick **case sensitive** to treat capital and small letters as different.

**Ticking values in a list**

- A category column lists its values in its own order, each with its number of
  rows. A long list loads more as you scroll.
- To find a value, type in the search box: `*` stands for any characters and
  `?` for one. Your ticks stay when you search again.
- **Select all** ticks every value listed so far, not values still to load.
  **Select none** clears the ticks.

**Empty cells**

- When a column you choose has empty cells, a warning says how many.
- Ordinary conditions never match a row whose cell is empty. To find those
  rows, choose **is empty**. It matches every cell that shows as empty,
  including text that is only spaces. Tick **negate** for "is not empty".
- A list of values ends with two entries: **(empty)** for cells with no value,
  and **(blank text)** for text that is empty or only spaces. Both look empty
  in the table, and **is empty** finds both. A
  [category](./glossary.md#help-glossary-category) column has only **(empty)**.
  See [Empty cell and blank text](./glossary.md#help-glossary-empty).

When no row passes, or two conditions contradict each other, the preview says
**No rows match the current configuration.**

<h3 id="help-preprocessing-filter-new-node-name">New Data Block name</h3>

Wordflow suggests a name made from the condition, such as
`qldelection2020_filtered_by_gender_in_F`. Type your own to find the Data Block
more easily later.

![The New Data Block name box with the suggested name in grey](tutorials/assets/preprocessing/filter_new_node_name.png)

<h2 id="help-preprocessing-split-group-section">Group</h2>

Group makes one Data Block for each group in a column: one for each party, each
decade or each age range. Use it before an analysis that compares Data Blocks,
so that one step replaces several Filters.

| Before | After, grouped by `party` |
|---|---|
| `speeches`, with a `party` column | `speeches · Labor`, `speeches · Liberal`, `speeches · Greens` |

1. Add one Data Block.
2. Choose the column beside **Split by**.
3. For dates and numbers, say how long each range is.
4. Untick the groups you don't need, then choose **Add to Project**.

![Group by party, with the three smallest groups unticked](tutorials/assets/preprocessing/group_values.png)

### Basic and Advanced

Group has an [**Advanced**](./ui.md#help-ui-tool-mode) switch at the top
right. With it off, you choose one column and, for dates and numbers, how long
each range is. Turn it on to set where the ranges start and to add a
[second column](#help-preprocessing-group-second-column).

With **Advanced** off, a start you set and a second column are not used; they
come back when you turn it on again. Combining and naming groups work either
way.

### Which columns are listed

- A text, category or true/false column is listed only if it has 50 or fewer
  different values, because each value becomes a Data Block. The list shows
  that number, such as *party (4 values)*. Empty cells are not counted.
- Number, date, date and time, and elapsed time columns are always listed,
  because they are grouped into ranges.
- If no column can be grouped, a line under **Split by** says so.

### Text, category and true/false columns

Each value is a group, listed with its number of rows: text with the most
common first, a category in its own order, and **(empty)** last.

### Date columns

There are two ways to cut dates into ranges. A line under the choices gives the
first and last dates in the column.

**One Data Block per** takes a length and a unit: years, months, weeks or days,
and also hours or minutes for a date and time column. Use `1 month` for one
Data Block per month, `5 years` for five-year ranges, or `15 minutes` for
social media posts.

- **Group suggests a length** that gives 12 groups or fewer: `10 years` for a
  hundred years of speeches, `1 week` for three weeks of posts. Once you change
  the length or the unit, both stay as you set them for that column.
- **Ranges start on a round date**, which the line under the choices names.
  Decades start in 1900, 1910 and so on, quarters in January, April, July and
  October, and weeks on a Monday. A length in months that does not divide the
  year, such as 5 months, starts with the first month in the column.
- **With Advanced on**, the row reads **Ranges starting at** and you set the
  start yourself. Use `5 years` from `1988`, `1 year` from `July` for financial
  years, or `1 week` from a Thursday. Dates before the start form one group,
  such as `Before 1988`.
- **Ranges are named** by their first and last year, month, day or minute,
  such as `1990 to 1994` or `2024-01-01 to 2024-01-07`. A range of length 1 has
  one name, such as `1996`.
- **The first and last ranges** are named by the dates the data has:
  `1901 to 1909 (9 years)` for a decade of speeches that begin in 1901.

**Split the full range into** a number of **equal time ranges** divides the
time between the first and last dates. Ranges of about a month or more start
and end on whole days, so one can be a day longer than another. So do all
ranges of a date column with no time of day. Shorter ranges start and end on a
whole minute.

Times are in [UTC](./glossary.md#help-glossary-utc) (world standard time), as
Wordflow stores them.

![Group by a date and time column, with one Data Block per week](tutorials/assets/preprocessing/group_dates.png)

![The same column with Advanced on, where the start of the ranges can be set](tutorials/assets/preprocessing/group_dates_advanced.png)

### Number and elapsed time columns

For **numbers**, choose **Ranges of size**, or **Split the full range into** a
number of equal ranges. A line under the choices gives the lowest and highest
values in the column.

- Group suggests the smallest size of 1, 2, 5, 10, 20, 50 and so on that gives
  12 ranges or fewer. A column of decimals can get a smaller size, such as 0.5.
  Once you change the size, it stays as you set it for that column.
- Ranges start at a round number: ages from 18 in ranges of size 10 start at
  10. With **Advanced** on, the row reads **Ranges starting at** and you set
  the start value yourself.
- A range is named from where it starts to just under where the next one
  starts, such as `20 to under 30`. The first range is named from the lowest
  value in the data, such as `18 to under 20`, and the last up to the highest,
  such as `90 to 94`.
- Equal ranges of a column of whole numbers are cut at whole numbers, so they
  can differ in size by one.

For **elapsed time**, choose how many minutes each Data Block covers, counted
from `0:00`, for example `5:00 to under 10:00`. Group suggests 1, 5, 10, 15, 30
or 60 minutes: the shortest that gives 12 groups or fewer.

### Choosing the groups to make

- Every group starts ticked. Untick any you don't need, or use **Select all**
  and **Select none**.
- Each new Data Block is named like `speeches · Labor`, and holds the rows a
  Filter on that value or range would keep. Change the first part of the names
  under **New Data Block names**.
- Ranges with no rows are not listed. When you ask for a number of equal ranges
  and some have no rows, a line under the list says how many.
- At most 50 Data Blocks are made at a time. With more groups, Group lists none
  and says how many there are. Use longer ranges, split the full range into
  equal ranges, or use Filter first to keep only the part you need.

### Combining groups

To make one group of several, drag one line of the list onto another. Or open
the menu on a line (the small arrow beside the group's name) and choose a group
under **Combine with…**.

| | Values (text, category, true/false) | Ranges (dates, numbers, elapsed time) |
|---|---|---|
| Combine with | any other value | only the range next to it in the list |
| Name | the values joined with ` + `, such as `Liberal + Nationals` | from the start of the first range to the end of the last, such as `1990 to 2004` |
| Its line shows | a small label for each value | how many ranges it is made of |
| **Take out…** | any one value, also with the **×** beside it | the range at either end |

- **Split back into its values** or **Split back into its ranges**, in the
  group's menu, undoes the whole group.
- A longer range covers everything between its ends, including a range with no
  rows that lies inside it.
- When you change the length, size, start or number of ranges, the new ranges
  are listed uncombined and without the names you typed. Both come back if you
  return to the earlier setting.
- **(empty)** cannot be combined.

![Four small parties combined into one group named Minor parties, and Liberal National named LNP](tutorials/assets/preprocessing/group_combined_values.png)

![Two weeks combined into one longer range](tutorials/assets/preprocessing/group_combined_ranges.png)

### Naming a group

To give any group your own name, double-click its name in the list, or choose
**Rename** in its menu. Type the name and press Enter. Esc keeps the old name.

- The Data Block gets the name you typed and holds the same rows.
- A name you typed is shown in bold. A small label after it says what the
  group is: the value, the range, or the range a longer range covers.
- **Revert to original name**, in the menu, takes your name away. So does
  emptying the box.
- **(empty)** can be named too, for example `No party`.
- A name too long for its line is cut short. Point to it to read all of it.

Because a double click on a name changes it, a click on the name does not tick
or untick the group. Use the tick box.

<h3 id="help-preprocessing-group-second-column">A second column</h3>

With **Advanced** on, you can group by two columns together, such as party and
decade. Choose **Add another column**, to the right of the **Split by** column,
and pick the column beside **and by**. It can be of any type and has its own
choices under it.

Group makes one Data Block for each combination that has rows, named with both
groups, such as `Labor, 1990 to 1999`. The combinations are listed in the order
of the first column's groups and, within each, the second column's.

![Group by party and by gender, with one Data Block for each combination](tutorials/assets/preprocessing/group_second_column.png)

**Good to know**

- The two columns sit side by side where there is room, and one under the
  other where the tool is narrow. The **×** beside the second column removes
  it.
- With more than 50 combinations, the message says how many groups each column
  gives, such as `61 groups (6 values of party × 11 ranges of date)`.
- The list holds combinations, so its lines cannot be dragged. Values are shown
  as small labels under their column instead: combine and name them there in
  the same way.
- Ranges cannot be combined or named while a second column is chosen. Ranges
  you combined earlier are listed one by one again, and a range you named shows
  the name Wordflow gave it. What you combined and named comes back when you remove the
  second column.
- A combination can have its own name: double-click it in the list, or choose
  **Rename** in its menu, so `LNP, M` can become `LNP men`. The name goes when
  you choose another column, remove the second one, change the ranges, or
  split a combined value it was made of.

<h2 id="help-preprocessing-join-section">Join</h2>

Join puts two Data Blocks side by side. It adds the columns of the second to
the rows of the first, wherever a value they share is the same. Use it when
your texts are in one table and information about them is in another.

| `speeches` (left) | `members` (right) | Result |
|---|---|---|
| `speaker`, `text` | `speaker`, `party` | `speaker`, `text`, `party` |
| Smith, "I rise to…" | Smith, Labor | Smith, "I rise to…", Labor |

1. Add two Data Blocks. The first is the **left** one and the second the
   **right** one.
2. Under **Match rows where**, choose the column in each that holds the shared
   value.
3. Read the match summary above the preview.
4. Choose the **Join type**, then **Add to Project**.

![The Join tool with two Data Blocks and one pair of columns to match](tutorials/assets/preprocessing/join.png)

<h3 id="help-preprocessing-join-column-picker">Match rows where</h3>

Here you say which columns hold the value the two Data Blocks share: one from
the left Data Block and one from the right. Their names can differ.

- Wordflow starts with the first column name both Data Blocks share. Check
  that it is the right one.
- Choose columns whose values are written the same way in both Data Blocks,
  such as an ID number, or a name spelled the same way in both.
- The two columns of a pair must be of the same type, for example both text or
  both whole numbers. If they are not, a message under the pair says so:
  change one column's type in the Data Editor first.
- Rows with an empty cell in a chosen column never match.

**When one column is not enough**, choose **Add another pair of columns**.
Rows then match only when every pair matches. For example, when speaker codes
such as `S1` start again in every interview, match turns to speakers on both
`source_file` and `speaker_code`.

![Two pairs of columns under Match rows where](tutorials/assets/preprocessing/join_column_picker.png)

- A new pair starts with the next column name both Data Blocks share, when
  there is one. **Remove** takes a pair away.
- A column can be used in one pair only.
- The preview appears once every pair has a column on both sides.

**A note about rows paired many times** appears when both Data Blocks have
several rows with the same values in the chosen columns. Each of those rows on
the left is paired with every one of them on the right, so the result has more
rows than the left Data Block. This is sometimes what you want. More often it
means the rows should match on one more column. The note does not stop you.

![The note that rows will be paired many times](tutorials/assets/preprocessing/join_multiply_note.png)

<h3 id="help-preprocessing-join-match-summary">Match summary</h3>

Above the preview table, a summary says what the join will do:

- how many rows of the left Data Block have a match, and how many do not
- how many rows of the right Data Block match nothing
- how many rows the result will have with the chosen join type

The counts cover every row of both Data Blocks, not only the rows in the
preview.

![The match summary above the preview table](tutorials/assets/preprocessing/join_match_summary.png)

Many rows without a match usually mean the wrong columns are chosen, or the
values are written differently in the two Data Blocks, for example with
different capital letters or extra spaces. When no rows match at all, the
summary is shown as a warning.

<h3 id="help-preprocessing-join-type">Join type</h3>

The join type decides which rows you end up with when some rows have no match.
Join starts on **Left**, and a sentence beside the list explains the type you
chose. The examples join `speeches` (left) with `members` (right).

| Join type | Rows you end up with | Example |
|---|---|---|
| **Left** | Every left row. The right's columns are empty where there is no match. | Every speech; the party is empty for speakers missing from `members` |
| **Inner** | Only the rows that have a match | Only speeches by speakers listed in `members` |
| **Right** | Every right row. The left's columns are empty where there is no match. | Every member, including those who made no speech |
| **Full** | Every row of both, matched where possible | Every speech and every member |
| **Keep matches** | The left rows that have a match. No columns are added. | The speeches whose speaker is in a list |
| **Keep non-matches** | The left rows that have no match. No columns are added. | The speeches left once listed speakers are dropped |

![Join type set to Left, with its explanation](tutorials/assets/preprocessing/join_type.png)

![The six join types](tutorials/assets/preprocessing/join_type_menu.png)

When both Data Blocks have a column with the same name, the right Data Block's
copy is named after that Data Block, for example `speaker_members` when the
right Data Block is `members`.

<h3 id="help-preprocessing-join-node-name">New Data Block name</h3>

Wordflow suggests a name from the two Data Blocks and the join type, such as
`speeches_left_join_members`. Leave the box empty to use it, or type your own.

<h2 id="help-preprocessing-segment-section">Segment</h2>

Segment cuts each text into smaller pieces and makes a new Data Block with one
row for each piece. Use it to turn whole transcripts into speaker turns, or
long documents into paragraphs or sentences.

| Before: one row | After: one row for each paragraph |
|---|---|
| `interview_01`, the whole transcript | `interview_01`, segment 1, first paragraph |
| | `interview_01`, segment 2, second paragraph |

Add one Data Block, choose its **Text column**, and choose what to split the
text into.

Each piece keeps the other columns of the row it came from. A **segment**
column numbers the pieces of each row from 1, so you can trace every piece
back to its text.

![Segment choices for the text column, with Sentences chosen](tutorials/assets/preprocessing/segment_methods.png)

| Choice | Where a new piece starts |
|---|---|
| **Sentences** | After `.`, `!`, `?` or `…` followed by a space. Each sentence keeps its own punctuation. |
| **Paragraphs** | After a blank line |
| **Lines** | At every line break |
| **A pattern** | Wherever a pattern you type is found |

The count below the choices, such as **5,885 segment rows**, says how many rows
the new Data Block will have.

**A pattern** takes a
[regular expression](./ui.md#help-ui-regular-expressions): a short pattern that
describes text, instead of the exact text. Type it under **Each segment starts
with**; `^` means the start of a line. For a transcript written as
`JOHN SMITH: Hello`, the pattern `^[\w\s]+:` starts a piece at each speaker.
It reads: at the start of a line (`^`), one or more letters, digits or spaces
(`[\w\s]+`), then a colon.
Then choose what happens to the text the pattern found:

- **Goes into its own column**, which you name, for example *speaker*. A colon
  at its end is removed.
- **Is dropped, like a delimiter**.

Text before the first match becomes segment 1.

![A pattern whose matched text goes into a column named retweet_of](tutorials/assets/preprocessing/segment_pattern.png)

**Good to know**

- The sentence rule is simple, so an abbreviation such as "Dr. Smith" also
  ends a sentence. It can differ slightly from Topic Modelling's sentence
  choice.
- The blank lines and line breaks between pieces are not kept. Spaces at the
  ends of a piece are removed, and empty pieces are left out.

<h2 id="help-preprocessing-summarise-section">Aggregate</h2>

Aggregate brings many rows together into one row for each group. Use it to
make one document for each speaker out of their separate turns, or to count
and add up within each group.

| Before: one row for each turn | After, grouped by `speaker` |
|---|---|
| Smith, "Thank you." | Smith, "Thank you. I agree.", 2 rows |
| Smith, "I agree." | |
| Jones, "Next question." | Jones, "Next question.", 1 row |

1. Add one Data Block and choose its **Text column**.
2. Under **Group by**, choose one or more columns. Rows with the same values in
   them form a group.
3. Under **Summarise the other columns**, choose what to keep of each column,
   then **Add to Project**.

![Aggregate grouped by username, with a summary chosen for each column](tutorials/assets/preprocessing/aggregate.png)

What you can keep depends on what the column holds:

| The column holds | Choices |
|---|---|
| Text | **Join text**, **Count distinct**, **Distinct values**, **First**, **Last** |
| Numbers, or elapsed time | **Sum**, **Mean**, **Minimum**, **Maximum**, **Count distinct**, **First**, **Last** |
| Dates | **Earliest & latest**, **Earliest**, **Latest**, **Count distinct**, **First**, **Last** |

**Count distinct** counts the different values in the group, and **Distinct
values** lists them. **Sum** on an elapsed time column gives, for example, each
speaker's total speaking time.

Aggregate starts with cautious choices:

- The text column is joined, with a blank line between texts. Change this
  under **Put between joined texts**.
- Dates keep their earliest and latest values.
- Every other column starts as **Leave out**, so ID numbers and the like are
  never joined or added up by surprise.

**Good to know**

- A **rows** column always counts the rows in each group.
- Groups appear in the order they first occur in the data.
- **Find a column** finds a column in a long list.

<h2 id="help-preprocessing-slice-section">Sample</h2>

Sample makes a smaller Data Block from a large one. Use it to try out an
analysis quickly, or to draw texts to read or code by hand.

![The Sample tool and its two tabs](tutorials/assets/preprocessing/sample.png)

It has two tabs:

- **Random sample** picks rows at random from the whole Data Block, so the
  result still reflects all of it.
- **Row range** takes rows in their present order, by position: the first 500
  rows, or rows 101 to 200. Nothing is random, so the rows you get depend on
  how the Data Block is sorted. Earlier versions called this tab Slice.

<h3 id="help-preprocessing-sample-fraction">Random sample: fraction or count</h3>

Under **Fraction / Count**, type how many rows to pick.

- A number below 1 is a share of the rows: `0.3` picks 30% of them.
- A whole number of 1 or more is a number of rows: `500` picks 500 rows.
- If you ask for more rows than the Data Block has, you get all of them, in a
  shuffled order.

![Random sample: Fraction / Count and Random seed](tutorials/assets/preprocessing/sample_random.png)

<h3 id="help-preprocessing-sample-seed">Random seed</h3>

The [seed](./glossary.md#help-glossary-sample-seed) is a number that fixes the
random choice. The same seed on the same data always picks the same rows, so
you or a colleague can draw the same sample again.

- Type any whole number from 0 up.
- Tick **No random seed** to let Wordflow pick the seed, so each sample you
  draw is different. The new Data Block keeps the rows it drew when you reopen
  the Project.
- Wordflow does not show the seed it picked. Type a seed yourself if you or a
  colleague may need to draw the same sample again.

<h3 id="help-preprocessing-slice-offset">Row range: start row and length</h3>

**Start row** is the first row to take, counted from 0: `0` means the first
row. For rows 101 to 200, set **Start row** to 100 and **Length** to 100.

![Row range with Start row 0 and Length 100](tutorials/assets/preprocessing/sample_slice.png)

<h3 id="help-preprocessing-slice-length">Length</h3>

**Length** is how many rows to take, counting from the start row. If fewer
rows are left, the range stops at the end of the Data Block.

<h3 id="help-preprocessing-slice-new-node-name">New Data Block name</h3>

Wordflow suggests a name that records the settings, such as
`Corpus_sampled_fr_0_2_rs_7` for a random sample of 0.2 with seed 7, or
`Corpus_rows_100_to_199` for a row range (the name counts from 0, as **Start
row** does). Type your own name if you prefer.

<h2 id="help-preprocessing-dedupe-section">Deduplicate</h2>

Deduplicate finds rows that repeat and keeps the first of each. Use it when a
collection holds the same text more than once, such as re-posted tweets or an
article saved twice. It makes two Data Blocks:

| New Data Block | What it holds |
|---|---|
| `…_deduplicated` | Your data without the repeats: the first row of each set of [duplicates](./glossary.md#help-glossary-duplicate), in the original order |
| `…_duplicates` | Every row that has a duplicate, including the one kept, so you can check what matched. A **duplicate_group** number marks rows that match each other, and a **kept** column the row that was kept. |

1. Add one Data Block and choose the **Deduplicating column**, usually the
   text. Rows are always compared on it.
2. To count rows as repeats only when other columns are the same as well,
   such as the author, tick those columns under **Additional columns to
   include**. **Select all** compares whole rows.
3. Read the line under the choices, such as *Removes 511 duplicate rows; 1,869
   rows kept*, then choose **Add 2 to Project**.

![Deduplicate on the text column, matching near-duplicate text](tutorials/assets/preprocessing/deduplicate.png)

**Texts that are nearly the same.** When the deduplicating column holds text,
tick **Match near-duplicate text**. Texts then match when they differ only in
capital letters, spacing or punctuation. Tick **Also ignore web links and
@mentions** as well, and a re-post such as `RT @user: Save the reef!` matches
`save the reef`.

<h2 id="help-preprocessing-concat-section">Stack</h2>

Stack puts two to six Data Blocks one below the other, as one longer Data
Block. Use it to bring together collections that have the same columns: two
rounds of interviews, or posts gathered in different months.

Add the Data Blocks, read the **Column check**, then choose **Add to
Project**. Two Data Blocks of 40 and 35 rows give one of 75 rows.

![The Stack tool with two Data Blocks ready to stack](tutorials/assets/preprocessing/concat.png)

<h3 id="help-preprocessing-concat-schema-status">Column check</h3>

The **Column check** says whether the Data Blocks have the same columns. They
can only be stacked when they do. When they don't, **These columns don't
match** lists for each Data Block:

- **Missing columns**: columns the others have and it lacks
- **Extra columns**: columns it has and the others lack
- **Different column types**: columns whose type is not the same, such as text
  in one and a whole number in another

![The list of columns that don't match](tutorials/assets/preprocessing/concat_schema_status.png)

Fix the differences in the Data Editor first: rename or delete columns, or
change a column's type.

**Good to know**

- Category columns match whatever their values and orders are. A category
  column and a text column of the same name do not match: change one of them.
- When category columns have different orders, a note says which order the
  stacked column gets. It keeps the combined order when the orders agree, and
  lists its values A to Z when they contradict each other.

<h3 id="help-preprocessing-concat-deduplicate">Deduplicate</h3>

Tick **Deduplicate**, beside **Add to Project**, to keep one copy of rows that
are the same in every column. Use it when the Data Blocks may overlap, such as
two downloads of the same collection.

To compare only some columns, or to keep a record of the duplicates, leave it
unticked and use the [Deduplicate](#help-preprocessing-dedupe-section) tool on
the stacked result.

<h3 id="help-preprocessing-concat-new-node-name">New Data Block name</h3>

Wordflow suggests a name made from the Data Blocks, such as
`Stack(interviews_2023, interviews_2024)`. Leave the box empty to use it, or
type your own.

<h2 id="help-preprocessing-troubleshooting">When something looks wrong</h2>

| What you see | Why | What to do |
|---|---|---|
| Rows with empty cells are missing from a Filter | Ordinary conditions never match an empty cell | Add a condition with **is empty** |
| A column is not listed under **Split by** | It has more than 50 different values | Bring values together with **Map values** in the Data Editor, or use Filter |
| Join's summary says no rows match | The wrong columns are chosen, or the values are written differently | Choose other columns, or tidy the values with **Clean text** in the Data Editor |
| Stack says the columns don't match | A column is missing, extra or of another type | Rename, delete or convert columns in the Data Editor |

<h2 id="help-preprocessing-practice">Practice</h2>

1. **Filter.** Keep one value of a category column, and compare the rows in
   the preview with the count beside the value.
2. **Sample.** Take a random sample of 0.2 with seed 7, then a row range with
   **Start row** 50 and **Length** 25, and compare their rows.
3. **Join.** Join two Data Blocks that share an ID or name column with
   **Inner**, and read the match summary.

[← Back to Help home](./index.md)
