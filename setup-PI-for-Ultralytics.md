
# Ultralytics Installation Guide for Raspberry Pi

This guide provides step-by-step instructions for installing Ultralytics (YOLO) on a Raspberry Pi. It covers headless setup, enabling SSH password authentication, and handling storage limitations.

## Prerequisites

- Raspberry Pi (3, 4, or 5 recommended)
- MicroSD card (16GB minimum, 32GB+ recommended)
- External USB drive (optional, for limited storage)
- Network connection (Ethernet or Wi-Fi)

---

## Part 1: Initial Raspberry Pi Setup

### Creating the Boot Image

1. Download Raspberry Pi Imager from [raspberrypi.com/software](https://www.raspberrypi.com/software/)
2. Flash an operating system (Raspberry Pi OS Lite recommended for headless)
3. **Before writing**, click the gear icon ⚙️ to configure:
   - Enable SSH
   - Set your SSH public key for password-less access
   - Configure Wi-Fi credentials (if needed)
   - Set username and password

### Connecting via SSH

```bash
ssh username@raspberry-pi-ip
```


Replace `username` with your Pi username and `raspberry-pi-ip` with your Pi's IP address.

---

## Part 2: Enable SSH Password Authentication

By default, Raspberry Pi OS disables password authentication for security. Follow these steps to enable it:

### Step 1: Edit Main SSH Configuration

```bash
sudo nano /etc/ssh/sshd_config
```

### Step 2: Modify Authentication Settings

Find these lines (they may be commented with `#`):

```bash
#PasswordAuthentication no
#ChallengeResponseAuthentication no
#UsePAM no
```

Change them to:

```bash
PasswordAuthentication yes
ChallengeResponseAuthentication yes
UsePAM yes
```

> **Note**: If these lines don't exist, add them anywhere in the file.

### Step 3: Check for Additional Configuration Files

Look for included configuration directories:

```bash
Include /etc/ssh/sshd_config.d/*.conf
```

### Step 4: Modify Cloud-Init Configuration (if exists)

```bash
sudo nano /etc/ssh/sshd_config.d/50-cloud-init.conf
```

Set `PasswordAuthentication yes` in this file if it exists.

### Step 5: Restart SSH Service

```bash
sudo systemctl restart ssh
```

---

## Part 3: System Update and Python Environment Setup

### Update System Packages

```bash
sudo apt update
sudo apt upgrade -y
```

### Choose Installation Location

Decide where to install the Python virtual environment:
- **Option A**: Internal SD card (default)
- **Option B**: External USB drive (if storage is limited)

### Create Virtual Environment

```bash
python -m venv --system-site-packages ml_venv
source ml_venv/bin/activate
```

> **What this does**: Creates an isolated Python environment to avoid dependency conflicts.

---

## Part 4: Installing Ultralytics

### Standard Installation

```bash
pip install ultralytics
```

### If You Encounter "No Space Left on Device" Error

This error occurs when the SD card doesn't have enough space for temporary installation files.

#### Solution 1: Clear pip cache and retry

```bash
pip cache purge
pip install --no-cache-dir --no-build-isolation --verbose ultralytics
```

#### Solution 2: Use External USB Storage

If Solution 1 fails, use an external USB drive as temporary storage.

**Step 1: Mount your USB drive** (assuming it's mounted at `/mnt/external/sda1/`)

**Step 2: Set temporary directory to USB drive**

```bash
export TMPDIR=/mnt/external/sda1/tmp mkdir -p /mnt/external/sda1/tmp
#TMPDIR=/mnt/external/sda1/tmp mkdir -p /mnt/external/sda1/tmp
```

**Step 3: Install using USB temporary storage**

```bash
TMPDIR=/mnt/external/tmp pip install --no-cache-dir --no-build-isolation --verbose ultralytics
```

---

## Part 5: Verify Installation

### Check Package Information

```bash
pip show ultralytics
```

### Test Import and Version

```bash
python -c "import ultralytics; print(ultralytics.__version__)"
```

**Expected output**: Version number (e.g., `8.0.0`)

### Install Missing Dependencies (if needed)

If you encounter errors about missing GUI libraries:

```bash
sudo apt install -y libgl1
```

This installs OpenGL support required for computer vision operations.

---

## Troubleshooting

### Common Issues

| Problem | Solution |
|---------|----------|
| SSH connection refused | Ensure SSH is enabled in Raspberry Pi Imager settings |
| Password authentication fails | Double-check `sshd_config` and restart SSH service |
| Permission denied | Use `sudo` for system-level commands |
| Installation still fails | Check available space: `df -h` |

### Testing Your Installation

Run a basic YOLO test:

```bash
python -c "
from ultralytics import YOLO
model = YOLO('yolov8n.pt')
print('Installation successful!')
"
```
