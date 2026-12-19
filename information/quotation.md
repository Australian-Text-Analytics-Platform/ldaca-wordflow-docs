<!-- markdownlint-disable MD033 -->

<h1 id="info-quotation-overview">About Quotation Extraction</h1>

- **What is this?**
  This is a tool that identifies and extracts quoted content from newspaper texts. It identifies the quoted content, its speaker, and the quoting expression (e.g. say, claim, admit). It also identifies the type of quote construction. It contains code that was adapted and developed (with permission) from the [GenderGapTracker](https://github.com/sfu-discourse-lab/GenderGapTracker).

  This tool has been designed to work with newspaper texts in English and should not be used for other text types. It will be slow to run the first time, because it needs to download the necessary model files. Processing large datasets can be quite time consuming, so **Preview** processes only a small batch of documents for each page, and **Run** works through all of them.

- **What do I need, and what do I get?**
  One Data Block with a text column of news texts. You get a table with each quotation marked in its text; click a row to read it in the whole document. After **Run**, **Add to Project** keeps the quotations as a new Data Block, one row for each, and the download icon saves them as a file.

- **Can I change any of the settings/parameters?**
  No. The quotation tool is based on a rigorous set of pre-defined linguistic rules, therefore the user cannot change anything on the interface. There is also a caveat that these fundamental rules are designed to extract quotations from newspaper articles published in North America (Canada), therefore, the accuracy of the tool may be affected when different dialects are processed for extraction. Check a sample of the results against the original texts before you draw conclusions.

- **Where can I read more about this method?**
  We recommend reading this [open access article](https://doi.org/10.1515/cllt-2023-0104) or [this blog post](https://www.atap.edu.au/posts/quotation-tool/). The [Quotation Help page](../tutorials/quotation.md#help-quotation-section) explains each step in Wordflow.

- **Where can I get help?**
  Please use the embedded feedback button at the bottom left of the interface to get in touch with the developer team in the Sydney Informatics Hub.
