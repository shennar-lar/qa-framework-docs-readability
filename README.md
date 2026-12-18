# QA Framework Documentation Quality Analysis Using NLP & Transformer Models

## Overview
This project analyzes the readability and linguistic complexity of the official open-source documentation for three widely used end-to-end test automation frameworks: **Playwright**, **Cypress**, and **Selenium**.

Using both a traditional readability formula (**Flesch-Kincaid Grade Level**) and a pretrained transformer model (**DeBERTa-v3**), this analysis investigates three practical questions:
1. **Which test automation framework has the easiest-to-read documentation?**
2. **Do traditional readability formulas agree with transformer-based NLP models on technical docs?**
3. **Which specific documentation topics create the highest reading complexity for QA engineers?**

---

## Dataset
Documentation Markdown files were collected directly from each framework's official public GitHub repository:

| Framework | Source Repository | Docs Analyzed (`>= 80` words) | Mean Words | Median Words |
| :--- | :--- | :---: | :---: | :---: |
| **Cypress** | `cypress-io/cypress-documentation` (`docs/`) | 349 | 1,353.4 | 954.0 |
| **Playwright** | `microsoft/playwright` (`docs/src/`) | 172 | 1,133.3 | 528.5 |
| **Selenium** | `SeleniumHQ/seleniumhq.github.io` (`*.en.md`) | 151 | 817.2 | 430.0 |

**Total Corpus:** **672 English documentation pages**.

### Preprocessing
To measure natural-language prose rather than syntax, preprocessing stripped YAML frontmatter, MDX `import` statements, fenced/inline code blocks, HTML/JSX tags, and raw URLs. Pages with fewer than 80 words after cleaning were excluded.

---

## Methodology

### 1. Traditional Readability Metric: Flesch-Kincaid Grade Level
Using the Python library `textstat`, Flesch-Kincaid Grade Level was computed for every cleaned document based on surface-level features (sentence length and syllable count).

### 2. Transformer-Based Readability Model: DeBERTa-v3
Each document's opening prose (truncated at `max_length = 512` tokens) was evaluated using the pretrained Hugging Face model [`agentlans/deberta-v3-base-readability-v2`](https://huggingface.co/agentlans/deberta-v3-base-readability-v2), executed on a Google Colab T4 GPU.

---

## Results

### Overall Comparison Across Frameworks

| Framework | Flesch-Kincaid Mean | Flesch-Kincaid Median | DeBERTa AI Mean | DeBERTa AI Median |
| :--- | :---: | :---: | :---: | :---: |
| **Playwright** | **9.22** | **9.14** | **9.34** | **9.43** |
| **Cypress** | 11.49 | 10.92 | 11.78 | 11.69 |
| **Selenium** | 11.81 | 10.95 | 11.64 | 11.40 |

![Average Documentation Grade Level: Traditional vs. AI Model](figures/framework_comparison.png)

**Key Finding:** Both Flesch-Kincaid and DeBERTa independently show that **Playwright's documentation is ~2.3 to 2.5 grade levels easier to read** than both Cypress and Selenium, averaging roughly a 9th-grade reading level compared to late high-school / early-college levels (~11.5–11.8).

---

### Score Distribution & Model Agreement

![Flesch-Kincaid Readability Distribution](figures/fk_boxplot.png)

![DeBERTa Readability and Correlation](figures/deberta_and_correlation.png)

* **Correlation (`r = 0.56`):** Flesch-Kincaid and DeBERTa show a moderate-to-strong positive correlation overall, confirming they capture a shared signal of document difficulty—while differing on individual pages.
* **Why AI Adds Value Over Surface Formulas:** Reference-heavy pages containing bullet lists or CLI flags without trailing periods (such as Cypress `recipes.mdx` and Selenium `cli_options.en.md`) caused Flesch-Kincaid scores to spike above **45.0**, whereas DeBERTa produced far more realistic complexity estimates (**19.7–22.1**).

---

### Easiest vs. Hardest Pages (By DeBERTa Score)

* **Cypress**
  * *Easiest:* `migration-guide.mdx` (6.82), `visit.mdx` (6.87), `writing-your-first-end-to-end-test.mdx` (6.90)
  * *Hardest:* `recipes.mdx` (22.06), `api.mdx` (20.90)
* **Playwright**
  * *Easiest:* `class-androidinput.md` (3.91), `class-video.md` (4.71), `class-webstorage.md` (5.39)
  * *Hardest:* `actionability.md` (16.96), `getting-started-mcp.md` (15.77), `test-global-setup-teardown-js.md` (14.99)
* **Selenium**
  * *Easiest:* `history.en.md` (6.27), `generating_application_state.en.md` (7.14), `avoid_sharing_state.en.md` (7.32)
  * *Hardest:* `cli_options.en.md` (19.73), `roadmap.en.md` (19.66), `script.en.md` (17.17)

---

## Practical QA Applications
* **Onboarding & Training:** Beginner tutorials (like Cypress's `writing-your-first-end-to-end-test.mdx`) score low (~6.9), while conceptual architecture pages (like Playwright's `actionability.md` or Selenium's `cli_options.en.md`) jump sharply—helping QA leads know where junior engineers will need extra guidance.
* **AI / RAG Readiness:** Overly dense technical documentation makes retrieval and summarization harder for LLM-based coding and QA assistants. Automated readability checks can flag sections that need clearer structure.

---

## Limitations & Future Work
* DeBERTa evaluated the first `512` tokens (~350–400 words) of each cleaned document rather than full multi-thousand-word pages.
* Future extensions could analyze readability by documentation folder (e.g., *Getting Started* vs. *API Reference*) or benchmark against a second transformer model such as ModernBERT.

---

## Technologies Used
* **Python** (Google Colab T4 GPU)
* **Hugging Face `transformers` & PyTorch** (`agentlans/deberta-v3-base-readability-v2`)
* **`textstat`** (Flesch-Kincaid Grade Level)
* **`pandas` & `matplotlib`** (Data cleaning, statistical correlation, visualization)
