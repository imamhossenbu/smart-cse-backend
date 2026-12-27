# SmartCSE API

API for SmartCSE academic management: attendance, results, routines, classrooms and notices. Express and MongoDB.

**Live:** https://smart-cse-server-sigma.vercel.app

## Features

- JWT authentication
- Attendance, courses, results and routines
- Classrooms and schedules
- Notices and feedback
- File uploads to Cloudinary

## Tech stack

Node.js, Express, MongoDB, Cloudinary, Nodemailer

## Run locally

```bash
git clone https://github.com/imamhossenbu/smart-cse-backend.git
cd smart-cse-backend
npm install
```

Create a `.env` file with your own values:

```env
PORT=
DB_USER=
DB_PASS=
JWT_SECRET=
FRONTEND_URL=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
EMAIL_USER=
EMAIL_PASS=
```

Then start it:

```bash
node index.js
```

## API routes

Under `/api`: `users`, `attendance`, `classrooms`, `courses`, `faculties`, `feedback`, `notices`, `results`, `routines`, `schedules` and `settings`.

## Related repositories

- [smart-cse](https://github.com/imamhossenbu/smart-cse): SmartCSE: academic management for a CSE department, covering attendance, results, routines, classrooms and notices. Built with Next.js.
