# LMS Backend

Backend API for a Learning Management System (LMS), built with Node.js, Express and MongoDB (Mongoose).

## Features

- Admin, trainer and student authentication (JWT)
- Course management for trainers
- Student course browsing and enrolment
- Stripe payments and trainer onboarding
- Image uploads with Multer and Cloudinary
- Email notifications with Nodemailer

## Tech Stack

- Node.js / Express 5
- MongoDB / Mongoose
- JWT + bcrypt
- Stripe
- Cloudinary
- Nodemailer

## Getting Started

```bash
npm install
cp .env.example .env   # fill in your own values
npm start
```

To create the first admin account, set `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `.env`, then run:

```bash
npm run seed:admin
```

## Environment Variables

See `.env.example` for the full list. Never commit your real `.env` file.
