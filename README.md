# St. Francis Student Portal

Responsive React + Tailwind CSS school portal demo with localStorage persistence and a Firebase-ready adapter.

## Run locally
1. Install Node.js 18+.
2. Extract this project and open its folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL shown by Vite.
5. Run `npm run build` to create a production build in `dist/`.

## Demo accounts
- Admin: `admin@stfrancis.ac.tz` / `admin123`
- Teacher: `teacher@stfrancis.ac.tz` / `teacher123`
- Student / Parent: `student@stfrancis.ac.tz` / `student123`

## Included
- Dashboard with summary cards, weekly attendance chart, activities and events.
- Student directory: add/edit/delete, class filter, search, CSV import/export.
- Attendance by class and date with Present / Absent / Late.
- Grades, grade calculation, ranking, class average and printable report cards.
- Fees, balances and M-Pesa / Cash payment recording.
- Announcements and school events.
- Role-aware navigation and local demo data.
- Responsive desktop sidebar and mobile bottom navigation.

## Important demo limitations
This is a frontend prototype. Demo credentials are hard-coded and localStorage is not secure. It has no real identity verification, server authorization, encrypted database, payment gateway, PDF/XLSX export, or multi-device synchronization. The student role is currently a read-only portal role, but the demo does not yet scope records to an individual student. Do not use it for real student personal information or financial records.

## Firebase migration outline
1. Create a Firebase project and enable Firebase Authentication and Cloud Firestore.
2. Install Firebase: `npm install firebase`.
3. Copy `.env.example` to `.env` and add your Firebase web app configuration.
4. Uncomment and complete `src/firebase.js`.
5. Replace the demo login with Firebase email/password authentication.
6. Store students, attendance, grades, fee records, announcements and events in Firestore collections.
7. Add Firestore Security Rules enforcing role-based access. Never rely on hiding buttons in React as authorization.
8. Use Cloud Functions or a trusted backend for privileged operations and payment verification.

Suggested Firestore collections: `users`, `students`, `attendance`, `grades`, `feeAccounts`, `payments`, `announcements`, `events`.
