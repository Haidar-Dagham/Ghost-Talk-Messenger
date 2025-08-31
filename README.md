# 🔒Ghost Talk🔒 Messenger

<p align="center">
  <strong>A secure, full-stack, real-time messaging web application featuring end-to-end encryption, voice messaging, and peer-to-peer voice calls.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Backend-Flask%20&%20Python-blue?logo=flask" alt="Flask Backend">
  <img src="https://img.shields.io/badge/Real--Time-Socket.IO-yellowgreen?logo=socketdotio" alt="Socket.IO">
  <img src="https://img.shields.io/badge/Voice%20Call-WebRTC-orange" alt="WebRTC Voice Calls">
  <img src="https://img.shields.io/badge/Database-SQLAlchemy-red?logo=sqlalchemy" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/Frontend-JavaScript-yellow?logo=javascript" alt="JavaScript Frontend">
</p>

---

## 🌟 About The Project

In an era where digital privacy is paramount, **🔒Ghost Talk🔒** emerges as a robust solution for secure communication. This project is a complete, full-stack web application built from the ground up to provide a safe and feature-rich environment for private conversations. It allows users to create secure chat rooms, invite others via a unique URL and PIN, and communicate with confidence.

The application goes beyond simple text messaging, offering a comprehensive suite of features including **end-to-end encrypted text**, **image sharing**, **voice messages**, and crystal-clear, real-time **peer-to-peer voice calls**. Designed for users who prioritize privacy and data security, this project serves as a powerful demonstration of modern full-stack development, real-time architecture, and security best practices.

---

## 📸 Key Features & Screenshots

The application provides a seamless and intuitive user experience across all its features, from initial registration to advanced in-session communication and administrative oversight.

<p align="center">
  <strong>1. Secure User Registration & Verification</strong><br>
  <em>Features a complete user lifecycle management system, including secure registration with password hashing and automated email verification via the SendGrid API to ensure account authenticity.</em><br>
  <img src="Screenshot_01_Registration.png" width="300" alt="The user registration form for creating a new account.">
</p>
<br>

---

<p align="center">
  <strong>2. Streamlined User Authentication</strong><br>
  <em>A clean and professional login interface for returning users. The system supports authentication via either username or email and includes a "Remember Me" option for persistent sessions.</em><br>
  <img src="Screenshot_02_Login.png" width="300" alt="The login page for existing users.">
</p>
<br>

---

<p align="center">
  <strong>3. Intuitive User Dashboard</strong><br>
  <em>After logging in, users are greeted with a central dashboard where they can instantly start a new, persistent chat session or rejoin any of their previously saved sessions with a single click.</em><br>
  <img src="Screenshot_03_Dashboard.png" width="300" alt="User dashboard showing options to start or join a session.">
</p>
<br>

---

<p align="center">
  <strong>4. Real-Time, Encrypted Chat Interface</strong><br>
  <em>The core of the application is a clean, responsive chat interface. All text messages are end-to-end encrypted using CryptoJS on the client-side, ensuring that only the participants can read the conversation.</em><br>
  <img src="Screenshot_04_Conversation.png" width="300" alt="The main chat window with the mobile keyboard active.">
</p>
<br>

---

<p align="center">
  <strong>5. Rich Multimedia Messaging</strong><br>
  <em>Communication is enhanced with the ability to send not only text but also compressed images and high-quality voice messages, which are recorded directly in the browser.</em><br>
  <img src="Screenshot_05_Send_Text_Voice_Image.png" width="300" alt="A conversation showing text, voice, and image messages.">
</p>
<br>

---

<p align="center">
  <strong>6. Integrated WebRTC Voice Calls</strong><br>
  <em>Users can initiate peer-to-peer voice calls directly within a session. The call interface provides essential controls like mute, speakerphone, and hold, all powered by WebRTC for low-latency, secure audio.</em><br>
  <img src="Screenshot_06_Voice_Call_Bar.png" width="300" alt="The voice call control bar is visible at the top of the chat.">
</p>
<br>

---

<p align="center">
  <strong>7. Easy & Secure Session Sharing</strong><br>
  <em>A modal allows users to easily share the session's unique URL and 4-digit PIN with others. Session names can also be customized for better organization.</em><br>
  <img src="Screenshot_07_Share_Session_URL_PIN.png" width="300" alt="The modal for sharing session URL and PIN.">
</p>
<br>

---

<p align="center">
  <strong>8. Powerful Application Management</strong><br>
  <em>An admin-exclusive dashboard provides a high-level overview of the application's health, including statistics on total users, online activity, and aggregate usage duration, demonstrating robust role-based access control.</em><br>
  <img src="Screenshot_08_Manager_Statistics.png" width="300" alt="The admin panel showing overall application statistics.">
</p>
<br>

---

## 🛠️ Technical Architecture & Skills Demonstrated

This project showcases a deep understanding of modern web technologies and software architecture, combining a powerful Python backend with a dynamic and responsive frontend.

* **Backend & Core Logic (Python / Flask)**:
    * **Flask Framework**: Serves as the robust foundation for the web application, handling routing, request management, and the overall application structure.
    * **Flask-SocketIO & Eventlet**: Implements real-time, bidirectional communication between the client and server for instant messaging and signaling, using an asynchronous-friendly server (Eventlet).
    * **Flask-SQLAlchemy**: Manages all database interactions through an Object-Relational Mapper (ORM), simplifying data persistence and complex queries.
    * **Flask-Login**: Provides a comprehensive solution for user session management, including authentication, "remember me" functionality, and route protection.
    * **SendGrid API**: Integrated for handling transactional emails, such as user email verification and password resets, ensuring a secure and professional user on-boarding experience.

* **Real-Time Communication (Socket.IO & WebRTC)**:
    * **Signaling**: Utilizes Socket.IO to securely relay signaling messages (offers, answers, ICE candidates) between clients to establish peer-to-peer WebRTC connections.
    * **Peer-to-Peer Voice**: Implements **WebRTC** to create direct, low-latency, and secure audio streams between users, minimizing server load and ensuring call privacy.

* **Frontend Development (JavaScript)**:
    * **Vanilla JavaScript (ES6+)**: Powers all client-side interactivity, from handling form submissions and real-time events to managing the complex logic of the WebRTC voice call lifecycle.
    * **Socket.IO Client**: Establishes and maintains the real-time connection to the backend, emitting events for new messages and listening for updates from other users.
    * **DOM Manipulation**: Dynamically updates the user interface to display new messages, user connection statuses, and call controls without requiring page reloads.

* **Database Management (SQLAlchemy & SQLite)**:
    * **Relational Database Design**: Features a well-structured SQLite database with clear models for Users, Sessions, and User Activity, including a many-to-many relationship to link users to their chat sessions.
    * **SQLAlchemy ORM**: Leverages Python classes to define database tables and relationships, enabling efficient and secure database operations and complex queries (e.g., fetching user statistics).

* **Security & Authentication**:
    * **End-to-End Encryption (E2EE)**: Employs the **CryptoJS** library on the client-side to encrypt and decrypt all text messages. The encryption key is derived from the session ID and PIN, ensuring the server never has access to the plaintext content.
    * **Password Hashing**: Uses **Werkzeug**'s security modules to securely hash all user passwords before storing them, protecting user credentials against database breaches.
    * **Role-Based Access Control (RBAC)**: Implements a decorator-based system to restrict access to sensitive routes, such as the application management page, to authorized administrators only.

* **User Interface (HTML5 & CSS3)**:
    * **Semantic HTML5**: Structures the application with clean, semantic markup for better accessibility and maintainability.
    * **Jinja2 Templating**: Leverages Flask's templating engine to dynamically render pages with server-side data.
    * **Modern & Responsive CSS**: Utilizes **Flexbox** and **Grid** for building a fully responsive layout that adapts seamlessly to both desktop and mobile devices. CSS variables are used for a consistent and easily maintainable theme.

---

## 🚀 Project Status & Contact

🔒Ghost Talk🔒 is a complete, fully functional portfolio project.

While the source code for this project is private to protect its integrity for publication, I am happy to discuss the technical architecture, design choices, and my development process in more detail.

* **Author**: Haidar Dagham
* **Website**: [DAGHAM.com](https://www.dagham.com/)
* **GitHub**: [@Haidar-Dagham](https://github.com/Haidar-Dagham)