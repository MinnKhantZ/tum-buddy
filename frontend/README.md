# Tum Buddy Frontend

React Native campus companion app — events, clubs, maps, timetable, marketplace.

## Tech Stack

- React Native 0.79.x + Expo SDK 53
- TypeScript
- Redux Toolkit + RTK Query
- React Navigation (Stack, Tab, Drawer)
- React Native Paper

## Setup

```bash
npm install
```

Create `.env` file:

```env
EXPO_PUBLIC_API_URL=http://localhost:3000/api
```

## Scripts

```bash
npm start          # Start Expo dev server
npm run android    # Run on Android
npm run ios        # Run on iOS
npm run typecheck  # Type check
```

## Project Structure

```
frontend/
├── App.tsx          # Main component with providers
├── app/
│   ├── Navigation.tsx
│   ├── store.ts     # Redux store
│   ├── api/         # RTK Query APIs
│   ├── screens/     # App screens
│   ├── components/  # Reusable UI
│   └── features/    # Redux slices
├── assets/
└── package.json
```
