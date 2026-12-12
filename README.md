# Classroom Management System – Backend

A full-stack Classroom Management System backend developed to manage students, teachers, classes, subjects, and enrollments efficiently.

## About the Project

The Classroom Management System is designed to simplify classroom administration by providing separate functionalities for students, teachers, and administrators.

The backend provides secure REST APIs, authentication, authorization, database management, and other services required by the frontend application.

## Technologies Used

- **Node.js** – JavaScript runtime environment
- **Express.js** – Backend web framework
- **TypeScript** – Type-safe development
- **PostgreSQL** – Relational database
- **Drizzle ORM** – Database ORM
- **Neon** – Serverless PostgreSQL database
- **Better Auth** – Authentication
- **Arcjet** – Application security
- **Cloudinary** – Media management
- **APM Insight** – Application performance monitoring

## Main Features

- User authentication and authorization
- Role-based access control (Student, Teacher, Admin)
- Student management
- Teacher management
- Classroom management
- Subject management
- Student enrollment management
- Secure API endpoints
- Database integration

## Project Structure

```text
classroom-backend/
├── drizzle/
├── src/
├── .env.example
├── .gitignore
├── drizzle.config.ts
├── package.json
├── package-lock.json
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/BiniyamTamiru/classroom-backend.git
```

### 2. Navigate to the Project

```bash
cd classroom-backend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory and configure the required environment variables using `.env.example` as a reference.

### 5. Run the Development Server

```bash
npm run dev
```

## Database

This project uses PostgreSQL with Drizzle ORM for database operations.

Neon is used to host the PostgreSQL database.

## Deployment

The backend is deployed using Render.

## Author

**Biniyam Tamiru**

Software Engineering Student  
Wolkite University, Ethiopia

## License

This project is developed for educational and learning purposes.
