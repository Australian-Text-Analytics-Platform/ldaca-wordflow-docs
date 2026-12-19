<!-- markdownlint-disable MD033 -->

<h1 id="help-tutorial-index">Wordflow Help</h1>

Wordflow helps you explore a collection of texts, such as interview transcripts, speeches, news articles or social media posts. You can count words, read every use of a word with the words around it, follow a subject over time, find recurring themes, collect quotations, and code texts by hand or with the help of an AI model. No programming is needed.

Open Help at any time from **Help** at the bottom of the sidebar, or click a **?** icon to go straight to the section about the control beside it. If a word is unfamiliar, the [Glossary](./glossary.md) says what it means.

## Two words to know

- A **Data Block** is a table of your data. Each row is one text: a document, a post, a comment or a speech. One column holds the text, and the others hold information about it, such as its date, author or source.
- A **Project** keeps one piece of research together: its Data Blocks, your analyses and their results. Wordflow saves it as you work.

Every tool works on Data Blocks, and a result can become a new Data Block. So the result of one tool can be the starting point of another. For example, search for *housing* in Concordance, add the matches to the Project, then chart them over time in Trends.

## Your first session

1. **Create a Project** in the [Data Loader](./data-loader.md).
2. **Upload your files, then add them to the Project**, or import sample data to try the tools first. Each file you add becomes a Data Block.
3. **Check and tidy your data** if it needs it. The [Data Editor](./ui.md#help-ui-data-viewer) changes a Data Block's columns, for example to clean text or to read a column as dates. The [Data Builder](./preprocessing.md) makes new Data Blocks, for example from the rows that pass a filter.
4. **Run an analysis.** Open a tool, drag a Data Block onto it and choose its settings. **Preview** checks them quickly, and **Run** works through all of your data.
5. **Keep or share the result.** **Add to Project** makes it a Data Block. Tables download as CSV or Excel files and charts as images, and [Export](./export.md) saves Data Blocks as files such as CSV or Excel, or a whole Project as one ZIP file.

## Which tool for which question

Each tool has its own Help page.

| You want to | Use |
|---|---|
| Count the most common words, or find the words that set one collection apart from another | [Frequency](./token-frequency.md) |
| Read every use of a word or phrase, with the words around it | [Concordance](./concordance.md) |
| See how the number of texts changes over time, or between groups | [Trends](./sequential-analysis.md) |
| Find recurring themes without deciding them in advance | [Topic Modelling](./topic-modeling.md) |
| Collect what people are reported to have said, and who said it | [Quotation](./quotation.md) |
| Code texts with your own codebook, by hand or with an AI model | [Annotation](./annotation.md) |

## The Wordflow window

The window has three columns: the sidebar on the left, the tool you are using in the middle, and your Project on the right.

![The Wordflow main window with its parts numbered 1 to 9: the sidebar on the left, a tool in the middle, and the Project Graph above the Data Editor on the right](tutorials/assets/ldaca_main.png)

[User Interface Overview](./ui.md) explains each part: Views, Data Blocks, Tasks, the Project Graph, the Data Editor, the tool itself, the data folder, Appearance, and Help and Feedback.

## How to use the help icons

- Click a **?** icon beside a control to open Help at its explanation, highlighted for a moment.
- Point to a **?** for a short reminder without opening Help.
- If a **?** has no Help section yet, a short message says so and Help stays closed.

## Other Help pages

- [User Interface Overview](./ui.md): what each part of the window does.
- [Data Loader](./data-loader.md): create Projects, upload your files and add them to a Project.
- [Data Builder](./preprocessing.md): make new Data Blocks from the ones you have, for example keep only some rows, make one Data Block for each group, or add columns from a second table.
- [Export](./export.md): download Data Blocks or a whole Project.
- [Settings](./settings.md): what each setting does, and when hints and suggestions appear.
- [Glossary](./glossary.md): what Wordflow's own words and the technical terms mean, such as Data Block, passage and token.

## Questions to check your understanding

**Q: What is a Project?**

One piece of research, kept together: your Data Blocks, your analyses and their results. Think of it as a project folder inside Wordflow.

**Q: What is the difference between the Data Editor and the Data Builder?**

The Data Editor changes the columns of a Data Block you already have. The Data Builder makes a new Data Block and leaves the one it came from unchanged.

**Q: Why are there separate Help pages?**

Each page covers one tool, so you can learn in small steps and a **?** icon can take you straight to the right place.
