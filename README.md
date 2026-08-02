# Vehicle Image Classification using Deep Learning

**Author:** Amit Singh  
**Assignment:** i2v Systems Computer Vision Task

---

# 🚗 Vehicle Image Classification using Deep Learning

## 📖 Overview

This project builds a **Deep Learning-based Vehicle Image Classification System** capable of recognizing different types of vehicles from images.

The dataset contains multiple vehicle categories including:

- Auto Rickshaw
- Bicycle
- Bus
- Car
- Truck
- Van
- Other vehicle classes

The complete project pipeline includes:

- Dataset Analysis
- Data Cleaning
- Image Preprocessing
- Model Training
- Model Evaluation
- ONNX Model Export
- ONNX Model Verification
- Image Inference

Multiple deep learning architectures were evaluated, and the best-performing model was selected for deployment.

---

# 📂 Project Structure

```
vehicle_project/
│
├── vehicle_classification.ipynb
├── vehicle_model.onnx
├── classes.txt
├── README.md
├── report.pdf
├── vehicle_dataset/
│   ├── train/
│   └── val/
│
└── verification_images/
```

---

# ⚙️ Installation

Install the required Python libraries before running the notebook.

```bash
pip install torch torchvision torchaudio
pip install scikit-learn seaborn matplotlib
pip install cleanvision
pip install onnx onnxruntime
pip install torchmetrics
```

---

# 📦 Dataset Setup

Extract the dataset.

```bash
unzip dataset.zip
```

Dataset structure:

```
vehicle_dataset/
├── train/
└── val/
```

Each folder contains images organized into their respective vehicle classes.

---

# 🧹 Data Cleaning

Dataset cleaning is performed using the **CleanVision** library.

The following issues are automatically detected:

- Near duplicate images
- Blurry images
- Odd image sizes
- Unusual aspect ratios
- Other problematic images

Removing these images improves overall dataset quality before training.

---

# 🖼️ Image Preprocessing

Images are preprocessed before training by applying:

- Resize
- Normalization
- Tensor Conversion
- Data Augmentation (during training)

These preprocessing steps help improve model generalization.

---

# 🤖 Model Training

The following deep learning architectures were evaluated:

- ResNet18
- EfficientNet-B0
- MobileNetV3

### Hyperparameter Tuning

Different combinations were tested:

**Learning Rates**

- 0.001
- 0.0005
- 0.0001

**Batch Sizes**

- 16
- 32

The model with the highest validation accuracy was selected.

### Training Configuration

| Parameter | Value |
|-----------|--------|
| Loss Function | CrossEntropyLoss |
| Optimizer | Adam |
| Epochs | 10 |

---

# 📊 Model Evaluation

The trained model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Mean Average Precision (mAP)

Additional visualizations include:

- Confusion Matrix
- Training & Validation Learning Curves

These metrics help analyze performance across all vehicle classes.

---

# 📈 Results

The best-performing model is selected automatically after comparing all trained architectures.

Example metrics include:

- Validation Accuracy
- Precision
- Recall
- F1-Score
- mAP

> Replace these values with your actual results if required.

---

# 🚀 Export Model to ONNX

The trained PyTorch model is exported using:

```python
torch.onnx.export(...)
```

Generated model:

```
vehicle_model.onnx
```

The ONNX format enables deployment across multiple platforms and inference engines.

---

# ✅ Verify ONNX Model

The exported ONNX model is verified using **ONNX Runtime**.

Verification steps include:

- ONNX model validation
- Dummy input inference
- Real image inference

Example:

```python
import onnx

onnx_model = onnx.load("vehicle_model.onnx")
onnx.checker.check_model(onnx_model)
```

---

# 🔍 Run Prediction

To test the trained model:

1. Place images inside:

```
verification_images/
```

2. Run the notebook or inference script.

The model will output the predicted vehicle class for each image.

---

# 📸 Sample Results

Add your output screenshots below.

```markdown
![Prediction 1](image1.png)

![Prediction 2](image2.png)

![Prediction 3](image3.png)

![Prediction 4](image4.png)
```

> Replace the filenames with your actual screenshots.

---

# 🛠 Technologies Used

- Python
- PyTorch
- TorchVision
- CleanVision
- ONNX
- ONNX Runtime
- TorchMetrics
- Scikit-learn
- Matplotlib
- Seaborn

---

# 📌 Future Improvements

- Increase dataset size
- Train for more epochs
- Fine-tune larger pretrained models
- Deploy using FastAPI
- TensorRT optimization
- Real-time webcam inference

---

# 👨‍💻 Author

**Amit Singh**

B.Tech Computer Science and Engineering

---

## ⭐ If you found this project useful, consider giving it a star.
