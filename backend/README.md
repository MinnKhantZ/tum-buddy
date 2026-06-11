# Tum Buddy Backend

Express.js REST API for campus management — auth, events, clubs, marketplace, messaging.

## Tech Stack

- Node.js 18+ (ES modules)
- Express.js 5.x
- PostgreSQL + Sequelize ORM
- JWT authentication

## Setup

```bash
npm install
cp .env.example .env
```

Configure `.env` with your PostgreSQL credentials and JWT secrets.

```bash
npm run seed    # Create tables and seed data
npm start       # Start server
```

## Default Admin

```
Phone: +1234567890
Password: admin123
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | User login |
| POST | `/api/auth/register` | User registration |
| GET | `/api/events` | List events |
| POST | `/api/events` | Create event (Admin) |
| GET | `/api/clubs` | List clubs |
| POST | `/api/clubs` | Create club (Admin) |
| GET | `/api/marketplace` | List products |
| POST | `/api/marketplace` | Create product |
| GET | `/api/messages/:clubId` | Get club messages |
| POST | `/api/upload/image` | Upload image |
