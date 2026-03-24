### Ultralytics

for this package better to use python 3.10 version
```bash
brew install python@3.10
```

## 🔥 Step 0 — clean reset (IMPORTANT)

Inside venv:

```bash
pip uninstall -y numpy ml-dtypes opencv-python onnx onnxruntime onnxsim ultralytics
```
or create a new virtual environment
---

## 🔧 Step 1 — install TensorFlow FIRST

```bash
pip install tensorflow-macos==2.16.2 tensorflow-metal
```

---

## 🔒 Step 2 — lock critical versions

```bash
pip install numpy==1.26.4 ml-dtypes==0.3.1
```

---

## 🔧 Step 3 — install OLDER compatible OpenCV

```bash
pip install opencv-python==4.8.1.78
```

👉 prevents numpy 2.x upgrade

---

## 🔧 Step 4 — install OLDER ONNX (IMPORTANT)

```bash
pip install onnx==1.15.0 onnxruntime==1.17.3 onnxsim==0.4.33
```

👉 these versions:

* don’t force ml-dtypes upgrade
* still work with Ultralytics export

---

## 🔧 Step 5 — install Ultralytics WITHOUT dependencies

```bash
pip install ultralytics --no-deps
```

👉 This is the trick:

* prevents pip from upgrading numpy again

---

## 🔧 Step 6 — install missing Ultralytics deps manually

```bash
pip install matplotlib pillow pyyaml scipy psutil polars ultralytics-thop
```

---

# ✅ Verify (VERY important)

```bash
pip list
```

You MUST see:

| Package          | Version |
| ---------------- | ------- |
| numpy            | 1.26.4  |
| ml-dtypes        | 0.3.1   |
| tensorflow-macos | 2.16.2  |
| opencv-python    | 4.8.x   |
| onnx             | 1.15.x  |

---

# 🚀 Then run the code to convert .pt to .tflite

```python
#lock autoupdate
import os
os.environ["ULTRALYTICS_AUTOINSTALL"] = "false"

from ultralytics import YOLO

model = YOLO("yolov8n.pt")
model.export(format="tflite")
```

---

# 💡 Why this works

You basically forced compatibility between:

* TensorFlow (old + strict)
* Ultralytics YOLO (new + flexible)
* ONNX (fast-moving)

---

# 🚀 a MUCH easier route

* a **Docker setup** (no dependency issues ever)
* or a **Colab workflow** (export to TFLite in 2 minutes)

