<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)

<h1 id="help-token-frequency-section">Frequency</h1>

Frequency counts the words in your texts. With one Data Block, it shows which words are used most. With two, it also shows which words set one group of texts apart from the other: for example, the words one party's candidates use more than another's, allowing for how much each group wrote.

Wordflow counts [tokens](./glossary.md#help-glossary-token): the units a text is split into, usually words. On this page, *token* and *word* mean nearly the same thing.

![The Frequency tool: two Data Blocks in the settings at the top, and their word clouds in the results below](tutorials/assets/token_frequency.png)

**In short**

1. [Add one or two Data Blocks](#help-token-frequency-data-block) and check the text column of each.
2. With two Data Blocks, [say which one you are studying](#help-token-frequency-reference).
3. Choose [**Run**](#help-token-frequency-run).
4. [Hide very common words](#help-token-frequency-stop-words), such as *the* and *and*.
5. Read the result as a picture in [Cloud view](#help-token-frequency-cloud-view) or as a list with counts in [List view](#help-token-frequency-list-view).
6. With two Data Blocks, read [Juxtorpus](#help-token-frequency-unified-word-cloud) and [Keyword Analysis](#help-token-frequency-statistical-measures) to see what sets them apart.

**On this page**

- [Settings](#help-token-frequency-parameters): [your data](#help-token-frequency-data-block), [Study and Reference](#help-token-frequency-reference)
- [Run](#help-token-frequency-run)
- [Results](#help-token-frequency-results): [stop words](#help-token-frequency-stop-words), [Filter tokens](#help-token-frequency-token-filter), [display limits](#help-token-frequency-token-limit)
- [Cloud view](#help-token-frequency-cloud-view) and [Juxtorpus](#help-token-frequency-unified-word-cloud)
- [List view](#help-token-frequency-list-view) and [Keyword Analysis](#help-token-frequency-statistical-measures)
- [When something looks wrong](#help-token-frequency-troubleshooting) and [what each setting starts as](#help-token-frequency-defaults)

<h2 id="help-token-frequency-parameters">Settings</h2>

The settings are in the **Frequency Analysis** box at the top. They say which texts to count and how to split them into words.

<h3 id="help-token-frequency-data-block">Step 1: Select your data</h3>

Add the [Data Blocks](./glossary.md#help-glossary-data-block) whose words you want to count.

1. Choose **Add Data Block** and pick one. You can also drag a Data Block onto Frequency, or use its **+** button. The heading counts them, for example **Data Blocks (1/2)**.
2. Under **Text column**, choose the column that holds the texts. Only text columns are listed.
3. Under **Tokeniser model**, Wordflow has chosen one for the language of your texts. Leave it unless the language it names is wrong.

![Two Data Block cards, each with a text column, a tokeniser model, a colour and the Use as Study corpus switch](tutorials/assets/token_frequency/data_block_cards.png)

**One Data Block or two?** One Data Block gives its word counts. Two also compare the Data Blocks with each other, in [Juxtorpus](#help-token-frequency-unified-word-cloud) and [Keyword Analysis](#help-token-frequency-statistical-measures). Two is the most Frequency takes.

**Tokeniser model.** A [tokeniser](./glossary.md#help-glossary-tokeniser) is the rule that splits text into tokens. Different tokenisers split the same text differently, so the choice changes the counts.

- The first time you add a Data Block, Wordflow reads the column, works out its language and chooses the first recommended tokeniser. **Run** needs a tokeniser for every Data Block.
- **Plain words** splits at spaces and punctuation. It is the first recommendation for any language that puts spaces between words, such as English, French or Indonesian. **Jieba** is the first for Chinese.
- Each tokeniser in the list names its language. The ones that fit your text come first, under **Recommended**.
- The link icon beside the list opens the tokeniser's own web page in a new tab.

![The tokeniser list, with the recommended tokenisers first](tutorials/assets/token_frequency/tokenizer_menu.png)

**Colour.** The **Colour** square sets that Data Block's colour in the clouds, lists and Keyword Analysis labels.

**Good to know**

- Selecting a Data Block in the sidebar or the Project Graph only opens it in the Data Editor. It does not add it to Frequency.
- The **×** on a card takes that Data Block out, and **Remove all** takes out both. Neither deletes anything from the Project.
- Wordflow remembers each Data Block's text column and tokeniser, and fills them in the next time you add it to Frequency or Concordance.
- A result keeps the tokeniser it was made with. If you change the tokeniser later, choose **Run** again to see the difference.

<h3 id="help-token-frequency-reference">Step 2: Study and Reference corpora (two Data Blocks)</h3>

With two Data Blocks, say which one you are studying. A [corpus](./glossary.md#help-glossary-corpus) (plural *corpora*) is a collection of texts; here, each Data Block is one.

- The **Study corpus** is the collection whose typical words you want to find.
- The **Reference corpus** is the one it is compared against.

For example, to find what is typical of one party's speeches, make that party the Study corpus and the other parties' speeches the Reference corpus.

Each card has a **Use as Study corpus** switch, and exactly one is on. The first Data Block you add starts as the Study corpus. Turn the switch on for the other card to swap them.

The choice matters when you read the comparison. Every "more" and "less" in the [Keyword Analysis](#help-token-frequency-statistical-measures) table describes the Study corpus compared with the Reference corpus, so swapping the two turns each "more" into "less".

<h2 id="help-token-frequency-run">Step 3: Run the analysis</h2>

Choose **Run** to count the words. The settings are locked while it works, and **Stop** cancels it.

- After it finishes, **Run** turns on again only when you change a setting that changes the counts.
- Stop words, **Filter tokens** and the display limits only change what is shown, so they do not turn **Run** on.
- If **Run** is greyed out, click it: Wordflow outlines what it is waiting for, such as an empty **Tokeniser model**.
- **Clear results**, at the end of the same row, removes this tab's results. See [Clear results](#help-token-frequency-clear-results).

[How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear) explains these buttons for every tool.

<h2 id="help-token-frequency-results">Results</h2>

The results appear in the **Frequency Results** box. At the top are the stop words row, then **Filter tokens**, the display limit and the **Cloud view / List view** buttons. The result for each Data Block follows, in the order of the cards above, and then the comparison when there are two.

The controls at the top change only what is shown. The counts stay the same until the next **Run**.

<h3 id="help-token-frequency-stop-words">Stop words</h3>

[Stop words](./glossary.md#help-glossary-stop-words) are words you choose to hide from the results, usually very common ones such as *the* and *and* that would otherwise fill the cloud. They are still counted; they are only hidden.

![The stop words list open for editing](tutorials/assets/token_frequency/stop_words.png)

The row reads **Stop words filter** with the number of words being hidden.

- **Use a ready-made list.** Open the list beside the switch (**Select language**, or **Saved list (N words)** once the tab has words) and pick one. Its words are added to yours, without repeats, so you can combine lists. Picking a list turns the filter on.
- **Add one word.** Right-click a word in a cloud or a list. It goes to the start of your list, where you can find it, and the filter turns on.
- **Type your own.** Turn on **Enable stop words** and choose **Edit list**. Type words with commas or new lines between them. Your changes apply when you click outside the box. **Hide list** closes it.
- **Start again.** Choose **Clear stop words** in the same list.

![The stop words list of ready-made lists: from other tabs, the classic lists and the detected language](tutorials/assets/token_frequency/stop_words_menu.png)

The ready-made lists come in three groups:

| Group | What it holds |
|---|---|
| **From other tabs** | The lists of your other Frequency and Topic Modelling tabs, for example *Topic Modelling · TM-1*. The words are copied: later changes in one tab do not reach the other. |
| **Wordflow classic lists** | The lists earlier versions of Wordflow used, including the revised English list. |
| **Languages (stopword library)** | Lists for about 60 languages. The language found in your first Data Block is shown, marked **(Detected)**; **Show all languages** shows the rest. |

**Good to know**

- While the list is closed and the filter is on, a line under the row, **Hidden words**, names the first eight words of the list, newest first, and counts the rest.
- Capital letters make no difference: *The* hides *the*.
- **Sort** puts the list in alphabetical order. It shows only while the list is open.
- Turning **Enable stop words** off keeps your list but stops hiding its words, and the list cannot be edited until you turn it on again. The switch is remembered with the tab. (In Topic Modelling the list opens in its own window, has a **Save** button, and can be edited while it is off.)
- Hiding words does not change the figures of the other words, in the lists or in Keyword Analysis.
- The sources and licences of the ready-made lists are under **Stop-word lists** in the References.

<h3 id="help-token-frequency-token-filter">Filter tokens</h3>

**Filter tokens** narrows every cloud, list and table to the words that fit what you type. Use `*` to stand for any letters:

- `pre*`: words that start with *pre*
- `*ing`: words that end in *ing*
- `*ation*`: words that contain *ation*

![Filter tokens set to *ing: both clouds show only words ending in ing](tutorials/assets/token_frequency/filter_tokens.png)

The filter looks through every word that is not a stop word, not only the ones on screen, so it also finds rarer words. Downloads follow it: a table download holds every matching row, and a cloud picture shows the filtered cloud. **Clear filter** removes it.

<h3 id="help-token-frequency-token-limit">Cloud display limit</h3>

The **Cloud display limit** sets how many words each word cloud shows, from 10 to 100. It starts at 40 and shows in Cloud view.

![Filter tokens, then the Cloud display limit beside the Cloud view and List view buttons](tutorials/assets/token_frequency/display_limits.png)

Type a number, or use the arrows, then press Enter or click away. The List display limit changes to the same number.

<h3 id="help-token-frequency-list-limit">List display limit</h3>

The **List display limit** sets how many words each frequency list shows, from 10 up to every different word in the Data Block. It shows in List view and applies in the same way.

Up to 100, it and the Cloud display limit follow each other. Above 100, the list grows longer while the cloud stays at 100.

<h2 id="help-token-frequency-cloud-view">Cloud view</h2>

Cloud view shows a [word cloud](./glossary.md#help-glossary-word-cloud) for each Data Block: the more often a word is used, the larger it is. With two Data Blocks, the [Juxtorpus](#help-token-frequency-unified-word-cloud) cloud follows.

![Cloud view: one word cloud for each of two Data Blocks](tutorials/assets/token_frequency/cloud_view.png)

- **Click** a word to read it in context: a new Concordance tab opens and searches the same Data Blocks for that word.
- **Right-click** a word to add it to the stop words.
- The download button on each cloud saves it as PNG, JPEG or SVG. With **Download stop words as well** ticked, you get the picture and your stop-word list in one zip file.

**Good to know**

- A cloud gives a quick impression. For exact figures, and for anything you report, use [List view](#help-token-frequency-list-view).
- Words are sized to fill the cloud, and resize when you drag its corner. A word used four times as often is drawn about twice as large, so the most frequent words do not crowd out the rest.

<h3 id="help-token-frequency-unified-word-cloud">Juxtorpus</h3>

Juxtorpus is one cloud that compares your two Data Blocks. It shows the words each one uses distinctively: more than the other does, for the amount of text in each.

![Juxtorpus cloud: words used more by the Study corpus in blue, words used more by the Reference corpus in green](tutorials/assets/token_frequency/juxtorpus.png)

How to read it:

- **Colour** says whose word it is. The bar at the top names the **Reference** and **Study** Data Blocks beside their colours. A word takes the colour of the side that uses it relatively more, and a colour in between when both use it about equally.
- **Size** says how often the word is used in the two Data Blocks together.

**Show words used at least … times in** each Data Block sits above the cloud, with one box for each Data Block. The two boxes leave out rare words: a word used only once or twice can look typical of one side by chance. A word is shown on a side only if that side uses it at least as many times as the number in its box.

- Wordflow sets both numbers for each result, so that a small and a large Data Block are held to the same standard. A number is never below 3. It goes up to 10 for the smaller Data Block, and higher in proportion for the larger one.
- Point to a box to see its number as a rate for each million words, and how many words pass it.
- To choose a number yourself, type it and press Enter. Clear the box, or choose **Automatic**, to go back. A number you type lasts until the next **Run**.
- A suggestion appears beside the boxes when one Data Block is 10 or more times the size of the other, or when a number is below 5. Differences that rest on so few uses may be chance.

**Good to know**

- Stop words, **Filter tokens** and the Cloud display limit apply here too. Each side shows up to the limit; if one side has fewer words, the other shows more.
- When so few words pass that the cloud shows all of them, some may be used about equally by both sides. A line under the boxes says so.
- A downloaded Juxtorpus cloud carries the Data Blocks' names, their colours and both numbers.

**How it works.** Both sides take the same rate for each million words: 3 uses in 5,000 words count like 600 in 1,000,000. Wordflow raises a number only while at least twice as many words still pass it as the cloud shows for that side. Words are ranked by log₁₀(O<sub>S</sub> + O<sub>R</sub>) × LogRatio (see [Keyword Analysis](#help-token-frequency-statistical-measures)), and each side shows its strongest.

<h2 id="help-token-frequency-list-view">List view</h2>

List view shows the words of each Data Block as a ranked list, most frequent first. With two Data Blocks, the [Keyword Analysis](#help-token-frequency-statistical-measures) table follows.

![List view: the five most frequent words of two Data Blocks, each with its Count and Per million](tutorials/assets/token_frequency/list_view.png)

Each row has:

- **Token**: the word, on a bar. The longer the bar, the closer the word is to the most frequent one.
- **Count**: how many times the word occurs.
- **Per million**: how many times it would occur in a million tokens of this Data Block (its [normalised frequency](./glossary.md#help-glossary-frequency)). Use it to compare Data Blocks of different sizes.

As in the clouds, click a word to open it in Concordance, and right-click it to add it to the stop words. The download button saves the list as CSV or Markdown, with both figures.

**Good to know**

- **Per million** is worked out from every token in the Data Block: Count ÷ all tokens × 1,000,000. Stop words and **Filter tokens** do not change it.
- With two lists side by side, scrolling one scrolls the other, so the same ranks stay level.

<h3 id="help-token-frequency-statistical-measures">Keyword Analysis</h3>

The **Keyword Analysis** table lists, word by word, how differently your two Data Blocks use each word. [Keyword analysis](./glossary.md#help-glossary-keyword) is the name of this method: it finds the words that are unusually frequent in the Study corpus compared with the Reference corpus.

![Keyword Analysis table](tutorials/assets/token_frequency/statistical_measures.png)

Three columns answer most questions:

- **Overuse**: which side uses the word more for its size, **Study** or **Reference**.
- **Significance**: how sure we can be that the difference is not chance. More stars mean more sure; **n.s.** means not significant.
- **LogRatio**: how big the difference is. 1 means twice as frequent in the Study corpus, 2 four times, and −1 half as frequent.

Using the table:

- Point to a column heading for a short explanation, and click it to sort.
- Click a word to open it in Concordance for both Data Blocks.
- The **Reference** and **Study** labels above the table are in each Data Block's colour. Point to one to see its name.
- Sorting covers the whole table, not only the page shown, and **N/A** values stay last. **Words per page** is below the table.
- The download button saves the whole table, in the order shown. With **Filter tokens** in use, it holds every matching row.

Every column:

| Column | What it shows |
|---|---|
| OR / OS | How many times the word occurs in the Reference and the Study corpus |
| %R / %S | The word's share of all tokens in each corpus, as a percentage |
| LL | Log-likelihood: how sure we can be the difference is real. Above 3.84, a difference this large would turn up by chance fewer than 5 times in 100 (written p < 0.05), the usual threshold for calling it [significant](./glossary.md#help-glossary-significance) |
| Overuse | The side that uses the word relatively more. Sorting puts the word most overused in Study first, or the one most overused in Reference |
| Signed LL | LL with a sign: plus when Study uses the word more, minus when Reference does |
| %DIFF | How much more (or less) frequent the word is in the Study corpus, as a percentage |
| Bayes | Bayes factor (BIC): a second measure of how sure we can be that the two corpora differ on this word. Above 2 is some evidence, above 6 strong, above 10 very strong |
| ELL | Effect size for log-likelihood: how big the difference is, on a scale that does not grow because the corpora are large |
| RRisk | Relative risk: %S divided by %R. 2 means twice as frequent in the Study corpus |
| LogRatio | RRisk on a doubling scale (binary log): 1 means twice as frequent, −1 half as frequent |
| OddsRatio | Close to RRisk for all but very common words: above 1 means more frequent in the Study corpus. (The odds of the word in the Study corpus divided by its odds in the Reference corpus) |
| Significance | \*\*\*\* p < 0.0001, \*\*\* p < 0.001, \*\* p < 0.01, \* p < 0.05, **n.s.** not significant (also below the table) |

The downloaded file uses the same column names with each Data Block's name added, for example `OR_speeches`. It has two more columns for each: `Expected_…`, the count the word would have if both used it equally, and `Total_…`, the number of tokens in that Data Block.

<h4 id="help-token-frequency-keyness-formulas">How the statistics are calculated</h4>

This part is for your methods section. For a token, O<sub>S</sub> and O<sub>R</sub> are its counts in the Study and Reference corpora, N<sub>S</sub> and N<sub>R</sub> are the corpora's total token counts, and N = N<sub>S</sub> + N<sub>R</sub>.

- **Relative frequency:** %S = O<sub>S</sub> ÷ N<sub>S</sub> × 100 and %R = O<sub>R</sub> ÷ N<sub>R</sub> × 100.
- **Expected frequencies:** E<sub>S</sub> = N<sub>S</sub> × (O<sub>S</sub> + O<sub>R</sub>) ÷ N, and E<sub>R</sub> likewise with N<sub>R</sub>.
- **LL** = 2 × (O<sub>S</sub> × ln(O<sub>S</sub> ÷ E<sub>S</sub>) + O<sub>R</sub> × ln(O<sub>R</sub> ÷ E<sub>R</sub>)), where a zero count adds nothing (Rayson and Garside 2000). The significance stars use the critical values 3.84, 6.63, 10.83, and 15.13.
- **%DIFF** = (%S − %R) ÷ %R × 100 (Gabrielatos and Marchi 2012). A token that never occurs in the Reference corpus has no %DIFF (shown as N/A).
- **Bayes (BIC)** = LL − ln(N) (Wilson 2013).
- **ELL** = LL ÷ (N × ln(the smaller of E<sub>S</sub> and E<sub>R</sub>)) (Johnston et al. 2006).
- **RRisk** = %S ÷ %R.
- **LogRatio** = log₂(%S ÷ %R), counting a zero frequency as 0.5 so the ratio stays finite (Hardie 2014).
- **OddsRatio** = (O<sub>S</sub> ÷ (N<sub>S</sub> − O<sub>S</sub>)) ÷ (O<sub>R</sub> ÷ (N<sub>R</sub> − O<sub>R</sub>)).

To read more, see the [Lancaster corpus linguistics resource](https://www.lancaster.ac.uk/fss/courses/ling/corpus/blue/l03_2.htm) and Paul Rayson's [log-likelihood and effect size calculator](https://ucrel.lancs.ac.uk/llwizard.html), which these formulas follow.

Results made before Wordflow 0.7.8 compared the Reference corpus with the Study corpus, so their %DIFF, RRisk, LogRatio and OddsRatio are reversed. Choose **Run** again to get the current direction.

<h3 id="help-token-frequency-clear-results">Clear results</h3>

**Clear results** removes this tab's result so you can start again. Until then, the result stays with the tab: it is still there when you go to another tool or reopen the Project.

After a failure or a stop, you can change the settings, but **Run** stays off until you choose **Clear results**. See [How Preview, Run and Clear work](./ui.md#help-ui-preview-run-clear).

<h2 id="help-token-frequency-troubleshooting">When something looks wrong</h2>

| What you see | Why | What to do |
|---|---|---|
| **Run** is greyed out | A Data Block, a text column or a tokeniser is missing | Add a Data Block and choose its **Text column** and **Tokeniser model**; clicking **Run** outlines what is missing |
| A Data Block you selected is not in Frequency | Selecting only opens a Data Block in the Data Editor | Use **Add Data Block**, the Data Block's **+** button, or drag it onto Frequency |
| **Add Data Block** is greyed out | Two Data Blocks are already added | Take one out with its **×** |
| The cloud is full of common words | No stop words are hidden | Pick your language in the stop words list |
| Nothing changes after you edit the stop words | The filter is off, or you are still in the box | Turn on **Enable stop words**, then click outside the box |
| Juxtorpus and Keyword Analysis are missing | Only one Data Block is added | Add a second Data Block and choose **Run** |
| Juxtorpus shows few words, or words used about equally | Few words are used as often as **Show words used at least** asks | Lower the numbers above the cloud; point to a box to see how many words reach it |
| No word in Keyword Analysis is significant | The two Data Blocks are much alike, or one is very small | Compare a larger or more different pair |

<h2 id="help-token-frequency-defaults">What each setting starts as</h2>

| Setting | Starts as | Notes |
|---|---|---|
| Data Blocks | None | Up to 2; two also give Juxtorpus and Keyword Analysis |
| Tokeniser model | The first recommended one for the text's language | Needed for every Data Block; a result keeps the one it was made with |
| Use as Study corpus | On for the first Data Block | Decides which side is OS/%S and which is OR/%R |
| Stop words | Empty, filter off | Pick a list for your language to begin |
| Filter tokens | Empty | Applies to every cloud, list, table and download; `*` stands for any letters |
| Cloud display limit | 40 | 10 to 100; the list limit follows it |
| List display limit | 40 | 10 to every different word; above 100 the cloud stays at 100 |

## Practice exercise

1. Add a Data Block and choose **Run**.
2. In the stop words list, pick the language marked **(Detected)** and compare the cloud before and after.
3. Right-click a frequent word that tells you little. Check that it is at the start of the stop-word list.
4. Add a second Data Block, choose which one is the Study corpus, and choose **Run** again.
5. Type `*ing` in **Filter tokens** and switch between Cloud view and List view.
6. In List view, sort the Keyword Analysis table by **LogRatio** to find the words most typical of each Data Block.
7. Click one of those words to read it in Concordance.

[← Back to Help home](./index.md)
