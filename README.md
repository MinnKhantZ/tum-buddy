# Tum Buddy

Campus companion app for students — events, clubs, maps, timetable, and marketplace.

## Tech Stack

- **Backend**: Node.js, Express.js, PostgreSQL, Sequelize
- **Frontend**: React Native, Expo, Redux Toolkit, TypeScript

## Project Structure

```
tum-buddy/
├── backend/          # Express.js API server
│   ├── server.js     # Main entry point
│   ├── src/          # Routes, controllers, models
│   └── package.json
├── frontend/         # React Native mobile app
│   ├── App.tsx       # Main component
│   ├── app/          # Screen components
│   └── package.json
├── package.json      # Root workspace config
└── README.md
```

## Setup

### Prerequisites

- Node.js 18+
- PostgreSQL
- Expo CLI (`npm install -g @expo/cli`)

### Install Dependencies

```bash
npm install
```

### Environment Variables

**Backend** (`backend/.env`):

```env
PORT=5000
DATABASE_URL=postgresql://user:password@localhost:5432/tumbuddy
JWT_SECRET=your_jwt_secret
```

**Frontend** (`frontend/.env`):

```env
EXPO_PUBLIC_API_URL=http://localhost:5000
```

### Development

```bash
# Start backend only
npm run dev:backend

# Start frontend only
npm run dev:frontend

# Seed database
npm run seed
```

### Deployment

- **Backend**: Deploy to Render, Railway, or similar platform
- **Frontend**: Build with EAS (`npx eas build`) or deploy to app stores

Set the root directory to `backend` or `frontend` on your deployment platform.

## License

MIT
