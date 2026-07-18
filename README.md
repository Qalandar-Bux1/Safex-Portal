# SafeX Portal

An internship management system built for SafeX Solutions. This project is an internship project that provides comprehensive tools for managing interns, mentors, groups, tasks, announcements, and attendance tracking.

## Technology Stack

### Frontend
- **React 19** - UI library
- **TypeScript** - Type-safe JavaScript
- **Vite** - Build tool and dev server
- **Tailwind CSS 4** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives
- **React Hook Form** - Form management
- **Zod** - Schema validation
- **Recharts** - Data visualization
- **Lucide React** - Icon library

### Backend
- **Node.js** - Runtime environment
- **Express** - Web framework
- **TypeScript** - Type-safe JavaScript
- **MongoDB** - Database
- **JWT** - Authentication

## Installation

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/Qalandar-Bux1/Safex-Portal.git
   cd Safex-Portal
   ```

2. **Install frontend dependencies**
   ```bash
   npm install
   ```

3. **Install backend dependencies**
   ```bash
   npm --prefix server install
   ```

4. **Configure environment variables**
   
   Create a `.env` file in the root directory (copy from `.env.example`):
   ```env
   NODE_ENV=development
   PORT=5000
   MONGO_URI=mongodb://127.0.0.1:27017/safex
   JWT_SECRET=replace_with_a_long_random_secret
   JWT_EXPIRES_IN=7d
   CORS_ORIGIN=http://localhost:5173,http://127.0.0.1:5173
   PUBLIC_SITE_URL=http://localhost:5173
   ```

5. **Start MongoDB**
   
   If using local MongoDB:
   ```bash
   # Start MongoDB service
   # On Windows: Start MongoDB service from Services
   # On macOS/Linux: sudo systemctl start mongod
   ```

6. **Run the application**
   
   Start both frontend and backend:
   ```bash
   npm run dev
   ```
   
   This will start:
   - Frontend at http://localhost:5173
   - Backend API at http://localhost:5000

### Individual Commands

- **Frontend only**: `npm run dev:frontend`
- **Backend only**: `npm run server:dev`
- **Build frontend**: `npm run build`
- **Build backend**: `npm run server:build`
- **Start production backend**: `npm run server:start`

## First Admin Setup

After starting the application, create the first admin user:

```http
POST http://localhost:5000/api/auth/bootstrap-admin
Content-Type: application/json

{
  "name": "SafeX Admin",
  "email": "admin@safexsolutions.com",
  "password": "password123"
}
```

Note: This endpoint can only be used once to create the first admin.

## Features

- **User Management**: Admin, Mentor, and Candidate roles
- **Group Management**: Create and manage intern groups
- **Task Management**: Assign and track tasks
- **Attendance Tracking**: Monitor intern attendance
- **Announcements**: Share important updates
- **Marks Entry System**: Track student performance and results
- **Role-based Access Control**: Different permissions for different user types

## API Documentation

For detailed API documentation, see [server/README.md](server/README.md)

## Project Structure

```
safex-portal/
├── public/           # Static assets
├── src/             # Frontend source code
├── server/          # Backend API
│   ├── src/        # Backend source code
│   └── README.md   # API documentation
├── .env.example    # Environment variables template
├── package.json    # Frontend dependencies
└── vite.config.ts  # Vite configuration
```

## License

This project is an internship project for SafeX Solutions.
