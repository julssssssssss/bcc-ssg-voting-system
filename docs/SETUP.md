# Setup Guide - BCC SSG Voting System

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- PostgreSQL (v12 or higher)
- Git
- Docker (optional)

## Local Development Setup

### 1. Clone the Repository

```bash
git clone https://github.com/julssssssssss/bcc-ssg-voting-system.git
cd bcc-ssg-voting-system
```

### 2. Setup Backend

```bash
cd backend
npm install
cp .env.example .env
```

Edit `.env` with your database credentials:

```
DATABASE_URL=postgresql://user:password@localhost:5432/bcc_voting
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
PORT=5000
```

### 3. Setup Frontend

```bash
cd ../frontend
npm install
cp .env.example .env
```

Edit `.env`:

```
REACT_APP_API_URL=http://localhost:5000
```

### 4. Database Setup

```bash
cd ../backend
npm run migrate
npm run seed  # Optional: Load sample data
```

### 5. Run Development Servers

**Backend** (Terminal 1):
```bash
cd backend
npm run dev
```

**Frontend** (Terminal 2):
```bash
cd frontend
npm start
```

Application will be available at `http://localhost:3000`

## Using Docker Compose

```bash
docker-compose up -d
```

This starts:
- PostgreSQL database
- Backend API server
- Frontend web app

Access the app at `http://localhost:3000`

## Troubleshooting

### Database Connection Error
- Verify PostgreSQL is running
- Check DATABASE_URL in `.env`
- Run migrations: `npm run migrate`

### Port Already in Use
- Change PORT in `.env`
- Or kill the process using the port

### CORS Errors
- Verify API_URL matches backend server
- Check CORS settings in `backend/src/config/cors.js`
