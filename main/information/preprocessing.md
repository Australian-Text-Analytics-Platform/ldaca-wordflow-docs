<!-- markdownlint-disable MD033 -->

<h1 id="info-preprocessing-overview">About Data Builder</h1>

The Data Builder makes new Data Blocks out of the ones you already have, so
your data has the shape your question needs. It never changes the Data Block
you start from.

**What it is for**

| Tool | Use it to… |
|---|---|
| Filter | keep only some of the rows, such as the speeches from 2020 |
| Group | make one Data Block for each party, decade or age range, ready to compare |
| Join | add columns from a second table, such as each speaker's party |
| Segment | cut long texts into sentences, paragraphs or speaker turns |
| Aggregate | bring rows together, such as everything one speaker said as one text |
| Sample | pick rows at random, or take a range of rows |
| Deduplicate | remove repeated rows, and keep a second Data Block of every row that had a repeat |
| Stack | put Data Blocks with the same columns into one |

**What you need.** At least one Data Block in the Project. Join needs two, and
Stack two to six.

**What you get.** New Data Blocks, each joined by a line in the Project Graph
to the one it was made from. You can use them in any tool.

**Keep in mind**

- Check the preview table before you choose **Add to Project**.
- In Join, read the match summary above the preview. Rows that find no match
  are easy to miss.
- A filtered or sampled Data Block holds only part of your data. Say so when
  you report results from it.
- To add or change columns of a Data Block itself, use the Data Editor below
  the Project Graph.

The [Data Builder page in Help](../tutorials/preprocessing.md#help-preprocessing-section)
explains each tool step by step.
