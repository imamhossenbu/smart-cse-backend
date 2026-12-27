<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="SmartCSE API cover with a sample of its code">

# SmartCSE API

**API for SmartCSE academic management: attendance, results, routines, classrooms and notices**

<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
<img src="https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white" alt="Cloudinary">

<a href="https://smart-cse-server-sigma.vercel.app"><b>Live API</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/smart-cse"><b>smart-cse</b></a>

</div>

---

## The app it powers

Screens from the SmartCSE web app, which uses this API.

<table>
<tr>
<td width="50%"><img src="docs/images/screen-1.webp" alt="Home page"><br><sub>Home page</sub></td>
<td width="50%"><img src="docs/images/screen-2.webp" alt="What students and teachers get"><br><sub>What students and teachers get</sub></td>
</tr>
</table>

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
