<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)
<h1 id="help-annotation-section">Annotation</h1>

Annotation is where you code your texts: each text gets one code from your
[Codebook](./glossary.md#help-glossary-codebook), such as *promise*, *cuts* or
*other*. You can code by hand, let an AI model suggest the codes for you to
check, or do both and see how far the two agree. For example, code 200 survey
answers yourself, have a model code the same answers, and compare the two
before the model codes the rest.

The codes are saved in a column beside the texts, so the other tools can
filter, count and chart them.

## In short

1. Under **Annotation Data Block**, add the Data Block that holds your texts
   and choose its **Text column**. See [Set up](#help-annotation-setup).
2. In **Annotation column**, choose the column for the codes, or
   **Start new annotation**.
3. Under **Codebook**, add a Codebook or choose **Create new**, then **Edit**
   its codes.
4. To code by hand, leave the switch on **Manual** and choose **Start**. See
   [Coding by hand](#help-annotation-manual).
5. To code with AI, first add an AI provider and its key under
   **Settings → Servers** (you do this once; see
   [Generative AI](./settings.md#help-settings-servers-ai)). Then turn the
   switch to **AI**, choose the **Provider** and a **Model**, and choose
   **Preview**, then **Run**. See [Coding with AI](#help-annotation-ai).
6. Use **Compare to** to set two coders side by side and read where they
   differ. See [Reliability statistics](#help-annotation-reliability).

## On this page

- [Set up your texts and Codebook](#help-annotation-setup):
  [AI Code Designer](#help-annotation-code-designer),
  [Categories](#help-annotation-categories),
  [Ordered scales](#help-annotation-scale),
  [Annotation column type](#help-annotation-column-type)
- [Coding by hand (Manual)](#help-annotation-manual):
  [The table toolbar](#help-annotation-table-toolbar),
  [Reliability statistics](#help-annotation-reliability)
- [Coding with AI](#help-annotation-ai):
  [Long texts](#help-annotation-long-texts),
  [Thinking](#help-annotation-thinking),
  [AI explanation](#help-annotation-ai-explanation),
  [Models we have checked](#help-annotation-checked-models),
  [Preview](#help-annotation-preview),
  [Run and review](#help-annotation-run-all)
- [Download, Clear results and Undo](#help-annotation-results)
- [If something goes wrong](#help-annotation-troubleshooting)

<h2 id="help-annotation-setup">Set up your texts and Codebook</h2>

Annotation needs three things: your texts, a column for the codes, and a
Codebook. Coding by hand and coding with AI use the same three.

1. **Add your texts.** Under **Annotation Data Block**, choose **Add Data
   Block** and pick one [Data Block](./glossary.md#help-glossary-data-block),
   or drag one onto that box. Then choose its **Text column**: the column
   that holds the texts to code.
2. **Choose where the codes go.** In the **Annotation column** list, choose a
   text or category column you already have. To make an empty one, choose
   **Start new annotation**, type a name and choose **Create**. The new column
   is added to the Data Block straight away, as a category column (see
   [Annotation column type](#help-annotation-column-type)).

   ![Create annotation column window, with a box for the new column's name](tutorials/assets/annotation/create_annotation_column.png)

3. **Add a Codebook.** A Codebook is a Data Block with a column of codes and a
   column of descriptions. Under **Codebook**, add yours and choose its
   **Code column** and **Description column**. To start an empty Codebook,
   choose **Create new**.
4. **Write or check the codes.** Choose **Edit** beside **Codes**. The
   [AI Code Designer](#help-annotation-code-designer) can draft a first set
   for you.
5. **Choose how to code.** Leave the switch on **Manual** to
   [code by hand](#help-annotation-manual), or turn it to **AI** to
   [code with AI](#help-annotation-ai).

![Annotation setup: the Annotation Data Block with its Text column and Annotation column on the left, the Codebook and its Codes on the right, and the Manual / AI switch below](tutorials/assets/annotation/setup.png)

### The Edit codebook window

**Edit** opens the **Edit codebook** window, where you add, rename, remove and
describe codes.

![Edit codebook window: the Ordered scale switch at the top right, the Brief for the AI Code Designer with Maximum classes and the AI Code Designer button, and Task context above the codes](tutorials/assets/annotation/edit_codebook.png)

- **Add code** adds a row. Type the code, and a description that says when it
  applies.
- **Drag a code by its grip** to change the order. The code lists and the
  **Codes** card follow it.
- **Use each code once, with its own description.** If a code is repeated, or
  two codes share a description, the window and the **Codes** card say so and
  offer a fix. AI **Preview** and **Run** wait until this is fixed.
- **Keep a code such as *Other*** for texts that fit none of the rest. AI
  coding gives every text a code, because an empty cell means "not coded yet".
  Without a catch-all code, the model picks the closest one.
- **Task context** (optional) says what the texts are and what the codes are
  for. For example: "Posts from a workers' forum, 2019 to 2023; the codes
  record attitudes to working from home". It is saved with the Codebook and
  sent with every AI request, after the **Prompt** and before the codes.
- **Ordered scale**, at the top right, is for codes that are levels from low
  to high, such as a rating. A Codebook is either
  [categories](#help-annotation-categories), as it starts, or an
  [ordered scale](#help-annotation-scale); coding and agreement differ
  between the two.

**Good to know**

- The window has two parts, each with its own scroll bar: the **Brief** for
  the AI Code Designer, and below it **Task context** and the codes. Drag the
  bar between them to give the codes more room; double-click it to reset.
- Changes you have not saved are kept when you close the window, press Esc or
  go to another tab or tool. The **Codes** card says they are waiting.
  **Cancel** asks before it discards them. They last while Wordflow stays
  open: reloading the page loses them.
- In the Codebook Data Block, Task context is one row named
  `__task_context__`. That row is never a code.

<h3 id="help-annotation-code-designer">AI Code Designer</h3>

The AI Code Designer writes a first draft of your Codebook for you to check
and change. It reads your **Brief**, a few sentences on what you want to find
out, and a sample of your texts. It works with **Manual** and with **AI**, and
it only drafts: the thinking and the checking stay with you.

Your Brief and the sample texts are sent to the
[AI provider](./glossary.md#help-glossary-ai-provider) you choose. Use it only
with texts you may share with that provider.

| Your Codebook is | The designer drafts |
|---|---|
| Categories | Up to **Maximum classes** codes with definitions, then a code named **Other** |
| An ordered scale | Up to **Maximum levels** levels, lowest first, then **Not applicable**, outside the scale |

1. In the **Edit codebook** window, write the **Brief**: a research question,
   hypothesis or aim, in up to 250 words and in any language. The codes are
   drafted in the Brief's language.
2. Set **Maximum classes** (2 to 10; it starts at 3). **Other** comes on top,
   so 3 gives at most four codes. The model may suggest fewer.
3. Choose **AI Code Designer**. If the Codebook already has codes, a warning
   says the draft will replace them. Choose **Continue**, or keep them by
   starting a fresh Codebook with **Create new**.
4. Check the settings in the designer window:

   | Setting | What it does | Starts as |
   |---|---|---|
   | **Provider** and **Model** | Where the request goes. You can pick a stronger model here without changing the one used for coding. | This tab's AI choice |
   | **Sample size** | How many texts are sent (20 to 300), picked at random | 100 |
   | **Sample seed** | A number that fixes the random pick: the same seed picks the same texts | 0 |
   | **Thinking effort** | How much the model reasons first, if it can. **None** turns reasoning off. | High |

   ![AI Code Designer window: a yellow note says what is sent where; below it are Provider and Model, Sample size, Sample seed, Thinking effort and the Design codebook button](tutorials/assets/annotation/code_designer.png)

5. Choose **Design codebook**. The window shows what it is doing and for how
   long. Models that reason can take several minutes, and models on your own
   computer longer. **Stop** cancels; after five minutes the request stops
   with a message.
6. The draft fills the **Edit codebook** window, marked
   **AI draft, not saved**. Read every code and definition, change what you
   like, and choose **Save**.

**Check the draft for real text and names.** The model is asked never to
quote your texts or name people, places or organisations from them. It may not
always comply. Check every definition before you save or share the Codebook.

**Good to know**

- The sample comes from the different, non-empty texts in the text column.
  Each is cut to its first 150 words (about 300 characters in Chinese or
  Japanese).
- A Brief mostly in Chinese or Japanese is counted in characters, up to 500.
- The Brief is kept with this tab on this computer, and is never sent when
  texts are coded. Task context goes to the designer too, as background; the
  designer never changes it.
- On an ordered scale, each level is defined by what one text shows, across
  the whole range your Brief implies, not only the range in the sample.
- **Save** replaces the Codebook in one step, so **Undo** in the Data Editor
  brings back the previous one.
- Once you change the codes by hand and save, the Brief turns grey and the
  designer waits, because the Brief no longer describes your codes. Edit the
  Brief to use it for the next draft.
- **Advanced**, at the top right of the designer window, shows the full
  instruction sent to the model, which you can change. **Restore default**
  brings back Wordflow's. Categories and ordered scales each keep their own.

<h3 id="help-annotation-categories">Categories</h3>

Unless you turn on **Ordered scale**, the codes are categories: separate
kinds of text, such as *promise*, *cuts* and *other*, with no order between
them. Their order in the Codebook is only the order of the code lists.

- **Each text gets exactly one code.** Write descriptions that don't overlap.
  Where two codes are easy to confuse, say which one wins.
- **With AI**, the model sorts each text into one of the codes. If your
  [examples](#help-annotation-ai) use codes that are not in the Codebook,
  those are sent too and the model can use them.
- **Agreement**: only the same code counts as agreement, and every
  disagreement counts the same. See
  [Reliability statistics](#help-annotation-reliability).

<h3 id="help-annotation-scale">Ordered scales</h3>

Use an ordered scale when you place each text on a scale, such as how urgent,
how positive or how certain it is. Turn on **Ordered scale**, at the top right
of the **Edit codebook** window, and the codes become levels: the first is the
lowest and the last the highest. Drag a level by its grip to put the levels in
order.

The setting is saved with the Codebook, and AI coding, the AI Code Designer
and **Compare to** all follow it.

**A code that is not a level.** A code such as **Not applicable**, for texts
the scale doesn't fit, is neither above the highest level nor below the
lowest.

- Click the **Outside the scale** button (a crossed circle) beside it. The
  button turns orange and the code moves under the heading "Outside the scale:
  the codes below are not levels".
- Every code above that heading is a level; every code below it is not. You
  can also drag a code across the heading.
- Keep one such code, so a text the scale doesn't fit is not left empty.

**What changes with an ordered scale**

- **AI coding** rates each text against the level descriptions on its own,
  not against the other texts sent with it. A text the scale doesn't fit gets
  a code outside the scale. Examples whose code is not in the Codebook are not
  sent.
- **Agreement** counts a near miss as partial agreement: Medium against High
  is a smaller disagreement than Low against High. See
  [Reliability statistics](#help-annotation-reliability).
- **Sorting and charts** put the levels in scale order when the annotation
  column was made with **Start new annotation** (see
  [Annotation column type](#help-annotation-column-type)). If you chose a
  text column you already had, the levels sort A to Z. To fix that, open the
  Data Editor, click the column's type, choose **Category**, and put the
  levels in order. Names that start with a number, such as "1 Low", already
  sort in scale order.

**Writing levels**

- Write each level so it can be judged from one text alone. Wording such as
  "more than usual" or "above average" asks the model to compare texts it
  cannot see, so the same text can get different levels in different requests.
- Three to five levels are usually easier to apply consistently than many
  fine steps.

**Good to know**

- In the Codebook Data Block the setting is one row named `__scale__`. The
  codes above it are the levels, in order; the codes below it are outside the
  scale. Deleting that row makes all the codes categories again.

<h3 id="help-annotation-column-type">Annotation column type</h3>

A column of codes can be stored as plain text or as a
[category](./glossary.md#help-glossary-category). The difference shows when
you sort or chart the codes: a text column puts them in A to Z order, and a
category column keeps them in the order of your Codebook.

This holds for the annotation column, a correction column, and the annotation
column of an Example Data Block. **Start new annotation** and a new correction
column make a category column. A text column you already have stays text.

How a category column gets its order:

- When the first code is saved to a new column, by you or by an AI Run, the
  column takes every code in the Codebook, in the Codebook's order.
- After that the column keeps its order. A code you add to the Codebook later
  joins the column the first time it is used, after the code above it in the
  Codebook.
- Reordering the Codebook, or removing a code from it, does not change the
  column.
- A value that is not a code in the Codebook goes last.

To set a different order, or to turn the column into text, click its type in
the Data Editor.

<h2 id="help-annotation-manual">Coding by hand (Manual)</h2>

With the switch on **Manual**, choose **Start** to open the **Annotations**
table. For each row, choose a code from its **Select code** list; **None**
removes a row's code. Each choice is saved to the annotation column at once.
**Close** hides the table and keeps your codes. Switching to **AI** hides it
too.

![Annotations table for coding by hand: the code list is open for one row, and Compare to, Correction and Show metadata are above the table](tutorials/assets/annotation/manual_table.png)

The open table follows the setup. Choose or create another Codebook, edit its
codes, or pick another annotation column, and the table and every score
update at once. The page, filters and **Compare to** columns stay as they
were. While a choice is half made, such as no annotation column picked yet,
the table keeps what it showed.

**Compare with another coder.** Use **Compare to** to add the column of
another coder or a model.

- Each column you add starts hidden as `•••`, so you can code without seeing
  how the other coder coded each row.
- Its header shows the agreement score and a filter button. Point to the
  score, or reach it with the Tab key, for the method and a table of where
  the two coders differ.
- Click the eye button to show the column's codes. Rows that differ are then
  coloured.
- Choose the statistic at the top of the **Compare to** list. See
  [Reliability statistics](#help-annotation-reliability).

![Compare to list: the three reliability statistics at the top, then the Filter columns box, Select all and the columns you can compare, with coder_b ticked](tutorials/assets/annotation/compare_to_menu.png)

**Filter the rows.** The funnel button in the header of the annotation column,
and of each compared column, opens a filter with two parts that work together:

| Choice | Rows kept |
|---|---|
| The tick box that starts **Differs from** | On a compared column: rows whose code differs from the annotation column. On the annotation column: rows that differ from at least one compared column. |
| **All rows**, **Has value** or **Empty** | Every row, rows with a code, or rows without one |

- **Empty** greys out the tick box, because an empty cell never differs.
- One column carries a filter at a time. A filter on another column replaces
  it.
- Removing a filtered column from **Compare to** clears the filter. Hiding
  the column does not.
- Preview has no row filter.

![Filter menu of the annotation column: Differs from any comparison column, then All rows, Has value and Empty](tutorials/assets/annotation/row_filter_menu.png)

**Values that are not codes.** A cell counts as empty when it is blank, or
when it holds something that is not a code in the Codebook: `P` instead of
`promise`, or a date pasted by accident.

- Such values are still shown, in grey italics. Point to one to see why.
- They never count as differences or towards a score, and they match
  **Empty**, not **Has value**.
- A value must match a code exactly, apart from spaces at its ends: `Promise`
  is not `promise`.
- The score says when values were left out: point to it to see how many, in
  which column. A column with no codes at all is left out of the score, and a
  **Compare to** header then reads **No codes from this codebook**.
- When most values in the annotation column are not codes, a line above the
  table asks whether the right Codebook is chosen.

<span id="help-annotation-row-viewer"></span>
**Read a whole row.** Long values wrap inside their column. To read
everything about one row, click **View row** (the expand icon) at the start
of the row. It is in the Manual table, the Preview table, and the Review
table (the table shown after an AI **Run**). Row Details opens with
the full text and every column the table shows, in the same order. Compared
columns stay hidden until you show them in the table. Nothing can be changed
there. **Previous row** and **Next row**, or the Left and Right arrow keys,
move between rows.

**Size and order**

- The table fills the space below the settings. Drag the bar between them to
  show more or fewer rows.
- To set the table's own height, drag its bottom-right corner; double-click
  the corner to undo this. The Manual, Preview and Review tables share this
  height.
- Drag a column header's grip to move the column. A correction column stays
  beside the annotation column. The tab remembers the order.

<h3 id="help-annotation-table-toolbar">The table toolbar</h3>

The Manual table, the Preview table and the Review table (the table shown
after an AI **Run**) share one row of buttons above the table. Point to a
button to see what it does. **Use as example** is on the Preview and Review
tables only.

| Button | What it does |
|---|---|
| **Compare to** | Adds other coders' or models' columns, each hidden until you show it, and chooses the reliability statistic |
| **Correction** | Adds a second code column beside the annotation column, for your own decisions. Where you disagree with a code, choose the right one in the correction column: it is saved to the Data Block straight away, and the original code stays as it was. **Create new…** makes an empty correction column. |
| **Use as example** | Makes this Data Block, with the correction column as its codes, the Example Data Block for AI coding. It turns **Advanced** on, and the Example Data Block pulses in the settings until you click it. See [Coding with AI](#help-annotation-ai). |
| **Show metadata** | Shows more of the Data Block's columns beside the codes, such as the date or the speaker |
| Download icon | Saves the coded Data Block as CSV or Excel. Preview has none, as nothing is saved until Run. |

**Good to know**

- **A [correction column](./glossary.md#help-glossary-correction-column)**
  keeps your reviewed decisions apart from the original codes. You can then
  see where a code was changed, and use the corrected rows as examples for AI
  coding with **Use as example**. To stop using it, click the **x** beside its name, choose it
  again in the list, or choose **None**. The column and its values are kept.
- **A column has one job.** A column ticked in **Compare to** is greyed out in
  **Show metadata**, and the other way round; **Select all** skips greyed-out
  columns. The correction column is greyed out in **Compare to** and not
  listed in **Show metadata**. To compare with it, stop using it as the
  correction column first.
- **Long lists.** Each list opens on the column already chosen. When a list
  is too long to show at once, a **Filter columns** box appears: type part of
  a name to shorten the list. **Select all matching** then ticks or unticks
  only what is listed.
- The text column keeps a readable width however many columns you show. When
  they no longer fit, the table scrolls sideways.

<h3 id="help-annotation-reliability">Reliability statistics</h3>

The score in the header of each compared column says how well that column
agrees with the annotation column. It counts only rows where both hold a code
from the Codebook. A score summarises agreement but does not explain it: read
the rows that differ too.

Choose one of three statistics at the top of the **Compare to** list:

| Statistic | What it tells you |
|---|---|
| **Percent Agreement** (%) | The share of rows where both columns hold the same code. Easy to read, but two coders who guess still agree some of the time. |
| **Cohen's Kappa** (κ), the one it starts on | Agreement with the part chance alone would give taken out. 1 is perfect, 0 is no better than chance, and below 0 is worse. |
| **Krippendorff's Alpha** (α) | Reads like Kappa, and is widely used in content analysis. As a rough guide, Krippendorff suggests relying on an Alpha of 0.8 or more, and drawing only tentative conclusions from 0.667 to 0.8. |

**Categories and ordered scales are scored differently**

| | [Categories](#help-annotation-categories) | [Ordered scale](#help-annotation-scale) |
|---|---|---|
| What agrees | Only the same code | The same level fully; a near miss partly |
| Cohen's Kappa | κ: every disagreement costs the same | Weighted Kappa, κw: a disagreement costs the square of its distance in levels |
| Krippendorff's Alpha | α (nominal): every disagreement costs the same | Ordinal Alpha, αo: a near miss costs less than a far one. How much less also depends on how often the levels in between were used |
| Not applicable or Other | An ordinary code | Outside the scale: as far from every level as the two ends are from each other |
| Percent Agreement | Exact matches | Exact matches |

With weighted Kappa on a five-level scale, for example, codes one level apart
cost a sixteenth of what the two ends cost.

**Where two coders differ.** Point to a score to see a table of code against
code (a [confusion matrix](./glossary.md#help-glossary-confusion-matrix)). Its
rows are the codes in the annotation column, and its columns are the codes in
the column you added with **Compare to**.

- Agreement runs down the diagonal, in green.
- For categories, the codes are listed A to Z and disagreements are not
  shaded.
- On a scale, the levels come in scale order, then the codes outside the
  scale. Each disagreement is shaded orange: the farther apart the two codes,
  the darker.
- The first line names the method, such as "Weighted Cohen's Kappa on an
  ordered scale" or "Cohen's Kappa on categories".

![The table shown when you point to a score on an ordered scale: agreement in green down the diagonal, and disagreements in orange, darker the farther apart the two codes are](tutorials/assets/annotation/scale_confusion_matrix.png)

**Three or more coders.** Choose **Krippendorff's Alpha** and tick two or more
columns in **Compare to**. The annotation column then shows one more score:
Alpha across every coder at once, such as **α 0.907 · 3 coders** (αo on an
ordered scale).

- Each compared column keeps its own score against the annotation column.
- A text counts when at least two coders gave it a Codebook code, so coders
  who each coded only part of the texts still count.
- Kappa and Percent Agreement compare two columns only. With them chosen, the
  annotation column shows no score.
- Point to the score for its coincidence matrix, Krippendorff's table of
  where several coders agree.

**Save a score for a report.** Point to the score, move the pointer into the
box that appears, and choose the **Download** icon at its top right, then SVG,
PNG or JPEG. The picture holds the score, its method and coders, any note
about values left out, the matrix and its key and, outside Preview, the Data
Block's name.

**Scores in Preview** cover only the page on screen. A picture saved from
Preview has a title ending "(Preview)" and a file name ending `_preview`.
Choose **Run** first to report the score for every text.

**Which to report**

- Pick one statistic and use it throughout a study.
- **Alpha** is the standard in content analysis. It also works for more than
  two coders, and for texts only some coders coded.
- **Kappa** is more common in machine-learning and annotation research, and
  many readers expect it for two coders.
- The two are usually close but not equal. Kappa lets each coder keep their
  own habits, such as using one code more often. Alpha counts a difference in
  habits as disagreement, and corrects slightly for small samples.
- If they differ a lot, look at the matrix: one coder is probably using a
  code much more often than the other.

**Good to know**

- Turning **Ordered scale** on or off changes the scores of earlier Previews
  and Runs too, as long as the Codebook still has the same codes. The AI's
  codes themselves don't change: a Run made before the scale was turned on
  sorted the texts and did not rate them. Run it again to have them rated.

**For your methods section.** Weighted Kappa uses quadratic weights. Ordinal
Alpha uses Krippendorff's ordinal distance. For each method, see
[Cohen's kappa](https://en.wikipedia.org/wiki/Cohen%27s_kappa), including
[weighted kappa](https://en.wikipedia.org/wiki/Cohen%27s_kappa#Weighted_kappa),
and [Krippendorff's alpha](https://en.wikipedia.org/wiki/Krippendorff%27s_alpha),
including its coincidence matrix and ordinal distance. In the coincidence
matrix, each cell counts the pairs of codes two coders gave the same text;
pairs from a text with three codes count half each.

<h2 id="help-annotation-ai">Coding with AI</h2>

With the switch on **AI**, a language model reads each text and gives it one
of your codes. **Preview** shows its codes for a page of rows and saves
nothing. **Run** works through the whole Data Block and saves the codes to the
annotation column. The model's codes are suggestions to check, not the truth.

**Before you start.** AI coding sends your texts, Codebook, prompt and
examples to the service you choose, and a paid service charges for each
request. Use it only with texts you may share with that service.

![AI settings with Advanced on: the Manual / AI switch turned to AI, AI explanation, the Provider and Model lists, then the Example Data Block, Prompt, Temperature, Thinking and the run settings, with Preview, Run and Clear results below](tutorials/assets/annotation/ai_settings.png)

**Choose a Provider and a Model.** A
[provider](./glossary.md#help-glossary-ai-provider) is a service that runs AI
models. Both lists are always shown, since they decide where your text is
sent.

- Set up providers under **Settings → Servers**, in **Generative AI**. See
  [Generative AI](./settings.md#help-settings-servers-ai).
- A provider marked **Needs API key** cannot list models, Preview or Run until
  you add its key (the password the service gives you). A Custom provider may
  need none.
- Some providers describe their models (OpenRouter, Google and some others).
  The **Model** list then shows one line under each model to help you choose.
- Models that are not made to read and answer text, such as models for
  images or scanned pages, are not listed.
- Not every model has been checked with Wordflow. See
  [Models we have checked](#help-annotation-checked-models).
- Deleting a provider does not remove codes a Run has saved. New Preview
  pages and later requests need the provider.

**On a Wordflow server**

- Your providers and keys are saved in your web browser, not on the server,
  and only for the account you are signed in with. They stay after you sign
  out or close the browser.
- Another account on the same browser can't see or use them. In a different
  browser, or a private (incognito) window, you enter them again.
- On a shared computer, delete them when you finish.
- A server may offer providers of its own, listed first and marked
  **Provided by this Wordflow server**. They need no key and can't be edited.
  One may limit **Requests at once**: your next Run with it then waits until
  your current one finishes.

**What a new tab starts with.** The first of these that applies:

1. the provider and model you last chose or ran in this Project on this
   computer;
2. if the Project has used none, the provider you last used in any Project;
3. otherwise, the first provider in the list.

In cases 2 and 3 the model is the provider's **Default model** from Settings,
if you set one (a server chooses for its own providers). Choosing a model in
a Project never changes that default.

**AI explanation**, at the end of the **Manual / AI** row, asks the model to
say briefly why it chose a code. See
[AI explanation](#help-annotation-ai-explanation).

### Advanced settings

The other AI settings show when you turn on
[**Advanced**](./ui.md#help-ui-tool-mode), at the top right of the Annotation
settings. With it off, Preview and Run use no examples, Wordflow's own prompt,
and the starting value of every setting below. What you set is kept for when
you turn it on again.

**Example Data Block** (optional). Examples show the model how you code. Add a
Data Block and choose its text column and an annotation column (text or
category) that holds codes you have checked.

- **Max examples per code** (it starts at 10) sets how many examples of each
  code are sent. A code with fewer examples sends all it has.
- **Sampling method** picks them: **Random**, **First N** or **Last N**.
- **Random seed** (0 unless you change it) fixes the random pick, so the same
  data and settings send the same examples.

**Prompt.** The instruction sent to the model with every request. Leave it
empty to use Wordflow's own.

**Settings for the provider.** On screen the heading names the provider, for
example **OpenAI settings** or **Custom endpoint settings**.

- **Thinking** lets the model reason before it answers. See
  [Thinking](#help-annotation-thinking) for when to turn it on.
- **[Temperature](./glossary.md#help-glossary-temperature)** sets how much
  the model varies its answers. A lower number gives the same text the same
  code more reliably. Some models ignore it, and Anthropic's models have no
  such setting.

**Run controls**, the same for every provider:

| Setting | What it does | Starts as |
|---|---|---|
| **Which rows to annotate** | **Only rows without an annotation**, or **Annotate all rows again** | Only rows without an annotation |
| **Rows per request** | At most how many rows go to the model in one request (1 to 100). Long texts go in smaller requests: see [Long texts](#help-annotation-long-texts). | 20 |
| **Requests at once** | How many requests Run sends at the same time, kept for each provider | 2 for a Custom provider, 10 for the others |
| **Retries if a request fails** | How often a failed request is sent again (0 to 10) | 2 |

- A server on your own computer usually works on one or two requests at a
  time. Set **Requests at once** to its limit, so requests don't wait until
  they time out.
- Change one setting at a time: cost, speed and how repeatable the answers
  are differ from model to model.
- Editing a key changes later requests. A Run already waiting or running
  keeps the key it started with.

<h3 id="help-annotation-long-texts">Long texts</h3>

Every model can read only so much text in one request. This limit is called
its context window, and it is counted in
[tokens](./glossary.md#help-glossary-token) (roughly, words).

- **When the provider tells Wordflow the limit**, Preview and Run fill each
  request with as many rows as fit, up to **Rows per request**. Long texts go
  a few at a time and short ones many at a time, so a Preview page of long
  texts may take several requests. OpenRouter does this, and so do Custom
  providers and servers that report the limit. OpenAI, Anthropic and Google
  do not.
- **When the limit is not known**, each request holds **Rows per request**
  rows. If the model refuses a request as too long, Wordflow sends it again in
  smaller parts, and uses the limit named in the refusal for the rest of the
  Run. Lower **Rows per request** if you see this often.
- **A single text too long for the model cannot be coded.** In a Run its row
  counts as failed, and the notice names the model and its limit. In a Preview
  the page fails with the same message. Wordflow never shortens a text to make
  it fit.

For a text that is too long, choose a model that takes longer texts, use fewer
examples, or split the texts first with **Segment** in the
[Data Builder](./preprocessing.md#help-preprocessing-segment-section).

<h3 id="help-annotation-thinking">Thinking</h3>

**Thinking** lets a model reason step by step before it answers. It starts
off: the model answers with the codes straight away, so Preview and Run are
much faster and cost less.

- **Turn it on when the codes are hard to tell apart**: subtle distinctions,
  codes that depend on irony or stance, or descriptions with several
  conditions. The codes can then be more precise.
- **It costs time and money.** The reasoning can take thousands of extra
  tokens per request, which you pay for, and each request takes longer.
- **Thinking effort** (low, medium or high) sets how much room the model has
  to reason. More room can help hard cases and costs more.
- **To decide**, Preview the same rows with **Thinking** off and on, and
  compare both with rows you have coded yourself. Keep it on only if the codes
  clearly improve.

Not every model can reason this way. Some reason unless told not to, such as
Qwen: for a Custom provider, Wordflow tells them not to while **Thinking** is
off. A few models reason whatever they are told, and return nothing unless
**Thinking** is on: see
[Models we have checked](#help-annotation-checked-models).

<h3 id="help-annotation-ai-explanation">AI explanation</h3>

**AI explanation** asks the model to say, in about 20 words, why it chose a
code. With **AI** chosen, it sits at the end of the **Manual / AI** row. It
works with every provider, with **Thinking** on or off, and the tab keeps your
choice for its next Preview or Run.

| Choice | What you get |
|---|---|
| **None** (it starts here) | No explanations |
| **Unclear cases** | An explanation only where another careful coder could reasonably have chosen differently. A row with a clear code gets none. |
| **All** | An explanation with every code. Where the choice is obvious it can be as short as "Self-explanatory". |

A case is unclear when the text fits two or more codes, fits none well, is too
short or vague to judge, depends on irony, an implied meaning or a condition,
or is of a kind the code descriptions don't mention.

**Use them to improve the Codebook.** Several explanations naming the same
two codes mean their descriptions overlap, or the codes could be merged or
split. Explanations saying that no code fits point to a missing code.

**Where you see them**

- A row with an explanation has a small info icon at the end of its text, in
  every Annotation table. Point to it, or reach it with the Tab key, to read
  the explanation. Row Details shows it too.
- The button beside the text column's name shows every explanation under its
  text, and hides them again.

**Where they are kept**

- **Preview** saves nothing. **Run** saves the explanations in a text column
  beside the annotation column, named after it with `___explanation` at the
  end (`stance___explanation` for `stance`).
- It is an ordinary column: you can read it in the Data Editor, and it is in
  every download.
- The tables treat any text column with that name as the explanations of that
  annotation column, so you can also write your own.

**An explanation always belongs to the code beside it**

- Each Run writes the explanation cell of every row it codes: the new
  explanation, or empty. Rows it doesn't touch keep their code and their
  explanation.
- A Run with **AI explanation** on **None** empties the explanations of the
  rows it codes again, because they explained the earlier codes. An orange
  message says how many were removed.
- Changing a code by hand in the Manual table empties that row's explanation.
  Changing it in the Data Editor does not.
- A correction column leaves the code and its explanation as they are.

**Read them with care**

- Treat an explanation like a colleague's margin note, not as the reason. It
  is the model's own account and can be wrong. A wrong code can come with a
  confident explanation, or with none.
- Read the text first: an explanation can steer how you read it.
- The number of explanations doesn't show how reliable a model is. To judge
  the codes, compare them with rows you have coded yourself (see
  [Reliability statistics](#help-annotation-reliability)).
- If you asked for explanations, or they led you to change the Codebook, say
  so when you report the codes.

**Good to know**

- The model writes the explanation before it chooses the code, so a few
  codes can differ from a Run without explanations.
- Explanations cost a little more, and **All** more than **Unclear cases**.
- How many explanations **Unclear cases** gives depends on the texts, the
  Codebook and the model. In our tests a mid-sized model explained almost
  every unclear text and no clear one; a small model explained no row, or
  every row. If a model writes none on texts you find unclear, try a larger
  model, or choose **All**.

<h3 id="help-annotation-checked-models">Models we have checked</h3>

This part lists the AI models we have tried with Annotation, and says what to
change when a model fails to answer. Wordflow asks every model to answer in a
fixed form: one numbered entry for each text, holding a code from your
Codebook. Most models do this, but not every
model has been checked, and a few need a setting changed.

If a Preview fails with an answer Wordflow couldn't read, a Run ends with
many failed rows, or a Run seems stuck, try a model from the first row of the
table, or change the setting its row names.

| What happened | Models |
| --- | --- |
| Every request answered in the right form | GPT 6 Luna, GPT 5.4 nano, GPT 4.1 nano, GPT 4o mini, Claude Haiku 5.5, Gemini 3.5 Flash Lite, Gemini 2.5 Flash Lite, Gemma 4 26B, Gemma 3 4B, Llama 3.1 8B, Mistral Small (2603), Ministral 8B, Qwen4 35B, Qwen 3.5 9B, Phi 4, Command R7B, Nova Micro |
| Right form, with an unreadable answer now and then, which Wordflow asks for again | Gemma 3 12B, Ministral 3B, GLM 5.3 Flash |
| No answer with **Thinking** off; answered with **Thinking** on | Granite 4.2 8B, Nemotron 3 Nano, DeepSeek 4.1 Flash; GPT 5 nano and GPT OSS 20B at 100 texts in a request |
| Not recommended | Llama 3.2 3B, Liquid LFM 3 1.7B, the Mac's built-in model (`fm serve`) |

**How they were checked.** In December 2026 the same small sets of made-up
survey answers were sent to each model, 20 to 24 texts in a request and then
100. This checks that a model follows the answer form. It does not check how
well a model codes your texts: for that, Preview and compare with rows you
have coded yourself (see
[Reliability statistics](#help-annotation-reliability)).

**Notes on the table**

- **Models that always reason.** Some models reason before they answer even
  with **Thinking** off. The reasoning uses up the room kept for the answer,
  so nothing comes back. Turn **Thinking** on for them (see
  [Thinking](#help-annotation-thinking)); it keeps more room. With Thinking on
  they were checked at up to 24 texts in a request.
- **Very small models.** Llama 3.2 3B numbered its answers correctly, but at
  100 texts in a request it gave some short answers the code of the longer
  answers around them. Nothing in the answer shows this. With a very small
  model (its name often ends in a size such as 3B or 4B), keep **Rows per
  request** at 20
  or lower and check a Preview against your own codes.
- **Liquid LFM 3 1.7B** gave almost no answers, with **Thinking** on or off.
- **The Mac's built-in model** refused some harmless texts and, asked to
  explain unclear cases only, explained almost every row.
- **Not on the list** doesn't mean a model won't work. Larger models from the
  same providers are expected to follow the form at least as well, and were
  not all sent the test.
- **Codes made before Wordflow 0.7.26.** Answers were not numbered then, and
  a text could get the code of the text beside it. For work that matters, run
  again into a new column with the same Codebook and settings, and use
  **Compare to** to read where the two differ.

<h3 id="help-annotation-preview">Preview</h3>

**Preview** is the first of the three buttons below the AI settings, before
[**Run**](#help-annotation-run-all) and
[**Clear results**](#help-annotation-results). It shows the model's codes for
a page of rows without saving them. Use it to test the Codebook and settings
before you pay for a whole Run.

1. Choose **Preview** and page through the codes.
2. Compare them with codes you already have. Where a code is wrong, you can
   choose the right one in a [correction column](#help-annotation-table-toolbar).
3. When the mistakes show a pattern, change the Codebook, the examples, the
   model or the settings, and Preview again.

**Good to know**

- Pages you have seen are kept with the tab and saved with the Project. Going
  back to a page, or reopening the tab, doesn't ask the provider again. A new
  Preview or **Clear results** removes them.
- Preview waits as long as the provider allows. Choose **Stop** when you no
  longer want to wait.
- After a Preview, the button turns on again when you change a setting. See
  [How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear).
- The Preview and Review tables keep the codes the AI was given, since it
  chose from them. If you change the Codebook afterwards, a note above the
  table says so. Preview or Run again to use the new codes.

<h3 id="help-annotation-run-all">Run and review</h3>

**Run** works through the whole Data Block with the same data and settings as
the Preview, and saves the codes to the annotation column. Choose it once the
Preview looks right. The Review table then shows the Data Block as it is now,
with the same toolbar, filters and scores as the Manual table. A correction
column you have checked can later serve as the examples for another Run.

**Run checks the annotation column first.** A line under the setup says what
the column holds, as soon as you choose it:

| The column holds | What Run does |
|---|---|
| Nothing | Starts at once |
| Codes from the Codebook | Says how many rows hold codes, and asks you to confirm: fill only the empty rows, or replace every code, as set in **Which rows to annotate**. If every row has a code and only empty rows are to be coded, Run says there is nothing to fill. |
| Values that are not codes | Usually the wrong column or the wrong Codebook. Run asks you to check both and to confirm that it will overwrite the whole column. Filling only the empty rows is not offered, because it would keep those values. |

**While Run works**

- Each different text is sent once. Rows with the same text, such as repeated
  replies or retweets, share one answer, so you pay for it once.
- **Tasks**, in the sidebar, shows how many texts are coded so far, about how long is left,
  and any failed requests. A slow provider can take minutes for a request;
  the Run is alive while Tasks keeps updating.

**If a Run stops early**, the codes already paid for are not lost.

- As answers come back they are kept in a temporary Data Block, named after
  yours with *annotation in progress*: the text column and the annotation
  column, one row for each different text. When a Run finishes, it is removed.
- When a Run stops first (you click **Stop**, close the tab, or Wordflow or
  the computer restarts), the temporary Data Block stays. The Annotation tab
  then offers a button named after your column, such as
  **Write them into "stance"**, which fills the rows with those texts and
  keeps every other value, and **Remove**.
- After writing them, the tab says which rows the next Run sends. With
  **Only rows without an annotation**, Run sends only the rest. If the tab is
  set to **Annotate all rows again**, it offers
  **Annotate only the empty rows**, and keeps that choice for later Runs.
- You can also bring the two together yourself with **Join** in the Data
  Builder, matching rows by the text column.

**When requests fail**

- A request that times out, or finds the provider busy, is sent again (see
  **Retries if a request fails**). If it still fails, its rows count as
  failed and the Run goes on.
- If three requests in a row fail that way, or the provider never answers,
  the Run stops. The codes that came back are kept as above.
- A fault that stops every request, such as a wrong API key, is shown in
  Annotation and in Tasks, and no codes are saved.
- When only some rows fail (a text too long for the model, or an answer
  Wordflow can't read), the other rows are saved and a warning counts the
  failed rows and requests. A failed row keeps the value it had.
- In the rare case that a model answers a text with no code, that row is left
  empty.

<h2 id="help-annotation-results">Download, Clear results and Undo</h2>

- **Download.** The download icon above the **Annotations** table, and above
  the Review table after a Run, saves the coded Data Block, with all its
  columns, as CSV or Excel.
- **Clear results** removes the tab's Preview and Run results. It does not
  undo codes already saved to the Data Block.
- **Undo** in the Data Editor reverses the latest change to the Data Block: a
  code chosen by hand, the codes of an AI Run, or a new column. Undo steps
  last only until the Project is closed.
- **Settings are locked** while Preview or Run is working. After a failure or
  a stop you can choose Preview or Run again straight away: the new one
  replaces the tab's earlier results, so **Clear results** is not needed
  first. See
  [How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear).
- The Preview and Review tables keep the settings they were made with while
  you set up the next one. The Manual table follows the setup.

**Before you use the codes**, read a sample of every code, look closely at
the mistakes that would matter most, and record who or what produced the
codes. Treat AI codes and agreement scores as evidence to check, not as proof.

<h2 id="help-annotation-troubleshooting">If something goes wrong</h2>

| What you see | Why | What to do |
|---|---|---|
| **Preview** and **Run** stay greyed out | A code is repeated or two codes share a description, or the provider needs an API key | Fix the codes in **Edit codebook**, or add the key under **Settings → Servers** |
| Values in grey italics, or a header that reads **No codes from this codebook** | The values are not codes in the chosen Codebook | Check that the right Codebook and column are chosen |
| A Preview fails, or a Run has many failed rows | The model may not follow the answer form, or a text is too long for it | See [Models we have checked](#help-annotation-checked-models) and [Long texts](#help-annotation-long-texts) |
| A Run stopped before the end | **Stop**, a closed tab, or a provider that stopped answering | Write the saved codes into the column, then Run the rest: see [Run and review](#help-annotation-run-all) |

## Practice exercise

1. Add a Data Block of short texts, choose **Start new annotation**, and
   create a Codebook with three codes and **Other**.
2. Choose **Start** and code twenty rows by hand.
3. Switch to **AI**, choose a provider and model, and **Preview** a page.
4. Add your column in **Compare to**, and filter to the rows that differ.

[← Back to Help home](./index.md)
