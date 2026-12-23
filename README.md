# Multimodal Disaster Alert Pipeline

**A collaborative academic project in Natural Language Processing, Deep Learning and multimodal AI.**

The project explores how social-media text and associated images can be combined to extract crisis-related information and produce a structured disaster alert. Given a tweet and an optional image, the pipeline generates an image caption, enriches the text, extracts named entities, predicts a damage-severity category and assembles a final alert.

<p align="center">
  <img src="docs/architecture.svg" alt="Architecture of the multimodal disaster alert pipeline" width="100%" />
</p>

## Project overview

The system combines four components:

1. **Image captioning:** BLIP generates a natural-language description of the associated image.
2. **Text enrichment:** the original post is combined with a filtered image caption to add visual context.
3. **Parallel text analysis:** a custom NER model extracts crisis-related entities, while a DistilBERT classifier estimates damage severity.
4. **Alert generation:** entity predictions and the severity category are assembled into a template-based alert.

This repository documents the original three-class pipeline developed for the collaborative academic project.

## Models and methods

| Component | Method | Purpose |
|---|---|---|
| Image captioning | `Salesforce/blip-image-captioning-base` | Convert an image into a textual caption. |
| Named Entity Recognition | Word embeddings + character CNN + two-layer BiLSTM | Identify disaster-related entities using BIO tagging. |
| Damage assessment | `distilbert-base-uncased` fine-tuned for 3-class classification | Predict little/no, mild or severe damage from caption-enriched text. |
| Alert generation | Rule-based/template-based formatting | Combine entities, severity and source context into an alert. |

### NER architecture

The custom sequence tagger combines learned word embeddings with character-level features extracted by 1D convolutional filters (kernel sizes 2, 3 and 4). A two-layer bidirectional LSTM models context across the token sequence, and a linear layer predicts BIO tags.

The included NER dataset contains 300 synthetic, domain-aligned sentences. It is not a direct extraction of CrisisMMD data; see `data/NER_data/README.md`.

### Damage-severity classification

The main training script fine-tunes `distilbert-base-uncased` for three classes using tweet text enriched with filtered BLIP captions:

- `0` — little or no damage
- `1` — mild damage
- `2` — severe damage

The fine-tuned DistilBERT checkpoint is created locally during training and is not included in this repository snapshot.

## Repository structure

```text
.
├── data/
│   ├── NER_data/          # Synthetic domain-specific NER splits
│   └── SA_data/           # Add the local CrisisMMD-derived CSV splits
├── docs/
│   ├── architecture.svg   # Project architecture diagram
│   └── MODEL_CARD.md      # Intended use, methods and limitations
├── images/                # Add locally obtained image splits
├── models/
│   └── ner/               # Trained NER checkpoint and mappings
├── notebooks/
│   └── preprocessing.ipynb
├── src/                   # Training, inference, evaluation and pipeline code
├── CITATION.md
├── CONTRIBUTORS.md
├── requirements.txt
└── README.md
```

## Getting started

### Requirements

- Python 3.10 or later (Python 3.11 is recommended).
- A CPU or CUDA-compatible GPU. Training the transformer model is substantially faster with a supported GPU.
- The local data files described below.

### 1. Clone the repository

```bash
git clone https://github.com/alvarorome/multimodal-disaster-alert-pipeline.git
cd multimodal-disaster-alert-pipeline
```

### 2. Create an environment and install dependencies

```bash
python -m venv .venv
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the project dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

For GPU training, install the PyTorch build that matches your CUDA setup, following the [official PyTorch installation selector](https://pytorch.org/get-started/locally/).

## Data setup

The repository intentionally does not redistribute the CrisisMMD tweets, images or the team-prepared damage CSV splits. The upstream dataset is available from the [official CrisisNLP resource](https://crisisnlp.qcri.org/crisismmd.html) and its [Hugging Face dataset card](https://huggingface.co/datasets/QCRI/CrisisMMD). Review the dataset terms and provide the required attribution before downloading or using it. See `CITATION.md` and `data/SA_data/README.md`.

Place the locally prepared CSV splits in `data/SA_data/` with these exact names:

```text
data/SA_data/
├── crisismmd_damage_train.csv
├── crisismmd_damage_dev.csv
└── crisismmd_damage_test.csv
```

To recreate the balanced CSV splits from the upstream Hugging Face dataset, run the included preparation script after installing the dependencies:

```bash
python src/build_crisismmd_damage_subset.py
```

The script creates the three CSV files, but it does not download the image files. The damage CSVs must contain the columns used by the training scripts, including `tweet_text`, `image_path` and `label`. Image paths must resolve to local files. The expected image folders are:

```text
images/
├── train/
├── dev/
└── test/
```

The caption cache is generated automatically at `data/SA_data/caption_cache.json` and is excluded from Git.

## Train and evaluate

### Train the NER model

The synthetic NER train/dev/test files are included in `data/NER_data/`.

```bash
python src/train_ner.py
```

The script saves the trained weights and vocabulary/tag mappings under `models/ner/`.

Evaluate the saved NER model:

```bash
python src/evaluate_ner_metrics.py --split test
```

### Train the damage-severity classifier

After preparing the CrisisMMD-derived CSV files and local images:

```bash
python src/train_sa_transformer.py
```

The script fine-tunes DistilBERT, uses BLIP captions to enrich the text inputs, evaluates validation/test performance and saves the model and tokenizer under `models/sa_transformer/`.

Evaluate the trained classifier:

```bash
python src/evaluate_sa_metrics.py --split test
```

The evaluation script reports accuracy, macro-F1, a confusion matrix and a classification report.

## Run predictions

### Full multimodal pipeline

The current `src/main.py` example reads a row from the test split and resolves its corresponding local image path. After setting up the data and training the damage classifier, run:

```bash
python src/main.py
```

The sample row and caption prompt are configured in the `__main__` block of `src/main.py`.

### NER on standalone text

```bash
python src/predict_ner.py --text "Flooding damaged roads near Houston after the storm."
```

### Damage classification on text and an optional caption

```bash
python src/predict_sa_transformer.py \
  "Flooding damaged several homes in Houston" \
  --caption "flood water covering a residential street"
```

The standalone damage-classification command requires the fine-tuned model under `models/sa_transformer/`.

## Evaluation and reproducibility

Training and evaluation scripts set random seeds where implemented and save model artifacts/configuration locally. For reproducible experiments, record the Python version, dependency versions, data split, model checkpoint and hardware used for each run. Do not compare scores across different splits or model variants without documenting those differences.

## Limitations and responsible use

- The NER training set is small and synthetic.
- Image captions may miss or misinterpret critical visual details.
- Social-media posts can be noisy, incomplete, unverified or unrelated to the attached image.
- The damage classifier predicts one of three dataset categories; its output is not a calibrated engineering assessment of structural damage.
- The generated alert is a research prototype and is not validated for operational emergency response.
- Model predictions should not be used as the sole basis for humanitarian, emergency or public-safety decisions.

Further technical details and limitations are documented in [`docs/MODEL_CARD.md`](docs/MODEL_CARD.md).

## Contributors

This is a collaborative academic project developed by four team members. See [`CONTRIBUTORS.md`](CONTRIBUTORS.md) for the contributors and their GitHub profiles.

## License and reuse

No open-source license is currently assigned to this repository. The project was developed collaboratively, so reuse or relicensing of the project code should be agreed with all contributors. Third-party datasets and pretrained models remain subject to their own terms and licenses.
