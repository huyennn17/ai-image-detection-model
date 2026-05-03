# ai-image-detection-model
AI image detection benchmark using CIFAKE for training and CIFAKE/GENIMAGE for evaluation. Compares SVM, SVM+PCA, ResNet-18, ResNet-50, augmented ResNet, and YOLO, highlighting overfitting and poor generalization on unseen data.

This project evaluates multiple machine learning and deep learning models for detecting AI-generated images. Models are trained on the CIFAKE dataset and tested on both CIFAKE (in-distribution) and GENIMAGE (out-of-distribution) to assess generalization.

## Models
- SVM  
- SVM + PCA  
- ResNet-18  
- ResNet-50  
- ResNet (with data augmentation)  
- YOLO  

## Key Insight
Most models achieve high accuracy on CIFAKE but perform close to random on GENIMAGE, indicating overfitting and poor generalization to unseen data.

## Datasets
Datasets are not included due to size:
- CIFAKE: https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images
- GENIMAGE: https://www.kaggle.com/datasets/yangsangtai/tiny-genimage?select=imagenet_ai_0419_biggan

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/huyennn17/ai-image-detection-model.git
cd ai-image-detection-model

### 2. Install dependencies
pip install -r requirements.txt

### 3. Prepare datasets

Datasets are not included in this repository. Download CIFAKE and GENIMAGE separately, then make sure they are in this structure and folder names match exactly:

CIFAKE/
└── train/
    ├── REAL/
    └── FAKE/
└── test/
    ├── REAL/
    └── FAKE/

GENIMAGE/
└── train/
    ├── REAL/
    └── FAKE/
└── val/
    ├── REAL/
    └── FAKE/

### 4. Run models
Launch Jupyter: jupyter notebook
Run each model in its notebook.
Click "Run All" or run cells step by step.

### 5. Outputs
Each model prints:

Accuracy
Precision
Recall
Confusion Matrix

Some models also display a confusion matrix plot.

Notes
- YOLO creates yolo_cls_data/ and runs/ automatically during training.
- The dataset paths are hardcoded in the files, so keep the folder names exactly the same. If you change the folder names or paths, update `TRAIN_DIR` and `TEST_DIR` in the code.
