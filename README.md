# X-Ray Image & Report Generation

## 📌 Overview
This project combines **computer vision (YOLOv8)** with **natural language processing (NLP)** to build an **AI-assisted medical diagnostic system**.  
The pipeline detects **pneumonia** in chest X-rays and automatically generates **diagnostic reports** through a **Gradio-based interface**.  
Performance was validated using **Randomized Controlled Tests (RCTs)** with **30** and **300 images**, and a large-scale classification benchmark.

---

## 🛠️ Tech Stack
- **YOLOv8** for pneumonia detection  
- **Transformer-based NLP model** (Hugging Face) for medical report generation  
- **Gradio** for interactive report generation UI  
- **Python, PyTorch, Pandas, OpenCV**  
- **Kaggle** for training and evaluation  

---

## 📊 Dataset
- Dataset: [Chest X-Ray Pneumonia (Kaggle)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)  
- Classes: `NORMAL` and `PNEUMONIA`  
- Includes X-ray images and aligned medical reports  

---

## 🔍 Methodology
1. **EDA**  
   - Class distribution: NORMAL vs PNEUMONIA  
   - Visualization of chest X-rays and bounding boxes  
   - Analysis of report structure and terminology  

2. **Preprocessing**  
   - **Images**: resizing, augmentation, normalization  
   - **Text**: cleaning, tokenization, keyword extraction  

3. **Model Training**  
   - YOLOv8 for X-ray image classification/detection  
   - Transformer-based NLP for report generation  
   - End-to-end integration → detection → report generation  

4. **Evaluation (RCTs + Classification)**  
   - **RCT-30**: Controlled 30-image test set  
   - **RCT-300**: Larger 300-image test set  
   - **624 image benchmark** classification report  

---

## 📈 Results

### Vision Model: Classification Report
| Class      | Precision | Recall | F1-Score | Support |
|------------|-----------|--------|----------|---------|
| NORMAL     | 0.91      | 0.91   | 0.91     | 234     |
| PNEUMONIA  | 0.94      | 0.94   | 0.94     | 390     |
| **Accuracy** | -         | -      | **0.93** | 624     |

- **Macro Avg**: Precision = 0.92, Recall = 0.92, F1 = 0.92  
- **Weighted Avg**: Precision = 0.93, Recall = 0.93, F1 = 0.93  

### RCT Validation
- **RCT-30 Accuracy**: 93%  
- **RCT-300 Accuracy**: 92%  

### NLP Report Generation
Findings: The X-ray shows bilateral opacities consistent with pneumonia.
Impression: Pneumonia detected. Recommend follow-up imaging and clinical correlation.

---

## 🚀 Features
- Detects **pneumonia in chest X-rays** with 93% accuracy  
- Generates **automatic diagnostic reports** using NLP  
- **Interactive Gradio app** for doctors and researchers  
- Evaluated using both **small (RCT-30)** and **large (RCT-300, 624 images)** tests  

---

## 📂 Project Structure
X-Ray-Image-and-Report-Generation/
│── data/
│── eda_notebook.ipynb
│── preprocessing.ipynb
│── models/
│ ├── best.pt
│ ├── report_generator/
│── inference.py
│── app_gradio.py
│── README.md


## ▶️ Usage

### Run detection + report generation
```bash
python inference.py --image sample_xray.png
python app_gradio.py
- Interactive **Gradio interface** to generate real-time reports  
- Example Generated Report:  
