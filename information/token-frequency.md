<!-- markdownlint-disable MD033 -->

<h1 id="info-token-frequency-overview">About Frequency Analysis</h1>

- **What is this?**
  This tool retrieves each token (~word) in your text / text collection. It creates a word cloud visualisation as well as a frequency list (= a list of each word and the raw/absolute frequency with which it occurs). You can download both to your Downloads folder.

- **What do I need to know before using this?**
  Your textual data should be consistently encoded (UTF-8) and should not contain any XML tags. If necessary, you can use the Data Editor (**Clean text**) to remove any content within angle brackets.

  The word cloud displays the top 40 tokens by default. Because of known limitations of such visualisations and critiques of how they represent frequency, it is recommended to use the frequency list for analysis rather than relying on the word cloud visualisation.

  The output differs depending on how a ‘token’ is defined. For example, whether punctuation counts as a token, whether a word like *high-school* is treated as one or two tokens or whether contractions like *you’re*, *don’t*, *isn’t* are treated as one or two tokens. Wordflow chooses a tokeniser model for each Data Block from the language of its text, and you can change it before running the analysis. A result keeps the tokeniser it was made with.

  The frequency list shows, and its download includes, both the raw (absolute) frequency of each token (word) and its normalised frequency per million tokens. Use the per-million figures when comparing text collections of different sizes. They are calculated from every token in the Data Block, so hiding stop words does not change them.

  Alternatively, if you select two Data Blocks (two text collections) within the Frequency tool, you can use the tool to identify the key words in a text collection by using in-built statistical measures (this is commonly called keywords analysis in corpus linguistics). Key words are words that are (statistically speaking) unusual in their frequency in the _study_ text collection, through comparison to the _reference_ text collection. You can only create a list of key words when you compare two text collections. The **Juxtorpus** cloud and the **Keyword Analysis** table show them.

- **Can I change any of the settings/parameters?**
  Yes. You can change the word cloud so that it displays more or fewer than the top 40 tokens (from 10 up to 100 tokens).

  You can also adjust the frequency list by using stop words: words that will not be included. You can do this manually (by writing your own stop words or by right-clicking a word in the list to add it as a stop word) or by picking a ready-made list: a list for the language detected in your text, a Wordflow classic list, or the list from another Frequency or Topic Modelling tab.

  Use **Filter tokens** to narrow every cloud, frequency list and the Keyword Analysis table to the words you are interested in, for example `*ing` for words ending in *ing*. The same filter is applied to downloads.

  When doing a keywords analysis, you can change the order in which keywords appear by sorting on any column, including **Significance**.

- **Where can I read more about this method?**
  Token frequency and keywords: see the ATAP [text analysis methods](https://www.atap.edu.au/text-analysis/methods/) page. The [Frequency Help page](../tutorials/token-frequency.md#help-token-frequency-section) explains every setting and every column of the Keyword Analysis table.

- **Is there a notebook version?**
  Yes, there is a legacy notebook for keywords analysis. You can access this here: https://github.com/Australian-Text-Analytics-Platform/keywords-analysis

- **Where can I get help?**
  Please use the embedded feedback button at the bottom left of the interface to get in touch with the developer team in the Sydney Informatics Hub.
