# Damage-assessment data

This project expects the following local files in this directory:

- `crisismmd_damage_train.csv`
- `crisismmd_damage_dev.csv`
- `crisismmd_damage_test.csv`

The CSV files are prepared from the CrisisMMD damage-assessment task. They must contain the columns used by the training pipeline, including `tweet_text`, `image_path`, and `label`.

The original images referenced by the CSVs must be available under `images/train/`, `images/dev/`, and `images/test/` (or at the paths recorded in the CSV files).

**Dataset files are not included in this repository.** Obtain CrisisMMD from its official source and follow its current terms, attribution and non-commercial/share-alike requirements. Do not upload the images or tweet data to this repository unless you have confirmed that redistribution is permitted.

The `caption_cache.json` file is generated locally by the pipeline and should not be committed.
