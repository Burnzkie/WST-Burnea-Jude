# Web System and Technologies – Hands-On Activity 1 (Week 1)

## 1. Student Name

Jude Burnea

## 2. Course and Section

BSIT 3 (no section)

## 3. Activity Title

Web System and Technologies – Hands-On Activity 1 (Week 1)

## 4. Activity Objectives

- To verify that the tools needed for web development are installed and working on my computer.
- To set up a GitHub repository for this subject and organize it properly.
- To analyze an existing web application and understand how its parts work together.
- To create a conceptual web architecture diagram for a Task Management Web Service.
- To document the activity clearly using Markdown.

## 5. Installed Development Tools

| Tool | Version / Status |
|---|---|
| Visual Studio Code | Installed (used to edit the repository) |
| Google Chrome | Installed (used for GitHub and web access) |
| Git | 2.51.0.windows.2 |
| PHP | 8.3.31 |
| Composer | 2.8.12 |
| Node.js | v22.20.0 |
| NPM | 10.9.3 |
| Postman | Installed (desktop app) |

## 6. Development Environment Verification

I ran each version command in Windows PowerShell to confirm that the tool is installed and can be found in my system PATH. Each command returned a version number without errors.

| Command | What it verifies | Screenshot |
|---|---|---|
| `git --version` | Git is installed | ![Git version](screenshots/git-version.png) |
| `php --version` | PHP is installed and accessible | ![PHP version](screenshots/php-version.png) |
| `composer --version` | Composer is installed and detects PHP | ![Composer version](screenshots/composer-version.png) |
| `node --version` | Node.js is installed | ![Node version](screenshots/node-version.png) |
| `npm --version` | NPM is installed | ![NPM version](screenshots/npm-version.png) |

I also opened the Postman desktop app to confirm that it is installed and working.

![Postman verification](screenshots/postman-verification.png)

## 7. Existing Web Application Analysis Summary

For the analysis, I chose **Google Classroom** because I use it as a student. The full document is in [web-application-analysis.md](web-application-analysis.md).

In summary:

- **Purpose:** Helps teachers and students manage classes, announcements, assignments, and grades online.
- **Users:** Students, teachers, and school administrators.
- **Visible frontend features:** Class cards, the Stream and Classwork tabs, assignment submission, private comments, grades, a to-do list, and notifications.
- **Possible backend processes:** Sign-in and authentication, role-based access, joining a class using a code, file upload handling, submission tracking, grading, and notifications.
- **Possible stored information:** Users, classes, enrollments, posts, assignments, submissions, grades, comments, and notifications.
- **Client-server communication:** The browser sends HTTPS requests to the server, and the server responds with the data needed to display the page.

The backend and database parts are my own conceptual understanding. They do not describe Google's actual internal design.

## 8. Web Architecture Diagram and Explanation

The diagram below shows the proposed **Task Management Web Service**.

![Web Architecture Diagram](web-architecture-diagram.png)

The architecture is divided into three layers:

**Presentation Layer**
- **User / Client:** The person who uses the system, such as a task owner or team member.
- **Web Browser:** The program used to open the application.
- **Frontend Application:** The user interface built with HTML, CSS, and JavaScript.

**Application Layer**
- **REST API:** The set of endpoints (for example, `/api/tasks`) that receives requests from the frontend.
- **Laravel Backend Application:** Handles validation, business logic, and request processing.

**Data Layer**
- **MySQL / PostgreSQL Database:** Stores and retrieves data such as users and tasks.

**Request flow:** Client → Browser → Frontend → (HTTP/HTTPS Request) → REST API → Laravel Backend → (SQL Query) → Database.

**Response flow:** Database → (Query Result) → Laravel Backend → REST API → (JSON Response) → Frontend → Browser → Client.

The frontend never connects to the database directly. All requests pass through the REST API and the Laravel backend, which helps keep the data protected and the system organized.

## 9. Learning Reflection

**What did you learn from this laboratory activity?**

I learned how to check whether my development tools are installed by using version commands in PowerShell. I also practiced setting up a GitHub repository, cloning it to my computer, and organizing the files in folders. Analyzing Google Classroom helped me see that a simple action like clicking "Turn in" involves the browser, the server, and the database working together. Creating the architecture diagram helped me understand how the layers are separated.

**Why is proper web architecture important in application development?**

Proper web architecture makes an application easier to build, understand, and fix. When the presentation, application, and data layers are separated, each part has its own job. If there is a problem, it is easier to find where it happened. It also helps with security, because the database is not exposed directly to the user, and it makes the system easier to expand later.

**How can Git and GitHub help you in your future development projects?**

Git lets me save the progress of my projects and go back to an earlier version if I make a mistake. GitHub keeps my work online, so it is backed up and I can access it from different computers. It will also help when I work with classmates or other developers, since we can share code and see the history of changes. A well-organized repository can also serve as proof of my work in the future.
