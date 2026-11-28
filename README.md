<!-- README for reactAI: shown on the repo's GitHub page -->
# reactAI – AI Legal Assistant for Sri Lankan Law

A full-stack MERN web app that answers questions about **Sri Lankan law** using Google's Gemini AI. Users can chat with the assistant, read the Constitution and 2024 Acts of Parliament as PDFs, and subscribe for more usage. Admins upload and manage the legal documents.

> Built in 2024 as a personal project to learn full-stack development with AI integration.

## Features

- **AI chat:** ask legal questions and get answers focused on Sri Lankan law (Gemini), shown as formatted Markdown
- **Legal documents:** browse and read the Constitution and Acts of Parliament in the app's PDF viewer
- **User accounts:** register, email verification, login with JWT cookies, forgot / reset password by email
- **Admin panel:** upload and manage PDF documents, manage users
- **Subscriptions:** a paid plan page using Stripe
- **Reviews:** users can send feedback by email

## Tech stack

| Part | Built with |
|---|---|
| Frontend | React 18, Vite, React Router, Axios, react-pdf, react-markdown, react-hot-toast |
| Backend | Node.js, Express, Mongoose, Multer (uploads), Nodemailer, node-cron |
| Database | MongoDB |
| Auth & security | JWT, bcrypt, Joi validation, joi-password-complexity |
| AI & payments | Google Generative AI (Gemini), Stripe |

## Project structure

```
reactAI/
├── client/          # React + Vite frontend
│   └── src/
│       ├── pages/       # Chat, PDF viewer, login, admin, subscription...
│       ├── components/  # Navbar
│       └── LAW/         # Constitution and 2024 Acts (PDF)
└── server/          # Express API
    ├── controllers/ # Auth logic
    ├── models/      # User, Token, PdfDetails
    ├── routes/      # Auth and user routes
    └── utils/       # Email helpers
```

## Run locally

You need [Node.js](https://nodejs.org/) and a MongoDB database (local or MongoDB Atlas).

```bash
# 1. Get the code
git clone https://github.com/alaricXshiran/reactAI.git
cd reactAI

# 2. Start the backend (runs on http://localhost:8000)
cd server
npm install
cp .env.example .env   # then fill in your own values
npm start

# 3. In a second terminal, start the frontend
cd client
npm install
npm run dev
```

## Environment variables

Create `server/.env` from `server/.env.example`:

| Variable | What it is |
|---|---|
| `MONGO_URL` | MongoDB connection string |
| `JWT_SECRET` | Long random string used to sign login tokens |
| `PORT` | Backend port (default 8000) |
| `GOOGLE_GEN_AI_KEY` | Gemini API key from Google AI Studio |
| `SALT` | bcrypt salt rounds, e.g. `10` |
| `BASE_URL` | Frontend URL used in email links |
| `HOST`, `SERVICE`, `EMAIL_PORT`, `SECURE`, `USER`, `PASS` | SMTP settings for sending emails |

> ⚠️ Never commit your real `.env` file. It is listed in `.gitignore`.
