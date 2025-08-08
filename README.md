# Temporal Multi-class Classification – PLAsTiCC Dataset 🪐📈

This project tackles a **multi-class classification** problem using time-series data from the **PLAsTiCC (Photometric LSST Astronomical Time-series Classification Challenge)**. The task involves predicting the class of astronomical objects based on their light curve measurements over time.

---

## 📌 Project Overview

The notebook performs:
- Exploratory Data Analysis (EDA)
- Grouping of flux time-series per object
- Feature extraction (mean flux, std, skew, etc.)
- Label merging for better interpretability
- Model training using **LightGBM**
- Evaluation using macro F1-score and confusion matrix

This is a simplified pipeline ideal for learning or prototyping a solution for time-series classification on astronomical data.

---

## 📁 Dataset Source

The dataset was obtained from the **Kaggle PLAsTiCC–2018 competition** (Photometric LSST Astronomical Time-series Classification Challenge):  
🔗 https://www.kaggle.com/c/PLAsTiCC-2018/data

Although the original competition is no longer open to new submissions, the data files were available during the competition period (September 28, 2018 – December 17, 2018).  
Also see: [PLAsTiCC Paper on arXiv](https://arxiv.org/abs/1810.00001)

Expected input files:
- `training_set.csv`: time-series measurements (`object_id`, `mjd`, `flux`, etc.)
- `training_set_metadata.csv`: object-level metadata (`target`, `hostgal_specz`, etc.)

If dataset is unavailable, mock or synthetic data may be required for testing the notebook.

---

## 🛠️ Dependencies

Install the required Python packages using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn lightgbm
```

---

## 🚀 How to Run

1. Clone the repo or download the notebook:
   ```bash
   git clone https://github.com/yourusername/Temporal-Multi-class-classification-PLasTICC-dataset.git
   cd Temporal-Multi-class-classification-PLasTICC-dataset
   ```

2. Place the `training_set.csv` and `training_set_metadata.csv` in the same directory as the notebook.

3. Run the Jupyter notebook:
   ```bash
   jupyter notebook PlasticcClassification.ipynb
   ```

---

## 🧪 Model & Results

- Classifier: **LightGBM**
- Target classes: 14+ astronomical object types
- Performance: Evaluated using **Macro F1 Score**
- Additional: Feature importance plots and confusion matrix visualizations provided

---

## 📬 Contact

This project is open for contributions or extensions into deep learning (e.g., using RNNs or transformers for raw light curves).

---

## 📝 License

This project is shared under the MIT License.
