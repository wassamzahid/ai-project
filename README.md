# AI-101 Machine Learning Assignment — Three Data Modalities (Fall 2026)

| Field | Details |
| :--- | :--- |
| **Student Name** | Muhammad Wassam Zahid |
| **Roll Number** | `70177917` |
| **Course** | AI-101 Introduction to Artificial Intelligence (Fall 2026) |
| **Instructor** | Dr. Muhammad Awais, AI Architect — Dept. of Intelligent Systems, The University of Lahore |
| **Repository** | https://github.com/wassamzahid/ai-project |
| **Graded Tasks (1 per pool)** | `A2`, `B1`, `C3` |
| **Completed Bonus Tasks** | `A1`, `A3`, `B2`, `B3`, `C1` *(C2 pending GPU run)* |

---

## Task Index & Deliverables

### Pool A — Numerical Data
| ID | Task | Dataset | Notebook | Report PDF |
| :--- | :--- | :--- | :--- | :--- |
| **A1** *(Bonus)* | Breast Cancer Diagnosis | UCI Breast Cancer Wisconsin (Diagnostic) | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70177917_A1_Report.pdf](A1_Breast_Cancer/report/70177917_A1_Report.pdf) |
| **A2** *(Graded)* | Concrete Compressive Strength | UCI Concrete Compressive Strength (ID 165) | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177917_A2_Report.pdf](A2_Concrete_Strength/report/70177917_A2_Report.pdf) |
| **A3** *(Bonus)* | Dry Bean Variety Recognition | UCI Dry Bean Dataset (ID 602) | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70177917_A3_Report.pdf](A3_Dry_Bean/report/70177917_A3_Report.pdf) |

### Pool B — Mixed (Numerical + Text) Data
| ID | Task | Dataset | Notebook | Report PDF |
| :--- | :--- | :--- | :--- | :--- |
| **B1** *(Graded)* | Fraudulent Job Postings | Kaggle EMSCAD (`shivamb/real-or-fake-fake-jobposting-prediction`) | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177917_B1_Report.pdf](B1_Fake_Job_Postings/report/70177917_B1_Report.pdf) |
| **B2** *(Bonus)* | Wine Critic Score Prediction | Kaggle WineEnthusiast (`zynicide/wine-reviews`) | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70177917_B2_Report.pdf](B2_Wine_Reviews/report/70177917_B2_Report.pdf) |
| **B3** *(Bonus)* | Clothing Review Star Ratings | Kaggle Women's E-Commerce Clothing Reviews | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70177917_B3_Report.pdf](B3_Clothing_Reviews/report/70177917_B3_Report.pdf) |

### Pool C — Unstructured Sequence-to-Sequence
| ID | Task | Dataset | Notebook | Report PDF |
| :--- | :--- | :--- | :--- | :--- |
| **C1** *(Bonus)* | English → Urdu Neural MT | Hugging Face `humarin/english-to-urdu-parallel-corpus` | [C1_notebook.ipynb](C1_English_Urdu_MT/C1_notebook.ipynb) | [70177917_C1_Report.pdf](C1_English_Urdu_MT/report/70177917_C1_Report.pdf) |
| **C2** *(Pending)* | Abstractive News Summarisation | Hugging Face `EdinburghNLP/xsum` | *Pending GPU execution* | *Pending* |
| **C3** *(Graded)* | Image Captioning (CNN + LSTM) | Kaggle Flickr8k (`adityajn105/flickr8k`) | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177917_C3_Report.pdf](C3_Image_Captioning/report/70177917_C3_Report.pdf) |

---

## How to Run
1. Install dependencies (Python 3.11+):
   ```bash
   pip install -r requirements.txt
   ```
2. Download datasets for Pool B and C3 following the instructions in each task's `data/README.md` (Pool A and C1/C2 load automatically via `scikit-learn`, `ucimlrepo`, and Hugging Face `datasets`).
3. Run any notebook top-to-bottom (`jupyter execute <TaskFolder>/<ID>_notebook.ipynb`). All random seeds are fixed (`RANDOM_STATE = 42`) and all preprocessing/scaling/vectorisation/tokenisation steps are fitted exclusively on the training split.
4. See [AI_DISCLOSURE.md](AI_DISCLOSURE.md) for the complete AI tool disclosure statement.
