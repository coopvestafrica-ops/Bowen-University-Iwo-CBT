# Bowen University Iwo CBT System
## Designed & Developed by: Ayanlowo Olatunji Ayobami
### Contact: +2347038193753

A complete Computer-Based Testing (CBT) system built with Flask. Perfect for schools, colleges, and online examination platforms.

## Features

### For Teachers
- ✅ Create and manage exams
- ✅ Add multiple choice questions
- ✅ Set exam duration and marks
- ✅ Activate/deactivate exams
- ✅ View student results and analytics
- ✅ Delete exams and questions

### For Students
- ✅ View available exams
- ✅ Take exams with timer
- ✅ Navigate between questions
- ✅ Auto-save answers
- ✅ View results and answer review
- ✅ Automatic exam submission when time expires

## Quick Start

### 1. Install Dependencies
```bash
cd CBT-Exam
pip install -r requirements.txt
```

### 2. Run the Application
```bash
python app.py
```

### 3. Open in Browser
Navigate to: `http://localhost:5000`

## How to Use

### Create Teacher Account
1. Click "Register here" on the login page
2. Select "Teacher" role
3. Fill in your details and click "Create Account"

### Create an Exam (as Teacher)
1. Login with your teacher account
2. Click "Create New Exam"
3. Enter exam title, description, and duration
4. Click "Create Exam"
5. Add questions using the form on the left
6. For each question:
   - Enter the question text
   - Enter 4 options (A, B, C, D)
   - Select the correct answer
   - Set marks for the question
7. Your exam is ready when published!

### Take an Exam (as Student)
1. Create a student account (select "Student" role)
2. Login with student credentials
3. Click "Start Exam" on any available exam
4. Read instructions and click "Start Exam"
5. Answer questions by clicking on options
6. Navigate between questions using the panel on the left
7. Click "Submit Exam" when done

## Screenshots

The system includes:
- Modern, responsive UI
- Countdown timer during exams
- Question navigation panel
- Automatic answer saving
- Detailed result view with answer review

## Tech Stack

- **Backend**: Flask (Python)
- **Database**: SQLite
- **Frontend**: HTML5, CSS3, Bootstrap 5
- **Authentication**: Flask-Login, Flask-Bcrypt

## Project Structure

```
CBT-Exam/
├── app.py              # Main Flask application
├── models.py           # Database models
├── requirements.txt    # Python dependencies
├── templates/          # HTML templates
│   ├── base.html
│   ├── login.html
│   ├── register.html
│   ├── student_dashboard.html
│   ├── teacher_dashboard.html
│   ├── create_exam.html
│   ├── manage_exam.html
│   ├── exam_results.html
│   ├── exam_info.html
│   ├── take_exam.html
│   ├── submit_exam.html
│   └── exam_result.html
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
└── README.md
```

## License

This project is open source and available for educational use.
