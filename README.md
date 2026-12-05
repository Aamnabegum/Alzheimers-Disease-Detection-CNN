# Alzheimer's Disease Detection Using CNN and MRI Brain Images

An educational deep learning project that explores Convolutional Neural Networks (CNNs) for Alzheimer's disease classification using MRI brain images.

## Overview

Alzheimer's disease is a progressive neurological condition that affects memory, thinking, and behavior. This project explores the use of deep learning and MRI brain images to classify image data through CNN-based models.

The project includes image preprocessing, model implementation, trained model weights, and a Jupyter Notebook for experimentation and evaluation.

## Features

- MRI brain image classification
- Image preprocessing and analysis
- CNN-based deep learning models
- Model training and evaluation
- Prediction using trained model weights
- Jupyter Notebook implementation

## Technologies Used

- Python 3.7
- TensorFlow 1.14
- Keras 2.3.1
- NumPy
- Pandas
- OpenCV
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
Alzheimers-Disease-Detection-CNN/
│
├── model/
│   ├── extension_weights.hdf5
│   ├── lenet_weights.hdf5
│   ├── resnet_weights.hdf5
│   ├── X.txt.npy
│   ├── Y.txt.npy
│   ├── extension_history.pckl
│   └── lenet_history.pckl
│
├── AlzheimerDetection.ipynb
├── AlzheimerDetection.html
├── requirements.txt
├── DatasetLInk.txt
├── run.bat
├── SCREENS.docx
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Aamnabegum/Alzheimers-Disease-Detection-CNN.git
```

### 2. Navigate to the project directory

```bash
cd Alzheimers-Disease-Detection-CNN
```

### 3. Create a virtual environment

```bash
python -m venv alz_env
```

Activate it on Windows:

```bash
alz_env\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `AlzheimerDetection.ipynb` and execute the notebook cells sequentially.

**Note:** This project uses legacy library versions. Python 3.7 is recommended for compatibility with the original dependencies.

## Models

The repository includes trained weight files for the CNN-based models used in the project:

- Extension CNN
- LeNet
- ResNet

The Jupyter Notebook contains the implementation and workflow for exploring these models.

## Dataset

The project uses MRI brain images organized into three orientations:

- Axial
- Coronal
- Sagittal

The dataset is not included in this repository. Refer to `DatasetLInk.txt` for the dataset source, if available.

## Learning Outcomes

Through this project, I explored:

- Deep learning fundamentals
- Convolutional Neural Networks
- MRI image preprocessing
- Image classification
- Model training and evaluation
- Python-based machine learning workflows

## Disclaimer

This project is developed for educational and academic purposes only. It is not a clinically validated diagnostic system and must not be used to diagnose Alzheimer's disease or make medical decisions.

## Author

**Aamna Begum**

B.E. Information Technology | 2027

- GitHub: [Aamnabegum](https://github.com/Aamnabegum)
- LinkedIn: [Aamna Begum](https://linkedin.com/in/aamna-begum-07711a295)

---

⭐ If you find this project interesting, feel free to explore the repository.
