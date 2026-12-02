
<h1 align="center">🎓 UniDone</h1>

<p align="center">
  <strong>Student–Advisor Meeting & Academic Project Management System</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/REST_API-A30000?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Under_Development-orange" />
  <img src="https://img.shields.io/badge/Methodology-Agile_Scrum-blue" />
</p>

---

## 📖 About the Project

UniDone is an academic software engineering project designed to improve communication between students and advisors while simplifying academic project management.

The system aims to centralize meeting requests, project groups, task assignments, submissions, feedback, and notifications within a single mobile platform.

UniDone is intended for Android and iOS platforms and is currently under development.

## ✨ Key Features

The planned system capabilities include:

- Role-based student and advisor accounts
- Academic project and group management
- Student–advisor meeting scheduling
- Meeting request approval and rejection
- Task creation and assignment
- Task submission and tracking
- Advisor feedback and revision requests
- In-app notifications

## 👥 User Roles

| Student | Advisor |
| --- | --- |
| View assigned projects | Manage academic projects |
| Request meetings | Approve or reject meeting requests |
| View assigned tasks | Create and assign tasks |
| Submit completed tasks | Review task submissions |
| Receive feedback | Provide feedback and request revisions |
| Track project progress | Monitor student progress |

## 🛠️ Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Backend programming |
| Django | Backend framework |
| Django REST Framework | REST API development |
| SQLite | Database management |
| Django ORM | Object-relational mapping |
| Simple JWT | Token-based authentication |
| DBeaver | Database inspection and SQL development |
| Git & GitHub | Version control |
| Jira | Agile project management |
| Draw.io | System modeling and diagram design |

## 🏗️ System Architecture

### High-Level Diagram

![High-Level Diagram](docs/diagrams/high-level-diagram.png)

### Context Diagram

![Context Diagram](docs/diagrams/context-diagram.png)

### Use Case Diagram

![Use Case Diagram](docs/diagrams/use-case-diagram.png)

### Sequence Diagram

[View Sequence Diagram](docs/diagrams/sequence-diagram.png)

## 🗄️ Database Design

The database is implemented using SQLite and Django ORM.

### Entity-Relationship Diagram

![Entity Relationship Diagram](docs/diagrams/erd.png)

### Core Database Models

| Model | Description |
| --- | --- |
| User | Student and advisor accounts |
| ProjectGroup | Academic project groups |
| GroupMember | Student group memberships |
| Project | Academic projects |
| Meeting | Student–advisor meetings |
| Task | Project tasks |
| TaskAssignment | Student task assignments |
| Submission | Task submissions |
| Feedback | Advisor feedback |
| Notification | System notifications |

### Business Rules

- A student can belong to only one active group.
- A group can have only one active project.
- An advisor can supervise multiple projects.
- Meeting requests require advisor approval or rejection.
- Task submissions may require revision and resubmission based on advisor feedback.

## 📂 Project Structure

```text
UniDone/
├── backend/
│   ├── accounts/
│   ├── config/
│   ├── core/
│   │   ├── management/
│   │   ├── migrations/
│   │   ├── models.py
│   │   └── tests.py
│   ├── manage.py
│   └── requirements.txt
├── docs/
│   └── diagrams/
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/pelintetk/UniDone.git
cd UniDone/backend
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows using Git Bash:

```bash
source .venv/Scripts/activate
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Apply Database Migrations

```bash
python manage.py migrate
```

### 5. Create an Administrator Account

```bash
python manage.py createsuperuser
```

### 6. Run the Development Server

```bash
python manage.py runserver
```

Django administration panel:

http://127.0.0.1:8000/admin/

## 🧪 Testing and Database Validation

The project includes database tests and business rule validation.

Run Django system checks:

```bash
python manage.py check
```

Check migration status:

```bash
python manage.py showmigrations
```

Run Django tests:

```bash
python manage.py test
```

## 📋 Agile Project Management

UniDone follows the Agile Scrum methodology. Project requirements, user stories, tasks, and sprint progress are managed through Jira.

| Sprint | Focus |
| --- | --- |
| Sprint 1 | Requirements Analysis |
| Sprint 2 | System Diagrams |
| Sprint 3 | Database Design |
| Sprint 4 | Project Setup, Database Implementation and GitHub Integration |

GitHub commits are associated with Jira tasks using issue keys.

Example:

```text
SE342-120: Implement Django database models and migrations
```

## 📈 Development Roadmap

- [x] Requirements analysis
- [x] User stories and business rules
- [x] System modeling and UML diagrams
- [x] Entity-relationship diagram
- [x] Django backend initialization
- [x] SQLite database integration
- [x] Database model implementation
- [x] Database migrations
- [x] JWT authentication setup
- [x] Jira and GitHub integration setup
- [ ] Complete backend REST API development
- [ ] Mobile application development
- [ ] Frontend and backend integration
- [ ] Comprehensive system testing
- [ ] Final deployment

## 🎓 Academic Information

- **University:** Maltepe University
- **Department:** Software Engineering
- **Course:** Software Validation and Testing
- **Development Methodology:** Agile Scrum

---

<p align="center">
  <strong>UniDone</strong><br>
  Simplifying academic collaboration.
</p>
