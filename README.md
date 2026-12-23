# AI-Powered Fitness Coach

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/) 
[![Django](https://img.shields.io/badge/Django-5.2-green.svg)](https://www.djangoproject.com/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-red.svg)](https://opencv.org/)

An AI-powered fitness web application that uses computer vision to track exercise movements in real time through a camera. The system analyzes posture, counts repetitions, estimates accuracy and calories, records workout sessions, and provides personalized workout and nutrition insights using Google Gemini.

## Features

- Real-time camera-based exercise tracking
- Push-up, sit-up, and squat detection
- Automatic repetition counting
- Exercise form and posture feedback
- Accuracy and calorie estimation
- Workout recording with FFmpeg conversion to browser-compatible MP4
- Personal fitness profile and BMI tracking
- 7-day calorie and exercise statistics
- Monthly BMI history charts
- Login activity calendar
- AI-generated workout insights and diet suggestions
- AI fitness chat based on the user's recent workout and BMI data
- Registration, login, password recovery, profile editing, and account deletion

## Tech Stack

- **Backend:** Django 5.2
- **Computer Vision:** OpenCV and MediaPipe
- **Pose Detection:** MediaPipe Pose Landmarker
- **AI:** Google Gemini API
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript, Chart.js
- **Video Processing:** FFmpeg
- **Email:** Django SMTP backend

## Prerequisites

- Python 3.10 or newer
- `pip` and virtual environment support
- A webcam
- FFmpeg installed and available on `PATH`
- A Google Gemini API key

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/devanandukkt/AI_powered_fitness_coach.git
cd AI_powered_fitness_coach
```

### 2. Create and activate a virtual environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

This repository does not currently include a `requirements.txt`. Install the packages used by the project:

```bash
pip install django django-extensions python-dotenv opencv-python mediapipe numpy google-genai
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
```

The application loads this variable in `AI_Fit/settings.py`.

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Create an administrator account (optional)

```bash
python manage.py createsuperuser
```

### 7. Start the development server

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser.

For camera access in a production or remote environment, serve the application through HTTPS. The repository includes certificate files, but they should be replaced or removed and not committed when hosting publicly.

## Gemini Configuration

The application uses the Gemini API for:

- Personalized workout insights
- Diet recommendations
- Interactive fitness chat

Set `GEMINI_API_KEY` in `.env` before starting Django.

> API usage may incur charges depending on your Google AI plan and usage limits.

## Email Configuration

Password recovery sends a temporary password through the configured SMTP account. Before deploying, replace the email credentials in `AI_Fit/settings.py` with environment-based values and use a Gmail application password or another SMTP provider.

Never commit real SMTP passwords or API keys to the repository.

## Security Notice

This repository currently contains hardcoded application settings and potentially sensitive values, including a Django secret key and SMTP credentials. Before any public deployment:

1. Generate a new Django `SECRET_KEY`.
2. Move `GEMINI_API_KEY`, SMTP credentials, and the Django secret key to environment variables.
3. Set `DEBUG = False`.
4. Configure a restricted `ALLOWED_HOSTS` list.
5. Rotate any credentials that may already have been exposed.
6. Remove committed private certificate/key material when it is not required.

## Usage

1. Register a new account and enter height, weight, age, gender, and name.
2. Sign in and open the fitness dashboard.
3. Choose Push Up, Sit Up, or Squat.
4. Allow browser camera access and position your full body clearly in frame.
5. Perform the exercise while the detector tracks landmarks and counts repetitions.
6. Stop the session to review the saved workout video.
7. Save the session to update workout history and charts.
8. Open AI Insights or AI Chat for personalized feedback.

## Supported Exercises

| Exercise | Tracking | Output |
|---|---|---|
| Push Up | Elbow and body angles | Repetition count, accuracy, calories |
| Sit Up | Torso movement and hip/shoulder landmarks | Repetition count, accuracy, calories |
| Squat | Knee, hip, and torso angles | Repetition count, accuracy, calories |

## Project Structure

```text
AI_powered_fitness_coach/
├── AI_Fit/                 # Django project settings and URLs
├── myapp/                  # Main application
│   ├── exercise_model/     # MediaPipe exercise detectors
│   ├── migrations/         # Database migrations
│   ├── templates/          # Django HTML templates
│   ├── models.py           # User, BMI, workout, and activity models
│   ├── views.py            # Web and camera-processing endpoints
│   ├── forms.py            # Registration and profile forms
│   ├── suggestion.py       # User context and Gemini request helpers
│   └── urls.py             # Application routes
├── static/                 # CSS, images, and videos
├── db.sqlite3              # SQLite database
├── manage.py               # Django command-line entry point
└── .env                    # Local environment variables (create manually)
```

## Useful Routes

| Route | Description |
|---|---|
| `/` | Dashboard and fitness statistics |
| `/register/` | Create an account |
| `/login/` | Sign in |
| `/profile/` | View profile and activity calendar |
| `/exercise/?exercise_type=pushup` | Push-up exercise session |
| `/exercise/?exercise_type=squat` | Squat exercise session |
| `/exercise/?exercise_type=situp` | Sit-up exercise session |
| `/admin/` | Django administration |

## Development Commands

```bash
# Start development server
python manage.py runserver

# Create migration files after model changes
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Run Django checks
python manage.py check

# Run tests
python manage.py test

# Open Django shell
python manage.py shell
```

## Troubleshooting

### Camera is unavailable

- Check that the browser has camera permission.
- Close applications that may already be using the webcam.
- Use `localhost` or HTTPS for camera access.

### MediaPipe model cannot be loaded

Ensure `myapp/pose_landmarker_lite.task` exists and that the application can read it from disk.

### Gemini API errors

- Confirm `GEMINI_API_KEY` is set in `.env`.
- Verify API access and quota in Google AI Studio.
- Restart Django after changing `.env`.

### FFmpeg warning or missing videos

Install FFmpeg and verify that this command works:

```bash
ffmpeg -version
```

The application can fall back to the original raw MP4 if conversion fails.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request with a clear description and testing notes.

## License

No license has been added to this repository. Add a license file before defining public reuse, modification, and distribution terms.

## Acknowledgements

- Django
- OpenCV
- MediaPipe
- Google Gemini
- Chart.js