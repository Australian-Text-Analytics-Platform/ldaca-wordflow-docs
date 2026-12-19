<!-- markdownlint-disable MD033 -->

<h1 id="info-annotation-overview">About Annotation</h1>

Annotation is where you code your texts: each text gets one code from your
Codebook, such as *promise*, *cuts* or *other*. Use it to apply a Codebook
consistently, to compare two coders, or to check how well an AI model codes
before you rely on it. The codes are saved in a column beside the texts.

**Two ways to code**

- **Manual**: you choose a code for each row in a table. Each choice is saved
  at once.
- **AI**: a language model suggests the codes. **Preview** shows its codes for
  a page of rows and saves nothing; **Run** codes the whole Data Block and
  saves the codes to the annotation column.

**What you need**

- A Data Block with your texts, and a column for the codes. **Start new
  annotation** makes an empty one.
- A Codebook: a Data Block with a column of codes and a column of
  descriptions. **Create new** starts an empty one, and the AI Code Designer
  can draft the codes for you to check.
- For AI coding, an AI provider set up under **Settings → Servers**, in
  **Generative AI**. Optionally, an Example Data Block with texts you have
  already coded.

**What you get**

- A column of codes you can filter, count and chart in the other tools, and
  download as CSV or Excel.
- With **Compare to**, a score for how far two coders agree (Percent
  Agreement, Cohen's Kappa or Krippendorff's Alpha) and the rows where they
  differ.
- With **AI explanation**, a few words from the model on why it chose a code.

**Keep in mind**

- AI coding sends your texts, Codebook, prompt and examples to the provider
  you choose, and a paid provider charges for each request. Use it only with
  texts you may share.
- A model's codes are suggestions, not the truth. Code some rows yourself,
  compare, and read the rows that differ, especially for codes that are rare
  or hard to tell apart.
- An agreement score summarises agreement; it does not explain it.
- **Undo** in the Data Editor reverses the latest codes saved to the Data
  Block, by hand or by a Run. **Clear results** removes a tab's Preview and
  Run results, not the saved codes.
- If a Run stops early, the codes that came back are kept. If only some rows
  fail, the others are saved and a warning counts the failed rows.

The [Annotation Help page](../tutorials/annotation.md#help-annotation-section)
explains each step.
