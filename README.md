# Face Recognition Attendance System

[![Python Version](https://img.shields.io/badge/python-3.8%20%7C%203.9%20%7C%203.10%20%7C%203.11-blue.svg)](https://www.python.org/)
[![Django Version](https://img.shields.io/badge/django-5.0+-green.svg)](https://www.djangoproject.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A state-of-the-art, automated attendance management system leveraging deep learning (MTCNN & FaceNet via PyTorch) and Django. The system captures, registers, and detects faces in real-time, matching them with known database encodings to mark check-ins and check-outs automatically.

---

## 📖 Table of Contents
1. [Project Overview](#project-overview)
2. [Problem Statement](#problem-statement)
3. [Features](#features)
4. [Technology Stack](#technology-stack)
5. [System Architecture](#system-architecture)
6. [Folder Structure](#folder-structure)
7. [Installation Steps](#installation-steps)
8. [Screenshots Section](#screenshots-section)
9. [Future Enhancements](#future-enhancements)
10. [Contributing](#contributing)
11. [License](#license)

---

## 🔍 Project Overview
The **Face Recognition Attendance System** is designed to streamline and automate the process of recording attendance. By deploying advanced face detection (MTCNN) and face encoding (FaceNet/InceptionResnetV1), the system recognizes registered students in real-time from webcam or IP camera feeds. It records check-in and check-out timestamps, tracks session durations, and provides a secure dashboard for administrators to approve registrations and manage logs.

---

## ⚠️ Problem Statement
Traditional attendance systems rely on manual register calls, sign-in sheets, or RFID/biometric card scans. These approaches have major limitations:
* **Time Inefficiency:** Significant class/work time is wasted taking roll call.
* **Proxy Attendance:** Students/employees can easily log attendance for their absent peers (buddy punching).
* **High Maintenance:** Fingerprint scanners, cards, and registers incur continuous overhead costs and physically deteriorate.
* **Contact-Based Vulnerabilities:** Fingerprint scanners present hygiene risks during health outbreaks.

Our face-recognition-based solution is contactless, fast, secure, and eliminates proxy attendance.

---

## ✨ Features
* **Student Registration:** Web-based student registration form that captures a profile photo directly from the user's camera (using HTML5/JS WebRTC) and stores details.
* **Face Dataset Creation:** Auto-encodes student images using deep learning pipelines during registration, storing 512-dimensional vector encodings.
* **Real-time Face Recognition:** Captures camera feeds, runs MTCNN for face localization, extracts FaceNet representations, and compares distances against stored profiles.
* **Attendance Tracking:** Fully automated check-in and check-out flow with a cool-down timer (to prevent multiple check-ins within the same minute).
* **Attendance Management & Admin Dashboard:** View, search, and filter attendance logs by student name or date. Includes administrative approval/deauthorization flow.
* **Sound Feedback:** Audio feedback (`suc.wav` played via `pygame` mixer) to confirm successful registration, check-ins, or check-outs.

---

## 🛠️ Technology Stack
* **Backend Framework:** Django (Python)
* **Computer Vision:** OpenCV (Open Source Computer Vision Library)
* **Deep Learning models:** PyTorch, MTCNN (Face Detection), and FaceNet / InceptionResnetV1 (Face Recognition & Encodings)
* **Audio System:** Pygame (for playing sound cues)
* **Database:** SQLite (default Django relational engine)
* **Frontend:** HTML5, CSS3 (Vanilla Custom Styling), JavaScript (WebRTC webcam integration)

---

## 📐 System Architecture

Below is the conceptual flow of the Face Recognition Attendance System:

```mermaid
graph TD
    A[Student Image Upload/Capture] --> B[MTCNN Face Detection]
    B --> C[FaceNet InceptionResnetV1 Encoding]
    C --> D[Database Storage Student Profile & Vector Encodings]
    
    E[Real-time Camera Input] --> F[MTCNN Face Detection on Frame]
    F --> G[Extract Encodings for Detected Faces]
    D --> H[Compare Cosine/Euclidean Distance]
    G --> H
    
    H -->|Distance < Threshold| I[Match Found: Mark Attendance]
    H -->|Distance >= Threshold| J[Unrecognized: Alert / Ignore]
    
    I --> K[Check-in or Check-out Marked in Django DB]
    K --> L[Play Success Sound & Display Overlay]
```

---

## 📂 Folder Structure

The directory structure of the project is organized as follows:

```text
Project-Face-attandence-system/
├── Project101/                # Django project settings and routing
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py            # Main settings (utilizes .env for secrets)
│   ├── urls.py                # Top-level URL configuration
│   └── wsgi.py
├── app1/                      # Attendance System Application
│   ├── migrations/            # Django DB Migrations
│   ├── __init__.py
│   ├── admin.py               # Admin site models registration
│   ├── apps.py
│   ├── forms.py               # Registration forms
│   ├── models.py              # Models (Student, Attendance, CameraConfiguration)
│   ├── suc.wav                # Audio success notification
│   ├── tests.py
│   ├── urls.py                # Application-level endpoints
│   └── views.py               # Face Recognition & Attendance business logic
├── templates/                 # HTML View Templates
│   ├── camera_config_delete.html
│   ├── camera_config_form.html
│   ├── camera_config_list.html
│   ├── capture_student.html   # Selfie capture & registration page
│   ├── error.html
│   ├── home.html              # Landing dashboard
│   ├── login.html             # User authentication
│   ├── selfie_success.html
│   ├── student_attendance_list.html # Attendance logs display
│   ├── student_authorize.html # Admin authorization interface
│   ├── student_delete_confirm.html
│   ├── student_detail.html
│   ├── student_list.html      # Directory of registered students
│   └── success.html
├── media/                     # Uploaded media (ignored in git)
│   └── students/              # Registered student photos
├── docs/                      # Expanded technical documentation
│   ├── architecture.md
│   ├── database_design.md
│   └── face_recognition_workflow.md
├── screenshots/               # Application UI showcase screenshots
│   └── README.md
├── .env.example               # Key-value template for configuration
├── .gitignore                 # Files excluded from Version Control
├── LICENSE                    # MIT License
├── requirements.txt           # Project dependencies
└── manage.py                  # Django administrative script
```

---

## 🚀 Installation Steps

Follow these steps to run the application locally:

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/Face-Recognition-Attendance-System.git
cd Face-Recognition-Attendance-System
```

### 2. Create a Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Requirements
```bash
pip install -r requirements.txt
```

### 4. Setup Environment Variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
Open `.env` and configure your credentials.

### 5. Run Database Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Create a Superuser (Admin Account)
To manage students and configure cameras, you need an admin account:
```bash
python manage.py createsuperuser
```

### 7. Run the Server
```bash
python manage.py runserver
```
Navigate to `http://127.0.0.1:8000/` in your browser.

---

## 📸 Screenshots Section

This section displays the application interface. (Place actual images in the [screenshots/](screenshots/) folder once they are generated).

| Dashboard Home Page | Student Registration |
| :---: | :---: |
| ![Dashboard Home Page](screenshots/home-page.png) | ![Student Registration](screenshots/student-registration.png) |

| Live Face Detection & Match | Attendance Log Management |
| :---: | :---: |
| ![Face Detection](screenshots/face-detection.png) | ![Attendance Dashboard](screenshots/attendance-dashboard.png) |

---

## 🔮 Future Enhancements
* **Cloud Deployment:** Migrate media/databases to AWS S3 & RDS for scale.
* **Real-time Notifications:** Send immediate SMS or Email notifications to parents/employers upon check-in/check-out.
* **Analytics Dashboard:** Visual insights showing attendance trends, daily averages, and late-coming rates using Chart.js.
* **Multi-Camera Support:** Centralized dashboard supporting feeds from multiple network cameras simultaneously using async/multithreaded workers.

---

## 🤝 Contributing
Contributions are welcome! Please read the [CONTRIBUTING.md](CONTRIBUTING.md) to learn how to submit pull requests and report issues.

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
