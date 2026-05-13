

# 🧠 1. What is the output shape of a YOLO Pose model?

Unlike detection (`[1, 300, 6]` → x, y, w, h, conf, class), pose models output:

### ✅ Typical YOLO Pose output:

```
[1, N, (5 + num_classes + num_keypoints * 3)]
```

For **COCO pose (17 keypoints)**:

```
[1, N, (5 + num_classes + 17*3)]
```

If `num_classes = 1` (person only), then:

```
5 + 1 + 51 = 57
```

👉 So output becomes:

```
[1, N, 57]
```

---

## 📦 What each value means

For each detection (row):

```
[x, y, w, h, obj_conf, class_conf, 
 kpt1_x, kpt1_y, kpt1_conf,
 kpt2_x, kpt2_y, kpt2_conf,
 ...
 kpt17_x, kpt17_y, kpt17_conf]
```

### 🔍 Breakdown:

* `x, y` → center of box (normalized or scaled depending on export)
* `w, h` → width & height
* `obj_conf` → object confidence
* `class_conf` → class probability
* Each keypoint:

  * `x, y` → location
  * `conf` → visibility score

---

# ⚙️ 2. What happens when you run:

```java
tflite.run(inputBuffer, outputBuffer);
```

### You must define output buffer properly

Example:

```java
float[][][] output = new float[1][N][57];
```

⚠️ Important:

* `N` depends on model export (often **8400, 25200, or 300**)
* You can inspect it via Netron or logs

---

# 🔎 3. How to inspect your actual TFLite output shape

### Option A: Print tensor info

```java
Tensor outputTensor = tflite.getOutputTensor(0);
int[] shape = outputTensor.shape();

Log.d("TFLITE", Arrays.toString(shape));
```

👉 This tells you exact shape like:

```
[1, 8400, 57]
```

---

# 🧮 4. Post-processing (VERY IMPORTANT)

YOLO models **do NOT return final detections**. You must:

### Steps:

1. Loop over all `N`
2. Filter by confidence
3. Convert box format
4. Apply **Non-Max Suppression (NMS)**

---

## ✏️ Example parsing:

```java
for (int i = 0; i < N; i++) {
    float objConf = output[0][i][4];

    if (objConf < 0.5) continue;

    float cx = output[0][i][0];
    float cy = output[0][i][1];
    float w  = output[0][i][2];
    float h  = output[0][i][3];

    float x1 = cx - w / 2;
    float y1 = cy - h / 2;
    float x2 = cx + w / 2;
    float y2 = cy + h / 2;

    // Keypoints start at index 6
    int kptStart = 6;

    for (int k = 0; k < 17; k++) {
        float kx = output[0][i][kptStart + k*3];
        float ky = output[0][i][kptStart + k*3 + 1];
        float kc = output[0][i][kptStart + k*3 + 2];
    }
}
```

---

# 🎨 5. Drawing on Android Canvas

Yes — **Canvas is exactly what you should use** ✅

---

## 🖼️ Basic drawing flow

### Step 1: Create a custom View

```java
public class OverlayView extends View {

    List<Detection> detections;

    Paint boxPaint;
    Paint keypointPaint;

    public OverlayView(Context context) {
        super(context);

        boxPaint = new Paint();
        boxPaint.setColor(Color.RED);
        boxPaint.setStyle(Paint.Style.STROKE);
        boxPaint.setStrokeWidth(5);

        keypointPaint = new Paint();
        keypointPaint.setColor(Color.GREEN);
        keypointPaint.setStyle(Paint.Style.FILL);
    }

    public void setDetections(List<Detection> detections) {
        this.detections = detections;
        invalidate();
    }
```

---

### Step 2: Draw results

```java
@Override
protected void onDraw(Canvas canvas) {
    super.onDraw(canvas);

    if (detections == null) return;

    for (Detection det : detections) {

        // Draw bounding box
        canvas.drawRect(det.x1, det.y1, det.x2, det.y2, boxPaint);

        // Draw keypoints
        for (Keypoint kp : det.keypoints) {
            if (kp.conf > 0.5) {
                canvas.drawCircle(kp.x, kp.y, 8, keypointPaint);
            }
        }
    }
}
```

---

# 🔗 6. Scaling coordinates correctly (IMPORTANT)

Model outputs are usually:

* **normalized (0–1)** OR
* **relative to input size (e.g., 640x640)**

You must map them to screen:

```java
float scaleX = viewWidth / modelInputWidth;
float scaleY = viewHeight / modelInputHeight;

float screenX = modelX * scaleX;
float screenY = modelY * scaleY;
```

---

# 🧩 7. Skeleton connections (optional but recommended)

To draw pose lines:

Example connections (COCO):

```
0-1 (nose-eye)
5-7 (shoulder-elbow)
7-9 (elbow-wrist)
...
```

```java
canvas.drawLine(x1, y1, x2, y2, linePaint);
```

---

# 🚨 Common mistakes

* ❌ Forgetting NMS → too many boxes
* ❌ Not scaling coordinates
* ❌ Using wrong output shape
* ❌ Not checking keypoint confidence
* ❌ Assuming `[1, 300, 6]` (that’s detection only)

---

# ✅ Summary

* Pose output = bounding box + **keypoints**
* Shape ≈ `[1, N, 57]` (for 17 keypoints)
* You must:

  * parse manually
  * apply filtering + NMS
  * draw with Canvas

---