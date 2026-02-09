# AI / Machine Learning / Data Science

# CIFAR-10 Image Classification with Machine Learning & Neural Network

โปรเจกต์นี้เป็นการเปรียบเทียบประสิทธิภาพของโมเดล Machine Learning และ Deep Learning
ในการจำแนกรูปภาพจากชุดข้อมูล **CIFAR-10** ซึ่งเป็นชุดข้อมูลมาตรฐานด้าน Computer Vision

---

## 📌 Project Overview
โปรเจกต์นี้ทำการฝึกและเปรียบเทียบโมเดลทั้งหมด 3 รูปแบบ ได้แก่
- Random Forest
- Support Vector Machine (SVM)
- Neural Network (Deep Learning)

โดยวัดผลลัพธ์จาก
- Accuracy
- Precision
- Recall
- Confusion Matrix

และแสดงตัวอย่างการทำนายภาพจริงจากชุดทดสอบ

---

## 📂 Dataset
ใช้ชุดข้อมูล **CIFAR-10** ซึ่งประกอบด้วย
- รูปภาพสีขนาด 32x32 พิกเซล
- จำนวน 60,000 ภาพ
- แบ่งเป็น 10 คลาส เช่น airplane, automobile, cat, dog ฯลฯ

---

## ⚙️ Models Used

### 1️⃣ Random Forest
- แปลงภาพเป็นขาวดำ
- Flatten ภาพเป็นเวกเตอร์
- ปรับขนาดข้อมูลด้วย StandardScaler

### 2️⃣ Support Vector Machine (SVM)
- ใช้ข้อมูลที่ผ่านการ preprocess เหมือน Random Forest
- เหมาะกับการจำแนกข้อมูลเชิงเส้นและไม่เชิงเส้น

### 3️⃣ Neural Network
- ใช้ TensorFlow / Keras
- โครงสร้าง Fully Connected Neural Network
- Activation Function: ReLU และ Softmax
- Optimizer: Adam

---

## 📊 Evaluation Metrics
- Accuracy
- Precision (macro average)
- Recall (macro average)
- Confusion Matrix
- Visualization เปรียบเทียบผลลัพธ์ของแต่ละโมเดล

---

## 🖼️ Visualization
- แสดงกราฟเปรียบเทียบ Accuracy และ Precision
- Confusion Matrix ของแต่ละโมเดล
- ตัวอย่างภาพจาก Test Set พร้อมผลการทำนายของทั้ง 3 โมเดล

---

## 🧪 Technologies Used
- Python
- TensorFlow / Keras
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Seaborn

---

## ▶️ How to Run
```bash
pip install tensorflow scikit-learn numpy pandas matplotlib seaborn
python ai.py
