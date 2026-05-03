## What is ADB?

**ADB (Android Debug Bridge)** is a command-line tool that lets you communicate with an Android device from your computer. It’s part of the Android SDK Platform Tools.

With ADB, you can:

* Transfer files
* Install/uninstall apps
* Run shell commands on your phone
* Debug apps
* **Pull (copy) data from the device**

---

## How to use ADB (basic setup)

1. Install **ADB (Platform Tools)**
2. Enable **Developer Options** on your phone
3. Turn on **USB Debugging**
4. Connect your phone via USB

Check connection:

```bash
adb devices
```

---

## How to pull data using ADB

The command you’re looking for is:

```bash
adb pull <remote-path> <local-path>
```

### Example:

```bash
adb pull /sdcard/DCIM/ C:\Users\YourName\Desktop\photos
```

👉 This copies your phone’s camera folder to your computer.

---

## Common use cases

### 1. Pull a single file

```bash
adb pull /sdcard/file.txt
```

### 2. Pull a folder

```bash
adb pull /sdcard/Download/
```

### 3. Pull app data (important ⚠️)

```bash
adb pull /data/data/com.example.app/
```

* This **usually requires root access**
* Without root, you can’t access most app private data

---

## Bonus: Browse before pulling

You can explore files first:

```bash
adb shell
cd /sdcard/
ls
```

---

## Key limitation

ADB can only access:

* Public storage (`/sdcard/`) ✅
* System/app private data (`/data/...`) ❌ (unless rooted or debug-enabled app)

--- 

ADB is used **in the terminal**,  

### 1. Install ADB (Platform Tools)

ADB comes from the Android SDK Platform Tools.

### On macOS (since you’re using zsh):

The easiest way is with Homebrew:

```bash
brew install android-platform-tools
```

---

### 2. Check installation

After installing, run:

```bash
adb version
```

If it works, you’ll see version info instead of an error.

---

### 3. Try your original command again

```bash
adb devices
```

---

## If you don’t use Homebrew

You can also install manually:

1. Download Platform Tools from Google
2. Extract the folder
3. Navigate into it in terminal:

```bash
cd ~/Downloads/platform-tools
./adb devices
```

👉 Note the `./` — that tells terminal to run adb from the current folder.

--- 