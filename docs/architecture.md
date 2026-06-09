# System Architecture

This document describes the high-level architecture and processing pipelines for the **Face Recognition Attendance System**.

---

## 🏗️ High-Level System Architecture

The application follows a traditional Model-View-Template (MVT) architecture pattern provided by Django, combined with a decoupled processing layer for computer vision and deep learning tasks.

```mermaid
graph LR
    User[Client / Browser] <--> Templates[Django Templates / HTML / JS]
    Templates <--> Views[Django Views / Controller]
    Views <--> Models[Django Models / ORM]
    Models <--> DB[(SQLite Database)]
    
    Views <--> CV_Engine[Computer Vision & Deep Learning Engine]
    CV_Engine <--> PyTorch[PyTorch - MTCNN & FaceNet]
    CV_Engine <--> OpenCV[OpenCV - Camera Capture]
```

---

## 🖥️ Frontend Flow

The frontend consists of responsive HTML templates styled with customized CSS. The registration interface leverages standard browser APIs to access capture devices.

```mermaid
sequenceDiagram
    participant User as User / Browser
    participant JS as Javascript (WebRTC)
    participant Django as Django backend
    
    User->>Django: Request registration page (/capture-student)
    Django-->>User: Render capture_student.html
    User->>JS: Allow camera permission access
    JS->>User: Display live camera stream on <video> canvas
    User->>JS: Click "Capture" button
    JS->>JS: Draw frame on canvas, convert to Base64 (Data URI)
    User->>JS: Fill name, email, class & click "Submit"
    JS->>Django: POST form data (including Base64 image payload)
    Django->>Django: Save student to database (unauthorized status)
    Django-->>User: Redirect to Success confirmation
```

---

## ⚙️ Backend Flow

The backend handles request routing, templates rendering, database interactions, authentication, and controls camera workers in separate threads.

* **Thread-based Camera Handling:** To avoid blocking the main server runtime (WSGI web workers), every camera configuration is spun up as a separate, background thread (`threading.Thread`) managed by the `capture_and_recognize` view.
* **Worker Threads:** Threads communicate errors back to the main thread, handle frame reads from OpenCV, and perform deep learning calculations.

---

## 👤 Face Recognition Pipeline

The face recognition subsystem uses deep convolutional networks via `facenet_pytorch`.

```mermaid
graph TD
    A[Frame Captured from Camera] --> B[Convert BGR to RGB]
    B --> C[MTCNN Face Detector]
    C -->|Detect Bounding Boxes| D{Face Found?}
    D -->|No| A
    D -->|Yes| E[Crop & Resize face to 160x160]
    E --> F[Normalize Image Tensor / 255.0]
    F --> G[Pass to InceptionResnetV1 Model]
    G --> H[Generate 512-dimensional Encoding Vector]
    H --> I[Compare with Database Encodings using L2 Norm]
    I --> J{Distance < Threshold?}
    J -->|Yes| K[Identify Registered Student]
    J -->|No| L[Mark as 'Not Recognized']
```

---

## 📅 Attendance Pipeline

The system manages check-in and check-out logs automatically with safety mechanisms:

```mermaid
flowchart TD
    A[Face Recognized: student_name] --> B{Fetch Today's Attendance Record}
    B -->|None Exists| C[Create New Attendance Record]
    C --> D[Mark check_in_time = Now]
    D --> E[Play Success Sound & Display Overlay]
    
    B -->|Record Exists| F{Has Check-out Time?}
    F -->|Yes| G[Already Checked Out Today - Ignore]
    F -->|No| H{Time since Check-in >= 60 seconds?}
    H -->|Yes| I[Mark check_out_time = Now]
    I --> J[Play Success Sound & Display Checked Out Overlay]
    H -->|No| K[Checked In Recently - Display Overlay & Ignore]
```

