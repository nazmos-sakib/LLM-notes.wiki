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