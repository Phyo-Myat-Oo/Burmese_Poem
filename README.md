# Burmese Poem Classification & Structural Analysis

An end-to-end **Myanmar NLP & Deep Learning** pipeline that extracts Burmese poetry from scanned books using OCR and Gemini structured JSON extraction, supports manual curation via a custom PyQt5 editor, classifies poems into 3 literary forms with deep learning, and analyzes traditional rhyme chains using rule-based Myanmar syllable phonology.

## Key Results

Evaluated on **1,148 curated poems** across **185 authors** (`918` train / `230` test; `870` Gemini-extracted JSON + `278` Excel records).

**Class distribution:** `ခေတ်ပေါ်ကဗျာ` (Modern Poem): **520** · `လင်္ကာ` (Traditional Verse): **406** · `သီချင်း` (Song): **222**

### Character-Level Tokenization (`vocab=108`, `max_len=500`)

| Model | Accuracy | Loss | Parameters | Train Time | Inference Time |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Transformer** | **0.7435** | 0.6650 | 171,267 | 166.8 s | 0.92 s |
| CNN | 0.7348 | **0.5979** | 57,315 | **13.6 s** | **0.13 s** |
| LSTM | 0.6304 | 0.7980 | 137,603 | 296.3 s | 0.63 s |

### Syllable-Level Tokenization

| Model | Accuracy | Loss | Parameters | Train Time | Inference Time |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Transformer** | **0.8217** | 0.5971 | 517,763 | 166.4 s | 0.89 s |
| CNN | 0.8000 | **0.5276** | 403,811 | **10.5 s** | **0.13 s** |
| LSTM | 0.6783 | 0.6696 | 484,099 | 190.9 s | 0.75 s |

> **Key takeaway:** Switching from character-level to **Myanmar syllable-level tokenization** boosted Transformer accuracy by **+7.82 percentage points** (`74.35% → 82.17%`) and CNN accuracy by **+6.52 pp** (`73.48% → 80.00%`).

## Pipeline Architecture

```mermaid
flowchart LR
    PDF["Scanned Burmese
Poetry Books"] --> OCR["1. OCR Extraction
(1.OCR/ocr_text_extractor)"]
    OCR --> LLM["2. Gemini Post-Processing
(Gemini Prompt/GEMINIPrompt.md)"]
    LLM --> JSON["Structured JSON
(RawPoemJsonFromGemini/)"]
    JSON --> ED["3. Manual Curation
(PyQt5 Poem Editor)"]
    ED --> DL["4. DL Classification
(Char vs. Syllable:
LSTM / CNN / Transformer)"]
    DL --> RB["5. Rule-Based Analysis
(Rhyme Chains & Than Bauk)"]
```

## Repository Structure

```text
Burmese_Poem/
├── 1.OCR/ocr_text_extractor/            # Vendored OCR tool (based on PhilixTheExplorer/lexo)
├── Gemini Prompt/GEMINIPrompt.md        # Master prompt for OCR cleaning & JSON extraction
├── RawPoemJsonFromGemini/               # 19 Gemini-extracted Burmese poetry book JSON files
├── 3. Manual Poem_Editor/
│   └── poem_editor.py                   # PyQt5 + PyMuPDF side-by-side manual verification GUI
├── 4. PoemSource/                       # Source Excel dataset & reference JSON
├── 6. Rule_based/
│   ├── rhyme_chain_extractor.py         # Myanmar rime normalization & rhyme-scheme extractor
│   ├── RhymeChainExtraction.ipynb       # Rhyme-chain experiments
│   ├── ThanBouk.ipynb                   # Than Bauk (သံပေါက်) rule checker
│   └── Custom_tokenization_for_Poem.ipynb
├── burmese_poem_classifier_dl_Char_tokenizer.ipynb
├── burmese_poem_classifier_dl_with_Syllable_tokenizer.ipynb
├── Pipfile / Pipfile.lock
└── README.md
```

## Setup & Usage

```bash
git clone https://github.com/Phyo-Myat-Oo/Burmese_Poem.git
cd Burmese_Poem

pipenv install
pipenv shell
```

1. **Manual curation GUI:**
   ```bash
   python "3. Manual Poem_Editor/poem_editor.py"
   ```
2. **Train & compare classifiers:**
   Open `burmese_poem_classifier_dl_Char_tokenizer.ipynb` or `burmese_poem_classifier_dl_with_Syllable_tokenizer.ipynb` in Jupyter.
3. **Rule-based rhyme & prosody analysis:**
   See `6. Rule_based/rhyme_chain_extractor.py`, `RhymeChainExtraction.ipynb`, and `ThanBouk.ipynb`.

> **Note:** The vendored OCR utility (`1.OCR/ocr_text_extractor`) uses Google Cloud Vision OAuth and expects local `credentials.json` / `token.json` files (ignored by `.gitignore`).

## Design Trade-offs & Next Steps

- **Syllable vs. character tokenization:** Myanmar abugida script combines consonants, medials, and diacritics into syllables. Syllable-level units capture phonetic and rhyme boundaries far better than raw Unicode code points.
- **Data consolidation:** Move reusable preprocessing, tokenization, and training functions from the notebooks into a `src/` package with `pytest` tests for `rhyme_chain_extractor.py`.
- **Evaluation depth:** Add stratified author-level splits (to ensure zero author overlap between train and test), macro-F1 scores, and per-class confusion matrices.
- **Cleanup note:** Remove the older duplicate `Rule_based/` folder once verified against `6. Rule_based/`.

## Credits & Contact

- OCR extraction utility adapted from [ocr_text_extractor / lexo](https://github.com/PhilixTheExplorer/lexo) (MIT License).
- **Author:** Phyo Myat Oo — [LinkedIn](https://www.linkedin.com/in/phyo-myat-oo-8aa753317/) · `phyomyatoo.work.1999@gmail.com`
