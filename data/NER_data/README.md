# Domain-specific NER dataset

The NER component uses a small synthetic, English-language dataset designed for disaster-alert information extraction.

- Total sentences: 300
- Splits: 240 training, 30 validation, 30 test
- Format: token-level CSV (`sentence_id`, `token_id`, `token`, `tag`)
- Tagging scheme: BIO
- Entity types: `DISASTER`, `LOCATION`, `CASUALTY`, `INFRASTRUCTURE`, `AID_RESOURCE`, `ORG`

This dataset is synthetic and domain-aligned; it is not a direct extraction of CrisisMMD tweets. Results on this small dataset should not be interpreted as evidence of broad real-world generalization.
