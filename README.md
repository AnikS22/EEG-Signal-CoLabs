<div align="center">

# 🧠 Feeling the Frequency

**Decoding what someone is doing from a single-electrode EEG headset and a smartwatch: per-subject machine learning on brain signals and wrist motion.**

<img src="docs/validation_accuracy_31_subjects.png" width="820" alt="Bar chart: Random Forest validation accuracy for each of 31 subjects, mean 85.5%, chance 25%">

*One Random Forest per person, four activities, 31 subjects. Mean validation accuracy **85.5%** against a 25% chance baseline.*

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)
![EEG](https://img.shields.io/badge/signal-EEG_+_IMU-7aa2f7?style=flat-square)
![Science Fair](https://img.shields.io/badge/🔬_Science_Fair-project-9ece6a?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

---

## 💡 The question

Consumer EEG headsets like the single-electrode NeuroSky are cheap and easy to wear. I wanted to know what you can actually decode from one, paired with a smartwatch. Using the public **BS-HMS** dataset, I trained a separate classifier for every subject to tell apart four things they did while wearing both devices:

| | Activity | What the subject did |
|---|---|---|
| 😊 | `Activity_One` | Watch a video chosen as **happy** |
| ⌨️ | `Activity_Two` | **Type** answers about that video |
| 😢 | `Activity_Three` | Watch a video chosen as **sad** |
| ⌨️ | `Activity_Four` | **Type** answers about that video |

## ✨ Highlights

| | |
|---|---|
| 👥 **31 subjects, one model each** | A full train / tune / evaluate pipeline repeated per person, 32 notebooks in all |
| 🎯 **85.5% mean accuracy** | Random Forest validation accuracy, median 85.4%, range 74.9% to 94.2%. Chance is 25% |
| 🥇 **Best subject: 94.2%** | Subject 01, on a 5,574-row validation split |
| 🌲 **Model comparison** | KNN (79.8%) vs Random Forest (88.2%) vs MLP on subject 07; Random Forest won |
| 🔧 **Hyperparameter sweeps** | 70 Random Forest configurations per subject (depth 1–7 × 10–100 trees) |
| 🧪 **Held-out test** | Saved models re-scored on an untouched test split for 9 subjects: about 85% to 94% |

## ⚙️ Pipeline

```mermaid
flowchart LR
    A["🧠 NeuroSky EEG<br/>(1 channel)"] --> C
    B["⌚ Smartwatch<br/>accel + gyro (x,y,z)"] --> C
    C["7 features per row"] --> D["Merge sessions +<br/>activities per subject"]
    D --> E["Split 80 / 10 / 10<br/>train · val · test"]
    E --> F["Compare KNN · RF · MLP"]
    F --> G["Sweep RF depth × trees"]
    G --> H["Best model per subject"]
    H --> I["📊 Test split + plots"]
```

| Step | Notebook |
|---|---|
| 1. Merge one subject's two sessions and four activities, split 80/10/10 | `notebooks/01_load_and_split_subject.ipynb` |
| 2. KNN vs Random Forest vs MLP on subject 07 | `notebooks/02_compare_knn_rf_mlp_subject07.ipynb` |
| 3. Random Forest sweep and best model, per subject | `notebooks/per_subject/subject_NN_random_forest.ipynb` |
| 4. Score saved models on the test split | `notebooks/04_test_subject01.ipynb`, `04_test_subject32.ipynb` |
| 5. Plot accuracy by subject | `notebooks/05_plot_accuracy_by_subject.ipynb` |

## 📊 Results

<table>
<tr>
<td width="50%" align="center">
<img src="docs/subject01_confusion_matrix.png" width="340" alt="Confusion matrix for subject 01">
<br><sub><b>Subject 01 confusion matrix (94.2%).</b> Happy and sad video-watching are almost never confused; most errors are between the two typing activities.</sub>
</td>
<td width="50%" align="center">
<img src="docs/test_accuracy_9_subjects.png" width="340" alt="Test accuracy for 9 subjects">
<br><sub><b>Held-out test accuracy, 9 subjects.</b> About 85% to 94%.</sub>
</td>
</tr>
<tr>
<td colspan="2" align="center">
<img src="docs/subject01_rf_depth_sweep.png" width="600" alt="Random Forest accuracy vs number of trees for depths 1 to 7">
<br><sub><b>Hyperparameter sweep, subject 01.</b> Depth drives accuracy; tree count barely matters.</sub>
</td>
</tr>
</table>

## 📦 Data

**BS-HMS** (Brain Signals and the corresponding Hand Movement Signals), from Shukla et al. at Syracuse University and the University of Wyoming. NeuroSky subset: 32 volunteers, two sessions each, four activities per session. Each row pairs one NeuroSky EEG reading with smartwatch accelerometer and gyroscope readings (7 features). The data lives on Google Drive and is not in this repo; subjects appear only by the dataset's numeric IDs.

## 🚀 Run it

1. Open a notebook in Google Colab and mount your Drive.
2. Change the paths at the top to your copy of the dataset.
3. Run `01_load_and_split_subject.ipynb` once per subject (set `SOURCE_PATH` to that user's folder), then that subject's training notebook.

## ⚠️ Limitations

What I'd fix before trusting these numbers outside a science fair:

- **Shuffled split.** Rows are shuffled before splitting, so train and test rows come from the same minutes of recording, which inflates accuracy. A session-based split (train on Session I, test on Session II) was not run.
- **Motion vs EEG.** Six of the seven features are wrist motion, and typing vs watching is easy to read from a smartwatch. There is no EEG-only run, so it's unclear how much the brain signal contributes.
- **Per-subject only.** Nothing here tests transfer to a new person.
- **Sweep ceiling.** The depth sweep stopped at 7 while accuracy was still rising.
- **Notebook issues.** `subject_29` loads subject 23's CSVs by mistake; `subject_26` has no saved output.
- **Poster number.** My 2025 poster reported 89% for Random Forest; I can't reproduce that exact figure from the outputs saved here.

## 📄 Credits

Anik Sahai, 2024. Dataset: BS-HMS by D. Shukla, S. Chen, Y. Lu, P. P. Kundu, R. Malapati, S. Poudel, Z. Jin and V. V. Phoha; see its documentation for terms and citation. MIT licensed, see [LICENSE](LICENSE).
