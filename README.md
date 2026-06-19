# EduWave — Ed-Tech Platform

A full-stack MERN ed-tech web application where students can browse, purchase, and watch courses, and instructors can create and manage their own course content.

## Tech Stack

**Frontend**
- React 18, React Router v6
- Redux Toolkit
- Tailwind CSS v3
- Axios, React Hook Form, Swiper, Chart.js

**Backend**
- Node.js, Express 4
- MongoDB (Mongoose)
- JWT Authentication
- Cloudinary (media uploads)
- Razorpay (payments)
- Nodemailer (transactional emails)

## Features

- **Students** — browse course catalog, add to cart, purchase via Razorpay, watch video lectures, track progress, submit reviews
- **Instructors** — create/edit/publish courses with a 3-step builder (info → sections/subsections → publish), analytics dashboard
- **Auth** — OTP email verification on signup, JWT sessions, forgot/reset password flow
- **Media** — video and thumbnail uploads via Cloudinary
- **Emails** — OTP, enrollment confirmation, payment success, password change via Nodemailer

## Project Structure

```
Ed-Tech-Platform/
├── src/               # React frontend
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── slices/
│   └── utils/
└── server/            # Express backend
    ├── controllers/
    ├── models/
    ├── routes/
    ├── middleware/
    ├── config/
    ├── mail/
    └── utils/
```

## Getting Started

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (or local MongoDB)
- Cloudinary account
- Razorpay test account

### 1. Clone the repository

```sh
git clone https://github.com/ravindra-singh0507/Ed-Tech-Platform.git
cd Ed-Tech-Platform
```

### 2. Set up environment variables

Create a `.env` file in the root:

```env
REACT_APP_RAZORPAY_KEY=your_razorpay_key_id
```

Create a `.env` file inside `server/`:

```env
MAIL_HOST=smtp.gmail.com
MAIL_USER=your_email@gmail.com
MAIL_PASS=your_app_password

JWT_SECRET=your_jwt_secret
FOLDER_NAME=MyCloudStorage

RAZORPAY_KEY=your_razorpay_key_id
RAZORPAY_SECRET=your_razorpay_secret

CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret

MONGODB_URL=your_mongodb_connection_string
PORT=4000
```

### 3. Install dependencies

```sh
# Install frontend dependencies
npm install

# Install backend dependencies
cd server && npm install
```

### 4. Run the app

```sh
# From the root — runs both frontend and backend concurrently
npm run dev
```

- Frontend: [http://localhost:3000](http://localhost:3000)
- Backend: [http://localhost:4000](http://localhost:4000)

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start frontend + backend concurrently |
| `npm start` | Start frontend only |
| `npm run server` | Start backend only (nodemon) |
| `npm run build` | Build frontend for production |

## API Routes

| Prefix | Description |
|---|---|
| `/api/v1/auth` | Signup, login, OTP, password reset |
| `/api/v1/profile` | User profile, enrolled courses, instructor dashboard |
| `/api/v1/course` | Course CRUD, sections, ratings, catalog |
| `/api/v1/payment` | Razorpay capture, verify, success email |
| `/api/v1/reach` | Contact form |

## Deployment

The backend is deployed on [Render](https://render.com) at `https://eduwave-ifbw.onrender.com`.

---

Made by Ravindra © 2023
