# Attendance Module (Teacher Side)

## Objective

The Attendance Module (Teacher Side) provides an attendance-marking interface for teachers inside SafeX Solutions' Marks Entry System. It allows a teacher to view the roster for an assigned subject/class, mark each student as present or absent for a selected date, and save those records to the backend.

## What Was Built

This module adds the Teacher-facing attendance workflow to the SafeX Portal. A Teacher account can sign in, open the Attendance page, select one of their assigned subjects/classes, view the active student roster, toggle Present/Absent for each student, and save the attendance records.

The module uses:

- `Teacher` model: stores teacher profiles and links them to login accounts.
- `Attendance` model: stores attendance records by subject, student, date, and present/absent status.
- `AttendancePage.tsx`: displays the subject selector, date picker, roster view, present count, and save button.

## How It Works

### Backend

The backend uses Express, Mongoose, Zod, and JWT-based role authorization.

Relevant models:

- `server/src/models/Teacher.ts`
  Stores teacher profile data such as name, email, expertise, linked `userId`, and active status.

- `server/src/models/Attendance.ts`
  Stores attendance records with `subjectId`, `studentId`, `date`, and `present`. A unique index prevents duplicate attendance records for the same student, subject, and date.

Relevant validation:

- `attendanceUpsertSchema` in `server/src/schemas/resourceSchemas.ts`
  Validates attendance save requests containing a subject id, date, and a list of student attendance values.

Relevant API endpoints:

- `GET /api/attendance?subjectId=<subjectId>&date=<yyyy-mm-dd>`
  Loads the selected subject, active student roster, and existing attendance records for that subject/date.

- `POST /api/attendance`
  Saves attendance records for the selected subject/date. The backend uses bulk upserts so existing records are updated and missing records are created.

Access control:

- Attendance routes require authentication.
- Only `Admin`, `SuperAdmin`, and `Teacher` users can access attendance.
- When the logged-in user is a Teacher, the backend checks that the selected subject is assigned to that teacher before allowing access.

### Frontend

The frontend attendance UI is implemented in:

- `src/pages/AttendancePage.tsx`

The page receives assigned subjects, student roster data, existing attendance records, and save/load handlers from `src/App.tsx`.

The flow is:

1. The Teacher opens the Attendance page.
2. The page selects the first available assigned subject by default.
3. The Teacher chooses a subject and date.
4. The app fetches the active roster and existing attendance records.
5. The Teacher toggles each student as Present or Absent.
6. The Teacher clicks `Save attendance`.
7. The frontend sends the updated attendance records to `POST /api/attendance`.

### Auth

Teacher access uses the existing SafeX authentication system.

An Admin or SuperAdmin creates a Teacher login account from:

```text
Settings -> Create user -> Role: Teacher
```

A matching Teacher profile is created from:

```text
Settings -> Manage teachers
```

The Teacher profile email should match the Teacher login email so the backend can link that Teacher account to its assigned subjects. Subjects are assigned to teachers from the Subjects management page.

## How To Run And View Locally

1. Open PowerShell in the project folder:

```powershell
cd "D:\SafeX Solution\SafeX portal"
```

2. Install dependencies:

```powershell
npm.cmd install
npm.cmd --prefix server install
```

3. Create `server/.env` if it does not already exist:

```env
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/safex
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=7d
CORS_ORIGIN=http://localhost:5173,http://127.0.0.1:5173
PUBLIC_SITE_URL=http://localhost:5173
```

4. Start MongoDB.

5. Start the app:

```powershell
npm.cmd run dev
```

6. Open the frontend:

```text
http://localhost:5173
```

7. Log in as Admin or SuperAdmin.

8. Create a Teacher login:

```text
Settings -> Create user -> Role: Teacher
```

9. Create a matching Teacher profile:

```text
Settings -> Manage teachers
```

10. Create or edit a subject and assign it to that Teacher:

```text
Subjects -> Add subject -> Teacher
```

11. Sign out, then log in as the Teacher.

12. Open the Attendance page, select the assigned subject/date, mark students present or absent, and save.

## Tech Stack Used

- React
- TypeScript
- Vite
- Tailwind CSS
- Express
- MongoDB
- Mongoose
- Zod
- JWT

## Challenges Faced

- **Connecting the Teacher role to assigned classes:** Initially, creating a Teacher login account and creating a Teacher profile were two separate actions that were not linked automatically. I had to make sure the Teacher profile's email matched the login account's email, and that subjects were explicitly assigned to that teacher, before the Attendance page could correctly filter and show only their own classes instead of every class in the system.

- **Deployment environment variable issues:** When deploying the backend to Render, the build initially failed because TypeScript's type declaration packages (`@types/*`) were in `devDependencies`, and Render's `NODE_ENV=production` setting caused `npm install` to skip them. I had to change the build command to `npm install --include=dev` so the backend could compile correctly in production.

- **Database connectivity in production:** After deployment, the backend could not connect to MongoDB Atlas because Atlas blocks unrecognized IP addresses by default. Since Render does not use a fixed IP address, I had to whitelist all IPs (`0.0.0.0/0`) in Atlas Network Access so the deployed backend could reach the database.

- **CORS configuration across environments:** Once the frontend on Vercel and backend on Render were deployed separately, requests between them were initially blocked by CORS because the backend's allowed origins did not include the live frontend URL. I had to update the `CORS_ORIGIN` environment variable to explicitly include the deployed Vercel domain.

- **A UI bug with the Drawer/modal pattern:** While testing the Groups feature, which uses a similar modal pattern to the Attendance-related forms, I found that Create buttons could silently fail to open their forms when the underlying list was empty. This happened because the modal component was rendered inside an early-return empty-state block and was never mounted. I fixed it by restructuring the component so the modal always renders, regardless of whether the list already has existing items.
