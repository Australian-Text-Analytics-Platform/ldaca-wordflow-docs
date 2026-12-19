<!-- markdownlint-disable MD033 -->

<h1 id="info-topic-modeling-overview">About Topic Modelling</h1>

Topic Modelling shows you what a large collection of texts talks about before
you have read it all. Wordflow cuts each text into **passages** and puts
passages that are about similar things into groups, called **topics**. You
read some passages of each topic, decide what it is about, and name it.

For example, in 26,000 news articles that mention obesity, it found topics
about sleep, school canteens, a sugar tax and weight-loss surgery.

<h3 id="info-topic-modeling-what-you-can-do">What you need and what you get</h3>

You need one or two Data Blocks with a text column. With two, Wordflow finds
one set of topics across both and shows how much each has of each topic.

You get:

- a chart with one bubble for each topic, sized by its number of documents,
  with similar topics close together;
- for each topic, the words that set it apart and the passages behind it,
  the most typical first;
- a grey **Ungrouped** bubble for the documents that fit no topic;
- controls to merge topics into broader ones, find topics by their words,
  colour the bubbles by a column such as party or decade, and give topics
  your own names;
- new Data Blocks with the documents or passages of the topics you choose.

<h3 id="info-topic-modeling-segmentation">Why passages and not whole documents</h3>

A long text is rarely about one thing. Wordflow groups passages: a paragraph,
a few short paragraphs together, a single line or a sentence, depending on the **Passages**
setting. One document can therefore belong to several topics, and no part of
it is counted twice. How the text is cut changes the topics, so it is worth
comparing two settings.

<h3 id="info-topic-modeling-interpretation">Interpret with care</h3>

A topic is a place to start reading closely, not a finding by itself.

- The computer groups passages that use similar language. A group can reflect
  subject matter, but also genre, one author, repeated notices, text length
  or leftovers of data cleaning. Only you can say what it means.
- The topic words are the words that set a topic apart from the others. They
  are not a summary of it, and not what an author meant.
- Much of a collection can be Ungrouped. That is expected, not an error, and
  topic sizes are then not shares of the whole collection.
- Sampling, **Passages**, **Topic size**, the number of topics shown and the
  **Seed** all change the result. Compare a few runs, and go back to the
  texts before you name or interpret a topic.

A topic here is a group of passages the computer found, not a theme in the
sense qualitative researchers use the word. A critical overview is in
[this open-access article](https://doi.org/10.1177/14614456241293075) and its
expert commentaries. For readers who program, a notebook that finds topics by
another method (a stochastic block model) is at
[topsbm](https://github.com/Australian-Text-Analytics-Platform/topsbm).

<h3 id="info-topic-modeling-pipeline">For your methods section</h3>

The steps of a run, with the names to report:

1. **Passages.** Each text is cut into passages that do not overlap, by
   paragraph or by sentence (Unicode sentence boundaries), up to a maximum
   number of tokens.
2. **Embedding.** A sentence-transformer model turns each passage into a
   vector: `all-MiniLM-L6-v2` (English) or
   `paraphrase-multilingual-MiniLM-L12-v2` (Multilingual).
3. **Grouping.** PaCMAP reduces the vectors, and HDBSCAN finds the groups of
   passages (the topics) and leaves the rest out as Ungrouped, which HDBSCAN
   calls noise. If you set **Ungrouped passages** to let them join, a
   left-out passage joins a topic by its cosine similarity to the topic's
   centre.
4. **Topic words.** Class-based TF-IDF (c-TF-IDF) ranks the words of each
   topic: a word scores high when it is frequent in the topic and less common
   in the others.
5. **Merging.** Lowering the number of topics merges the most similar ones,
   by average-linkage clustering on the cosine similarity of their centres.
6. **Documents.** How much of a document belongs to each topic is the share
   of its characters in that topic's passages.

Also report your settings (**Model**, **Passages**, **Max tokens**, **Topic
size**, **Seed**, sampling, **Ungrouped passages**) and the Wordflow version.

For every setting and control, see
[Topic Modelling in Help](../tutorials/topic-modeling.md).
