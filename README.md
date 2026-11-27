# YOLO Assignment: Four Practical Computer Vision Tasks

**Student:** Youmna Awad

This repository contains four YOLO-based computer vision subtasks built with Ultralytics YOLO, OpenCV and Roboflow (run on Google Colab).

> Videos are large, so they are hosted on Google Drive. Links are below.

---

## Subtask 1: Fire and Smoke Detection
- **Notebook:** `SubTask1 - Fire Smoke Detection/Youmna_Awad_fire_smoke_detection.ipynb`
- **Dataset:** Roboflow `gfo-fc1de / fire-and-smoke-detector-yykya`, version 14 (classes: fire, smoke)
- **Model:** YOLO11n, image size 640, 50 epochs
- **Input video:** [Watch / download](https://drive.google.com/drive/folders/1jcA-Z_6BpFL7XiGPz6Va9bySjM6vPLcU?usp=drive_link)
- **Output video (predictions):** [Watch / download](https://drive.google.com/drive/folders/1SAEkKSUPIrtqpnCY4XLLcR9XlJYaf_g4?usp=drive_link)

## Subtask 2: Object Counting in Video
- **Notebook:** `SubTask2 - Object Counting/Youmna_Awad_object_counting.ipynb`
- **Model:** pretrained YOLO11n (COCO) with Ultralytics `ObjectCounter`
- **Counting line:** (x1, y1) = (..., ...), (x2, y2) = (..., ...)
- **Final count:** IN = ..., OUT = ...
- **Input video:** [Watch / download](https://drive.google.com/file/d/1gSie2hazwTGHQYxHtuU2NDUKrDzXQDVW/view?usp=drive_link)
- **Output video:** [Watch / download](https://drive.google.com/file/d/1M0xTYr2zfT5QUt69ZhRi8A7xX1pNSrgL/view?usp=drive_link)

## Subtask 3: VisionEye Object Mapping
- **Notebook:** `SubTask3 - VisionEye/Youmna_Awad_visioneye_mapping.ipynb`
- **Model:** YOLO11n, selected classes: person, car
- **Input video:** [Watch / download](https://drive.google.com/file/d/19ucyrH_pGoCuYqdAaz0ueL7BU4DPd_V9/view?usp=drive_link)
- **Output video:** [Watch / download](https://drive.google.com/file/d/13OUKHGKWT2noTD9oC9rzgLZZc5Naw-sM/view?usp=drive_link)

## Subtask 4: Custom Detection on the Neural Ocean Dataset
- **Notebook:** `SubTask4 - Neural Ocean/Youmna_Awad_neural_ocean_detection.ipynb`
- **Dataset:** Roboflow `neural-ocean / neural_ocean`, version 3
- **Model:** YOLO11s, 60 epochs, image size 832, SGD, patience 10
- **Weights:** `best.pt`, `last.pt` ([download](PUT_DRIVE_LINK_HERE) if not included in the folder)
- **Test images and predictions:** shown inside the notebook

---

## How to run
1. Open a notebook in Google Colab and set the runtime to GPU.
2. Add your own Roboflow API key where the notebook says `PUT_YOUR_API_KEY_HERE`.
3. Upload your input video when the notebook asks, then run all cells.

## Notes and limitations
- Results depend on video quality, lighting and object size.
- The nano model is fast but less accurate than larger YOLO models.
