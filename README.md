# Student Management System

A full-stack student management application built with **React, Flask and MongoDB**, with a Docker-based local deployment and a Jenkins CI pipeline.

The repository is also used to practise DevOps workflows: container builds, service orchestration, persistent storage, automated frontend checks and container vulnerability scanning.

## Project status

| Area | Current implementation |
|---|---|
| Application | React frontend and Flask REST API |
| Database | MongoDB |
| Authentication | JWT and bcrypt password hashing |
| Containers | Dockerfiles for frontend and backend |
| Local orchestration | Docker Compose with MongoDB health check and named volume |
| CI | Jenkins pipeline for frontend lint/test/build, backend syntax validation, Docker image builds and Trivy scans |
| Cloud deployment | Not yet implemented |
| Terraform infrastructure | Not yet implemented |
| Kubernetes application deployment | Not yet implemented |
| Prometheus/Grafana application monitoring | Not yet integrated |

Do not interpret planned work as completed functionality. Cloud deployment, Terraform, Kubernetes and monitoring are future extensions.

## Architecture

```text
Browser
   |
   | HTTP
   v
React static build served by Nginx
   |
   | /api/* reverse proxy over Docker network
   v
Flask REST API
   |
   v
MongoDB
   |
   v
Named Docker volume (persistent database files)
```

Docker Compose creates three services:

- `frontend`: builds the React application and serves it through Nginx.
- `backend`: runs the Flask API.
- `mongodb`: stores application data and exposes a health check used by the backend startup dependency.

MongoDB is not published to the host. The backend is bound to host loopback on port 5000. The frontend host port defaults to 8082 and can be changed with `FRONTEND_PORT`.

## Application features

### Authentication

- User registration and login.
- JWT-based authentication.
- Password hashing with bcrypt.
- Protected student API endpoints.
- JWT expiration handling.
- Duplicate username detection and input validation.

### Student management

- Create, view, update and delete student records.
- Search by name, course or email.
- Form validation and user-facing success/error states.

### Dashboard

- Student and course statistics.
- Student search and management interfaces.
- Responsive student table.

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, JavaScript, CSS |
| Web server | Nginx |
| Backend | Python, Flask |
| Database | MongoDB, PyMongo |
| Authentication | JWT, bcrypt |
| Containers | Docker |
| Orchestration | Docker Compose |
| CI | Jenkins |
| Security scanning | Trivy |
| Version control | Git and GitHub |

## Prerequisites

For local container deployment:

- Docker Engine or Docker Desktop with Docker Compose v2.
- Git.
- A terminal (Linux, macOS, WSL2 or Windows PowerShell).

For the Jenkins pipeline, the Jenkins agent must have:

- Git and the Jenkins Pipeline plugins.
- Node.js/npm available on `PATH`.
- Python available on `PATH`.
- Docker CLI and permission to access the Docker daemon.
- Trivy available on `PATH`.

The Jenkinsfile supports both Unix-like agents and Windows agents. It does not push images to a registry or deploy to a cloud environment.

## Run with Docker Compose

### 1. Clone the repository

```bash
git clone https://github.com/Rajeshkumar8967/student-management-system.git
cd student-management-system
```

### 2. Create the root environment file

Create a file named `.env` in the repository root. Do not commit this file.

```env
JWT_SECRET=replace-with-a-long-random-secret
FRONTEND_PORT=8082
```

Use a unique, randomly generated secret for real deployments. Do not reuse the example value.

### 3. Validate and start

```bash
docker compose config --quiet
docker compose up -d --build
```

The frontend is available at:

```text
http://localhost:8082
```

The backend is published only on the local host at:

```text
http://127.0.0.1:5000
```

The frontend Nginx configuration proxies `/api/` requests to the backend service over the internal Compose network.

If port 8082 is already in use, choose another available host port in the root `.env` file, for example `FRONTEND_PORT=8083`, then recreate the frontend service:

```bash
docker compose up -d --build frontend
```

### 4. Verify the deployment

```bash
docker compose ps
docker compose logs --tail=50
```

Expected state: MongoDB is `healthy`; backend and frontend are `running`.

Check the frontend HTTP response:

```bash
curl -I http://localhost:8082
```

Then test registration, login and student CRUD operations in the browser.

### 5. Stop the application

```bash
docker compose down
```

This stops and removes the project containers and network but preserves the named MongoDB volume.

**Data warning:** `docker compose down -v` removes the named database volume and permanently deletes its stored data. Do not use it unless you intentionally want to reset the database.

## CI pipeline

The root `Jenkinsfile` currently performs these stages:

1. Checkout source code.
2. Install frontend dependencies using `npm ci`.
3. Run frontend ESLint.
4. Run the configured Vitest test command.
5. Build the frontend.
6. Run Python bytecode compilation as a backend syntax check.
7. Build frontend and backend Docker images tagged with the Jenkins build number.
8. Inspect the built images.
9. Scan both images with Trivy for HIGH and CRITICAL vulnerabilities.

The backend stage is a syntax check, **not a backend unit-test suite**. Add automated backend tests before describing backend test coverage as implemented.

### Jenkins agent setup

Install the required tools on the Jenkins agent and ensure their executables are available on `PATH`. The pipeline does not contain machine-specific Trivy installation paths.

Configure the job to build this repository's `Jenkinsfile`. A Multibranch Pipeline or a Pipeline job connected to source control can be used. Configure a GitHub webhook separately if push-triggered builds are required; a webhook is not created by this Jenkinsfile.

A successful pipeline has not been claimed here. Run it on your Jenkins agent and retain the console output as evidence. Trivy is configured to fail the build when HIGH or CRITICAL findings are detected.

## API overview

### Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |

### Students

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/students/` | List students |
| POST | `/api/students/` | Create a student |
| GET | `/api/students/<id>` | Get one student |
| PUT | `/api/students/<id>` | Update a student |
| DELETE | `/api/students/<id>` | Delete a student |

Student endpoints require a valid JWT bearer token.

## Security notes

- Keep root and backend `.env` files out of Git.
- Use a unique, high-entropy JWT secret outside local learning environments.
- MongoDB is not published on a host port in the Compose configuration.
- The backend host port is bound to `127.0.0.1`, not all network interfaces.
- The frontend stores its JWT in browser `localStorage`. This is a learning-project implementation; production authentication should assess XSS risk and an appropriately configured secure, HTTP-only cookie design.
- The current Flask application should be further hardened before production use. In particular, do not use Flask debug mode in a production deployment, and add explicit health/readiness checks and automated backend tests.

## Troubleshooting

### Frontend port is already allocated

Change `FRONTEND_PORT` in the root `.env` file to an unused port, then run:

```bash
docker compose up -d --build frontend
```

### Backend cannot connect to MongoDB

Inspect service status and logs:

```bash
docker compose ps
docker compose logs mongodb --tail=100
docker compose logs backend --tail=100
```

The backend uses the Compose service name `mongodb` as its database hostname. Do not use `localhost` from inside the backend container to reach the MongoDB container.

### Inspect application containers

```bash
docker compose ps -a
docker compose logs --tail=100
```

## Roadmap

These are planned improvements, not current capabilities:

- Add automated backend unit and integration tests.
- Add application-level health and readiness endpoints.
- Publish versioned Docker images to a registry.
- Implement a verified deployment pipeline to AWS.
- Provision cloud infrastructure with Terraform.
- Add Prometheus/Grafana monitoring and alerting.
- Evaluate a Kubernetes deployment after the container and cloud deployment workflows are stable.

## Author

**Rajesh Kumar**

Aspiring DevOps / Cloud Engineer

GitHub: https://github.com/Rajeshkumar8967
