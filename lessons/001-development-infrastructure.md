# Lesson 001 — Development Infrastructure

Date: December 2, 2026
Method: C.L.E.A.R. | Hands-on, AI-assisted development

## C — Concept

Establish a reusable local software development environment.

- Git tracks changes; GitHub hosts repositories.
- A repository contains project files and version history.
- A commit records a change; a branch provides a separate development line.
- VS Code is a development editor; Python executes code.
- A virtual environment isolates dependencies; pip installs packages.
- Streamlit provides a web interface; SQLite stores local records; pytest runs automated tests.

## L — Logic

Remote repository → local Git checkout → isolated Python environment → application → local database and browser interface.

Separating code, dependencies and persistent data makes software easier to maintain and reproduce. Branches can isolate experimental changes from stable code when used with review and testing.

## E — Example

With guidance, I configured Git, Python and VS Code on Windows, cloned a repository, created a virtual environment, installed dependencies and launched a local Streamlit application. I also practiced troubleshooting command syntax and installation issues.

```powershell
git status
git pull
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
```

The application launched successfully. Stop the running process with Ctrl+C. These commands assume an existing Python application and the correct working directory.

## A — Application

Apply version control and repeatable setup to future Python and security projects. Industrial analogies: PLC backups resemble source control; offline programming resembles isolated development; commissioning resembles deployment; fault diagnosis resembles debugging.

## R — Recall

1. Explain Git versus GitHub.
2. Explain commits, branches and repositories.
3. Why isolate dependencies?
4. What does requirements.txt contain?
5. What is localhost?
6. How do Python, VS Code, Streamlit and SQLite differ?
7. Retrieve updates, launch and stop an application without assistance.

**Evidence:** Local application launch observed. **Competency:** Applied with guidance, not independent mastery.
