# Decision-Support Assistant: Second Reading of Breast Tumor Cases
 
A pathology laboratory wants an assistant that helps decide, for each case, whether a breast tumor is **malignant** or **benign**, and that hands the case to a human whenever it is not sure enough.
 
## Core idea
 
Not all errors are equal. Costs are expressed in units, where one human review costs 1:
 
| | decided malignant | decided benign |
|---|---|---|
| **truly malignant** | 0 | **30** (missed tumor) |
| **truly benign** | **2** (unneeded biopsy) | 0 |
 
Models are chosen and judged on their **cost**, not only on their accuracy. For each case, the assistant picks the class with the lowest expected cost, or hands the case to a human if even that cost exceeds the price of a review.
 
## Main results (N = 6, test set of 92 cases)
 
| Strategy | Total cost |
|---|---|
| Always "benign" | 1020 |
| Everything to a human | 92 |
| Model alone (SVM, C = 10) | 22 |
| **Assistant (model + human)** | **16** |
 
- **82.6%** saving compared with "everything to a human".
- 12 of 92 cases (13%) sent to a human, and 2 errors made without one (two false alarms, no missed tumor).
- A human review stops being worth it above about 1.9 units.
 
## Repository contents
 
| File | Role |
|---|---|
| `Notebook.ipynb` | Full notebook, steps 0 to 7 |
| `outils_mini_projet.py` | Provided helper functions: data loading, cost matrix, `decider`, `bilan`, etc. |
| `requirements.txt` | Required libraries |
| `data/` | Data for the other subjects (subject 1 uses the dataset built into scikit-learn) |
 
## The steps
 
0. Frame the mission (decision, two kinds of errors, costs)
1. Understand the data and the cost without any machine
2. Prepare the cases (missing values, scaling, `Pipeline`)
3. Choose the decision engine (KNN, tree, SVM, tuned on cost)
4. Decide at minimum cost with a human in the loop
5. Explain the decisions (tree of depth 4 at most)
6. Find profiles of cases (PCA and K-means)
7. Prototype `assistant(dossier)` and data degradation test
 
## Running the project
 
```bash
pip install -r requirements.txt
jupyter notebook NOM_Prenom_N_Notebook.ipynb
```
 
Then use **Restart & Run All**. The notebook runs from top to bottom without errors and reproduces the figures of the note. Reproducibility relies on `N = 6`, the seed used everywhere.
 
## Data
 
The Wisconsin Breast Cancer dataset (569 cases, 30 measurements computed from images of cell samples), provided by scikit-learn. The `personnaliser` function keeps 80% of the rows, removes 6 columns, and deletes 8% of the values in two columns (`worst radius`, `mean texture`) to create missing values to handle.
 
 