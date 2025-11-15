# CodeLab Connect  
A collaborative coding platform designed for structured programming lab sessions in academic environments.

CodeLab Connect simplifies code sharing, enhances teacher visibility, and encourages genuine learning by minimizing copy-paste dependency. The platform provides an efficient workflow for students, instructors, and administrators during lab hours.

---

## Purpose

Programming lab sessions often suffer from fragmented communication, formatting issues when sharing code, and the widespread use of copy-paste shortcuts. Instructors face limited visibility into student progress and struggle to provide timely feedback.

CodeLab Connect addresses these challenges through a focused workflow that supports real-time collaboration without requiring user login.

---

## Core Features

### Student Workflow
- Join lab rooms using a room code  
- Write and submit code through an integrated editor  
- Provide logic explanations with each submission  
- Participate in peer discussions  
- Access typing analytics (typed vs. pasted input)  
- Benefit from temporary copy-paste restrictions during supervised sessions  

### Teacher Workflow
- Real-time dashboard of student activity  
- Review submissions and explanations  
- Provide structured feedback  
- Approve, reject, or request revision of student logic  
- Monitor typing behavior to identify potential issues  
- Detect similarity across multiple submissions  

### Admin Controls
- Moderation tools for editing, deleting, or reviewing flagged posts  
- Activity logs for system oversight  
- Management of rooms and lab sessions  

---

## Design Overview

The UX architecture of CodeLab Connect is built on:

- User research across students, teachers, and lab assistants  
- Defined information architecture separating all user roles  
- Low-fidelity wireframes for testing navigation and flow  
- High-fidelity UI optimized for clarity and speed  
- A structure designed to minimize cognitive load during lab tasks  

---

## Recommended Technology Stack

**Frontend:** React, Next.js, or Flutter  
**Backend:** Node.js, Express, or Firebase  
**Database:** Firestore or MongoDB  
**Real-Time Communication:** WebSockets or Firebase RTDB  

---

## Local Setup

```bash
git clone https://github.com/<username>/codelab-connect.git
cd codelab-connect
npm install
npm start
