# CampusNest Roommate Finder

CampusNest is a student housing platform for exploring rental listings and connecting with potential roommates and landlords.

**Live demo:** [campusnest-roommate-finder.vercel.app](https://campusnest-roommate-finder.vercel.app)

## Project overview

The repository contains a React frontend and a Spring Boot REST API. The README documents the intended student, landlord, and admin workflows, including listing discovery, roommate matching, property review, and account verification.

## Technology

- **Frontend:** React, Vite, Tailwind CSS
- **Backend:** Java 17, Spring Boot, Maven
- **Database:** PostgreSQL
- **Deployment:** Vercel (frontend)

## Run locally

Clone the repository:

```bash
git clone https://github.com/priyansh-27/campusnest-roommate-finder.git
cd campusnest-roommate-finder
```

Start the backend:

```bash
cd backend
mvn spring-boot:run
```

In a second terminal, start the frontend:

```bash
cd frontend
npm install
npm run dev
```

Configure database and service settings using the setup guide and the backend's local configuration. Do not commit credentials.

## Project structure

```text
backend/    Spring Boot API and Maven configuration
frontend/   React application
README.md
```

## Author

Priyansh Kushwaha · [GitHub](https://github.com/priyansh-27) · [Portfolio](https://priyansh-portfolio-two.vercel.app/)
