# Face Recognition Workflow

This document explains the deep learning and computer vision pipeline utilized by the **Face Recognition Attendance System** to detect, encode, and recognize students.

---

## 🚀 Pipeline Overview

Instead of using the traditional, CPU-heavy HOG/dlib `face_recognition` library, this system uses PyTorch-based state-of-the-art models for real-time inference speed, high precision, and compatibility with GPU acceleration:

1. **MTCNN (Multi-task Cascaded Convolutional Networks)**: For highly robust face detection and alignment.
2. **InceptionResnetV1 (FaceNet)**: Trained on `vggface2` to extract high-quality 512-dimensional face embeddings.
3. **Pygame Sound Engine**: For real-time audible success triggers.

---

## 🛠️ Step-by-Step Execution Workflow

### 1. Model Initialization (`app1/views.py`)
```python
from facenet_pytorch import MTCNN, InceptionResnetV1
import torch

# MTCNN is initialized to detect multiple faces per frame and keep bounding box coordinates
mtcnn = MTCNN(keep_all=True)

# Pre-trained InceptionResnetV1 (FaceNet) is loaded on eval mode
resnet = InceptionResnetV1(pretrained='vggface2').eval()
```

### 2. Student Registration & Dataset Encoding
When a student registers:
1. They capture their photo through the web interface.
2. The image is saved under the `media/students/` folder.
3. When the live face recognition view is loaded, `encode_uploaded_images()` retrieves all authorized student images, processes them using `detect_and_encode()`, and saves the generated 512-dimensional vector encodings into memory:

```python
def detect_and_encode(image):
    with torch.no_grad():
        boxes, _ = mtcnn.detect(image)
        if boxes is not None:
            faces = []
            for box in boxes:
                # Crop and resize detected face
                face = image[int(box[1]):int(box[3]), int(box[0]):int(box[2])]
                if face.size == 0:
                    continue
                face = cv2.resize(face, (160, 160))
                # Transpose dimensions for PyTorch format [Channels, Height, Width]
                face = np.transpose(face, (2, 0, 1)).astype(np.float32) / 255.0
                face_tensor = torch.tensor(face).unsqueeze(0)
                # Obtain 512-dimensional vector representation
                encoding = resnet(face_tensor).detach().numpy().flatten()
                faces.append(encoding)
            return faces
    return []
```

### 3. Live Recognition and Distance Matching
When frames are captured in real-time by OpenCV:
1. The frame is converted to RGB.
2. Any faces present in the frame are detected and encoded via `detect_and_encode()`.
3. The newly generated face encoding is compared against the database of known encodings using the Euclidean distance (`L2 norm`):

```python
def recognize_faces(known_encodings, known_names, test_encodings, threshold=0.6):
    recognized_names = []
    for test_encoding in test_encodings:
        # Calculate L2 (Euclidean) distance between the test encoding and all known encodings
        distances = np.linalg.norm(known_encodings - test_encoding, axis=1)
        min_distance_idx = np.argmin(distances)
        
        # Verify if distance falls below confidence threshold
        if distances[min_distance_idx] < threshold:
            recognized_names.append(known_names[min_distance_idx])
        else:
            recognized_names.append('Not Recognized')
    return recognized_names
```

### 4. Attendance Marking & Success Feedback
If a face is recognized as a registered student:
* The system checks the database for today's record.
* If a new record is created (representing a **Check-In**), the system plays `suc.wav` using `pygame.mixer` and displays a green overlay confirmation on the OpenCV frame.
* If a record already exists, it verifies if at least **60 seconds** have passed since the check-in time. If yes, it logs a **Check-Out**, updates the database, plays the success sound, and shows a red checkout overlay.
