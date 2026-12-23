# Model and system card

## Intended use

An academic prototype for experimenting with multimodal analysis of crisis-related social-media posts. Given tweet text and an optional associated image, the system enriches text with an image caption, extracts crisis-related entities, estimates damage severity, and formats an alert.

It is intended for coursework, demonstration and further research. It is **not** a validated emergency-response product and must not be used to make operational decisions during disasters.

## Components

### Image captioning

- Model: `Salesforce/blip-image-captioning-base`
- Library: Hugging Face Transformers
- Purpose: produce a textual description of an input image.

### Named Entity Recognition

- Architecture: word embeddings + character-level CNN features + a two-layer bidirectional LSTM.
- Character CNN kernel sizes: 2, 3 and 4.
- Tagging: BIO sequence labels for disaster-related entities.
- Training data: a 300-sentence synthetic, domain-aligned dataset included under `data/NER_data/`.
- A trained NER checkpoint and its vocabulary/tag mappings are included under `models/ner/`.

### Damage-severity classification

- Base model: `distilbert-base-uncased`
- Task: three-class sequence classification.
- Labels: `0 = little or no damage`, `1 = mild damage`, `2 = severe damage`.
- Input: tweet text enriched with a filtered BLIP caption.
- The fine-tuned classifier checkpoint is not included in this repository; it is produced by `src/train_sa_transformer.py` after the required data and images are placed locally.

### Alert generation

The pipeline combines the extracted entities, the damage class and the original post/caption into a template-based alert. The current alert templates in `src/alert_generator.py` contain Spanish text.

## Evaluation

The repository provides scripts for entity-level NER evaluation and damage-classification evaluation. The latter reports accuracy, macro-F1, a confusion matrix and a classification report. No benchmark score is advertised here because model results depend on the exact locally supplied dataset split and checkpoint.

## Limitations

- The NER dataset is small and synthetic.
- Social-media posts may be noisy, ambiguous, incomplete or misleading.
- Image captions can omit relevant damage details or describe irrelevant content.
- Combining a caption with a tweet can introduce errors when the image and text are weakly related.
- Damage classification is a three-class prediction, not a calibrated measure of physical damage.
- The system has not been validated for real-time emergency operations or field deployment.
