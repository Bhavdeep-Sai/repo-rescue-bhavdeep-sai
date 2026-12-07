
# Campus Notice Board

A lightweight REST API for students to access campus
club announcements in one place.

## Tech Stack

- Node.js 18+
- Node.js HTTP module
- Node.js built-in test runner
- Git and GitHub

## Setup Instructions

Clone the repository:

```bash
git clone https://github.com/Bhavdeep-Sai/repo-rescue-bhavdeep-sai.git
cd repo-rescue-bhavdeep-sai
```

Install dependencies:

```bash
npm ci
```

Use `.env.example` as a reference for local configuration.
Never commit real credentials.

## Environment Variables

| Variable | Description |
| --- | --- |
| PORT | Server port (default: 3000) |
| ADMIN_API_KEY | Reserved configuration variable |
| DB_PASSWORD | Reserved configuration variable |

The application currently reads PORT from the process
environment. The other variables are not required to run it.

## Run the Application

```bash
npm start
```

The application runs at http://localhost:3000.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | /health | Check application health |
| GET | /notices | Retrieve campus notices |

## Run Tests

```bash
npm test
```

## Project Structure

```text
.github/       Pull request template
docs/          Project documentation
src/           Application source code
tests/         Automated tests
.env.example   Environment variable template
.gitignore     Git ignore configuration
package.json   Project configuration
package-lock.json  Dependency lock file
README.md      Project documentation
```

## Architecture Overview

The application uses a lightweight Node.js HTTP server
that receives requests and returns JSON responses.
Campus notices are stored in memory.

No external database is required.

## Product Requirements Document

Refer to the [PRD](docs/PRD.md) for project requirements.
