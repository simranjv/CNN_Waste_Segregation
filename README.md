# Waste Material Segregation using CNN

An image classification project that uses Convolutional Neural Networks (CNNs) to segregate waste into 7 categories: **Cardboard, Food Waste, Glass, Metal, Other, Paper, Plastic**.

---

## Folder Contents

| File | Description |
|---|---|
| `CNN_Waste_Segregation_Simran_Chhabra.ipynb` | Main assignment notebook |
| `CNN_Waste_Segregation_Summary.docx` | Summary report with graphs and conclusions |

---

## How to Run

### Step 1 — Unzip the project folder

Download and unzip `CNN_Waste_Segregation_Simran_Chhabra.zip`. You will get a folder like:

```
CNN_Waste_Segregation_Simran_Chhabra/
├── CNN_Waste_Segregation_Simran_Chhabra.ipynb
└── CNN_Waste_Segregation_Summary.docx
```

---

### Step 2 — Download the dataset

Download `data.zip` from the link below and place it **inside** the `CNN_Waste_Segregation/` folder:

📥 **Dataset:** [https://drive.google.com/drive/folders/1sajIcvGxBemqK_YIHFoY28EyV1Su_b5M](https://drive.google.com/drive/folders/1sajIcvGxBemqK_YIHFoY28EyV1Su_b5M)

> Make sure the file is named exactly **`data.zip`** and is placed inside the unzipped project folder.

Your folder should now look like:

```
CNN_Waste_Segregation_Simran_Chhabra/
├── CNN_Waste_Segregation_Simran_Chhabra.ipynb
├── CNN_Waste_Segregation_Summary.docx
└── data.zip                  ← downloaded here
```

---

### Step 3 — Run the notebook

Open `CNN_Waste_Segregation_Simran_Chhabra.ipynb` in **Jupyter Notebook** or **Anaconda Navigator** and run all cells.

> The first code cell will automatically unzip `data.zip` into a `data/` folder — no manual extraction needed.

---

## Requirements

- Python 3.11
- TensorFlow 2.18
- Keras 3.x
- numpy, pandas, matplotlib, seaborn, scikit-learn, Pillow

Install all dependencies via Anaconda or:

```bash
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn Pillow
```
