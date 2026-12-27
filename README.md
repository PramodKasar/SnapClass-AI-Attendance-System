# SnapClass: AI Attendance System

A Streamlit app that takes classroom attendance using face recognition or voice recognition, with separate portals for teachers and students.

**Live app:** https://snapclass-main.streamlit.app

## Features

**Teachers**
- Register and log in with a username and password (hashed with bcrypt)
- Create subjects and share them by code, link or QR code
- Take attendance from one or more classroom photos, or from a voice recording
- Review results before saving them
- View attendance records by class session

**Students**
- Log in with FaceID, or register a new profile with a face photo
- Optionally add a voice sample for voice attendance
- Enroll in or leave subjects
- See total and attended classes for each subject

## How recognition works

**Face:** dlib detects faces and produces a 128-value embedding for each. A linear SVM picks the closest registered student, and the match is accepted only if the embedding distance is 0.6 or less.

**Voice:** Librosa splits the recording at silences, and Resemblyzer creates an embedding for each segment of at least 0.5 seconds. Each is compared with the voice profiles of enrolled students, with a similarity threshold of 0.65.

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

| Layer | Technology | Used for |
|---|---|---|
| Language | Python 3.11 | Whole application |
| Interface | Streamlit, HTML, CSS | Pages, dialogs, camera and audio input, styling |
| Face recognition | dlib, face_recognition_models | Face detection and 128-value embeddings |
| Classification | scikit-learn (linear SVM) | Matching faces to students |
| Voice recognition | Resemblyzer, Librosa | Voice embeddings and audio segmentation |
| Database | Supabase (PostgreSQL) | Users, subjects, enrollments and attendance |
| Security | bcrypt | Teacher password hashing |
| Data | NumPy, pandas | Embedding math and attendance reports |
| Utilities | segno, Pillow | QR codes and image handling |

## Project structure

```
├── app.py               # Entry point and routing
├── requirements.txt
└── src/
    ├── screens/         # Home, teacher and student screens
    ├── components/      # Dialogs, header, footer, subject cards
    ├── pipelines/       # Face and voice recognition
    ├── database/        # Supabase client and queries
    └── ui/              # Styling
```

## Getting started

### Prerequisites

- Python 3.11
- Git
- A [Supabase](https://supabase.com) project
- A camera and microphone

### 1. Install

```bash
git clone https://github.com/PramodKasar/SnapClass-AI-Attendance-System.git
cd SnapClass-AI-Attendance-System

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

On Windows, installing Resemblyzer’s `webrtcvad` dependency may require Microsoft C++ Build Tools.

### 2. Set up the database

Run this in the Supabase SQL editor:

```sql
create table teachers (
  teacher_id bigint generated always as identity primary key,
  username text unique not null,
  password text not null,
  name text not null
);

create table students (
  student_id bigint generated always as identity primary key,
  name text not null,
  face_embedding jsonb,
  voice_embedding jsonb
);

create table subjects (
  subject_id bigint generated always as identity primary key,
  subject_code text unique not null,
  name text not null,
  section text not null,
  teacher_id bigint not null references teachers on delete cascade
);

create table subject_students (
  subject_id bigint references subjects on delete cascade,
  student_id bigint references students on delete cascade,
  primary key (subject_id, student_id)
);

create table attendance_logs (
  id bigint generated always as identity primary key,
  student_id bigint not null references students on delete cascade,
  subject_id bigint not null references subjects on delete cascade,
  timestamp timestamp not null,
  is_present boolean not null default false
);

alter table teachers enable row level security;
alter table students enable row level security;
alter table subjects enable row level security;
alter table subject_students enable row level security;
alter table attendance_logs enable row level security;
```

### 3. Add your credentials

Create `.streamlit/secrets.toml`:

```toml
SUPABASE_URL = "https://your-project.supabase.co"
SUPABASE_KEY = "your-service-role-key"
```

The service role key bypasses row level security. Keep it on the server and never commit this file.

### 4. Run

```bash
streamlit run app.py
```

## Usage

1. A teacher registers, creates a subject and shares its code.
2. Students create a FaceID profile and enroll.
3. The teacher selects the subject, then adds classroom photos or records audio.
4. The teacher checks the results and clicks **Confirm & Save**.

To use share links with your own deployment, change `app_domain` in `src/components/dialog_share_subject.py`.

## Limitations

- There is no liveness detection, so a photo of a student could pass face recognition.
- Accuracy depends on lighting, camera quality, face angle and background noise.
- Face and voice embeddings are biometric data. Get students’ consent and protect the database.

## Author

Created by [Pramod Kasar](https://github.com/PramodKasar).
