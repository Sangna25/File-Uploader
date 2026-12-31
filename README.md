# CloudVault

A full-stack cloud storage web application for uploading, organizing and managing files and folders with authenticated access.

[Live demo](https://file-uploader-khaki.vercel.app)

## Features

- User registration and login with Passport.js sessions
- Protected file and folder operations
- Cloudinary-backed file uploads and downloads
- Create, rename and delete folders; rename and delete files
- Responsive React interface

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React, React Router, CSS |
| Backend | Node.js, Express.js |
| Database | PostgreSQL, Prisma |
| Authentication | Passport.js, session-based authentication |
| Storage and uploads | Cloudinary, Multer |

## Project structure

- `client/` — React application
- `server/` — Express API and data-access layer

## Run locally

Configure PostgreSQL, Cloudinary and session credentials in the server environment before starting it. Use the existing Prisma configuration and database schema. Start both applications in separate terminals:

```bash
cd server
npm install
npm run dev
```

```bash
cd client
npm install
npm run dev
```

Open the Vite local URL in your browser.

Created by [Sangna Patel](https://github.com/Sangna25).
