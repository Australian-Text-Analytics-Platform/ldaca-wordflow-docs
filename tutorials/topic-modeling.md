<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)

<h1 id="help-topic-modeling-section">Topic Modelling</h1>

Topic Modelling shows you what a large collection of texts talks about before
you have read it all. Wordflow cuts each text into
[passages](./glossary.md#help-glossary-passage) and puts passages that are
about similar things into groups. Each group is a
[topic](./glossary.md#help-glossary-topic). You read some passages of each
group, decide what it is about, and give it a name.

For example, in 26,000 news articles that mention obesity, it found groups of
passages about sleep, school canteens, a sugar tax and weight-loss surgery.

A topic is a place to start reading closely, not a finding by itself. The
computer finds passages that use similar language. Only you can say what they
mean.

![The Topic Modelling tool, with the settings at the top and the results below](tutorials/assets/topic_modelling.png)

## In short

1. [Add one or two Data Blocks](#help-topic-modeling-data-block) and choose the
   text column of each.
2. Choose [**Run**](#help-topic-modeling-run). A first run on a large
   collection can take many minutes.
3. Look at the [bubble chart](#help-topic-modeling-bubble-chart): each bubble
   is a topic.
4. In the topic list below the chart, click the eye on a topic's card to
   [read its example passages](#help-topic-modeling-examples). Right-clicking
   a bubble does the same.
5. [Name the topics](#help-topic-modeling-name-topics) you understand.
6. Select topics and choose
   [**Add to Project**](#help-topic-modeling-add-to-project) to keep their
   documents for more work.

## On this page

- [Settings](#help-topic-modeling-parameters) and
  [Run](#help-topic-modeling-run)
- [Reading the results](#help-topic-modeling-results):
  [Topics](#help-topic-modeling-number-of-clusters),
  [Ungrouped](#help-topic-modeling-ungrouped),
  [Topics per doc](#help-topic-modeling-top-topics-per-row),
  [Colour by](#help-topic-modeling-color-by),
  [stop words](#help-topic-modeling-words-per-topic)
- [Bubble chart](#help-topic-modeling-bubble-chart),
  [Highlight terms](#help-topic-modeling-highlight-terms),
  [Topic list](#help-topic-modeling-topic-list),
  [Name a topic](#help-topic-modeling-name-topics),
  [Examples](#help-topic-modeling-examples)
- [Add to Project](#help-topic-modeling-add-to-project) and
  [Download the chart](#help-topic-modeling-download)
- [Troubleshooting](#help-topic-modeling-troubleshooting),
  [what each setting starts as](#help-topic-modeling-defaults), and
  [a comparison of settings](#help-topic-modeling-benchmark)

<h2 id="help-topic-modeling-parameters">Settings</h2>

The settings at the top of the tool say which texts to read and how to group
them. For a first run, add your data and choose **Run**: the other settings
suit most collections as they are.

<h3 id="help-topic-modeling-data-block">Step 1: Select your data</h3>

Choose **Add Data Block** to add one or two
[Data Blocks](./glossary.md#help-glossary-data-block), or drag them onto
Topic Modelling, or use their **+** button. Then choose the text column of
each. In this page, a *document* is one row of a Data
Block: one article, post, speech or transcript.

- **One Data Block**: Wordflow finds the topics in its texts.
- **Two Data Blocks**: Wordflow finds one set of topics across both, and shows
  how much each has of each topic. Use this to compare, for example, the
  speeches of two parties.
- The **Colour** square sets the Data Block's colour in the chart and the
  topic list.
- A column whose name starts with `TOPIC_` cannot be the text column: it holds
  topics from an earlier run, not texts.

<h3 id="help-topic-modeling-sampling">Step 2: Choose a sample</h3>

**Sampling** sets how much of each Data Block is read, as a percentage. It
starts at 100%, which reads every document.

- A lower percentage picks documents at random and makes a trial run faster.
  It can miss rare themes and make small topics less steady.
- The label shows how many documents will be read, for example **Sampling
  (1,380 documents)**. Each Data Block has its own percentage.
- The same [**Seed**](#help-topic-modeling-random-seed) and percentage always
  pick the same documents.

![A Data Block card with its text column, Sampling and Colour, and the settings below it, with Advanced turned on](tutorials/assets/topic_modelling/parameters.png)

**Good to know**

- A run has two slow parts: the model reads every passage, then similar
  passages are grouped into topics. Reading takes most of a first run. Later
  runs on the same text reuse it and are much faster.
- For long text (over about 5 million
  [tokens](./glossary.md#help-glossary-token), which are words or parts of
  words), a note under the Data Blocks says how long a first run takes on a
  fast recent computer. Older computers often take several times longer.
- For a very large collection,
  [Topic sampling](#help-topic-modeling-topic-sampling) shortens the grouping
  and keeps every document in the result. With **Suggestions** on, a
  suggestion points at both settings.

<h3 id="help-topic-modeling-options">Step 3: Choose the settings</h3>

Most collections need no change here.

- **Model** and **Topic size** are always shown. **Remote GPU** is shown only
  when you have a Topic Modelling server.
- **Passages**, **Max tokens**, **Seed**, **Topic sampling** and **Ungrouped
  passages** are advanced. Turn on [**Advanced**](./ui.md#help-ui-tool-mode)
  at the top right of the settings to see them, under **Advanced settings**.

With **Advanced** off, a run uses the value each advanced setting
[starts as](#help-topic-modeling-defaults): Automatic passages, Max tokens
Auto, seed 0, no Topic sampling, and Ungrouped passages left as they are. What
you set there is kept for when you turn **Advanced** on again.

<h4 id="help-topic-modeling-embedding-model">Model (embedding model)</h4>

The **Model** reads each passage and turns it into numbers, so that passages
about the same thing end up close together. This kind of model is called an
[embedding model](./glossary.md#help-glossary-embedding). There are two:

| Model | Use it for | Max tokens |
| --- | --- | --- |
| **English** (it starts on this one) | English text | up to 256 |
| **Multilingual** | Chinese, Japanese, Korean and about 50 other languages. It also places a Chinese sentence close to its English translation. It is slower. | up to 128 |

The English model can read Chinese, Japanese or Korean text, but does not
understand it. Its topics form around shared characters and small grammar
words, not subjects.

Wordflow chooses **Multilingual** for you, and lowers **Max tokens** to 128,
when:

- a Data Block's [tokeniser](./glossary.md#help-glossary-tokeniser) (set in
  Frequency) is a Chinese, Japanese or Korean one, such as Jieba or IPADIC; or
- its text looks like a language other than English, judged from the first 100
  rows.

A note under the settings says why. You can switch back to **English**, and
your Max tokens returns. With **Suggestions** on, choosing English for such a
Data Block shows a suggestion with a **Use Multilingual** button.

**Good to know**

- A saved run keeps the model it used.
- On a Mac with Apple silicon, the first run after installing or updating
  Wordflow prepares the model once, which can add up to a minute. Results on
  such a Mac can differ very slightly from those on another computer.

<h4 id="help-topic-modeling-segmentation-method">Passages (how text is split)</h4>

**Passages** sets how each text is cut into
[passages](./glossary.md#help-glossary-passage), the pieces that are grouped
into topics. *Advanced setting.* One choice is used for every Data Block.

![The Passages list, with Automatic, Paragraph and Sentence](tutorials/assets/topic_modelling/segments_menu.png)

| Choice | A passage is | Use it for |
| --- | --- | --- |
| **Automatic** (it starts on this one) | One paragraph, or several short paragraphs that follow each other, up to **Max tokens** | Most texts: articles, speeches, transcripts |
| **Paragraph** | The text up to each line break, never joined with another | Short texts kept one to a line, such as survey answers or social media posts |
| **Sentence** | One sentence | Topics at the level of single sentences |

How **Automatic** works:

- Automatic takes a paragraph to be the text between two blank lines. If the
  text has no blank lines, each line is a paragraph.
- Automatic adds the next paragraph to a passage while it still fits **Max
  tokens**. A paragraph is never cut to fill a passage.
- Joined paragraphs give each passage more to go on, and far fewer passages
  (about 5 times fewer on 26,000 news articles), so the run is much faster.

The **Paragraph** choice is stricter: it starts a new passage at every line
break, also inside a block between blank lines.

**Good to know**

- **Text too long for one passage is cut at natural pauses.** Automatic cuts a
  long paragraph into its sentences and joins those up in the same way.
  Paragraph cuts it at the end of the sentence nearest its middle. A sentence
  that is still too long is cut at the comma, semicolon, colon or dash nearest
  its middle.
- **Very little is left out**: only passages with no letters or digits, and
  scraps of fewer than four tokens left when a long stretch without
  punctuation has to be cut.
- **Passages never overlap**, so no text is counted twice.
- **Sentence** uses rules that work in every language. An abbreviation can
  sometimes end a passage early.

<h4 id="help-topic-modeling-max-segment-tokens">Max tokens (maximum tokens per passage)</h4>

**Max tokens** is the largest size a passage can have, counted in
[tokens](./glossary.md#help-glossary-token): words or parts of words.
*Advanced setting.* Choose **Auto**, which it starts on, or **32**, **64**,
**128** or **256** (up to 128 with the **Multilingual** model).

- A smaller size gives more, shorter passages, each about one narrow point.
- A larger size gives fewer, fuller passages. With **Automatic** passages, it
  is also how far short paragraphs are joined together.
- A very small size, such as 32, makes many passages that are only fragments,
  and the number of topics can change a lot from run to run. 128 or 256
  usually gives steadier topics.

<span id="help-topic-modeling-max-tokens-auto"></span>**Auto** chooses the size
when the run starts:

1. Wordflow measures the pieces that **Passages** keeps whole (sentences,
   paragraphs or whole texts) in all the text it reads.
2. It takes the smallest of 32, 64, 128 and 256 that holds at least 9 in 10 of
   those pieces whole, or the model's limit when none does.
3. After the run, **Max tokens** shows the size, for example **Auto (64)**.
   Before a run it may show an estimate from the first 200 texts, such as
   **Auto (about 64)**.

Choosing a size yourself fixes it. Choose **Auto** again to go back.

**Good to know**

- With **Suggestions** on and a size chosen by hand, Wordflow measures the
  first 200 documents in the same way. When a smaller size is enough, a
  suggestion such as "Your sentences are short: 64 tokens per passage is
  plenty" offers to set it.
- The limit includes a few tokens the model adds itself.
- A saved run made with a size that is no longer offered opens at the next
  smaller size.

<h4 id="help-topic-modeling-remote-gpu">Remote GPU</h4>

**Most people do not need this setting and will not see it.** **Remote GPU**
has another computer with a fast graphics processor (a
[GPU](./glossary.md#help-glossary-gpu)) read your text. That takes seconds
where your computer can take many minutes on a large collection.

- You need access to a Topic Modelling server. Your university, a research
  cloud or a shared Wordflow server may offer one. You then get its address
  and an [API key](./glossary.md#help-glossary-ai-provider), which works as
  its password.
- Without a server, nothing changes: the text is read on this computer, and
  **Remote GPU** is not shown.
- With **Remote GPU** ticked, your passages are sent to that server to be
  read. Everything else still happens here.

To set up and use a server:

1. Open **Settings → Servers**, and find **Topic Modelling**. A shared
   Wordflow server lists its own servers there. In the desktop app, add yours:
   a name, the address (ending in `/v1`) and an API key if it needs one.
2. Choose **Check**, which lists the server's models and confirms the key.
   Choose which model is **English** and which is **Multilingual**, then save.
3. Tick **Remote GPU**, beside **Topic size**. With more than one server,
   choose which one beside the tick box.

**Good to know**

- The tick box is greyed out when the server does not offer the selected
  **Model**. The text is then read on this computer.
- If the server fails, the run stops with the server's message. It does not
  switch to this computer part way, because the two give very slightly
  different results. Untick **Remote GPU** to run here.
- Saved runs remember the server they used. Text read on a server is kept
  apart from text read on this computer, so switching reads it again once.
- In the desktop app, after a run that spent five minutes or more reading the
  text here, a suggestion asks whether you have access to a server.

<h4 id="help-topic-modeling-min-cluster-size">Topic size: minimum (Min topic size)</h4>

**Min topic size**, the first box of **Topic size**, is the smallest number of
passages a topic can have. It starts at 10, and the lowest value is 2.

- A smaller value finds more, smaller topics. Some of them may be chance
  groupings with no real theme.
- A larger value finds fewer topics, each with more passages behind it.
- Topic size counts passages, not documents. A change needs a new **Run**.

<h4 id="help-topic-modeling-max-cluster-size">Topic size: maximum (Max topic size)</h4>

**Max topic size**, the second box of **Topic size**, is the largest number of
passages one topic can hold. Leave it empty for **Auto**, or type a number
larger than Min topic size, which is then used exactly.

What **Auto** does:

- Sometimes one huge topic swallows most of a collection. Auto steps in when
  one topic is the main topic of more than half of the documents. A document's
  main topic is the one that covers most of its text.
- Auto splits that topic into smaller ones, and keeps the split when it gives
  more topics. Passages that fit none of them become
  [Ungrouped](#help-topic-modeling-ungrouped).
- When splitting does not give more topics, Auto keeps the large topic and
  says so. Then type a Max topic size yourself, for example a few thousand
  passages, and compare.

After a run with Auto:

- The line under the settings says what Auto did, for example *one topic was
  the main topic of 83% of documents, so topics larger than 1,540 passages
  were split*.
- The empty box shows in grey the size Auto worked with. Press **Tab** to fill
  it in and change it, or type a number. A smaller Max gives more, smaller
  topics, though more text may become Ungrouped. A larger Max gives fewer,
  broader topics.

<h4 id="help-topic-modeling-random-seed">Seed (random seed)</h4>

Some steps of a run use chance, such as picking a sample. The **Seed** is a
number that fixes those choices, so that a run can be repeated. *Advanced
setting.* It starts at 0. See
[Sample and seed](./glossary.md#help-glossary-sample-seed).

- The same seed always picks the same documents for each sample and, with
  [Topic sampling](#help-topic-modeling-topic-sampling), the same passages.
- The same seed and settings give very similar topics, but not always
  identical ones. A few passages on the border between two topics can move,
  and now and then a small topic appears or merges. The main topics stay.
- To check how steady your topics are, compare runs with a few seeds.

<h4 id="help-topic-modeling-topic-sampling">Topic sampling</h4>

**Topic sampling** is for very large collections. It finds the topics from a
random sample of passages, then gives every other passage the topic of the
sampled passage most similar to it. *Advanced setting*, off unless you tick
it.

- Every passage is still read and still gets a topic, or is Ungrouped when
  the sampled passage most similar to it is. No document is left out of the
  result.
- **Passages to sample** shows a suggested size in grey, which **Run** uses.
  Press **Tab** to change it, or type your own number (at least 1,000).
- The note under the tick box shows the sample, the estimated number of
  passages in the collection, and what the sample may miss.
- After the run, the line under the settings reads, for example, **topics
  found from a sample of 100,000 (seed 0)**.

**When it helps.** Grouping twice as many passages takes about four times as
long. 26,000 news articles make about 107,000 passages, which group in under
a minute, so only a collection many times larger needs sampling. The note
under the unticked box suggests it then.

**What it costs.** A theme needs at least **Min topic size** passages *inside
the sample* to be found. With 107,000 passages, a sample of 20,000 and Min
topic size 10, a theme needs about 54 passages in the collection to show up.
A thin sample can also merge neighbouring themes into one large topic. Use
the largest sample that runs in a time you can accept, and compare two seeds.

**What it does not change.** Reading the text takes most of a long run, and
every passage is still read. Topic sampling only shortens the grouping.
**Sampling** in Step 2 is different: it leaves documents out.

<h4 id="help-topic-modeling-ungrouped-passages">Ungrouped passages</h4>

**Ungrouped passages** says what happens to the passages that grouping leaves
out of every topic. *Advanced setting.*

On varied text, grouping often leaves out more than half of the passages
(see [Ungrouped](#help-topic-modeling-ungrouped)). Most of them do resemble a
topic: they lie between two topics, or just outside one.

| Choice | What happens | Use it when |
| --- | --- | --- |
| **Stay Ungrouped** (it starts on this one) | A passage is in a topic only when grouping put it there. | You want each topic to hold only its clearest passages, and do not read topic sizes as shares of the collection. |
| **Join a topic they fit** | An Ungrouped passage joins the topic it is most similar to, when it fits that topic at least as well as the loosest passage already in it. The rest stay Ungrouped. | Much of the collection is Ungrouped and you want topic sizes that describe most of it. No topic becomes looser than it was. |
| **Always join the nearest topic** | Every Ungrouped passage joins the topic it is most similar to, however loosely. | Not recommended for most work: only when every passage must be in a topic. Some passages are then only loosely about their topic. |

**Good to know**

- **None of the three choices changes which topics are found.** The topics
  are found first. Joining
  only adds passages to topics that exist. A topic's words, its place on the
  chart and the way topics merge when you lower **Topics** stay the same.
- **Joined passages count** in the topic, in its bubble and in **Add to
  Project**. Each is marked **Joined** in the topic's
  [examples](#help-topic-modeling-joined-examples).
- **Each passage that joins makes its topic a little less tightly about one
  thing**: slightly with **Join a topic they fit**, more with **Always join
  the nearest topic**.
- **Joining happens once, during the run.** Changing **Topics** afterwards
  does not change how many passages are Ungrouped.
- **The line under the settings reports it**, for example *35,666 Ungrouped
  passages joined their most similar topic; 15,550 (18%) are Ungrouped*.
- **What we measured.** With **Join a topic they fit**, 85,727 news comments
  went from 58% Ungrouped to 18%, with the same 271 topics.

<h2 id="help-topic-modeling-run">Step 4: Run the analysis</h2>

Choose **Run**. Wordflow then:

1. cuts each text into passages;
2. reads every passage with the **Model**;
3. groups similar passages into topics;
4. finds the words that set each topic apart from the others;
5. works out how much of each document belongs to each topic.

What to expect:

- The first run is the slowest, because the model is loaded, or downloaded,
  and all the text is read.
- Settings are locked while **Run** works. **Stop** cancels it.
- After a run, **Run** turns on again only when you change a setting that
  affects the topics. The Display options do not.
- After a failure or a stop, **Run** stays off until you choose
  [**Clear results**](#help-topic-modeling-clear-results). Your settings stay.

See [How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear). The
**i** icon beside the tool's name opens **About Topic Modelling**, which names
the method behind each step for your methods section.

**Good to know**

- In grouping, every passage counts once, whatever its length.
- When Wordflow works out how much of a document belongs to each topic, a
  longer passage counts for more, by its number of characters. The document's
  Ungrouped text is counted too, and can be the largest part.

<h2 id="help-topic-modeling-results">Reading the results</h2>

The results show the topics as a chart of bubbles, with a list of the topics
and the passages behind each one.

![Topic Modelling results: the summary line, the bubble chart with the Display options beside it, and the topic list beside the examples of Topic 8](tutorials/assets/topic_modelling/results.png)

- **The summary line** under **Topic Modelling Results** gives the totals of
  the run: documents read, passages, topics, then how many documents have
  text in a topic and how many are fully Ungrouped. For example: *26,163
  documents · 107,551 passages · 20 topics (merged from 782) · 16,541 (63%)
  in a topic · 9,622 (37%) Ungrouped*. With two Data Blocks, point to it for
  the figures of each.
- **The [bubble chart](#help-topic-modeling-bubble-chart)** shows each topic
  as a bubble.
- **Display options** change how the result is shown, with no new run. **Add
  to Project** is there too.
- **The [topic list](#help-topic-modeling-topic-list)** and the
  [examples of one topic](#help-topic-modeling-examples) are below.

To arrange the results:

- Drag the bar between the chart and the Display options, or between the topic
  list and the examples. Double-click a bar to put it back.
- The icon at the right of the **Display options** heading moves the options
  below the chart, across the width of the window, and back. In a narrow window they are always
  below the chart, and the topic list sits above the examples.
- Click **Display options** to fold them into one line. The Highlight terms
  box and **Add to Project** stay in reach.
- Drag the grip at the bottom of the chart, or of the list, to change its
  height.

The tab remembers these choices on this computer.

![Display options moved below the chart: Topics, Topics per doc, Words per topic, Colour by, the stop words switch and list, the Highlight terms box and Add to Project](tutorials/assets/topic_modelling/result_settings.png)

<h3 id="help-topic-modeling-number-of-clusters">Topics (number of topics)</h3>

**Topics** sets how many topics are shown. Lower it to merge the most similar
topics into broader ones, and raise it to separate them again. No new run is
needed.

- A result opens with the number of topics the run found, up to 100. A run
  that found more opens with them merged into 100, so the chart stays
  readable, and a suggestion says how many it found.
- Use the slider, or the number box beside it, to go from one topic up to
  every topic the run found.
- Wordflow updates the topics when you release the slider, pause on the arrow
  keys, press Enter or leave the number box. The chart stays, with **Updating
  topics…**, until the new topics are ready.

What changes with the number:

- The topics get new words, sizes, places on the chart and numbers. Names you
  gave come back when you return to the number where you gave them (see
  [Name a topic](#help-topic-modeling-name-topics)).
- Selected topics and the chart's zoom are cleared. Highlight terms, stop
  words and Words per topic stay.
- [Ungrouped](#help-topic-modeling-ungrouped) is never counted or merged.

**Good to know**

- The number is remembered with the result. A new run starts again from the
  number it finds (at most 100) and Topics per doc 2.
- **Add to Project** and downloads use the topics on screen, and wait while
  the topics are updating.
- If the new number is lower than **Topics per doc**, that setting is lowered
  to match.
- A result with no topic, or only one, has nothing to merge, so the control
  cannot be changed.
- Downloaded charts call this setting **Number of topics**.

<h3 id="help-topic-modeling-ungrouped">Ungrouped</h3>

**Ungrouped** holds the passages that fit no topic.

Wordflow reports Ungrouped in two ways. The line under the settings counts
Ungrouped **passages**. The grey bubble and the summary line count
**documents** that are fully Ungrouped: none of their text is in any topic.

A passage is put in a topic only when it sits among many passages like it.
The others stay Ungrouped and are not forced into the nearest topic, so a
topic remains a group of passages that really are alike. The analysis did not
fail on them: they were too varied, or too much like everything else, to form
a group. Other tools call them *outliers* (BERTopic) or *noise* (HDBSCAN).

**How much is Ungrouped.** On varied text such as news, it can be a lot. In
the [comparison below](#help-topic-modeling-benchmark), 37% of the documents
had no topic at all. Topic sizes then cannot be read as shares of the whole
collection.

**To place more text in topics**, set
[Ungrouped passages](#help-topic-modeling-ungrouped-passages) under
**Advanced**. With **Suggestions** on, a result with 30% or more of its
documents Ungrouped suggests it. **Min topic size** and **Max topic size**
are not the way: they decide which topics are found, and change how much is
Ungrouped only a little. In the comparison, a Min topic size of 5 took 37%
down to 30%, but made 2,848 topics in place of 782.

**The Ungrouped bubble and list entry**

- Ungrouped has a grey bubble, always in the bottom-left corner of the chart,
  and an entry in the topic list with no topic words.
- Its size is the number of documents that are **fully** Ungrouped: none of
  their text is in any topic.
- Selecting it works like selecting a topic. Its examples are in random
  order, because Ungrouped has no centre to rank them by.

**Why only fully Ungrouped documents are counted.** Ungrouped is not a theme,
so it is never one of a document's strongest topics in **Topics per doc**. A
document that is 60% Ungrouped and 40% about a sugar tax stays in the sugar
tax bubble. That way:

- every document with text in any topic is in at least one topic bubble;
- every document with none is in the Ungrouped bubble;
- so the bubbles together cover every document.

A document's **main topic** (the `TOPIC_top1` column) is a different measure:
the label that covers most of its text, where Ungrouped counts. The document
above has Ungrouped as its main topic, and is still in the sugar tax bubble.

**A theme that every document shares does not become a topic.** Topics come
from what makes groups of passages different from one another. In a
collection gathered with a search term, such as *obesity*, that term is the
background of every document. The topics are the settings it appears in:
sleep, school canteens, a sugar tax.

<h3 id="help-topic-modeling-top-topics-per-row">Topics per doc (top topics per document)</h3>

**Topics per doc** sets how many bubbles one document can be counted in: the
bubbles of its strongest topics, which cover most of its text. It starts at
2. A document that is mostly about a sugar tax, and partly about school
canteens, is then counted in both bubbles.

- One document can be in several bubbles, so the bubble sizes can add up to
  more than the number of documents.
- Ungrouped never counts, and neither does a topic with none of the
  document's text.
- Topics that tie at the cut-off all count, so a document can be in more
  bubbles than this number.

To change it, type a number and press Enter or leave the box. It changes the
bubble sizes, the counts in the topic list and the
[pop-up card](#help-topic-modeling-bubble-chart) of a bubble, the CSV
download, and which documents **Add to Project** takes. It does not move the
bubbles or clear your selection, Highlight terms or zoom.

The note behind the **?** and downloaded charts call this setting **Top topics
per document**.

<h3 id="help-topic-modeling-color-by">Colour by</h3>

**Colour by** colours the bubbles by a column of your data, in place of the
Data Block colour. You can then see, for example, which topics each party or
each decade talks about most. It works on a result from one Data Block, and
needs no new run.

- The list offers every column, other than the text column, with 2 to 8
  different values among the documents read. Each name is followed by its
  number of values, for example *Country (3)*.
- A column added after the run, such as an annotation column, is offered too.
- Empty values form a grey **(missing)** group.
- Choose **Data Block colour** to go back. A new run starts there again.

How a bubble gets its colour:

1. For each value, Wordflow counts the documents in the bubble that have it.
2. Each count is divided by how many documents have that value in all, so
   that a common value does not win only because it is common.
3. The bubble blends the colours of the two values with the largest results.

A legend under the chart shows which colour is which value, and a downloaded
chart includes it. The pop-up card and the topic list show every value's
[count and percentage](#help-topic-modeling-sizes).

**Good to know**

- When no column has 2 to 8 values, **Colour by** stays on **Data Block
  colour**. Point to it to see why.
- It is not available for two Data Blocks, where the colours already show
  which Data Block each topic comes from.

<h4 id="help-topic-modeling-color-by-legend">Change a colour, or leave a value out</h4>

Use the legend under the chart to change a value's colour, or to leave a value
out of the colouring.

- **To change a colour**, click the coloured dot before the value and choose a
  colour, or open **Custom** for any other. Two values can share a colour, for
  example to show *Mostly women* and *Almost all women* as one group.
- **To leave a value out**, click its name. Click it again to bring it back. A
  value left out is struck through, with a hollow dot.

What leaving a value out does:

- Nothing is removed from the result. Bubbles keep their size, and the pop-up
  card and topic list still show the value's count, on a grey chip.
- The bubbles are coloured by the values that remain. You can compare two
  values out of four, or leave one value to see which topics it is in.
- A bubble with none of the remaining values is drawn as an outline only.

What is remembered:

- A colour you choose is saved with the tab, for that column and value. It is
  there after another run and when you open the Project again.
- Values left out are kept while the tab is open, and come back when you run
  the analysis again. A downloaded chart shows them struck through.

<h4 id="help-topic-modeling-color-by-opacity">What bubble opacity shows</h4>

With **Colour by** on, how solid a bubble looks shows whether its topic
belongs mostly to a few values or is spread across all of them.

- The more a topic is concentrated in a few values, the more solid its bubble.
- The more evenly it is spread across the values, the paler.
- Without **Colour by**, every bubble is equally solid.

**How it works**

Opacity comes from the topic's concentration, which is one minus Pielou's
evenness:

1. Each value's share p is its count in the topic divided by how many
   documents have that value, scaled so that the shares of the K values add
   up to 1.
2. Evenness J = H ÷ ln K, where H = −Σ pᵢ ln pᵢ is the Shannon entropy of the
   shares. J is 1 for an even spread and 0 when one value has everything.
3. Opacity = 0.25 + 0.55 × √(1 − J), from 0.25 (even) to 0.8 (one value).

When values are left out on the legend, K counts the values still coloured.
The result is then scaled by how much of the bubble they make up: opacity =
0.08 + (opacity from step 3 − 0.08) × √share, where share is the part of the
topic's documents that have a value still coloured.

<h3 id="help-topic-modeling-words-per-topic">Words per topic and stop words</h3>

**Words per topic** sets how many of a topic's words are shown in the topic
list and the pop-up card, and searched by **Highlight terms**. It starts at 15
and can be 3 to 100.

[Stop words](./glossary.md#help-glossary-stop-words) are words you hide from
the topic words because they are common and say little, such as *the* and
*and*.

- The switch before the stop words menu turns your saved list on or off.
  While it is off, the menu reads **Use stop words**.
- Choosing a list from the menu turns the switch on. The menu then reads
  **Saved list (N words)**.
- To stop using the list, turn the switch off or choose **Don't use stop
  words**. The list is kept, and you can edit it while it is off.
- The pencil button (**Edit stop words**) opens the list in its own window.
  **Sort** puts it in alphabetical order, and **Save** keeps your changes.
  (In Frequency the list opens in the tool itself and has no **Save**.)
- While the list is in use, a **Hidden words** line under it names the first
  eight words of the list and counts the rest. A word you hide by
  right-clicking goes to the front of the list, so it shows there.

The menu offers lists from three places:

| Group | What it offers |
| --- | --- |
| **From other tabs** | Stop words saved in your other Frequency or Topic Modelling tabs |
| **Wordflow classic lists** | The lists earlier versions of Wordflow used |
| **Languages (stopword library)** | Lists for about 60 languages: the language found in your first Data Block, marked **(Detected)**, and the rest under **Show all languages** |

**Good to know**

- Any list you choose is added to your saved list, and repeated words are
  skipped. So you can combine lists and keep your own words.
- A list taken from another tab is a copy: later changes in one tab do not
  change the other.
- **Clear stop words** empties the list.
- These controls only change what is shown. They need no new run.

<h3 id="help-topic-modeling-bubble-chart">Bubble chart</h3>

Each bubble is one topic. The chart shows how large the topics are and which
of them are alike.

| What you see | What it means |
| --- | --- |
| **Size** | The number of documents counted in the topic, by [Topics per doc](#help-topic-modeling-top-topics-per-row) |
| **Position** | Bubbles near each other are topics with similar language. Only closeness matters: left, right, up and down mean nothing. |
| **Colour** | The Data Block's colour, or the values of [Colour by](#help-topic-modeling-color-by). With two Data Blocks, a blend of their colours. |
| **Grey bubble, bottom left** | [Ungrouped](#help-topic-modeling-ungrouped): the documents with no text in any topic |
| **Bold, underlined label** | A topic you have [named](#help-topic-modeling-name-topics) |

With two Data Blocks, the blend shows which one has more of the topic, by
[percentage](#help-topic-modeling-sizes) and not by count. A **Bubble colour**
legend under the chart names each Data Block beside its colour, and downloads
carry it too.

To move around the chart:

- Drag an empty part of the chart to move it.
- To zoom, pinch on a trackpad, or hold ⌘ on a Mac (Ctrl elsewhere) while
  scrolling. A plain scroll moves the page.
- The buttons at the top left of the chart are **Zoom in**, **Zoom out**,
  **Fit view**, **Select topics**, **Clear filter** and **Download chart**.
  **Fit view** shows every bubble again.

To choose topics:

- Click a bubble to select its topic. Click it again to deselect it.
- Right-click a bubble to [read its examples](#help-topic-modeling-examples).
- **Select topics** turns on a lasso. Draw a loop around the centres of
  several bubbles, and the topic list shows only those topics. The lasso stays
  on, and each new loop adds topics.
- **Clear filter** shows every topic in the list again. Topics you selected by
  clicking stay selected.

**The pop-up card.** Rest the pointer on a bubble to open a card with the
topic's words, as a word cloud, and its sizes.

![The pop-up card of Topic 12: its words as a word cloud, and one coloured chip for each Data Block with the total](tutorials/assets/topic_modelling/bubble_hover.png)

- The order of the words shows how strongly each word sets this topic apart.
  The size of a word shows how often it occurs in the topic's passages.
- **Click a word** to add it to the
  [Highlight terms](#help-topic-modeling-highlight-terms), or to remove it if
  it is already a term.
- **Right-click a word** to add it to the stop words. The stop words switch
  turns on if it was off.
- The card opens after a short pause and stays open while the pointer is in
  it, so you can move into it and click its words. Hold Shift to keep it open.

**Good to know**

- The chart is stretched to fill its space, and laid out again when you resize
  it. Bubbles are moved apart only as far as needed, so that none is hidden.
- A topic with no documents counted in it is not drawn. It stays in the topic
  list.

<h4 id="help-topic-modeling-sizes">Counts and percentages</h4>

The pop-up card and the topic list show a topic's size as one coloured chip for
each Data Block, or for each value when **Colour by** is on, followed by the
total. Each chip has two numbers, for example **296 · 7.9%**:

- **The count** is how many documents from that group are in the topic. These
  are the rows you get from that group when you add the topic to your Project.
- **The percentage** is that count out of all the group's documents in this
  run (after sampling). Point to a chip to see both, for example *Senate: 353
  of 2,871 documents (12.3%)*.

How to read the percentages:

- The percentages in one topic do not add up to 100%, because each one is out
  of a different group. A topic that every group talks about can hold 70% of
  each group's documents.
- When **Topics per doc** is more than 1, one document can be in several
  topics. A group's percentages across all the topics can then add up to more
  than 100%.
- The bubble colour compares these percentages, not the counts. That is why a
  group with few documents can colour a bubble with only a few of them: 1 of
  15 documents (6.7%) weighs about as much as 296 of 3,729 (7.9%).

<h3 id="help-topic-modeling-highlight-terms">Highlight terms</h3>

**Highlight terms** finds topics by their words.

1. Type one or more terms in the box, or click words in a pop-up card. Words
   that match are coloured straight away, in the topic list and the pop-up
   cards.
2. Click **Search** beside the box, or press Enter. The topics that do not
   match fade in the chart and leave the topic list.
3. The button now reads **Show all**. It brings every topic back and keeps
   your terms, still coloured, so you can search by them again.

Emptying the box removes the filter straight away. Clicking away from the box
does not search.

How terms match:

- Spaces, commas and other punctuation separate terms. A topic matches when
  any one of its words contains any one term. `chil, home` finds topics with
  *child*, *children* or *chill*, and topics with *home* or *homeless*.
- `*` (any letters) and `?` (one letter) match a whole word. `gs*` and `gs?`
  both find topics with *gst*.
- Only the words shown are searched, as many as **Words per topic** sets.

**Good to know**

- Each term has its own colour: orange, blue, green, purple, red and yellow,
  then the same again. A term keeps its colour until you remove it.
- A word clicked in a pop-up card works like the same word typed, so it also
  colours longer words that contain it. Clicking such a longer word, like
  *household* while the term is *house*, adds it as a term of its own.
- Terms you typed with `*` or `?` are never removed by a click.
- Point to the magnifier for a reminder of how terms work.

<h3 id="help-topic-modeling-topic-list">Topic list</h3>

The topic list shows every topic as a card, with its number or name, its
[size](#help-topic-modeling-sizes) and its words.

- The heading counts the cards, for example **Topics 249**. **Ungrouped** has
  a card too, so the number can be one more than in the summary line. While Highlight
  terms or the lasso is filtering, it reads, for example, **Topics 15 / 249**.
- Point to a topic's words to see all of them.
- Click a topic, in the list or in the chart, to select it. Click it again to
  deselect it, or use **Clear** to deselect them all.
- Selected topics move to the **Selected** group at the top, the latest first.
  The **Others** are below, and each group scrolls on its own.
- A selected topic that the search or the lasso leaves out stays in its group,
  shown faded.
- The eye at the right of a card shows the topic's
  [examples](#help-topic-modeling-examples).

<h3 id="help-topic-modeling-name-topics">Name a topic</h3>

When you know what a topic is about, give it a name of your own, such as
*Sleep* in place of *Topic 12*.

1. Point to the topic's card in the list and click the pencil beside its
   name. In the examples, click the pencil beside the title, or double-click
   the title.
2. Type the name and press Enter. Esc cancels. An empty name removes the name.

The name shows in the topic list, the examples title and the bubble's pop-up
card. The bubble keeps its short label, such as *T12*, now bold and
underlined. **Add to Project** and the **Interactive HTML** download carry the
names too.

**Good to know**

- Names stay with their topics when you change
  [**Topics**](#help-topic-modeling-number-of-clusters). A merged topic shows
  which named topics it holds, for example *includes Sleep, Diet*, and a topic
  inside a named one shows *part of Sleep*.
- Names are saved with the Project. They belong to the run that found the
  topics: a new run finds new topics, so it starts without names.
- A name can have up to 120 characters. Ungrouped cannot be named.

<h3 id="help-topic-modeling-examples">Examples of a topic</h3>

The examples are the passages behind a topic. Read them to decide what the
topic is about.

- To show them, click the eye at the right of the topic's card, or right-click
  its bubble. An eye then marks the card and the bubble.
- One topic is shown at a time. Showing another replaces it.
- To stop, click the eye or right-click the bubble again, or use **×**.

![The topic list, with two selected topics, beside the most typical examples of Topic 8](tutorials/assets/topic_modelling/topic_examples.png)

| Control | What it does |
| --- | --- |
| **Most typical** | Lists first the passages closest to the topic's centre: the average of the passages grouping put in it |
| **Random** | Lists them in a random order that is the same every time you open this result |
| **One per document** | On at first. Shows one passage from each document: its most typical one, or its first in the random order |
| **Label** | Names each example by a column, such as a speaker or a date, in place of its row |

With **Colour by** on, you can limit the examples to one of its values. With
two Data Blocks, you can limit them to one Data Block, and **Label** lists
only the columns both have.

In each example:

- About three lines are shown. **Show more** shows the whole passage.
- The topic's words are in the bubble's colour.
- A badge such as **Top 10%** says the passage is more typical of the topic
  than 90% of its passages. Green marks the top quarter, amber the middle half
  and grey the bottom quarter.
- **Open document** shows the whole document (see below).

**Good to know**

- The badge ranks passages within one topic. It is not the chance that the
  passage belongs to the topic. Point to it for the passage's similarity to
  the topic's centre.
- A merged topic is ranked from the centre of all its passages together, so a
  badge changes as you change **Topics**.
- Highlight terms and the lasso never hide the examples. If they leave out the
  topic shown, a note says so, with **Clear filters**.
- A run from Wordflow 0.7.10 or earlier shows no badges. Run it again to rank
  its examples.

<span id="help-topic-modeling-joined-examples"></span>**Joined passages.**
When [Ungrouped passages](#help-topic-modeling-ungrouped-passages) lets
passages join a topic, an example that joined is marked, for example **Joined
· Top 60%**.

- Its rank is on the same scale as the others: where it falls among the
  passages grouping put in the topic. Those keep the badge they would have
  with **Stay Ungrouped**.
- **Joined · Outside** marks a passage less similar to the centre than every
  passage grouping put there. That is uncommon with **Join a topic they
  fit**, and common with **Always join the nearest topic**.

**Open document** shows the whole document with its other columns, and the
topic's words under the title.

- The passage you opened has a tint of the bubble's colour. The topic's other
  passages have a lighter tint, and passages of other topics a grey one.
  Ungrouped text is not highlighted.
- In the topic's passages, its words are bold and italic.
- **Previous passage** and **Next passage**, or the Left and Right arrow keys,
  step through the topic's passages in that document.
- The pin beside a column's name keeps that column at the top, in every
  document you open. Click it again to unpin.

![A document opened from an example: the passage of Topic 8 is tinted, and the topic's words are bold and italic](tutorials/assets/topic_modelling/topic_document.png)

<h3 id="help-topic-modeling-add-to-project">Add to Project</h3>

**Add to Project** saves the documents of the topics you chose as new Data
Blocks, so that you can read them, filter them or use them in another tool.

1. Select the topics you want. With none selected, every topic is included.
2. Choose **Add to Project**.
3. Under **Rows**, choose what one row is (see the table).
4. Tick the columns to keep, change the name if you wish, and add.

![Add Topic Modelling results to Project, with the Rows choice at the top](tutorials/assets/topic_modelling/add_to_project.png)

| Rows | What you get | Which documents |
| --- | --- | --- |
| **One row per document** (it starts on this one) | One row for each document, with its main topic (`TOPIC_top1`) and how much of it belongs to each topic (`TOPIC_coverage`) | The documents in the chosen bubbles. For Ungrouped, the fully Ungrouped documents. |
| **One row per topic** | One row for each topic in each document. The text column holds only the passages of that topic, one to a line, so a document with three topics becomes three rows. Each row has the topic (`TOPIC_topic`), its share of the document's text (`TOPIC_share`) and its number of passages (`TOPIC_segment_count`). | Every passage of each chosen topic, from every document that has any. So there can be more documents than the bubble counts: for one topic in a test on 26,000 news articles, 656 against a bubble of 552. |

Use **One row per topic** when you are interested in particular topics, not
whole documents.

For each Data Block you also get a small Data Block named *… topic meanings*.
It lists each topic with its words (`TOPIC_topic` and `TOPIC_topic_meaning`),
so that you can look up what a topic number stands for.

**Good to know**

- **Names.** When a chosen topic has a name, the new Data Blocks get a name
  column (`TOPIC_top1_name` or `TOPIC_topic_name`), empty for topics without
  one.
- **Ungrouped in One row per topic.** Ungrouped passages are left out unless
  you choose Ungrouped. Their rows then have `TOPIC_topic` −1. 500 fully
  Ungrouped documents and 1,000 partly Ungrouped ones give 1,500 rows.
- **The suggested name** includes the chosen topics, for example *Corpus topic
  5*, *Corpus topics 3, 7*, *Corpus Sleep, Diet*, *Corpus ungrouped* or, with
  more than three, *Corpus 8 topics*. **One row per topic** names end in
  *passages*. You can change the name.
- **The topics are taken as shown**, including any merging by **Topics**.
- **The `TOPIC_coverage` column** cannot be used by most tools yet. The Data
  Builder's Filter can use it, to keep rows by how much of them a topic
  covers. In the Data Editor you can only copy, rename or delete it.
- **Two Data Blocks.** Untick a Data Block to leave it out. **Sync columns**
  makes your column ticks apply to both: only columns with exactly the same
  name in both can then be ticked.
- **A Data Block made by an earlier Topic Modelling run.** Its old `TOPIC_`
  columns are not offered: the new ones replace them.
- **An old result.** For a result made by an old version of Wordflow, **One
  row per topic** asks you to run the analysis again first.

<h3 id="help-topic-modeling-download">Download the chart</h3>

**Download chart**, the last button at the top left of the chart, saves the
chart as a PNG, SVG or JPEG picture, or as **Interactive HTML**.

- A picture shows the part of the chart you see, as you have moved and zoomed
  it. Its heading lists the Data Block, **Number of topics**, **Top topics per
  document**, **Random seed** and, when it is on, **Colour by**.
- With **Include representative words (CSV)** ticked, you also get a CSV file
  of every topic, its words and its counts.

**Interactive HTML** saves the chart as one web page that opens in any
browser, with no internet connection. It shows the chart as on screen, with
the names you gave. In that page you can:

- point to a bubble for its words and its size chips;
- type **Highlight terms**, which work as in Wordflow;
- with **Colour by** on, click a value in the legend to leave it out or bring
  it back (choose the colours in Wordflow before downloading);
- zoom with the **+** and **−** buttons, or hold ⌘ (Mac) or Ctrl (Windows)
  while scrolling, and drag a zoomed chart. **Reset view** shows it all again.

The page cannot change the topics or add anything to a Project.

<h3 id="help-topic-modeling-clear-results">Clear results</h3>

**Clear results** removes this tab's result, with the names you gave its
topics. Data Blocks you already added to the Project stay. Your settings stay
for the next run.

<h2 id="help-topic-modeling-troubleshooting">Troubleshooting</h2>

| What you see | What to try |
| --- | --- |
| Almost all passages are Ungrouped (the line under the settings says how many) | Raise **Sampling**, try another **Passages** choice, or ask whether the texts have themes in common at all |
| 30% or more of the documents are fully Ungrouped (the summary line says how many) | Under **Advanced**, set [Ungrouped passages](#help-topic-modeling-ungrouped-passages) to **Join a topic they fit** and run again |
| One topic holds most of the collection | Type a lower [Max topic size](#help-topic-modeling-max-cluster-size) and run again |
| Topics change a lot between runs | Raise **Sampling**, and compare runs with a few seeds |
| A topic's words describe layout or repeated notices, not subject matter | Remove the repeated text in the Data Editor, or choose a **Passages** setting that fits how the texts are laid out |
| One paragraph or sentence becomes many passages | Choose a larger **Max tokens**, or **Automatic** passages |
| Topic words are full of common words such as *the* and *and* | Turn on [stop words](#help-topic-modeling-words-per-topic) |
| The run takes very long | Reading the text takes most of a first run, so lower **Sampling**. A larger **Max tokens** and [Topic sampling](#help-topic-modeling-topic-sampling) shorten only the grouping that follows |
| Chinese, Japanese or Korean text gives topics around single characters | Choose the **Multilingual** [Model](#help-topic-modeling-embedding-model) |

<h2 id="help-topic-modeling-defaults">What each setting starts as</h2>

| Setting | Default |
| --- | --- |
| Sampling | 100% for each Data Block |
| Model | English |
| Topic size | 10 to Auto |
| Passages | Automatic |
| Max tokens | Auto |
| Seed | 0 |
| Topic sampling | Off |
| Ungrouped passages | Stay Ungrouped |
| Topics | The number the run found, up to 100 |
| Topics per doc | 2, or the number of topics when that is smaller |
| Words per topic | 15 |
| Colour by | Data Block colour |

## Practice exercise

1. Run a Data Block with **Passages** set to **Automatic**.
2. Show the examples of the largest topic, read a few, and name the topic.
3. Change **Topics per doc** and watch the bubble sizes change while the
   bubbles stay in place.
4. Lower **Topics** and compare the words of the merged topics.
5. Choose **Clear results**, turn on **Advanced**, choose **Paragraph** or
   **Sentence**, and run again with the same **Sampling** and **Seed**.
6. Compare the chart, the topic words, and how many documents are Ungrouped.

<h2 id="help-topic-modeling-benchmark">Appendix: a comparison of Max tokens and Min topic size</h2>

This is one comparison, made once while developing Wordflow, on one
collection and one computer. It is here for reference and is not advice:
other collections, languages and computers can behave quite differently, so
try settings on your own data.

- **Collection**: 26,163 news articles that mention obesity (about 25 million
  tokens).
- **Computer**: Apple M5 Pro, 18 cores, 64 GB memory.
- **Settings**: Automatic passages, Topic size 10 to Auto, Sampling 100%, no
  Topic sampling, seeds 0 and 1.

| | Max tokens 128 | Max tokens 256 |
| --- | --- | --- |
| Passages | 224,502 | 107,551 |
| First run, reading the text (seed 0) | 13 minutes | 14 minutes |
| Second run, reading reused (seed 1) | 2.9 minutes | 1.0 minute |
| Topics (seed 0, seed 1) | 1,215 and 60 | 782 and 815 |
| Largest topic's share of passages (seed 0, seed 1) | 2% and 95% | 2% and 2% |
| Text Ungrouped (seed 0) | 69% | 62% |
| Agreement between the two seeds on each document's main topic (0 to 1) | 0.22 | 0.68 |

What it showed for this collection:

- Reading the text took about as long at both sizes. It follows the amount of
  text, not the size of the passages.
- 256 grouped the passages about three times faster, because there were half
  as many.
- 256 gave similar results with both seeds. 128 did not: with seed 1, one
  topic took 95% of the passages.
- The largest topics were much the same at both sizes, so 128 did not give
  sharper topics.

Agreement is the normalised mutual information of the documents' main topics
in the two runs.

A second comparison, at Max tokens 256 and seed 0, changed **Min topic size**
with the text already read:

| Min topic size | Topics | Grouping time | Text Ungrouped | Documents fully Ungrouped |
| --- | --- | --- | --- | --- |
| 3 | 9,675 | 6.8 hours | 45% | 16% |
| 5 | 2,848 | 7.6 minutes | 58% | 30% |
| 10 (it starts at this value) | 782 | about 1 minute | 62% | 37% |
| 20 | 26 | 1.2 minutes | none: one topic held 94% of the passages | none |

A smaller Min topic size left fewer documents Ungrouped, but made many more,
smaller topics and, at 3, took hours to group. A larger one put almost
everything into one topic (with Wordflow 0.7.11; Auto now splits such a
topic).

[← Back to Help home](./index.md)
