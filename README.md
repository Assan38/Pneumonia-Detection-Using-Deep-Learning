gi<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=230&section=header&text=PneumoAI&fontSize=80&fontColor=ffffff&fontAlignY=35&desc=Pneumonia%20or%20Normal%3F%20An%20explainable%20deep%20learning%20answer%20from%20one%20chest%20X-ray&descSize=18&descAlignY=58&animation=fadeIn" alt="PneumoAI" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=2C8FFF&center=true&vCenter=true&width=720&lines=Upload+a+chest+X-ray.;Get+Normal+or+Pneumonia+in+seconds.;See+exactly+where+the+model+looked.;ResNet50+%2B+Grad-CAM+%2B+Flask" alt="Typing animation" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/ResNet50-Transfer%20Learning-E34F26?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Grad--CAM-Explainable%20AI-2EA44F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Flask-Web%20App-000000?style=for-the-badge&logo=flask&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-Imaging-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
</p>

<p align="center">
  <a href="#-the-30-second-pitch"><b>Pitch</b></a> &nbsp;•&nbsp;
  <a href="#-results-that-matter"><b>Results</b></a> &nbsp;•&nbsp;
  <a href="#-how-it-works"><b>How it works</b></a> &nbsp;•&nbsp;
  <a href="#-dataset--kermany-chest-x-ray"><b>Dataset</b></a> &nbsp;•&nbsp;
  <a href="#-why-i-built-it-this-way"><b>Decisions</b></a> &nbsp;•&nbsp;
  <a href="#-run-it-in-4-commands"><b>Run it</b></a>
</p>

<br/>

<table align="center">
  <tr>
    <td align="center" width="190"><h2>95.60%</h2><sub><b>TEST ACCURACY</b></sub></td>
    <td align="center" width="190"><h2>0.9915</h2><sub><b>ROC-AUC</b></sub></td>
    <td align="center" width="190"><h2>98.39%</h2><sub><b>PRECISION</b></sub></td>
    <td align="center" width="190"><h2>95.18%</h2><sub><b>RECALL</b></sub></td>
    <td align="center" width="190"><h2>96.76%</h2><sub><b>F1-SCORE</b></sub></td>
  </tr>
</table>

<br/>

## 🎯 The 30-second pitch

> **One question, one answer: does this chest X-ray show pneumonia — yes or no?**

PneumoAI is a **binary classifier**. It looks at a chest X-ray and returns exactly one of two answers:

<table align="center">
  <tr>
    <td align="center" width="360">
      <h3>🟢 NORMAL</h3>
      No signs of pneumonia detected
    </td>
    <td align="center" width="360">
      <h3>🔴 PNEUMONIA</h3>
      Signs of pneumonia detected
    </td>
  </tr>
</table>

Every answer comes with a **confidence score** and a **Grad-CAM heatmap** that shows *where on the X-ray* the model was looking — so the result can be checked, not just trusted.

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🧠 The model</h3>
      ResNet50, pretrained on ImageNet and fine-tuned on chest X-rays for a two-class decision.
    </td>
    <td width="33%" valign="top">
      <h3>🔥 The explanation</h3>
      Grad-CAM heatmaps overlaid on the scan, highlighting the regions that drove the prediction.
    </td>
    <td width="33%" valign="top">
      <h3>🌐 The product</h3>
      A Flask web app: upload an image, get the result on screen. No notebook required.
    </td>
  </tr>
</table>

### 💼 What this project demonstrates

| Skill | Where it shows up |
|---|---|
| **Deep learning** | Transfer learning and fine-tuning of ResNet50 |
| **Model evaluation** | Accuracy, precision, recall, F1, ROC-AUC, confusion matrix |
| **Handling imbalanced data** | Decision threshold tuned instead of left at the default |
| **Explainable AI** | Grad-CAM visual explanations for every prediction |
| **Deployment** | Trained model served through a working Flask web application |
| **End-to-end ownership** | Data → training → evaluation → explanation → usable app |

---

## 📈 Results that matter

Evaluated on the held-out test set.

| Metric | Score | In plain words |
|---|:---:|---|
| **Test Accuracy** | **95.60%** | Overall share of X-rays classified correctly |
| **ROC-AUC** | **0.9915** | Separates Normal from Pneumonia very well at every threshold |
| **Precision** *(adjusted threshold)* | **98.39%** | When it says "Pneumonia", it is almost always right |
| **Recall / Sensitivity** *(adjusted threshold)* | **95.18%** | It catches the large majority of real pneumonia cases |
| **F1-Score** *(adjusted threshold)* | **96.76%** | Strong balance between precision and recall |

<table>
  <tr>
    <th align="center">📉 Training accuracy</th>
    <th align="center">🧮 Confusion matrix</th>
    <th align="center">📊 ROC curve</th>
  </tr>
  <tr>
    <td><img src="docs/accuracy.png" alt="Accuracy" /></td>
    <td><img src="docs/cm.png" alt="Confusion Matrix" /></td>
    <td><img src="docs/roccurve.png" alt="ROC Curve" /></td>
  </tr>
</table>

---

## ⚙️ How it works

```mermaid
flowchart LR
    A([🩻 Upload chest X-ray]) --> B[Resize to 224 × 224<br/>and preprocess]
    B --> C[[🧠 Fine-tuned ResNet50]]
    C --> D{Pneumonia?}
    D -- No --> E([🟢 NORMAL])
    D -- Yes --> F([🔴 PNEUMONIA])
    C --> G[🔥 Grad-CAM heatmap]
    E --> H[/📋 Result page:<br/>prediction + confidence + heatmap/]
    F --> H
    G --> H
```

| Step | What happens |
|:---:|---|
| **1** | You upload a chest X-ray through the web page |
| **2** | The image is resized to **224 × 224** pixels and preprocessed |
| **3** | The fine-tuned **ResNet50** model analyses it |
| **4** | The model answers **Normal** or **Pneumonia** |
| **5** | The app shows the prediction with its **confidence score** |
| **6** | **Grad-CAM** draws a heatmap over the regions that influenced the answer |

---

## 🗂️ Dataset — Kermany Chest X-Ray

<p>
  <a href="https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia"><img src="https://img.shields.io/badge/Kaggle-Download%20dataset-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" /></a>
  <a href="https://data.mendeley.com/datasets/rscbjbr9sj/2"><img src="https://img.shields.io/badge/Mendeley%20Data-Original%20source-9D1620?style=for-the-badge" /></a>
  <a href="https://doi.org/10.1016/j.cell.2018.02.010"><img src="https://img.shields.io/badge/Cell%202018-Research%20paper-1F6FEB?style=for-the-badge" /></a>
</p>

The model is trained on the **Kermany et al. (2018) Chest X-Ray dataset**, a widely used public benchmark for pneumonia detection.

| | |
|---|---|
| 🏥 **Source** | Guangzhou Women and Children's Medical Center, China |
| 🖼️ **Images** | 5,856 chest X-rays (JPEG) |
| 🏷️ **Classes used** | **2 — `NORMAL` and `PNEUMONIA`** |
| 👩‍⚕️ **Labelling** | Graded by expert physicians |
| 📜 **License** | CC BY 4.0 |

**Links**

- 📦 Kaggle: [Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
- 🗄️ Mendeley Data (original): [Labeled OCT and Chest X-Ray Images for Classification](https://data.mendeley.com/datasets/rscbjbr9sj/2)
- 📄 Paper: [Identifying Medical Diagnoses and Treatable Diseases by Image-Based Deep Learning](https://doi.org/10.1016/j.cell.2018.02.010)

<details>
<summary><b>📊 Dataset split (Kaggle version)</b></summary>
<br/>

| Split | Normal | Pneumonia | Total |
|---|---:|---:|---:|
| Train | 1,341 | 3,875 | 5,216 |
| Validation | 8 | 8 | 16 |
| Test | 234 | 390 | 624 |
| **Total** | **1,583** | **4,273** | **5,856** |

Pneumonia images outnumber Normal images by roughly 3 : 1 in training, which is why this project reports precision, recall, F1 and ROC-AUC rather than accuracy alone.

</details>

<details>
<summary><b>📁 Folder layout after download</b></summary>
<br/>

```text
chest_xray/
├── train/
│   ├── NORMAL/
│   └── PNEUMONIA/
├── val/
│   ├── NORMAL/
│   └── PNEUMONIA/
└── test/
    ├── NORMAL/
    └── PNEUMONIA/
```

</details>

<details>
<summary><b>📚 Citation</b></summary>
<br/>

```bibtex
@article{kermany2018identifying,
  title   = {Identifying Medical Diagnoses and Treatable Diseases by Image-Based Deep Learning},
  author  = {Kermany, Daniel S. and Goldbaum, Michael and Cai, Wenjia and others},
  journal = {Cell},
  volume  = {172},
  number  = {5},
  pages   = {1122--1131},
  year    = {2018},
  doi     = {10.1016/j.cell.2018.02.010}
}
```

</details>

---

## 🏗️ Model architecture

```mermaid
flowchart LR
    I[Input<br/>224 × 224 × 3] --> R[ResNet50 backbone<br/>ImageNet weights<br/>selected layers fine-tuned]
    R --> H[Custom<br/>classification head]
    H --> O((Sigmoid<br/>output))
    O --> N[🟢 Normal]
    O --> P[🔴 Pneumonia]
```

| Component | Choice |
|---|---|
| **Backbone** | ResNet50 pretrained on ImageNet |
| **Head** | Custom classification layer for binary output |
| **Fine-tuning** | Selected ResNet50 layers unfrozen |
| **Loss** | Binary cross-entropy |
| **Optimizer** | Adam |
| **Training control** | Early stopping + learning-rate reduction |

---

## 🧭 Why I built it this way

| Decision | Reason |
|---|---|
| 🔁 **Transfer learning** | A few thousand images is too little to train a deep network from scratch; ImageNet features give a strong head start. |
| 🧱 **ResNet50** | Residual connections make a deep network trainable, and it is a proven, reproducible baseline. |
| 🎚️ **Adjusted threshold** | With imbalanced classes the default 0.5 cut-off is not ideal; tuning it balances missed cases against false alarms. |
| 🔥 **Grad-CAM** | In healthcare a bare prediction is not enough — the heatmap shows whether the model is looking at the lungs. |
| ⏱️ **Early stopping + LR reduction** | Limits overfitting and avoids wasted training time. |
| 🌐 **Flask** | A lightweight way to turn a trained model into something anyone can use. |

---

## 🛠️ Tech stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" />
</p>

| Layer | Tools |
|---|---|
| **Model** | TensorFlow, Keras, ResNet50 |
| **Explainability** | Grad-CAM |
| **Image processing** | OpenCV, NumPy |
| **Web app** | Flask, HTML, CSS |

---

## 🚀 Run it in 4 commands

```bash
git clone https://github.com/Assan38/Pneumonia-Detection-Using-Deep-Learning.git
cd Pneumonia-Detection-Using-Deep-Learning
pip install -r requirements.txt
python app.py
```

Open the local URL shown in the terminal, upload a chest X-ray and read the result.

<details>
<summary><b>🧪 Recommended: use a virtual environment</b></summary>
<br/>

```bash
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # macOS / Linux
pip install -r requirements.txt
```

</details>

<details>
<summary><b>📂 Project structure</b></summary>
<br/>

```text
Pneumonia-Detection-Using-Deep-Learning/
│
├── app.py                  # Flask app: upload, prediction, Grad-CAM
├── requirements.txt
├── README.md
│
├── code/
│   └── model_train.ipynb   # Training and evaluation
│
├── model/
│   └── best_model.h5       # Trained model
│
├── docs/                   # Evaluation plots
│   ├── accuracy.png
│   ├── cm.png
│   └── roccurve.png
│
├── static/
│   ├── css/
│   └── results/            # Generated heatmaps
│
└── templates/
    ├── index.html
    ├── upload.html
    ├── result.html
    └── about.html
```

</details>

---

## 🔮 What's next

- [ ] Test on chest X-rays from a different hospital
- [ ] Compare ResNet50 with DenseNet121 and EfficientNet
- [ ] Package with Docker and deploy online

---

## ⚠️ Disclaimer

> This project is for **academic and educational purposes only**. It is not a certified medical diagnostic system and must not replace professional medical advice or diagnosis.

---

<h2 align="center">👨‍💻 Author</h2>

<p align="center">
  <b>Jampani Assan</b><br/>
  B.Tech — Artificial Intelligence and Machine Learning
</p>

<p align="center">
  <a href="https://github.com/Assan38"><img src="https://img.shields.io/badge/GitHub-Assan38-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

<p align="center">
  ⭐ <b>If this project caught your eye, a star would mean a lot.</b>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=110&section=footer" width="100%" />
</p>
