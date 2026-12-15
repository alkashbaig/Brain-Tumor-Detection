
# Brain Tumor Detection Using MRI Images

## Overview
This project focuses on detecting brain tumors from MRI (Magnetic Resonance Imaging) scans using Machine Learning techniques. It uses image processing and handcrafted feature extraction to classify MRI images into two categories: Tumor and No Tumor.

The project explores multiple machine learning algorithms and compares their performance to identify the most effective classification model.

## Dataset
The dataset used in this project is the Brain MRI Images for Brain Tumor Detection dataset.

**Dataset:** [Brain MRI Images for Brain Tumor Detection – Kaggle](https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection)

The dataset contains two categories:
- `yes` – MRI images containing tumors.
- `no` – MRI images without tumors.

After preprocessing and duplicate removal, 228 unique images were retained:
- Tumor: 141 images
- No Tumor: 87 images

## Methodology

### 1. Image Preprocessing
- Brain region cropping.
- Gaussian blurring.
- Thresholding and morphological operations.
- Image resizing to 128 × 128 pixels.
- Duplicate image detection using MD5 hashing.

### 2. Feature Extraction

The following techniques are used:

- **HOG (Histogram of Oriented Gradients):** Extracts shape and gradient information.
- **DCT (Discrete Cosine Transform):** Captures frequency-domain features.
- **LBP (Local Binary Patterns):** Extracts texture information.
- **Intensity Statistics:** Extracts mean, standard deviation, minimum, and maximum intensity values.
- **Colour Statistics:** Captures image channel information.
- **Mask Features:** Extracts measurements from segmented brain regions.

The final feature matrix contains 1,804 features per image.

### 3. Machine Learning Models

The following models are implemented and evaluated:

- Support Vector Machine (SVM – RBF Kernel)
- SVM with PCA
- Tuned SVM with PCA
- Linear SVM
- Logistic Regression with PCA
- Random Forest
- XGBoost

## Model Performance

The SVM (RBF Kernel) achieved the best held-out test macro-F1 score.

| Evaluation Metric | Score |
|---|---:|
| Training Accuracy | 97.48% |
| Cross-Validation Accuracy | 84.92% |
| Test Accuracy | 84.06% |
| Precision | 86.36% |
| Tumor Recall | 88.37% |
| No-Tumor Recall | 76.92% |
| Macro F1-Score | 82.89% |

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- OpenCV
- Scikit-learn
- Scikit-image
- SciPy
- XGBoost
- KaggleHub
- Jupyter Notebook / Google Colab

## Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/alkashbaig/Brain-Tumor-Detection.git
cd Brain-Tumor-Detection
```

### 2. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn pillow scipy scikit-image opencv-python scikit-learn kagglehub xgboost
```

### 3. Download the Dataset

Download the dataset from Kaggle and arrange it into the following structure:

```text
brain_tumor_dataset/
├── yes/
└── no/
```

### 4. Run the Notebook

Open `Brain_Tumor_Detection_MRI.ipynb` in Jupyter Notebook or Google Colab and execute all cells.

## Future Improvements

- Implement CNN-based brain tumor classification.
- Explore transfer learning using pretrained deep learning models.
- Increase dataset size and diversity.
- Improve generalization through external validation.
- Develop a web-based interface for MRI image classification.
- Explore explainable AI techniques such as Grad-CAM.

## Disclaimer

This project is developed for educational and research purposes only. It is not intended for clinical diagnosis or medical decision-making.

## Author

**Mirza Alkash Baig**

B.Tech – Electrical and Computer Engineering  
Jamia Millia Islamia

---

If you find this project useful, consider giving the repository a ⭐.
