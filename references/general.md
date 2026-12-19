<!-- markdownlint-disable MD033 -->

<h1 id="ref-general-platform">Wordflow</h1>


## How to cite Wordflow

If you use Wordflow in your research, please include the following statement (or an appropriate variation):

> This study has utilised **Wordflow**, developed by the Sydney Informatics Hub (SIH) for the Language Data Commons of Australia (LDaCA), available at [https://doi.org/10.5281/zenodo.20408328](https://doi.org/10.5281/zenodo.20408328).

Where relevant, please also cite the specific tools, notebooks, datasets or software releases you used, with their DOIs or web addresses. For the latest version, see the [GitHub repository](https://github.com/Australian-Text-Analytics-Platform/Ldaca_Text_Analytics_Tools).

Please also tell the LDaCA team about publications and grant applications that used Wordflow or other LDaCA tools. This helps to keep Wordflow funded and developed.

---

## Acknowledgements

Wordflow and associated LDaCA tools were developed by the **Sydney Informatics Hub (SIH)** and **Sydney Corpus Lab** in collaboration with partners across the **Language Data Commons of Australia (LDaCA)**.

LDaCA and its associated tools have received investment from the **Australian Research Data Commons (ARDC)**, which is enabled by the **National Collaborative Research Infrastructure Strategy (NCRIS)**.

---

## Key Developers and Contributors

The design, development, and maintenance of Wordflow have been led and supported by staff from the [**Sydney Informatics Hub (SIH)**](https://informatics.sydney.edu.au/) and [**Sydney Corpus Lab**](https://sydneycorpuslab.com/):

- _**Chao Sun**_
- _**Senhui (Alex) Guo**_
- _**Monika Bednarek**_
- *Michael Lynch*
- *Sebastian Hann*
- *Atiq Ur Rehman*
- *Kelvin Lee*


Their work covers software engineering, research infrastructure, data processing, interface design and research translation.

---

## Testing, Feedback, and Community Contributions

We thank the researchers, collaborators and community members who have supported Wordflow by:

- testing it and taking part in pilot studies;
- giving feedback on how it works, its features and its Help;
- reporting problems and suggesting improvements;
- taking part in workshops, demonstrations and early trials.

Their help has been essential in making Wordflow meet the needs of many research communities.

---

<h2 id="ref-stop-word-lists">Stop-word lists: sources and licences</h2>

Frequency and Topic Modelling offer ready-made lists of stop words: very common words, such as *the*, that you can hide from results. Their sources and licences are listed here.

**Wordflow classic lists**

| List | Source | Licence |
|---|---|---|
| English (231 words) | Wordflow's own list, revised by Monika Bednarek (Sydney Corpus Lab) | Part of Wordflow |
| French (146 words) | Subset of the [Snowball](https://snowballstem.org/) French stop list, as distributed with [NLTK](https://www.nltk.org/) | Snowball: BSD 3-Clause |
| Spanish (151 words) | Subset of the Snowball Spanish stop list, as distributed with NLTK | Snowball: BSD 3-Clause |
| German (131 words) | 104 words from the Snowball German stop list (via NLTK); the source of the other 27 words was not recorded | Snowball: BSD 3-Clause |
| Japanese (310 words) | The SlothLib stop-word list (Tanaka Laboratory, Kyoto University), as republished on [Kaggle](https://www.kaggle.com/datasets/lazon282/japanese-stop-words) | SlothLib: Modified BSD |
| Korean (679 words) | [stopwords-iso/stopwords-ko](https://github.com/stopwords-iso/stopwords-ko) | MIT, Copyright (c) 2016 Gene Diaz |

Earlier versions also offered a classic Chinese list from goto456/stopwords. It was removed in 0.7 because that list carries no licence. The library's Chinese list below is still available.

**Languages (stopword library)**

The lists for about 60 languages come from the open-source [`stopword`](https://github.com/fergiemcdowall/stopword) package (MIT, Copyright (c) 2015 to 2022 Fergus McDowall). Each language list keeps its own copyright notice, under the MIT or Apache 2.0 licence; the package ships them in its `dist/3rd-party.txt` file.

---

© Language Data Commons of Australia (LDaCA)

Version {{VERSION}} - released on {{BUILD_DATE}}<span data-build-commit></span>.
