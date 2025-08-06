# Sepia Filter Detection

## 📌 Description
Python project for classifying images as **normal** or **with sepia filter** using different machine learning approaches:
- ANN with `scikit-learn` (MLPClassifier)
- Custom ANN implemented from scratch (NumPy)
- CNN implemented with PyTorch

Dataset includes manually prepared **normal** and **sepia** images, with automatic sepia filter generation for training purposes.

---

## 🛠️ Technologies
Python 3.x, NumPy, scikit-learn, Matplotlib, Seaborn, Pillow, PyTorch, torchvision

---

## 📂 Structure
sepia-filter-detection/  
├── data/                     # Contains 'normal' and 'sepia' image folders  
├── ann_sklearn.py            # ANN with scikit-learn  
├── ann_custom.py             # Custom ANN implementation with NumPy  
├── cnn_pytorch.py            # CNN implementation with PyTorch  
├── generate_sepia.py         # Script to create sepia images from normal ones  
└── README.md                 # Documentation  

---

## 🚀 Run
```bash
# Clone repository
git clone https://github.com/username/sepia-filter-detection.git
cd sepia-filter-detection

# Install dependencies
pip install -r requirements.txt

# Run desired model
python ann_sklearn.py
python ann_custom.py
python cnn_pytorch.py
