<!-- markdownlint-disable MD033 -->

<h1 id="info-concordance-overview">About Concordance Search</h1>

- **What is this?**
  A concordance is a display of every single instance of a search term in your text / text collection, together with words on the left and on the right. This shows you how the words are used in your data and is useful for qualitative analysis and identifying patterns (by sorting what occurs to the left and right).

- **What do I need to know before using this?**
  Your textual data should be consistently encoded (UTF-8) and should not contain any XML tags. If necessary, you can use **Clean text** in the Data Editor to remove any content within angle brackets.

  The default is to search for **whole words**. For example, a search for *student* will retrieve *student* but not *students*. If you untick the default, results will show all words that contain the search expression but which may include irrelevant results.

  You can use regular expressions to search for various word patterns, or combinations of words. For example, if you tick the **Regular expression** box and input `child\w*`, it will retrieve any word starting with the string *child* (followed by **zero** or more characters), such as *child*, *children*, *childhood*. If you want to retrieve all the hashtags in your data, you can use the regular expression `#\w+`. This will retrieve anything starting with a hashtag followed by **one** or more characters. Another example is `tax|budget|welfare`, which can be used to search three words at one time. For more understanding of regular expressions, please refer to online tutorials like [RegexOne](https://regexone.com/), or ask a generative AI tool to create patterns for you (but carefully review and test them).

  If you tick **Case sensitive**, the results for *students* will only show you instances of *students* but not *Students*. The default is for results to include all instances (case insensitive), but you can adjust this if you want results for *Apple* but not *apple*, for example.

- **What do Preview and Run do?**
  **Preview** searches your documents a page at a time, starting from the first, so you can test a search quickly. No match in a Preview does not mean the word is absent. **Run** searches every document. Sorting the whole result, the full chart, downloads and **Add to Project** all need a Run, so choose **Run** before you report a figure.

- **Can I change any of the settings/parameters?**
  Yes, you can adjust how many words you want to be included on the left and on the right of the search term/expression (0 to 50 on each side). You can also change the default options.

  In addition, you can choose to view the dispersion: how the search expression is distributed in the individual texts. You can also choose which metadata you want to display in the concordance.

  You can sort the results by the word just before a match (**L1**) or just after it (**R1**), to see which words most often stand next to yours. **Add to Project** keeps the matches, or the documents that contain them, as a new Data Block that you can analyse with any other tool. The **Advanced** switch shows the remaining options, such as searching the text after it is split into words (tokens), which helps with text written without spaces between words, such as Chinese or Japanese.

- **Where can I read more about this method?**
  The [Concordance Help page](../tutorials/concordance.md#help-concordance-section) explains every setting, view and column.

- **Where can I get help?**
  Please use the embedded feedback button at the bottom left of the interface to get in touch with the developer team in the Sydney Informatics Hub.
