# Buenavista Community College SSG Voting System

A comprehensive web application for managing student government (SSG) elections at Buenavista Community College.

## Features

- **Student Voting**: Secure voting interface for eligible students
- **Candidate Management**: Registration and profile management for candidates
- **Real-time Results**: Live vote counting and results display
- **Admin Dashboard**: Manage elections, candidates, and view analytics
- **Authentication**: Student login with verification
- **Security**: One vote per student, session management, audit logs

## Technology Stack

### Frontend
- React.js
- Tailwind CSS
- Axios for API calls

### Backend
- Node.js with Express
- PostgreSQL/MongoDB
- JWT Authentication
- Bcrypt for password hashing

### Deployment
- Docker for containerization
- Docker Compose for local development

## Project Structure

```
bcc-ssg-voting-system/
├── frontend/          # React web app
├── backend/           # Express API server
├── docs/              # Documentation
├── docker-compose.yml # Local development setup
└── README.md
```

## Getting Started

See [SETUP.md](docs/SETUP.md) for detailed installation and setup instructions.

## Contributing

Please read [CONTRIBUTING.md](docs/CONTRIBUTING.md) for our code of conduct and the process for submitting pull requests.

## License

MIT License - see LICENSE file for details
