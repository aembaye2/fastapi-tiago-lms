
# URLs once running
# Service	URL
Frontend	http://localhost:5173
Backend API	http://localhost:8000
Swagger UI	http://localhost:8000/docs
Mailcatcher (email inbox)	http://localhost:1080
Adminer (DB UI)	http://localhost:8080
Traefik UI	http://localhost:8090

# Only one user is seeded automatically: the admin superuser defined by FIRST_SUPERUSER / FIRST_SUPERUSER_PASSWORD. There is no other default user. 
You can register additional users via the frontend at http://localhost:5173/signup — the confirmation email will show up in Mailcatcher at http://localhost:1080.

# To do list:
Given this project from repo with authentication in place, thoughtfully build Course, Lesson, Quiz, Question, Assignment, Submission models and their relationships in the backend, Backend routes for those resources, Frontend pages/components for them. Please make different types of questions including multiple choice, true/false, and math algorithmic questions. Implement quiz grading logic and display results to users. Ensure that only authenticated users can access course content and submit assignments. Make also a UI to edit each type of questions and a dashboard for instructors to manage their courses, lessons, quizzes, and assignments.