
# AI Task Manager

The **AI Task Manager** is a smart productivity application that leverages **Generative AI, voice recognition, and sentiment analysis** to help users organize tasks, set reminders, and manage their schedules efficiently. It integrates features such as **priority-based scheduling, progress tracking, email notifications, and focus mode recommendations**.

---

## Features

* **Voice-based Task Input** – Add tasks through voice commands.
* **Natural Language Parsing** – Extracts task details (title, deadline, priority) using NLP.
* **Priority Scheduling** – Automatically prioritizes tasks based on urgency and importance.
* **Sentiment Analysis** – Detects stress or mood from voice tone and suggests focus/break modes.
* **Email Notifications** – Option to send schedules to a provided email address.
* **Database Support** – Stores tasks persistently using a database model.
* **Streamlit Frontend** – Interactive UI for managing and visualizing tasks.
* **Logging & Config Management** – Centralized error handling and configurable environment settings.

---

## Project Structure

```
AI_Task_Manager/
│
├── app.py                     # Entry point for running the application
├── requirements.txt           # Project dependencies
│
├── nlp/
│   ├── task_parser.py         # Extracts task details from text/voice
│   ├── sentiment.py           # Analyzes sentiment from user input
│   └── voice_io.py            # Handles voice input/output
│
├── scheduler/
│   ├── task_scheduler.py      # Task scheduling logic
│   └── priority_model.py      # Priority prediction model
│
├── database/
│   ├── db_connection.py       # Database connection setup
│   ├── models.py              # Database models/schema
│   └── task_operations.py     # CRUD operations for tasks
│
├── utils/
│   ├── logger.py              # Centralized logging
│   ├── config.py              # Configuration management
│   └── helpers.py             # Utility/helper functions
│
├── notifications/
│   └── mail.py                # Handles sending task schedules via email
│
├── frontend/
│   └── streamlit_ui.py        # Streamlit-based user interface
│
├── docs/
│   ├── README.md              # Documentation
│   └── architecture.md        # System architecture overview
│
└── demo/                      # Demo files or sample runs
```

---

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/AI_Task_Manager.git
   cd AI_Task_Manager
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate   # On Linux/Mac
   venv\Scripts\activate      # On Windows
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure environment variables in `.env` (for database and email):

   ```
   DB_URI=your_database_uri
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_app_password
   ```

---

## Usage

Run the Streamlit frontend:

```bash
streamlit run frontend/streamlit_ui.py
```

This will launch the app in your browser.

* Add tasks via voice or text.
* Optionally provide an email to receive the schedule.
* Check progress, priorities, and recommendations directly in the dashboard.

---

## Requirements

* Python 3.8+
* Streamlit
* SpeechRecognition
* PyAudio
* NLTK / spaCy
* Scikit-learn
* SQLAlchemy
* smtplib (for emails)
* dotenv (for configuration)

All dependencies are listed in `requirements.txt`.



Do you want me to also **add a short "Quick Demo Workflow" section** (like step-by-step showing how a user adds a task and gets an email), or should we keep it minimal and professional?
