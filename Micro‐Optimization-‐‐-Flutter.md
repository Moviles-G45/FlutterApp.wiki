# 🧪 Performance Profiling: 

## First:

### 📉 Before Optimization

In the initial profiling analysis using Flutter DevTools, we noticed a Jank frame occurring during the budget submission process. This means that the frame took longer than expected to render, particularly due to heavy processing on the main thread, which caused UI blocking.

<img width="442" alt="image" src="https://github.com/user-attachments/assets/fd3967ad-0cf1-4150-ad8c-f42c643068f1" />

As shown in the image above, the raster thread peaked at 13.0 ms, exceeding the 16ms threshold and causing a dropped frame.

---

### 🧩 Applied Micro-Optimization: `Isolate` for API Calls

To resolve the performance issue and improve responsiveness, we applied the following micro-optimization strategy:

* The budget saving process, including network communication and JSON serialization, was extracted from the main UI thread.
* We used `Isolate.spawn()` to run this operation asynchronously in a separate isolate, preventing any delay in the UI rendering pipeline.

<img width="387" alt="image" src="https://github.com/user-attachments/assets/fbde8233-adb5-4ee1-85a9-ee67e1e04a6a" />

This ensured that the user interface remained responsive even during the heaviest part of the operation: API submission and validation.

---

### 📈 After Optimization

After implementing the isolate optimization, we re-ran the Flutter performance profiler. The raster thread stayed consistently below the 16ms threshold. No Jank frames were detected.

<img width="442" alt="image" src="https://github.com/user-attachments/assets/b216d4a4-48ab-49c3-bd60-73cf64501ffb" />

This demonstrates that the isolate successfully offloaded the work from the UI thread, reducing lag and improving app responsiveness.

