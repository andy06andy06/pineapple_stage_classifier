
# Pineapple Growth Stage Classifier

This repository features a **Deep Learning**-based image classification system specifically designed to identify various growth stages and maturity levels of pineapples (ranging from Stage 501 to 709, across 9 categories). By utilizing transfer learning, this system enables precise analysis of agricultural product status to support intelligent harvesting and quality control.

## 🚀 Key Features

* **Multi-Stage Maturity Recognition**: Fine-grained classification across 9 distinct pineapple growth stages.
* **Automated Dataset Distribution**: Includes the `Data_distribution.ipynb` script to automatically split raw images into Training, Validation, and Test sets using a 7:2:1 ratio while maintaining proper directory structures.
* **Support for Major Architectures**: Built on PyTorch and Torchvision, with out-of-the-box support for ResNet, VGG, Inception, DenseNet, and more.
* **Robust Training Pipeline**: Integrated data augmentation workflow featuring random horizontal/vertical flips and Color Jitter to ensure model robustness under varied field lighting conditions.
* **Professional Evaluation Metrics**: Automatically generates Loss/Accuracy trend plots and produces high-quality heatmap Confusion Matrices for intuitive error analysis between categories.

## 🛠️ Technical Details

### 1. Model Architecture

The core system defaults to **ResNet18** as the backbone. Through fine-tuning, the final fully connected layer is modified to match the 9 growth stage classes.

### 2. Image Preprocessing

* **Input Resolution**:  (for ResNet/VGG) or  (for Inception).
* **Augmentation Techniques**: `RandomHorizontalFlip`, `RandomVerticalFlip`, and `ColorJitter` (adjusting brightness, contrast, saturation, and hue).
* **Normalization**: Uses standard ImageNet mean and standard deviation.

### 3. Classification Categories (Stages)

The system classifies pineapples into the following 9 maturity stages:
`stage_501`, `stage_505`, `stage_509`, `stage_601`, `stage_605`, `stage_609`, `stage_701`, `stage_705`, `stage_709`.

## 📂 Repository Structure

* `Data_distribution.ipynb`: Distributes raw images from the `Pineapple_image/` folder into the structured `model_dataset/` directory.
* `classification.ipynb`: The main execution pipeline for model initialization, training loops, trend visualization, and confusion matrix generation.
* `model_dataset/`: Contains the partitioned data (Train/Val/Test) created by the distribution script.
* `.gitignore`: Configured to exclude large image datasets and generated PowerPoint reports.

## 💻 Usage Instructions

### Prerequisites

Install the required Python packages:

```bash
pip install torch torchvision matplotlib seaborn scikit-learn

```

### Data Preparation

1. Place your original pineapple images into the `Pineapple_image/` folder, organized by subfolders named after their respective stages.
2. Run `Data_distribution.ipynb` to generate the `model_dataset/` directory with `train`, `val`, and `test` subdirectories.

### Training & Evaluation

Open `classification.ipynb`:

1. Set `data_dir` to your local dataset path.
2. Choose your desired `model_name` (e.g., "resnet").
3. Run all cells to begin training and generate evaluation reports.

## 📊 Experimental Results

The model demonstrates excellent performance on the test set:

* **Accuracy**: Consistently achieves approximately **96.18%**.
* **Confusion Matrix Analysis**: As seen in the generated heatmap, most misclassifications occur between adjacent growth stages (e.g., stage_701 vs. stage_705), which is consistent with the overlapping physiological characteristics found in actual biological growth.
