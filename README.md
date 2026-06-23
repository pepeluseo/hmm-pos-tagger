# Hidden Markov Model POS Tagger

A Natural Language Processing project that implements a **Part-of-Speech (POS) tagger** using a **Hidden Markov Model (HMM)** with the `pomegranate` library. The project also includes a **Most Frequent Class (MFC)** baseline tagger to compare performance against the HMM-based approach.

This project was developed as part of the Udacity NLP curriculum and focuses on probabilistic sequence modeling, corpus statistics, and supervised POS tagging using the universal tagset.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Approach](#approach)
- [Implemented Components](#implemented-components)
- [Model Architecture](#model-architecture)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [How to Run](#how-to-run)
- [Evaluation Criteria](#evaluation-criteria)
- [Expected Results](#expected-results)
- [Technologies Used](#technologies-used)
- [Key Learnings](#key-learnings)
- [Submission Files](#submission-files)
- [Author](#author)

---

## Project Overview

Part-of-Speech tagging is the task of assigning a grammatical category to each word in a sentence, such as noun, verb, adjective, adverb, pronoun, determiner, conjunction, and punctuation.

In this project, a POS tagger is built using a **Hidden Markov Model**, where:

- Hidden states represent POS tags.
- Observations represent words.
- Emission probabilities model the likelihood of a word given a tag.
- Transition probabilities model the likelihood of moving from one tag to another.

The HMM tagger is compared against a simple baseline model: the **Most Frequent Class tagger**, which assigns each word the POS tag it was most frequently associated with in the training corpus.

---

## Objectives

The main goals of this project are:

1. Load and inspect a tagged text corpus.
2. Estimate frequency counts from the training data.
3. Implement a Most Frequent Class baseline tagger.
4. Implement unigram, bigram, start, and end tag counts.
5. Build a basic Hidden Markov Model using `pomegranate`.
6. Evaluate the HMM tagger against the baseline model.
7. Export the completed notebook as HTML for review.

---

## Dataset

The project uses a tagged text corpus provided by Udacity. The corpus contains sentences where each word is associated with a POS tag from the **universal tagset**.

The universal tagset includes 12 tag categories:

| Tag | Description |
| --- | --- |
| `NOUN` | Noun |
| `VERB` | Verb |
| `ADJ` | Adjective |
| `ADV` | Adverb |
| `PRON` | Pronoun |
| `DET` | Determiner |
| `ADP` | Adposition |
| `NUM` | Numeral |
| `CONJ` | Conjunction |
| `PRT` | Particle |
| `X` | Other |
| `.` | Punctuation |

---

## Approach

The project follows a structured probabilistic modeling workflow:

### 1. Emission Counts

The function `pair_counts()` calculates how many times each word appears with each tag.

Example:

```python
emission_counts["NOUN"]["time"]
```

This value represents how many times the word `time` was tagged as `NOUN` in the training corpus.

### 2. Most Frequent Class Baseline

A lookup table is built where each word is assigned its most frequently observed tag in the training data.

Example:

```python
mfc_table["time"] = "NOUN"
```

This baseline provides a simple benchmark for evaluating the HMM model.

### 3. Tag Counts

The following frequency counts are implemented:

- `unigram_counts()` — counts individual POS tags.
- `bigram_counts()` — counts pairs of consecutive POS tags.
- `starting_counts()` — counts tags that appear at the beginning of sentences.
- `ending_counts()` — counts tags that appear at the end of sentences.

### 4. Hidden Markov Model

The HMM is built using:

- States for each POS tag.
- Emission probabilities `P(word | tag)`.
- Transition probabilities `P(tag_i | tag_i-1)`.
- Start probabilities for sentence-initial tags.
- End probabilities for sentence-final tags.

The model is decoded using the Viterbi algorithm.

---

## Implemented Components

The following functions and components were completed:

```python
pair_counts()
unigram_counts()
bigram_counts()
starting_counts()
ending_counts()
basic_model
mfc_table
```

These implementations support the full POS tagging pipeline from raw corpus statistics to HMM-based sequence prediction.

---

## Model Architecture

The HMM network contains:

- 12 POS tag states.
- 12 transitions from the start state to tag states.
- 144 transitions between tag states.
- 12 transitions from tag states to the end state.

Total expected transitions:

```text
12 + 144 + 12 = 168 edges
```

Each state uses a discrete emission distribution over the observed vocabulary.

---

## Project Structure

A typical project structure is:

```text
Project-Part-of-Speech-Tagging/
│
├── HMM tagger.ipynb          # Main completed notebook
├── HMM tagger.html           # Exported HTML version of the notebook
├── HMM warmup (optional).ipynb
├── helpers.py
├── data/
├── tags-universal.txt
├── hmm-tagger.yaml
└── README.md
```

Depending on the environment, some auxiliary files may vary, but the required submission files are the completed notebook and its HTML export.

---

## Installation

### Option 1: Using the Udacity Workspace

The Udacity Workspace already includes the required files and environment. Open the notebook and run all cells.

### Option 2: Running Locally

Clone the project repository:

```bash
git clone https://github.com/udacity/Project-Part-of-Speech-Tagging.git
cd Project-Part-of-Speech-Tagging
```

Create the Conda environment using the provided YAML file:

```bash
conda env create -f hmm-tagger.yaml
conda activate hmm-tagger
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
HMM tagger.ipynb
```

---

## How to Run

1. Open the notebook:

   ```text
   HMM tagger.ipynb
   ```

2. Run all notebook cells from top to bottom.

3. Confirm that all assertions pass successfully.

4. Verify that the model evaluation cells show the expected accuracy values.

5. Export the notebook to HTML:

   ```bash
   jupyter nbconvert --to html "HMM tagger.ipynb"
   ```

6. Prepare the final submission ZIP containing:

   ```text
   HMM tagger.ipynb
   HMM tagger.html
   ```

---

## Evaluation Criteria

The project is evaluated according to the Udacity rubric. The submission should satisfy the following requirements:

### General Requirements

- The notebook includes all required code implementations.
- All cells have been executed and show output.
- The HTML export includes the executed notebook outputs.
- The original test assertions have not been modified.

### Baseline Tagger Requirements

- `pair_counts()` is correctly implemented.
- The emission counts include all 12 universal POS tags.
- The word `time` is the most common word tagged as `NOUN`.
- The MFC tagger passes all assertion checks.

### HMM Requirements

- `unigram_counts()` is correctly implemented.
- `bigram_counts()` is correctly implemented.
- `starting_counts()` is correctly implemented.
- `ending_counts()` is correctly implemented.
- The HMM topology contains the expected 168 edges.
- The HMM tagger passes all assertion checks.

---

## Expected Results

The rubric expects the following minimum performance:

| Model | Training Accuracy | Testing Accuracy |
| --- | ---: | ---: |
| Most Frequent Class Tagger | > 95.5% | > 93.0% |
| Hidden Markov Model Tagger | > 97.0% | > 95.5% |

The HMM model should outperform the MFC baseline because it uses contextual information from neighboring POS tags through transition probabilities.

---

## Technologies Used

- Python
- Jupyter Notebook
- Pomegranate
- NumPy
- Pandas
- Hidden Markov Models
- Viterbi Decoding
- Natural Language Processing
- Universal POS Tagset

---

## Key Learnings

This project demonstrates how probabilistic sequence models can be applied to Natural Language Processing tasks. The main takeaways include:

- How to calculate corpus-level frequency statistics.
- How baseline models can be used for comparison.
- How emission and transition probabilities are estimated from training data.
- How Hidden Markov Models represent sequential dependencies.
- How the Viterbi algorithm is used to infer the most likely hidden tag sequence.
- Why context-aware models generally perform better than simple lookup-based models.

---

## Submission Files

The final Udacity submission should include:

```text
HMM tagger.ipynb
HMM tagger.html
```

These files should be compressed into a ZIP archive before submission if not submitting directly through the Udacity Workspace.

---

## Author

**Jose Luis Lazaro Contreras**  
System Developer Associate  
Málaga, Spain

---

## Acknowledgements

This project is based on the Udacity Part-of-Speech Tagging project and uses the `pomegranate` library to build the Hidden Markov Model.
