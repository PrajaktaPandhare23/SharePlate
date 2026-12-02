# SharePlate AI 🌱

### AI-Powered Food Donation and Management Platform

SharePlate AI is a full-stack food donation platform designed to connect food donors with verified NGOs, helping reduce food waste and support communities in need.

The platform aims to simplify food donation coordination through food and monetary donations, NGO management, volunteer-based pickup and delivery, and AI-powered assistance.

## 🎯 Project Objectives

- Reduce food waste by connecting food donors with NGOs.
- Make food donation and distribution more accessible.
- Support both food and monetary donations.
- Simplify NGO verification and donation management.
- Improve donation coordination through AI-powered assistance.

## ✨ Planned Features

- **User Authentication:** Secure registration, login, and role-based access.
- **Food Donations:** Create, manage, and track surplus food donations.
- **NGO Management:** NGO registration, document submission, and verification.
- **Donation Requests:** Allow NGOs to request available food donations.
- **Volunteer Management:** Coordinate food pickup and delivery.
- **Monetary Donations:** Support financial contributions and fundraising campaigns.
- **Payment Integration:** Secure online payment processing.
- **Reviews and Ratings:** Enable donors to review NGOs.
- **Dashboards:** Separate dashboards for donors, NGOs, volunteers, and administrators.
- **Notifications:** Keep users informed about donation activities.
- **AI Assistant:** Provide intelligent assistance using RAG and AI-powered information retrieval.

## 🛠️ Technology Stack

### Backend
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- REST APIs
- Maven
- Flyway

### Frontend
- React.js
- JavaScript
- Vite
- HTML5
- CSS3
- React Router DOM
- Axios

### Database
- PostgreSQL

### AI & Advanced Technologies (Planned)
- Retrieval-Augmented Generation (RAG)
- Vector Search
- PostgreSQL with pgvector
- Spring AI
- Model Context Protocol (MCP)
- AI Agents

## 📁 Project Structure

```text
SharePlate-AI/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   └── resources/
│   │   └── test/
│   ├── pom.xml
│   └── mvnw
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── constants/
│   │   ├── context/
│   │   ├── features/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── services/
│   │   └── utils/
│   ├── package.json
│   └── vite.config.js
│
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

Install the following before running the project:

- Java Development Kit (JDK) 21
- Maven
- Node.js and npm
- PostgreSQL
- IntelliJ IDEA or another suitable IDE

### 1. Clone the Repository

```bash
git clone https://github.com/PrajaktaPandhare23/SharePlate.git
```

Navigate into the project:

```bash
cd SharePlate
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a PostgreSQL database named `SharePlate`.

Configure the following properties in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/SharePlate
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}
```

Set your PostgreSQL password as an environment variable named `DB_PASSWORD`.

Run the Spring Boot application:

```bash
mvn spring-boot:run
```

Backend server:

```text
http://localhost:8080
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend development server:

```text
http://localhost:5173
```

## 🏗️ Architecture

SharePlate AI is being developed as a modular full-stack application.

- **Frontend:** React-based user interface.
- **Backend:** Spring Boot REST API.
- **Database:** PostgreSQL for persistent data storage.
- **Security:** Spring Security with JWT-based authentication (planned).
- **AI Layer:** RAG, vector search, MCP, and AI-powered assistance (planned).

## 🔐 Security

- Sensitive credentials are stored outside the source code.
- Environment variables are used for database credentials.
- Role-based authorization will protect application resources.
- Secure payment verification will be implemented for monetary donations.

## 🚧 Development Status

**Current Status:** Initial project setup completed.

The backend Spring Boot application, PostgreSQL connection, and React frontend development environment have been initialized.

Core modules, business logic, authentication, and AI capabilities are under development.

## 👩‍💻 Author

**Prajakta Pandhare**

GitHub: [PrajaktaPandhare23](https://github.com/PrajaktaPandhare23)

---

⭐ If you find this project interesting, consider giving it a star!

**SharePlate AI — Turning Surplus Food into Shared Hope.**