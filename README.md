```markdown
Author: Amit Singh  
Assignment: i2v Systems Computer Vision Task

# Vehicle Image Classification using Deep Learning

** ## Overview
This project builds a deep learning model to classify different types of vehicles from images.  
The dataset contains vehicle categories such as auto-rickshaw, bicycle, bus, car, truck, van, and others.

The complete pipeline includes:

- Dataset analysis
- Data cleaning
- Image preprocessing
- Model training
- Model evaluation
- Model export to ONNX format
- ONNX model verification and inference

Multiple deep learning architectures were tested, and the best performing model was selected for the final system.

---

## Project Structure
vehicle_project/

│
├── vehicle_classification.ipynb
├── vehicle_model.onnx
├── classes.txt
├── README.md
├── report.pdf
├── vehicle_dataset/
│ ├── train/
│ └── val/
└── verification_images/




---

## Installation

Install the required libraries before running the notebook.

```bash
pip install torch torchvision torchaudio
pip install scikit-learn seaborn matplotlib
pip install cleanvision
pip install onnx onnxruntime
pip install torchmetrics


Dataset Setup
unzip dataset.zip

The dataset structure should look like:
The dataset structure should look like:

vehicle\_dataset/
├── train/
└── val/
Each folder contains images of different vehicle classes.

---




## Data Cleaning

Dataset cleaning is performed using the CleanVision library.

The following issues are automatically detected:

Near duplicate images

Blurry images

Odd image sizes

Unusual aspect ratios

Problematic images are removed to improve the dataset quality before training.






## Model Training
The project evaluates multiple deep learning models:

ResNet18

EfficientNet-B0

MobileNetV3

Hyperparameter tuning is performed using different:

learning rates (0.001, 0.0005, 0.0001)

batch sizes (16, 32)

The model with the best validation accuracy is automatically selected for final training.

Training settings:

Loss Function: CrossEntropyLoss

Optimizer: Adam

Epochs: 10






## Model Evaluation
The model is evaluated on the validation dataset using:

Accuracy

Precision

Recall

F1-score

mAP (Mean Average Precision)

Additional visualizations include:

Confusion Matrix

Learning Curve

These metrics help analyze the model's performance across all classes.





##  Export Model to ONNX

torch.onnx.export(...)
The exported model file:
vehicle\_model.onnx
This format allows the model to be deployed in different environments.






## Verify ONNX Model 

The ONNX model is verified using ONNX Runtime.

Verification steps include:

ONNX model validation

Dummy input inference test

Real image inference test

Example verification code:
onnx.checker.check_model(onnx_model)







## Run Prediction

To test the model on images:

Place images inside the verification_images folder.

Run the inference script or notebook cell.

The model will output the predicted vehicle class.

**

![alt text](image.png)
![alt text](image.png)
![alt text](image.png)
![alt text](image.png)






Author

Amit Singh
B.Tech Computer Science and Engineering


