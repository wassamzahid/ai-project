# AI Use Disclosure

I used **Gemini 4** (Antigravity AI coding assistant) for structuring notebook workflows, implementing scikit-learn `ColumnTransformer` and PyTorch sequence-to-sequence boilerplate, writing Matplotlib/Seaborn visualisation scripts, hyperparameter grid scaffolding, and formatting the two-page double-column IEEE-style reports.

The following parts were generated or substantially assisted by AI:
- **Executed Jupyter Notebooks (`A1`–`A3`, `B1`–`B3`, `C1`, `C3`):** cell structure, preprocessing pipelines, PyTorch model definitions, evaluation loops, and plotting scripts.
- **Reports (`report/*.pdf` and `report/source/*.tex` for `A1`–`A3`, `B1`–`B3`, `C1`, `C3`):** HTML/CSS/LaTeX double-column report layout and drafting/polishing of prose based on the executed notebook outputs.

I verified this content by executing every notebook end-to-end from top to bottom on the actual datasets, inspecting saved outputs and figures, checking all metrics against `scikit-learn`, `lightgbm`, `sacrebleu`, `rouge-score`, and `nltk` library documentation, and manually auditing model predictions and error examples.

All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.
