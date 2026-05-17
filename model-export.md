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
```bash
yolo export model=yolo26n.pt format=tflite int8=True include_postprocess=True
```
(Some Ultralytics versions support this instead of nms=True)

`full_integer_quant.tflite`:
→ raw tensor head
→ Android must replicate Python YOLO decode

Ultralytics often:

⚠️ drops the postprocessing (NMS + decode) during quantization

So even if your FP32 model had NMS baked in, the INT8 one loses it.

If nms=True STILL doesn’t work -> Some YOLO builds ignore it for INT8.
```bash
yolo export model=yolo26n.pt format=tflite int8=True include_postprocess=True
```
this does not run as it yealds an error:
```log
  File "/Users/naz/Documents/Master-Arbeit/venv/lib/python3.10/site-packages/ultralytics/cfg/__init__.py", line 526, in check_dict_alignment
    raise SyntaxError(string + CLI_HELP_MSG) from e
SyntaxError: 'include_postprocess' is not a valid YOLO argumen
```

---

# Other step:

```bash
yolo export model=yolo26n.pt format=saved_model nms=True   
```
if this shows error like:
```
'nms=True' is not available for end2end models. Forcing 'nms=False'
```
means:
```
YOLO model is an end-to-end model, and Ultralytics is telling you:

❌ “I cannot attach NMS/postprocessing to this model”

👉 So it silently exports a model WITHOUT decoding + NMS
```

# 🚨 What the Warning REALLY Means

```text
'nms=True' is not available for end2end models. Forcing 'nms=False'
```

## 👉 Translation (plain English):

> Your YOLO model is an **end-to-end model**, and Ultralytics is telling you:
>
> ❌ “I cannot attach NMS/postprocessing to this model”
>
> 👉 So it silently exports a model **WITHOUT decoding + NMS**

---

# 🧠 What is an “end2end model”?

In Ultralytics terms:

### ✅ End2End model =

* already includes internal detection head logic
* but **NOT compatible with export-time NMS injection**

So during export:

```text
PyTorch model → (graph locked) → cannot modify → no NMS added
```

---

# 💥 Why this breaks your INT8 pipeline

Because:

| Step   | FP32               | INT8       |
| ------ | ------------------ | ---------- |
| Export | may include decode | ❌ loses it |
| NMS    | maybe present      | ❌ removed  |
| Output | usable             | ❌ raw head |

---

# 🔥 Why your FP32 still works

Your FP32 model likely:

✔ came from a different export path
✔ or includes implicit decode
✔ or Ultralytics handled it differently

---

# 🚨 But your INT8 model now is:

```text
RAW YOLO HEAD OUTPUT
```

Which explains EVERYTHING you saw:

* near-zero coordinates ✅
* confidence ≈ 0 ✅
* garbage detections ✅

---

# 🎯 The Core Problem

> ❌ You CANNOT use `nms=True` with your current model
> ❌ So you CANNOT get “ready-to-use detections” from export

---

# 🚀 Your REAL Options (only 3 viable paths)

---

# ✅ OPTION 1 — 🔥 BEST: Use NON-end2end export

You need to **disable end2end behavior**

Try:

```bash
yolo export model=yolo26n.pt format=tflite int8=True end2end=False nms=True
```

---

## ⚠️ If this works:

You’ll finally get:

```text
[1, N, 6]  ✅ real detections
```

---

## ❌ If this fails (very likely)

Ultralytics may ignore `end2end=False` depending on model.

---

# ✅ OPTION 2 — Export ONNX → then TFLite (most reliable)

This bypasses Ultralytics limitations.

---

## Step 1: Export ONNX

```bash
yolo export model=yolo26n.pt format=onnx
```

---

## Step 2: Add NMS via ONNX tools or keep decoded head

---

## Step 3: Convert to TFLite

Using TensorFlow or ONNX-TFLite pipeline.

---

👉 This gives you FULL control over:

* decode
* sigmoid
* NMS

---

# ✅ OPTION 3 — Accept reality and decode in Android (what you tried)

This is what your current INT8 model expects:

✔ apply sigmoid
✔ convert cx,cy,w,h
✔ compute confidence
✔ apply NMS

---

👉 BUT:

This is harder
and error-prone (you saw that)

---

# 🔥 My STRONG recommendation (based on your situation)

Since:

✔ your FP32 pipeline already works
✔ you want INT8
✔ Ultralytics blocks NMS

---

## 👉 DO THIS:

### Use SAME LOGIC as FP32

but adapt for INT8:

* dequantize
* THEN run EXACT SAME parsing logic as FP32

---

# 💡 Key Insight (very important)

Your FP32 model likely outputs:

```text
[x1, y1, x2, y2, conf, class]
```

But INT8 model outputs:

```text
quantized version of SAME STRUCTURE
```

👉 NOT raw YOLO head (despite appearances)

BUT values are:

```text
compressed into int8 → need proper dequant
```

---

# 🚨 Why your decoding still looked wrong

Because:

```text
scale = 0.003921569
zero = -128
```

So:

```text
real_value = (int8 - (-128)) * 0.003921569
```

Example:

```text
-128 → 0.0
-127 → 0.0039
```

👉 That’s EXACTLY what your logs show

---

# 💥 Meaning:

Your model outputs are:

> 👉 normalized VERY SMALL values (0–1 range)

So your issue is likely:

### ❌ bounding box scaling is wrong

NOT decoding

---

# 🚨 Your real bug now

```kotlin
RectF(x1, y1, x2, y2)
```

but values are:

```text
0.0039 → basically 0
```

---

# ✅ FIX (this is critical)

You must scale to input size:

```kotlin
val x1 = deq(d[0]) * 640f
val y1 = deq(d[1]) * 640f
val x2 = deq(d[2]) * 640f
val y2 = deq(d[3]) * 640f
```

---

# 🎯 Final Diagnosis

That warning means:

> 🚨 You will NEVER get ready-made detections from export
> (with your current model)

---

# 🧭 What you should do next

## ✔ Easiest path (recommended for you)

👉 Keep your current INT8 model
👉 Fix scaling properly
👉 DO NOT try to force NMS export anymore

---

## ✔ Alternative (cleaner but harder)

👉 Rebuild model via ONNX → TFLite with NMS

---
 