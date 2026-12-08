# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Teacher sign-in to register or unregister students
- Public, read-only activity rosters

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Configure teacher credentials as environment variables. Do not commit credentials to the repository:

   ```
   export TEACHER_USERNAME=teacher
   export TEACHER_PASSWORD='use-a-strong-password'
   ```

3. Run the application:

   ```
   uvicorn app:app --app-dir src --reload
   ```

4. Open your browser and go to:
   - Application: http://localhost:8000
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

In production, use your deployment platform's secret manager for the credentials,
serve the application over HTTPS, and set `TEACHER_COOKIE_SECURE=true`.

## API Endpoints

| Method | Endpoint                                                          | Description                                                    |
| ------ | ----------------------------------------------------------------- | -------------------------------------------------------------- |
| GET    | `/activities`                                                     | View activities and participant rosters (public)               |
| POST   | `/teacher/login`                                                  | Sign in with configured teacher credentials                    |
| GET    | `/teacher/session`                                                | Check the current teacher session                              |
| POST   | `/teacher/logout`                                                 | Sign out and invalidate the current session                    |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Register a student (teacher session required)                  |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister a student (teacher session required)                 |

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

Activity data and teacher sessions are stored in memory, which means activity
registrations and active sessions are reset when the server restarts.
