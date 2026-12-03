# 🎓 EduSphere AI — Beginner's Guide to Running the Project

Welcome! This step-by-step guide is designed to help anyone—even total beginners—get the **EduSphere AI** Academic Management & Intelligence Platform up and running on a local machine from scratch.

---

## 📋 Table of Contents
1. [System Prerequisites](#1-system-prerequisites)
2. [Project Architecture Overview](#2-project-architecture-overview)
3. [Step 1: Environment Configuration (`.env`)](#step-1-environment-configuration-env)
4. [Step 2: Start the Backend Server (Spring Boot)](#step-2-start-the-backend-server-spring-boot)
5. [Step 3: Start the Frontend Application (React + Vite)](#step-3-start-the-frontend-application-react--vite)
6. [Step 4: Login & Demo Accounts](#step-4-login--demo-accounts)
7. [Step 5: Exploring Key Features](#step-5-exploring-key-features)
8. [🛠️ Troubleshooting & FAQs](#%EF%B8%8F-troubleshooting--faqs)

---

## 1. System Prerequisites

Before running the application, make sure you have the following software installed on your computer:

| Requirement | Minimum Version | How to Check | Download Link |
| :--- | :--- | :--- | :--- |
| **Java Development Kit (JDK)** | JDK 17 or JDK 21 | Open terminal/cmd: `java -version` | [Adoptium Eclipse Temurin](https://adoptium.net/) |
| **Node.js & npm** | Node v18+ & npm 9+ | `node -v` and `npm -v` | [Node.js Official Download](https://nodejs.org/) |
| **Git** (Optional) | Any modern version | `git --version` | [Git Download](https://git-scm.com/) |
| *(Optional)* **PostgreSQL** | 14+ (Required only if NOT using in-memory H2 DB) | `psql --version` | [PostgreSQL Download](https://www.postgresql.org/) |

> [!NOTE]
> Maven is included inside the project via the Maven Wrapper (`mvnw` / `mvnw.cmd`), so you **do not need to install Maven manually**.

---

## 2. Project Architecture Overview

The repository consists of two main folders:

```text
College_management/
├── backend/          # Java Spring Boot 3 REST API (Port 8080)
├── frontend/         # React + Vite Dashboard (Port 5173)
├── .env.example      # Sample environment configuration file
└── BEGINNER_GUIDE.md # You are here!
```

- **Backend Port**: `http://localhost:8080`
- **Frontend Port**: `http://localhost:5173`
- **Database**: H2 (In-Memory fallback) or PostgreSQL

---

## Step 1: Environment Configuration (`.env`)

1. Open the project root folder in your terminal or file explorer.
2. Locate `.env.example` in the root directory.
3. Create a copy of `.env.example` and rename it to `.env`:

   - **On Windows (Command Prompt / PowerShell):**
     ```cmd
     copy .env.example .env
     ```
   - **On macOS / Linux:**
     ```bash
     cp .env.example .env
     ```

4. Open `.env` in any text editor (VS Code, Notepad, etc.) and inspect the configuration:

```env
# Database Credentials (If using PostgreSQL)
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/eduspheredb
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=Welcome@123

# JWT Security Configurations (Used for Auth Tokens)
JWT_SECRET=super_secret_jwt_key_for_edusphere_ai_platform_2026_dev_mode
JWT_EXPIRATION_MS=86400000

# Groq AI Integration Secrets (For AI Student Advisor & Text-to-SQL)
GROQ_API_KEY=gsk_your_groq_api_key_here
GROQ_API_URL=https://api.groq.com/openai/v1/chat/completions
GROQ_MODEL=qwen/qwen3.8-27b
```

> [!TIP]
> **Getting a Free Groq API Key:**
> To enable the AI Natural Language to SQL feature, sign up for a free API key at [console.groq.com](https://console.groq.com/) and set your key as `GROQ_API_KEY`. If left as default, the rest of the application will work normally except for live AI chat responses.

---

## Step 2: Start the Backend Server (Spring Boot)

The backend provides all REST API services and auto-seeds initial dummy data (users, marks, classes, certificates).

### Option A: Standard Run (Recommended)

1. Open a Terminal / Command Prompt and navigate to the project root or `backend` folder:
   ```bash
   cd College_management
   ```

2. Run the Spring Boot application using Maven Wrapper:

   - **Windows (Command Prompt / PowerShell):**
     ```cmd
     ./mvnw.cmd spring-boot:run -f backend/pom.xml
     ```
     *or navigate to backend first:*
     ```cmd
     cd backend
     mvnw.cmd spring-boot:run
     ```

   - **macOS / Linux:**
     ```bash
   
   
     ```

3. **Wait for initial build & startup:**
   Maven will automatically download required dependencies on the first run. Look for this line in the console log:
   ```text
   Started Application in X.XXX seconds (JVM running for X.XXX)
   ```

> [!NOTE]
> The backend runs on **`http://localhost:8080`**. Do not close this terminal window while testing the app.

---

## Step 3: Start the Frontend Application (React + Vite)

1. Open a **NEW** separate Terminal window (keep the backend terminal running!).
2. Navigate to the `frontend` folder:
   ```bash
   cd College_management/frontend
   ```
3. Install the Node.js packages (required only once or when packages change):
   ```bash
   npm install
   ```
4. Start the frontend development server:
   ```bash
   npm run dev
   ```
5. You will see output similar to this:
   ```text
     VITE v5.2.0  ready in 300 ms

     ➜  Local:   http://localhost:5173/
     ➜  Network: use --host to expose
   ```
6. Open your web browser and navigate to **`http://localhost:5173`**.

---

## Step 4: Login & Demo Accounts

The system automatically populates pre-configured test users upon startup so you can test immediately without creating an account manually.

### 🔑 Available Test Accounts

| Role | Email Address | Password | Description |
| :--- | :--- | :--- | :--- |
| 🧑‍🎓 **Student 1** | `student@edusphere.edu` | `student123` | High performing student (Rahul Verma, CGPA 8.65) |
| 🧑‍🎓 **Student 2** | `alex@edusphere.edu` | `alex123` | Student with academic risk alert (Ananya Sen, CGPA 5.80) |
| 👨‍🏫 **Faculty (Tutor/Advisor)** | `faculty@edusphere.edu` | `faculty123` | Senior Professor (Dr. Ramesh Kumar) |
| 👩‍🏫 **Faculty** | `priya@edusphere.edu` | `priya123` | Assistant Professor (Prof. Priya Sharma) |
| 🛠️ **Administrator** | `admin@edusphere.edu` | `admin123` | Department Administrator |

---

## Step 5: Exploring Key Features

Once logged in as a student (`student@edusphere.edu` / `student123`):

1. **Dashboard Overview Tab**: View your CGPA stat cards, recent mark notifications, active risk advisory warnings, and download your **Academic PDF Report**.
2. **Academic Performance Tab**: View subject-wise internal mark breakdowns, semester GPA comparisons, top strengths, and subjects requiring attention.
3. **Certificate Tab**: Check uploaded certificates (NPTEL, Hackathons) and submit new certificate files for faculty review.
4. **AI Advisor & Text-to-SQL Tab**: Type natural language questions like:
   - *"What are my internal marks?"*
   - *"What is my CGPA & semester GPA?"*
   - *"Show all subjects and credits"*
   - *"List my approved certificates"*
5. **Student Profile Tab**: Update contact details and view linked LeetCode & GitHub stats.

---

## 🛠️ Troubleshooting & FAQs

### Q1: Ports `8080` or `5173` are already in use.
- **Backend Port 8080 Conflict**: Change `server.port=8080` to `server.port=8081` in `backend/src/main/resources/application.yml` or `application.properties`.
- **Frontend Port 5173 Conflict**: Vite will automatically pick the next available port (e.g., `5174`). Follow the port shown in your terminal output.

### Q2: Maven build fails with "Java version mismatch" or "Unsupported class file version"
- Make sure Java JDK 17 or higher is installed and active in your environment path.
- Check active version:
  ```bash
  java -version
  ```
- If Java 8 or Java 11 is selected, install JDK 17+ and update your `JAVA_HOME` environment variable.

### Q3: `npm install` errors out on the frontend
- Clear `node_modules` and force reinstall:
  ```bash
  cd frontend
  rm -rf node_modules package-lock.json
  npm install
  ```

### Q4: Database Connection Errors (PostgreSQL)
- By default, if PostgreSQL is not running locally, update `spring.profiles.active=dev` or switch to the in-memory H2 database by ensuring `application.yml` H2 settings are used.
- To use the **H2 Web Console** directly in your browser:
  1. Open `http://localhost:8080/h2-console`
  2. JDBC URL: `jdbc:h2:mem:eduspheredb`
  3. User Name: `sa`
  4. Password: *(leave blank)*
  5. Click **Connect**.

---

🎉 **Congratulations!** You now have EduSphere AI running locally on your computer. Happy coding!
