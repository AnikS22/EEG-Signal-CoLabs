# Feeling the Frequency

Per-subject classifiers that tell apart four recording activities (watching a happy video, writing about it, watching a sad video, writing about it) in the BS-HMS EEG dataset. Google Colab notebooks, scikit-learn, 2024.

<img src="docs/subject01_confusion_matrix.png" width="360" alt="Random Forest confusion matrix for subject 01, four activities">

*Subject 01, Random Forest, validation split (5,574 rows): 94.2% accuracy. Happy-video and sad-video rows (Activity One and Three) are almost never confused; most errors are between the two writing activities.*

## Data

BS-HMS (Brain Signals and the corresponding Hand Movement Signals; Shukla et al., Syracuse University and University of Wyoming), NeuroSky subset: 32 volunteers, two sessions each, four activities per session. Each row combines one NeuroSky single-channel EEG reading (`Value`) with smartwatch accelerometer and gyroscope readings (x, y, z each), so a model sees 7 features. The notebooks read the data from a Google Drive copy; it is not in this repo. Subjects appear only by the dataset's numeric IDs (User01 to User32).

The four labels:

| Label | Activity |
|---|---|
| Activity_One | watch a video chosen as happy |
| Activity_Two | type answers to questions about that video |
| Activity_Three | watch a video chosen as sad |
| Activity_Four | type answers to questions about that video |

## Method

1. For one subject, concatenate both sessions and all four activities, shuffle the rows, and split 80/10/10 into train, validation and test (`01_load_and_split_subject.ipynb`).
2. On subject 07, compare KNN, Random Forest and an MLP (`02_compare_knn_rf_mlp_subject07.ipynb`). KNN reached 79.8% and Random Forest 88.2% on the validation split; the MLP run has no saved output.
3. For each subject, sweep Random Forest depth (1 to 7) and tree count (10 to 100), keep the best, and save it (`per_subject/`).
4. Score saved models on the held-out test split (`04_test_*.ipynb`) and plot test accuracy by subject (`05_plot_accuracy_by_subject.ipynb`).

## Results

Random Forest, validation accuracy, one model per subject, 31 subjects with saved output: mean 85.5%, median 85.4%, range 74.9% (subject 11) to 94.2% (subject 01). Chance is about 25%.

Test-split accuracy was saved for 9 subjects and falls between about 85% and 94% (`docs/test_accuracy_9_subjects.png`). My 2025 science-fair poster reported 89% for Random Forest; I can't reproduce that exact figure from the outputs saved here.

Caveats I would fix before trusting these numbers:

- Rows are shuffled before splitting, so train and test rows come from the same few minutes of recording, one sample apart. That inflates accuracy. A split by session (train on Session I, test on Session II) is the honest test and was not run.
- Six of the seven features are wrist motion. Typing versus watching is easy to read from the smartwatch, so much of the accuracy likely comes from motion, not EEG. There is no EEG-only run.
- The depth sweep stopped at 7 and accuracy was still rising there (`docs/subject01_rf_depth_sweep.png`).
- Notebook `subject_29` loads subject 23's CSVs by mistake, and `subject_26` has no saved output.
- Models are per subject. Nothing here tests whether a model transfers to a new person.

## Running

Open a notebook in Google Colab, mount your Drive, and change the paths at the top to your copy of the dataset. Run `01_load_and_split_subject.ipynb` once per subject first (set `SOURCE_PATH` to that user's folder), then the training notebook.

## Layout

| Path | What it is |
|---|---|
| `notebooks/01_load_and_split_subject.ipynb` | merge one subject's sessions and activities, split 80/10/10 |
| `notebooks/02_compare_knn_rf_mlp_subject07.ipynb` | KNN vs Random Forest vs MLP on one subject |
| `notebooks/per_subject/subject_NN_random_forest.ipynb` | Random Forest sweep and best model for subject NN |
| `notebooks/04_test_subject01.ipynb`, `04_test_subject32.ipynb` | saved model on the test split |
| `notebooks/05_plot_accuracy_by_subject.ipynb` | test accuracy bar chart |
| `docs/` | figures pulled from the notebook outputs |

## Credits

Anik Sahai, 2024. Dataset: BS-HMS by D. Shukla, S. Chen, Y. Lu, P. P. Kundu, R. Malapati, S. Poudel, Z. Jin and V. V. Phoha; see the dataset documentation for its terms and citation. MIT licensed, see [LICENSE](LICENSE).
