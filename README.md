# Tum Buddy - Campus Companion App 🎒🏫

A comprehensive mobile application designed to enhance campus life for students, providing tools for event management, club activities, marketplace interactions, campus navigation, and timetable management. Built with React Native, Expo, and a robust Express.js backend with PostgreSQL.

![React Native](https://img.shields.io/badge/React%20Native-0.81.5-blue)
![Expo](https://img.shields.io/badge/Expo-SDK%2054-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6)
![Node.js](https://img.shields.io/badge/Node.js-18+-339933)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1)
![Redux Toolkit](https://img.shields.io/badge/Redux%20Toolkit-2-764ABC)

## ✨ Features

### 📅 Event Management
- **Browse Events**: View upcoming and past campus events with detailed information
- **Create Events**: Staff/admin can create events with title, location, date, and time
- **Push Notifications**: Automatic reminders 15 minutes before each event
- **Date/Time Pickers**: Native date and time selection for event scheduling

### 🏛️ Club System
- **Club Directory**: Browse all campus clubs and organizations
- **Join Requests**: Request to join clubs with admin approval workflow
- **Club Management**: Create, edit, and delete clubs (owner/admin only)
- **Member Management**: Approve/reject join requests, view member lists
- **Announcements**: Post and view club announcements

### 💬 Club Chat
- **Real-Time Messaging**: Chat within club communities (5-second polling)
- **Message Grouping**: Messages grouped by sender for readability
- **Auto-Scroll**: Automatically scrolls to latest messages
- **Keyboard-Aware**: Layout adjusts when keyboard appears

### 🛒 Campus Marketplace
- **Buy & Sell**: Student-to-student marketplace for books, electronics, furniture
- **Image Upload**: Add photos to product listings via camera or gallery
- **Search & Filter**: Full-text search, category filters, price sorting
- **Availability Status**: Mark items as available or sold
- **Contact Info**: Call sellers or open contact links directly

### 🗺️ Campus Navigation
- **Interactive Map**: Navigate campus with 14 pre-defined location markers
- **Location Details**: View information cards for each campus location
- **Quick Navigation**: Horizontal chip bar for jumping to specific locations

### 📊 Timetable
- **Weekly Grid**: Monday-Friday schedule with 6 periods
- **Current Highlight**: Automatically highlights current day and period
- **Pulsing Animation**: Active period pulses for visibility

### 👤 Profile & Settings
- **Profile Management**: Edit name, major, and roll number
- **Password Change**: Secure password update with verification
- **Theme Switcher**: Light, dark, and system theme options
- **Role-Based Access**: Student and admin roles with different permissions

### 🎨 Modern UI
- **Glassmorphism Design**: Glass-effect cards and buttons with blur backgrounds
- **Gradient Backgrounds**: Beautiful gradient overlays throughout the app
- **Animated Transitions**: Smooth Moti + Reanimated animations
- **Skeleton Loading**: Pulsing skeleton placeholders during data loading
- **Floating Tab Bar**: Custom blur-background bottom navigation

## 🛠️ Tech Stack

### Mobile App
- **Framework**: React Native 0.81.5 with Expo SDK 54
- **Language**: TypeScript 5
- **State Management**: Redux Toolkit + RTK Query
- **Navigation**: React Navigation (Stack, Bottom Tabs, Drawer)
- **UI Components**: React Native Paper v5, custom Glassmorphism components
- **Maps**: React Native Maps
- **Animations**: React Native Reanimated v4 + Moti
- **Effects**: Expo Blur, Expo Linear Gradient
- **Notifications**: Expo Notifications (local push)
- **Image Picker**: Expo Image Picker

### Backend API
- **Runtime**: Node.js 18+ (ES modules)
- **Framework**: Express.js 5.1
- **ORM**: Sequelize 6
- **Database**: PostgreSQL
- **Auth**: JWT (access + refresh tokens) with bcrypt
- **File Upload**: Multer (5MB limit)
- **Security**: Helmet, CORS, role-based middleware

## 📋 Prerequisites

Before you begin, ensure you have:

- **Node.js** 18 or higher
- **npm** or **yarn**
- **PostgreSQL** database
- **Expo CLI**: `npm install -g @expo/cli`
- **Android Studio** (for Android development)
- **Xcode** (for iOS development, macOS only)

## 🚀 Quick Start

### 1. Clone Repository

```bash
git clone <your-repo-url>
cd tum-buddy
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Setup

**Backend** (`backend/.env`):

```env
NODE_ENV=development
PORT=5000

# Database
DB_DEV_HOST=localhost
DB_DEV_USER=postgres
DB_DEV_PASSWORD=postgres
DB_DEV_DATABASE=campus_helper
DB_DEV_PORT=5432

# JWT Secrets
ACCESS_TOKEN_SECRET=change_me_to_a_secure_random_string
REFRESH_TOKEN_SECRET=change_me_to_another_secure_random_string
```

**Frontend** (`frontend/.env`):

```env
EXPO_PUBLIC_API_URL=http://localhost:5000/api
```

### 4. Database Setup

```bash
# Create database
createdb campus_helper

# Seed default admin and sample data
npm run seed
```

**Default Admin Credentials:**
```
Phone: +1234567890
Password: admin123
```

### 5. Start Development

```bash
# Start backend only
npm run dev:backend

# Start frontend only
npm run dev:frontend
```

## 📁 Project Structure

```
tum-buddy/
├── package.json                    # Root workspace config
├── .gitignore
├── README.md
│
├── backend/
│   ├── package.json
│   ├── server.js                   # Entry point
│   ├── .env.example
│   ├── src/
│   │   ├── config/
│   │   │   ├── corsOptions.js      # CORS configuration
│   │   │   └── db.config.js        # PostgreSQL + Sequelize config
│   │   ├── controllers/
│   │   │   ├── Auth.js
│   │   │   ├── Club.js
│   │   │   ├── Event.js
│   │   │   ├── Marketplace.js
│   │   │   ├── Message.js
│   │   │   ├── Timetable.js
│   │   │   └── User.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Event.js
│   │   │   ├── Club.js
│   │   │   ├── MarketplaceItem.js
│   │   │   ├── Message.js
│   │   │   ├── Timetable.js
│   │   │   └── Announcement.js
│   │   ├── routes/
│   │   ├── services/
│   │   └── seeders/
│   └── uploads/
│
└── frontend/
    ├── package.json
    ├── App.tsx
    ├── app.json
    ├── eas.json
    ├── tsconfig.json
    └── app/
        ├── Navigation.tsx
        ├── store.ts
        ├── api/
        ├── components/
        │   └── ui/
        ├── screens/
        ├── theme/
        ├── types/
        └── utils/
```

## 🗄️ Database Schema

| Model | Key Fields |
|-------|-----------|
| **User** | id, name, phone (unique), password, role (admin/student), major, rollno, refresh_token |
| **Event** | id, title, description, date, place, user_id |
| **Club** | id, name, description, admin_id, student_ids (JSONB), pending_ids (JSONB) |
| **MarketplaceItem** | id, title, description, price, category, contact_phone, contact_link, image_url, status, user_id |
| **Message** | id, club_id, user_id, content |
| **Announcement** | id, club_id, user_id, content |
| **Timetable** | id, major, year, sem, lectureSessions (JSON) |

## 🔐 API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register (phone + password) |
| POST | `/api/auth/login` | Login (returns access + refresh tokens) |
| POST | `/api/auth/refresh` | Refresh access token |
| POST | `/api/auth/logout` | Invalidate refresh token |
| GET | `/api/auth/me` | Get current user |
| PATCH | `/api/auth/me` | Update profile |
| POST | `/api/auth/change-password` | Change password |

### Events
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/events` | List all events |
| POST | `/api/events` | Create event (auth) |
| PUT | `/api/events/:id` | Update event (owner/admin) |
| DELETE | `/api/events/:id` | Delete event (owner/admin) |

### Clubs
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/clubs` | List all clubs |
| GET | `/api/clubs/mine` | List user's clubs |
| GET | `/api/clubs/:id` | Get club details |
| POST | `/api/clubs` | Create club (auth) |
| PUT | `/api/clubs/:id` | Update club (owner/admin) |
| DELETE | `/api/clubs/:id` | Delete club (owner/admin) |
| POST | `/api/clubs/:id/join` | Request to join |
| POST | `/api/clubs/:id/approve` | Approve join (owner/admin) |
| POST | `/api/clubs/:id/reject` | Reject join (owner/admin) |
| POST | `/api/clubs/:id/leave` | Leave club |
| GET | `/api/clubs/:id/messages` | Get chat messages |
| POST | `/api/clubs/:id/messages` | Send chat message |
| POST | `/api/clubs/:id/announcements` | Post announcement |

### Marketplace
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/marketplace` | List items (search, filter, sort) |
| GET | `/api/marketplace/:id` | Get item details |
| POST | `/api/marketplace` | Create listing (auth) |
| PUT | `/api/marketplace/:id` | Update listing (owner/admin) |
| DELETE | `/api/marketplace/:id` | Delete listing (owner/admin) |

### Upload
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/upload` | Upload image (auth, 5MB max) |

## 🚀 Deployment

### Backend (Render/Railway)

Set environment variables:

```env
NODE_ENV=production
PORT=5000
DB_HOST=your_production_host
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_DATABASE=campus_helper_prod
ACCESS_TOKEN_SECRET=secure_random_string
REFRESH_TOKEN_SECRET=another_secure_random_string
```

### Frontend (EAS Build)

```bash
# Build for Android
npx eas build --platform android

# Build for iOS
npx eas build --platform ios

# Submit to stores
npx eas submit --platform android
npx eas submit --platform ios
```

Update `EXPO_PUBLIC_API_URL` to your deployed backend URL.

## 🧪 Development

### Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start backend |
| `npm run dev:backend` | Start backend |
| `npm run dev:frontend` | Start Expo dev server |
| `npm run seed` | Seed database |
| `npm run typecheck` | TypeScript check (frontend) |

## 🐛 Troubleshooting

**Database connection failed:**
- Ensure PostgreSQL is running
- Check credentials in `backend/.env`
- Run `npm run seed` to initialize

**Backend not reachable:**
- Verify `EXPO_PUBLIC_API_URL` matches backend port
- Check CORS_ORIGIN if frontend is on different domain

**Image upload failing:**
- Ensure `uploads/` directory exists and is writable
- Check 5MB file size limit

**Chat not updating:**
- Verify polling interval (5 seconds)
- Check network connectivity

**Theme not switching:**
- Go to Settings screen
- Select Light/Dark/System
- Restart app if needed

**Build failures:**
```bash
npx expo install --fix
rm -rf node_modules .expo
npm install
```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## 📝 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- **Expo Team** for the amazing development platform
- **React Native Community** for excellent libraries
- **Sequelize Team** for the robust ORM
- **React Native Paper** for Material Design components
- **Moti** for declarative animations

---

**Built with ❤️ for better campus life**
