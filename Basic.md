```bash
brew install python@3.12
(python3.12 -m venv .venv)
python -m venv myenv
source myenv/bin/activate  # Linux / macOS
myenv\Scripts\activate     # Windows

pip install torch pillow transformers accelerate
```

TensorFlow → a framework to build and train models
Transformers → a library of ready-to-use models

TensorFlow / PyTorch = the engine 🔧
Transformers = the prebuilt cars 🚗

python3.14 doesnot support tensorflow

Create a fresh conda environment (Python 3.10–3.12 recommended in 2026)text
```bash
conda create -n tf python=3.11
conda activate tf
```

Install TensorFlow + Metal GPU support
Two main reliable ways in 2026:
```bash
conda install -c apple tensorflow-deps
python -m pip install --upgrade pip
python -m pip install tensorflow
python -m pip install tensorflow-metal
```
Option B – Pure pip style (often works fine in 2025–2026)text

```bash
python -m pip install --upgrade pip setuptools wheel
python -m pip install tensorflow
python -m pip install tensorflow-metal     # for GPU acceleration
pip install tensorflow-macos==2.16.2 tensorflow-metal
```

 

### ✅ Export installed packages

Activate your virtual environment, then run:

```bash
pip freeze > requirements.txt
```

This creates a file listing **all installed packages + exact versions**.

---

### ✅ Recreate on another machine

On the new computer:

1. Create a fresh virtual environment:

```bash
python -m venv venv
```

2. Activate it:

* Linux/macOS:

```bash
source venv/bin/activate
```

* Windows:

```bash
venv\Scripts\activate
```

3. Install everything:

```bash
pip install -r requirements.txt
```

---

### ⚠️ Important notes

* This ensures **same versions**, which is what you want for consistency.
* It’s much faster and more reliable than copying the folder.
* Works across machines and OSes (mostly — some OS-specific packages can differ).

---

### 🔍 Optional (cleaner list)

If you want only the packages *you explicitly installed* (not dependencies), use:

```bash
pip list --format=freeze
```

But usually `pip freeze` is better for exact replication.

---
