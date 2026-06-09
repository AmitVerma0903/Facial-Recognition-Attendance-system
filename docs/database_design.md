# Database Design

This document details the database schema, models, and relationships used in the **Face Recognition Attendance System**. The schema is built using Django's ORM and mapped to an SQLite relational database.

---

## 🗺️ Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    STUDENT {
        bigint id PK
        varchar name "255"
        varchar email "255"
        varchar phone_number "15"
        varchar student_class "100"
        varchar image "upload_to='students/'"
        boolean authorized
    }
    
    ATTENDANCE {
        bigint id PK
        bigint student_id FK
        date date
        datetime check_in_time "NULL"
        datetime check_out_time "NULL"
    }

    CAMERA_CONFIGURATION {
        bigint id PK
        varchar name "100" "UNIQUE"
        varchar camera_source "255"
        float threshold
    }

    STUDENT ||--o{ ATTENDANCE : "has"
```

---

## 📋 Data Dictionary / Table Definitions

### 1. `app1_student`
Stores information about registered students, including their profile images used to generate face encodings.

| Field Name | Django Data Type | SQL Type | Key | Null/Blank | Default | Description |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| `id` | `BigAutoField` | `integer` | **PK** | No | *Auto-increment* | Unique identifier for the student. |
| `name` | `CharField` | `varchar(255)` | - | No | - | Full name of the student. |
| `email` | `EmailField` | `varchar(255)` | - | No | - | Email address of the student. |
| `phone_number`| `CharField` | `varchar(15)` | - | No | - | Contact phone number. |
| `student_class`| `CharField` | `varchar(100)` | - | No | - | Class or department name. |
| `image` | `ImageField` | `varchar(100)` | - | No | - | Path to the uploaded profile image. |
| `authorized` | `BooleanField` | `bool` | - | No | `False` | Registration status (must be approved by admin). |

---

### 2. `app1_attendance`
Logs the check-in and check-out times of authorized students.

| Field Name | Django Data Type | SQL Type | Key | Null/Blank | Default | Description |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| `id` | `BigAutoField` | `integer` | **PK** | No | *Auto-increment* | Unique identifier for the attendance record. |
| `student_id` | `ForeignKey` | `integer` | **FK** | No | - | References `app1_student.id` (on_delete=CASCADE). |
| `date` | `DateField` | `date` | - | No | *Current Date* | The date the attendance is recorded. |
| `check_in_time`| `DateTimeField` | `datetime` | - | Null/Blank | - | Timestamp when the student checked in. |
| `check_out_time`| `DateTimeField`| `datetime` | - | Null/Blank | - | Timestamp when the student checked out. |

#### Notes on `Attendance` Methods:
* **`mark_checked_in()`**: Sets `check_in_time` to current timestamp and saves.
* **`mark_checked_out()`**: Sets `check_out_time` to current timestamp (requires `check_in_time` to exist first).
* **`calculate_duration()`**: Returns a formatted string (e.g., `2h 15m 30s`) of duration between check-in and check-out.

---

### 3. `app1_cameraconfiguration`
Stores the configuration parameters for camera feeds, enabling support for multiple inputs (IP cameras, RTSP streams, or local webcams).

| Field Name | Django Data Type | SQL Type | Key | Null/Blank | Default | Description |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| `id` | `BigAutoField` | `integer` | **PK** | No | *Auto-increment* | Unique identifier. |
| `name` | `CharField` | `varchar(100)`| - | No (Unique) | - | A unique alias name for the camera feed. |
| `camera_source`| `CharField` | `varchar(255)`| - | No | - | System camera index (e.g., `0`, `1`) or RTSP/HTTP feed. |
| `threshold` | `FloatField` | `real` | - | No | `0.6` | The Euclidean confidence limit for recognizing a face. |

---

## 🔗 Schema Relationships & Integrity
* **Cascading Deletes:** The relationship from `Attendance` to `Student` is configured with `on_delete=models.CASCADE`. If a student profile is deleted, all their associated attendance history is permanently removed from the database to maintain referential integrity.
* **Date Uniqueness Constraint:** The view uses `get_or_create(student=student, date=current_date)` to guarantee that only one attendance record exists per student per day, containing unique check-in and check-out fields for that day.
