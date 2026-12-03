# Web Application Analysis: Google Classroom

**Student:** Jude Burnea
**Course:** BSIT 3 – Web Systems and Technologies
**Activity:** Week 1 Hands-On Activity

> **Note:** I use Google Classroom as a student, so the frontend section is based on what I can see and do in the application. The backend, database, and communication sections are my own conceptual understanding of how a web application like this could work. They are not Google's actual internal design, which is not public.

---

## 1. Name and Purpose

**Name:** Google Classroom

**Purpose:** Google Classroom is a web-based learning platform that helps teachers and students manage coursework online. Teachers can post announcements, assignments, and learning materials, while students can view them, submit their work, and check feedback in one place. It reduces the need for paper handouts and makes it easier to keep track of deadlines.

## 2. Intended Users

- **Students** join classes using a class code or an invitation, view classwork, submit assignments, and read comments from teachers.
- **Teachers** create classes, post materials and assignments, review submissions, and give grades and feedback.
- **School administrators** manage accounts for the school or institution (this is based on what I understand about Google Workspace for Education, since I have not used an admin account).    

## 3. Visible Frontend Features

These are the features I can see directly as a student:

| Feature | What I see and do |
|---|---|
| **Class cards on the home page** | Each class I joined appears as a card with the subject name. Clicking it opens that class. |
| **Join class** | A "+" button lets me enter a class code to join a new class. |
| **Stream tab** | Shows announcements and posts from the teacher in order, with a comment box under each post. |
| **Classwork tab** | Lists assignments, quizzes, and materials, often grouped by topic. Each shows a due date. |
| **Assignment page** | Shows instructions and attached files. I can upload my work or link a Google Doc, then click Turn in. |
| **Private comments** | I can send a private message to the teacher about my submission. |
| **People tab** | Shows the teacher and classmates in the class. |
| **Grades and feedback** | After checking, I can see my score and the teacher's comments. |
| **To-do list** | Shows work that is assigned, missing, or done across all my classes. |
| **Notifications** | Alerts me about new posts, due dates, and returned work. |

## 4. Possible Backend Processes

The frontend only shows the page, so the processes below are what I think happen behind the scenes when I use it.

- **Authentication:** When I sign in with my school Google account, the server checks my identity and decides what I am allowed to access. A student should not be able to open the teacher's grading page.
- **Authorization:** The server checks my role (student or teacher) for every request. For example, only teachers can create assignments.
- **Joining a class:** When I enter a class code, the server checks if the code exists and then adds me to that class's member list.
- **Loading class content:** When I open a class, the server finds the posts and assignments for that class and sends them back.
- **File upload handling:** When I submit a file, the server receives it, checks it, stores it, and links it to my submission.
- **Submission tracking:** When I click "Turn in," the server records the time and marks my work as submitted. It can also compare the time with the due date to mark it late.
- **Grading and feedback:** When a teacher enters a grade, the server saves it and makes it visible to the right student.
- **Notifications:** When a teacher posts something, the server creates notifications for the class members.

## 5. Possible Information Stored in the Database

Again, this is only what I think a system like this would need to store, not Google's real database design.

- **User information:** name, email, profile photo, and role.
- **Class information:** class name, section, subject, class code, and who owns the class.
- **Enrollment records:** which students belong to which classes.
- **Posts and announcements:** the text, the author, the date posted, and the class it belongs to.
- **Assignments:** title, instructions, due date, point value, and attached materials.
- **Submissions:** which student submitted, which assignment, the files, the submission time, and the status (assigned, turned in, returned, late).
- **Grades and feedback:** the score and teacher comments connected to a submission.
- **Comments:** public and private messages with their authors and timestamps.
- **Notifications:** what happened, who should see it, and whether it was read.

Large files, like uploaded documents, would probably be kept in a file storage system, while the database holds the information that links them to the right submission.

## 6. Client-Server Communication

When I use Google Classroom, my browser is the **client**, and Google's servers are the **server**. They communicate through **HTTPS**, which is HTTP with encryption. This is why the browser shows a lock icon in the address bar.

A simple example of what likely happens when I open a class:

1. I click on a class in my browser.
2. The browser sends an **HTTPS request** to the server asking for that class's content.
3. The server checks that I am signed in and allowed to see the class.
4. The server gets the needed data from the database.
5. The server sends back a **response**, commonly in a format like JSON, or as a page for the browser to display.
6. The browser shows the posts and assignments on my screen.

When I click **Turn in**, a similar flow happens, except the browser sends data (my submission) to the server, and the server saves it and replies that it was successful.

I can also notice some of this from the user side. The page often updates without a full reload, which suggests the browser requests data in the background and updates only part of the page.

## 7. Summary

Google Classroom is a good example of a web application with a clear client-server structure. The frontend gives students and teachers a simple way to work with classes and assignments, while the backend (as I understand it conceptually) handles accounts, permissions, files, and data storage. Studying it helped me see how the features I use every day depend on several parts working together.
