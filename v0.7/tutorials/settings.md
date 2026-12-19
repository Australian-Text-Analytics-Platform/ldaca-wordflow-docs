<!-- markdownlint-disable MD033 MD041 -->

[← Back to Help home](./index.md)

<h1 id="help-settings-section">Settings</h1>

Settings is where you change how Wordflow looks and behaves, and connect it
to outside services such as an AI provider. Open it with the gear icon at the
top right of the window. A change takes effect as soon as you make it; there
is no Save button. The question-mark icons in Settings open the matching
section of this page.

## In short

You can use Wordflow without changing any setting. The one most people add
is an AI provider, to use AI in Annotation: see
[Generative AI](#help-settings-servers-ai).

## On this page

Settings has six tabs down its left side:

- [General](#help-settings-general): a light or dark screen, tabs and updates
- [Portal](#help-settings-portal): your LDaCA access token, for restricted collections
- [Servers](#help-settings-servers): AI providers and Topic Modelling servers
- [Project](#help-settings-project): the data folder, caches to clear when disk space is short, and favourites
- [Views](#help-settings-views): which tools the sidebar shows
- [Guidance](#help-settings-guidance): tips, and how to turn them off or see them again

Most settings follow your account. On a Wordflow server they are the same
wherever you sign in. In the desktop app there is no signing in, and they are
kept with your data folder. A few are kept on this computer or in this web
browser instead, and each section says which.

<h2 id="help-settings-general">General</h2>

**General** holds the settings for how Wordflow looks and behaves as a whole:
the theme, tabs and, in the desktop app, updates.

<h3 id="help-settings-appearance">Appearance</h3>

The switch changes between the **Light 2026** and **Dark 2026** themes. The
screen changes at once, and the choice follows your account. See
[Appearance](./ui.md#help-ui-appearance).

<h3 id="help-settings-preference-sync">Preference sync</h3>

**Preference sync** is for information only: it shows what is saved with your
account, and there is nothing to change. It lists your favourite Projects and
visible views, with a count of each. The theme, **Enable multi-tab** and the
two **Guidance** switches follow your account too.

Kept elsewhere:

- AI provider keys and the LDaCA access token: see
  [Servers](#help-settings-servers) and [Portal](#help-settings-portal).
- On this computer: the Contextual Hints you have acknowledged, and the
  desktop app's **Automatically check for updates**.

<h3 id="help-settings-multi-tab">Enable multi-tab</h3>

**Enable multi-tab** lets each analysis tool hold several tabs, so you can
keep several analyses side by side. It is on to begin with. Turn it off if you find one analysis in each
tool easier to follow. Your tabs and results are not deleted, and come back
when you turn it on again.

<h3 id="help-settings-desktop-updates">Desktop updates</h3>

Shown in the desktop app only. With **Automatically check for updates** on,
Wordflow looks for a new version when it starts, and daily while it stays
open, and opens its update window when there is one. The check sends nothing
about you, your Projects or your data. Turn the switch off to stop it.

<h2 id="help-settings-portal">Portal</h2>

The **LDaCA access token** is a code that tells the
[LDaCA Data Portal](https://data.ldaca.edu.au) who you are, so Wordflow can
import the restricted collections you have been given access to. See
[Import LDaCA collections](./data-loader.md#help-data-loader-import-ldaca-button).

- **Get a token** by signing in to the Data Portal, and paste it here. A new
  token replaces the saved one, and you can remove it at any time.
- **The badge** beside the heading says whether a token is saved. On a
  Wordflow server it can say **Set by the server**: the server provides a
  token, and one you save here is used in its place.
- **Where it is kept.** In the desktop app, on this computer. On a Wordflow
  server, in this web browser, for the account you are signed in with; a
  different browser or a private window needs it again.
- **When it is sent.** Only when you list or import LDaCA collections.

<h2 id="help-settings-servers">Servers</h2>

Servers are other computers that Wordflow can send work to. Each has an
address and, usually, an API key: a password that lets Wordflow use the
service in your name. Nothing is sent until you run a tool that uses one.

<h3 id="help-settings-servers-ai">Generative AI</h3>

Add a provider here to let an AI model suggest codes in **Annotation**, or
draft a Codebook with the
[AI Code Designer](./annotation.md#help-annotation-code-designer). Without a
provider, Annotation can only be done by hand.

| Word | What it means |
|---|---|
| AI provider | A service that runs AI language models: OpenRouter, OpenAI, Anthropic or Google, or a **Custom** server with its own address, such as one your university runs or one on your own computer |
| Model | One of the AI systems a provider offers; they differ in quality, speed and price |
| API key | The password the provider gives you. A paid service charges the key's owner |

**To add a provider**

1. Get an API key from the provider. You make an account on its website and
   create a key there; a paid service asks for a payment method first. The
   key is a long code: copy it.
2. In Wordflow, click **Add provider**, choose the **Provider**, paste the
   key and give the provider a name. For a **Custom** provider, also type its
   **Server address**, which the people who run it give you.

You can then set a **Default model** for it:
new Annotation tabs start with that model, unless the Project has already
used another. Names, keys and default models can be changed later; the kind
of provider and a Custom address cannot.

**What is sent, and where**

- **Your texts go to the provider.** AI annotation sends the texts you
  annotate, with your codes and Task context. The AI Code Designer sends your
  Brief and a sample of your texts. Use a provider only with texts you may
  share with it.
- **The key** is sent only with the requests that use it.
- **In the desktop app**, providers and keys are kept on this computer, and a
  saved key is never shown again.
- **On a Wordflow server**, they are kept in this web browser, for the account
  you are signed in with; a different browser or a private window needs them
  again. On a shared computer, delete your providers when you finish.

See the [AI workflow](./annotation.md#help-annotation-ai).

<h3 id="help-settings-servers-topic">Topic Modelling</h3>

Here you can add a faster computer for Topic Modelling to use: a server with
a GPU, a processor that reads a large collection much faster. Most people
leave this empty, because Topic Modelling works without it, by reading the
text on this computer.

It is for people with access to such a server, for example through a
university or a research cloud. A Wordflow server may provide its own; those are listed but
cannot be changed here. See
[Remote GPU](./topic-modeling.md#help-topic-modeling-remote-gpu).

<h2 id="help-settings-project">Project</h2>

**Project** holds the settings for where your work is kept: the data folder,
the caches you can clear to free disk space, and your favourite Projects.

<h3 id="help-settings-data-folder">Data folder</h3>

The data folder is where Wordflow keeps your Projects, imported files and
settings, and the language models some tools download the first time you use
them. Change it if, for example, you want
your work on a larger disk. See [Data folder](./ui.md#help-ui-working-directory).

- Changing it reloads Wordflow. Your Projects and files stay in the old
  folder: Wordflow does not copy them, and shows them again only when you
  choose the old folder again. Models download again when a tool needs them.
- To take a Project to another data folder or computer, download it as a ZIP
  and use **Import Project**; do not move its files by hand. See
  [Project manager](./data-loader.md#help-data-loader-workspace-manager).
- On a Wordflow server, the person who runs it sets the data folder, and
  Settings says so.

<h3 id="help-settings-tool-caches">Tool caches</h3>

A cache holds the results of slow steps, so later runs on the same text are
faster. The list shows how much disk space each cache uses. Clear one when you
are short of space: nothing in your Projects changes, and the next run on the
same text is slower while the cache fills again. See
[Tool caches](./ui.md#help-ui-tool-caches).

<h3 id="help-settings-favourite-projects">Favourite Projects</h3>

The Projects you starred in the Data Loader. **Remove** takes a Project off
this list; it does not delete the Project.

<h2 id="help-settings-views">Views</h2>

**Visible views** chooses which tools appear in the sidebar. Hide the tools
you never use to keep the sidebar short.

- Untick a tool to hide it, and tick it to bring it back. Its tabs and
  results are not deleted.
- The Data Loader is always shown, so you can always reach your Projects.
- The pencil icon beside **Views** in the sidebar opens the same list.

<h2 id="help-settings-guidance">Guidance: Contextual Hints and Suggestions</h2>

Wordflow has two kinds of guidance, each with its own switch under
**Settings → Guidance**. Both start on.

| | Contextual Hints | Suggestions |
|---|---|---|
| What they are | Short tips that teach you where things are | Reminders that a result or run looks unusual |
| When they appear | The first time you reach a step in a tool | Each time the situation happens |
| What they point at | The next control to use | The settings that may help |
| How they go away | **Got it**, or using what the hint points at | By themselves once you carry on, or **Dismiss** |
| Do they come back? | Not once acknowledged, until you reset the history | Yes, whenever the situation happens again |
| Switch | **Show contextual hints** | **Show suggestions** |

Neither ever dims or blocks the page: you can keep working while one shows.

<h3 id="help-settings-contextual-hints">Contextual Hints</h3>

Contextual Hints show you around while you learn Wordflow.

- **When they appear.** Each tool has a few hints tied to steps, such as
  adding a Data Block or getting a first result. One shows at a time, and the
  next waits for your next click or key press.
- **What a hint looks like.** It outlines what it points at; the outline
  pulses on a button to click.
- **Acknowledging a hint.** **Got it**, **Enter**, or using what it points at.
  It does not appear again on this computer.
- **Pausing.** **Not now**, or **Escape**, pauses hints for this visit to the
  tool without acknowledging anything. Leave the tool and come back to see the
  hint again.
- **Turning them off.** Untick **Show contextual hints**. A hint's **Turn off
  hints…** points the way there, step by step. Tick it again at any time.

<h4 id="help-settings-reset-hints">Bringing acknowledged hints back</h4>

**Reset Contextual Hint history** lets the hints you have acknowledged appear
again when you next reach their steps. Use it after a break from Wordflow, or
before showing Wordflow to someone new.

- The badge under **Show contextual hints** counts the hints you have
  acknowledged. Resetting sets it back to zero.
- Resetting affects only you, on this computer.
- It does not turn hints on: **Show contextual hints** must be ticked too.

<h3 id="help-settings-suggestions">Suggestions</h3>

Suggestions appear, with a lightbulb, when a result or a run looks unusual. A
pulsing border marks the settings that may help.

- **They need no closing.** A suggestion fades once you carry on with other
  things; typing in a box does not count.
- **They never mark a button that loses work**, such as **Clear results** or
  **Stop**; they only name it.
- **To turn them off**, untick **Show suggestions**. A suggestion's **Turn off
  suggestions…** points the way there. Tick it again at any time.

A suggestion appears in these situations:

| Tool | When | What it suggests |
|---|---|---|
| Concordance | A **Preview** finds no matches on the page it checked, while the Data Block has more documents | Show more **Documents per page**, or **Run** to search them all |
| Topic Modelling | One topic holds more than half of the grouped passages | A lower **Max topic size** |
| Topic Modelling | More topics than the chart can show clearly, so similar topics are shown combined at first | Change **Topics** (the number of topics shown) to see more of them, or raise **Min topic size** and run again to find fewer |
| Topic Modelling | Fewer than five topics | A slightly lower **Min topic size** |
| Topic Modelling | 30% or more of the documents are [Ungrouped](./topic-modeling.md#help-topic-modeling-ungrouped) | Under **Advanced**, set [Ungrouped passages](./topic-modeling.md#help-topic-modeling-ungrouped-passages) to **Join a topic they fit**; if many remain after that, **Always join the nearest topic** |
| Topic Modelling | A run is still splitting or reading the text after five minutes | **Stop**, then lower **Sampling** to read fewer documents |
| Topic Modelling | The collection is large: roughly 16,000 documents or more, or 66,000 passages with **Topic sampling** not in use | A sample of documents or passages for a faster first run |
| Topic Modelling | A run read the text on this computer's processor, and no Topic Modelling server is set up | A remote GPU server, only if you have access to one |
| Topic Modelling | **Max tokens** was set by hand and your passages are much shorter | **Apply** lowers Max tokens to fit |
| Topic Modelling | The text is not English, or is Chinese, Japanese or Korean, and the English model is chosen | The **Multilingual** model |
| Trends | You compare counts with a second Data Block (**Normalise against**), and it lacks one of the columns the chart is grouped by | Read the note under the chart, which says what each count was divided by |
| Export and downloads | An Excel download is refused because a cell holds more than 32,767 characters | Choose **CSV** to keep the full text |

Some Topic Modelling suggestions point at settings that show only when
**Advanced** is on; the suggestion says so.

**A greyed-out Run is a separate thing.** Clicking it outlines what Run is
waiting for, such as an empty **Tokeniser model** in Frequency, whether or not
Suggestions are on.
