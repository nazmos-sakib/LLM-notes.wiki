**fully documented Float32 YOLO26 Android pipeline**, 

---

# 📱 YOLO26 Float32 Android Inference Pipeline (CameraX → TFLite)

## 🔁 Overview Flow

```
CameraX (ImageProxy 640x480 RGBA)
        ↓
Convert → Bitmap
        ↓
Rotate → match PreviewView
        ↓
Letterbox → 640x640 (model input)
        ↓
Normalize[0,1] → Float32 ByteBuffer
        ↓
TFLite Inference
        ↓
Postprocess (NMS, decode)
        ↓
Scale boxes back → PreviewView
```

---

# 🧩 Step 1: CameraX Configuration

```kotlin
ImageAnalysis.Builder()
    .setTargetAspectRatio(AspectRatio.RATIO_4_3)
    .setOutputImageFormat(ImageAnalysis.OUTPUT_IMAGE_FORMAT_RGBA_8888)
```

### ✅ Result:

* Input frames: **640×480**
* Format: **RGBA (no YUV headache 🎉)**

---

# 🖼️ Step 2: ImageProxy → Bitmap

Since you're already using RGBA, conversion is straightforward.

```kotlin
fun imageProxyToBitmap(image: ImageProxy): Bitmap {
    val bitmap = Bitmap.createBitmap(
        image.width,
        image.height,
        Bitmap.Config.ARGB_8888
    )
    image.use { bitmap.copyPixelsFromBuffer(image.planes[0].buffer) }
    return bitmap
}
```

### ⚠️ Important:

* No color conversion needed (already RGBA)
* This is **fast path** vs YUV

---

# 🔄 Step 3: Rotation (CRITICAL)

CameraX frames are not aligned with `PreviewView`.

```kotlin
fun rotateBitmap(src: Bitmap, rotationDegrees: Int): Bitmap {
    val matrix = Matrix().apply {
        postRotate(rotationDegrees.toFloat())
    }
    return Bitmap.createBitmap(src, 0, 0, src.width, src.height, matrix, true)
}
```

### 📌 Source of truth:

```kotlin
imageProxy.imageInfo.rotationDegrees
```

---

# 📦 Step 4: Letterboxing → 640×640 (YOLO requirement)

You must preserve aspect ratio and pad.

## 🧠 Why:

* Model expects **square input**
* Your input is **640×480 (4:3)**

---

## ✅ Implementation

```kotlin
data class LetterboxResult(
    val bitmap: Bitmap,
    val scale: Float,
    val dx: Float,
    val dy: Float
)

fun letterbox(src: Bitmap, size: Int = 640): LetterboxResult {
    val w = src.width
    val h = src.height

    val scale = minOf(size / w.toFloat(), size / h.toFloat())
    val newW = (w * scale).toInt()
    val newH = (h * scale).toInt()

    val resized = Bitmap.createScaledBitmap(src, newW, newH, true)

    val output = Bitmap.createBitmap(size, size, Bitmap.Config.ARGB_8888)
    val canvas = Canvas(output)

    val dx = (size - newW) / 2f
    val dy = (size - newH) / 2f

    canvas.drawColor(Color.BLACK)
    canvas.drawBitmap(resized, dx, dy, null)

    return LetterboxResult(output, scale, dx, dy)
}
```

---

# 🔢 Step 5: Bitmap → Float32 ByteBuffer

## 🎯 Model expects:

* Shape: `[1, 640, 640, 3]`
* Format: **RGB**
* Range: **0.0 – 1.0**

---

## ✅ Implementation

```kotlin
fun bitmapToFloatBuffer(bitmap: Bitmap): ByteBuffer {
    val inputSize = 640
    val buffer = ByteBuffer.allocateDirect(4 * inputSize * inputSize * 3)
    buffer.order(ByteOrder.nativeOrder())

    val pixels = IntArray(inputSize * inputSize)
    bitmap.getPixels(pixels, 0, inputSize, 0, 0, inputSize, inputSize)

    for (pixel in pixels) {
        val r = ((pixel shr 16) and 0xFF) / 255f
        val g = ((pixel shr 8) and 0xFF) / 255f
        val b = (pixel and 0xFF) / 255f

        buffer.putFloat(r)
        buffer.putFloat(g)
        buffer.putFloat(b)
    }

    buffer.rewind()
    return buffer
}
```

---

# 🧠 Step 6: Inference

```kotlin
interpreter.run(inputBuffer, outputBuffer)
```

---

# 📦 Step 7: Postprocessing (YOLO Decode)

Typical YOLO26 output:

```
[x, y, w, h, conf, class...]
```

You:

1. Apply **confidence threshold**
2. Convert **xywh → xyxy**
3. Apply **NMS**

---

# 🔁 Step 8: Map Boxes Back to Original Image

This is where most pipelines break ❗

You must reverse letterboxing.

---

## ✅ Reverse Mapping

```kotlin
fun mapBoxBack(
    box: RectF,
    scale: Float,
    dx: Float,
    dy: Float
): RectF {
    return RectF(
        (box.left - dx) / scale,
        (box.top - dy) / scale,
        (box.right - dx) / scale,
        (box.bottom - dy) / scale
    )
}
```

---

# 📺 Step 9: Map to PreviewView

If your PreviewView is scaled:

* Apply **view scaling transform**

```kotlin
val scaleX = previewWidth / imageWidth.toFloat()
val scaleY = previewHeight / imageHeight.toFloat()
```

---

# ⚡ Performance Optimizations (IMPORTANT)

## 🚀 1. Avoid Bitmap allocations

* Reuse buffers
* Use a single `Bitmap` if possible

## 🚀 2. Use Interpreter options

```kotlin
val options = Interpreter.Options().apply {
    setNumThreads(4) // tune this
}
```

---

## 🚀 3. Skip unnecessary copies

* Combine rotation + letterbox if optimizing hardcore

---

# 🧨 Common Mistakes (Watch out)

❌ Forgetting rotation → wrong detections
❌ Not reversing letterbox → shifted boxes
❌ Using BGR instead of RGB
❌ Not normalizing (0–255 vs 0–1)
❌ Ignoring stride/output format

---

# 🧪 Final Sanity Checklist

✔ Input tensor = `[1, 640, 640, 3]`
✔ Float32 normalized
✔ Letterbox applied
✔ Rotation handled
✔ Output decoded correctly
✔ Boxes mapped back correctly

---
