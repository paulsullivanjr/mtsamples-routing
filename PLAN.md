# Plan

Classify medical transcription notes by specialty, end to end.

## 1. Data
- [x] Load and explore `mtsamples.csv`
- [x] Clean: drop missing transcriptions, document types + Surgery, notes filed under more than one specialty, duplicates; keep specialties with 50+ notes (1,304 notes, 9 specialties)
- [x] Stratified train/test split (80/20, `random_state=42`)

## 2. Baselines
- [x] Dumb baseline: most-frequent class, macro F1
- [x] TF-IDF + logistic regression: macro F1, per-class report, confusion matrix
- [x] Error analysis: confused specialty pairs, read misrouted notes

## 3. Transformer
- [x] Fine-tune a pretrained transformer on the same split (Bio_ClinicalBERT, `02_transformer.ipynb`)
- [x] Compare against the TF-IDF baseline: macro F1 0.902 vs 0.856
- [x] Save the model: `models/bioclinicalbert-final`

## 4. Phoenix demo (`~/projects/routing_demo`)
- [ ] Export the model
- [ ] Serve it with Bumblebee
- [ ] Simple UI: paste a note → predicted specialty + confidence
- [ ] Sample-notes dropdown, a CHIEF COMPLAINT / HPI / ASSESSMENT template, and a low-confidence "needs human review" flag (short notes are out of distribution)

## Writing
- [x] LinkedIn post #1: data cleaning
- [ ] Blog post per stage (see `BLOG_LOG.md`)
