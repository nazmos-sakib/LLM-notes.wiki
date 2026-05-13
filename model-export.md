```bash
yolo export model=yolov8n.pt format=tflite int8=True
```
```
$:> tree                                                                                                                                                                                             ─╯
yolo26n-pose_saved_model/
.
├── assets
├── fingerprint.pb
├── metadata.yaml
├── saved_model.pb
├── variables
│   ├── variables.data-00000-of-00001
│   └── variables.index
├── yolo26n-pose_float16.tflite
├── yolo26n-pose_float32.tflite
├── yolo26n-pose_full_integer_quant.tflite
├── yolo26n-pose_int8.tflite
└── yolo26n-pose_integer_quant.tflite
```

**multiple export formats + variants** packed into one directory. 

# 📁 What each file/folder is

## 1. TensorFlow SavedModel (full folder)

These files together form a **TensorFlow SavedModel**:

* `saved_model.pb` → main graph definition
* `variables/` → model weights
* `assets/` → optional files (often empty)
* `fingerprint.pb` → metadata for TF runtime
* `metadata.yaml` → Ultralytics export info

👉 **Use this if:**

* You want to run inference with **TensorFlow (Python / TF Serving)**
* You plan to **convert again** (e.g., to TF.js, CoreML, etc.)

👉 **You need ALL of these together** (not individually)

---

## 2. TFLite models (the important part for you)

These are the actual deployable models:

### 🔹 `yolo26n-pose_float32.tflite`

* Full precision (32-bit float)
* ✅ Highest accuracy
* ❌ Largest size, slowest

👉 Use for: testing / debugging

---

### 🔹 `yolo26n-pose_float16.tflite`

* Half precision (16-bit float)
* ✅ Smaller + faster than float32
* ⚖️ Slight accuracy drop

👉 Use for: **GPU inference (mobile / edge)**

---

### 🔹 `yolo26n-pose_int8.tflite`

* Fully INT8 quantized (weights + activations)
* ✅ Smallest + fastest
* ❌ Needs calibration data (already done by YOLO export)

👉 Use for: **Edge TPU / microcontrollers / fast CPU**

---

### 🔹 `yolo26n-pose_full_integer_quant.tflite`

* Strict integer-only version
* ✅ Required for some hardware (e.g., Edge TPU)
* ⚠️ Inputs/outputs are also INT8

👉 Use for: **hardware accelerators**

---

### 🔹 `yolo26n-pose_integer_quant.tflite`

* Hybrid quantization (weights int8, activations float)
* ⚖️ Middle ground

👉 Use for: general CPU optimization if full int8 causes issues

---

# ✅ What you actually need

## 👉 If your goal is TFLite deployment:

Pick **ONE file only**, depending on your target:

### 📱 Mobile (Android / iOS)

* Use: `float16.tflite`
  ✔ best balance

---

### ⚡ Fast CPU / embedded

* Use: `int8.tflite`
  ✔ fastest + smallest

---

### 🧠 Edge TPU (Coral)

* Use: `full_integer_quant.tflite`
  ✔ required format

---

### 🧪 Testing accuracy

* Use: `float32.tflite`

---

# ❗ What you can ignore

Unless you need TensorFlow:

* ❌ `saved_model.pb`
* ❌ `variables/`
* ❌ `assets/`
* ❌ `fingerprint.pb`
* ❌ `metadata.yaml`

---

# 💡 Simple rule

👉 **You only need ONE `.tflite` file**
Everything else is optional / intermediate.

---

# 🚀 Recommendation

Since you used `int8=True`, I’d suggest:

➡️ Start with:

* `yolo26n-pose_int8.tflite`

If accuracy is too low:

* try `float16.tflite`

---
