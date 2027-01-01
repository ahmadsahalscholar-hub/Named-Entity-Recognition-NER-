# Named Entity Recognition (NER) Using NLTK

This project demonstrates **Named Entity Recognition (NER)** and syntactic chunking on unstructured English text using Python's **Natural Language Toolkit (NLTK)**. By combining word tokenization, Part-of-Speech (POS) tagging, and named entity chunking, the notebook identifies and categorizes real-world entities—such as people (`PERSON`) and geopolitical locations (`GPE`)—and renders the resulting parse tree visually.

---

## 📂 Repository Structure

* `Named_Entity_Recognition(NER).ipynb` — Main Jupyter Notebook containing word tokenization, POS tagging, Penn Treebank tagset exploration, named entity chunking (`ne_chunk`), and SVG syntax tree visualization.
* `README.md` — Project documentation.

---

## ⚙️ NLP Workflow Pipeline

1. **Setup & NLTK Resource Downloads**
   * Importing `nltk` and downloading required corpora and taggers (`punkt`, `punkt_tab`, `averaged_perceptron_tagger_eng`, `maxent_ne_chunker`, `maxent_ne_chunker_tab`, `words`, and `tagsets_json`).
2. **Word Tokenisation (`nltk.word_tokenize`)**
   * Splitting raw input sentences into discrete word and punctuation tokens while preserving abbreviations (e.g., `'E.'`) and hyphenated words (e.g., `'African-Americans'`).
3. **Part-of-Speech (POS) Tagging (`nltk.pos_tag`)**
   * Assigning grammatical tags (such as `NNP`, `NN`, `VBD`, `DT`, `IN`, `JJ`, `RB`) to each token and inspecting Penn Treebank tag definitions via `nltk.help.upenn_tagset()`.
4. **Named Entity Chunking (`nltk.ne_chunk`)**
   * Grouping tagged tokens into structured syntactic trees (`nltk.Tree`) to extract named entities.
5. **Syntax Tree Visualization (`svgling`)**
   * Rendering the chunked `nltk.Tree` diagram directly inside Jupyter/Colab notebooks using `svgling` and IPython HTML formatting for clear dark-mode readability.

---

## 🔍 Sample Processing Output

### 1. Word Tokenisation (`nltk.word_tokenize(sentence)`)
* **Input Snippet:**
  > *"WASHINGTON -- In the wake of a string of abuses by New York police officers in the 1990s, Loretta E. Lynch, the top federal prosecutor in Brooklyn..."*
* **Tokenized Output Snippet:**
  ```python
  ['WASHINGTON', '--', 'In', 'the', 'wake', 'of', 'a', 'string', 'of', 'abuses', 'by', 'New', 'York', 'police', 'officers', 'in', 'the', '1990s', ',', 'Loretta', 'E.', 'Lynch', ',', 'the', 'top', 'federal', 'prosecutor', 'in', 'Brooklyn', ...]
  ```

### 2. Named Entity Recognition (`nltk.ne_chunk`)

| Extracted Entity | Entity Label | Description |
| :--- | :---: | :--- |
| **WASHINGTON** | `GPE` | Geo-Political Entity |
| **New York** | `GPE` | Geo-Political Entity |
| **Loretta E. Lynch** | `PERSON` | Person Name |
| **Brooklyn** | `GPE` | Geo-Political Entity |

---

## 🚀 How to Run the Project

1. Clone this repository:
   ```bash
   git clone https://github.com/ahmadsahalscholar-hub/Named-Entity-Recognition-NER-
   ```
2. Install the required Python libraries:
   ```bash
   pip install nltk svgling ipython
   ```
3. Download the required NLTK data packages inside Python/Colab:
   ```python
   import nltk
   nltk.download([
       'punkt',
       'punkt_tab',
       'averaged_perceptron_tagger_eng',
       'maxent_ne_chunker',
       'maxent_ne_chunker_tab',
       'words',
       'tagsets_json'
   ])
   ```
4. Open and run all cells in `Named_Entity_Recognition(NER).ipynb` using Jupyter Notebook or Google Colab.
