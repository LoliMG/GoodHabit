<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0e1322,50:134e4a,100:2dd4bf&height=200&section=header&text=GoodHabit&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=Build%20routines%20and%20track%20your%20daily%20progress&descAlignY=60&descSize=18&animation=fadeIn" width="100%" alt="GoodHabit" />

<a href="https://good-habit.vercel.app"><img src="https://img.shields.io/badge/🌱_Try_it_online-2dd4bf?style=for-the-badge&logoColor=white" alt="Try it online" /></a>
<img src="https://img.shields.io/badge/React-20232a?style=for-the-badge&logo=react" alt="React" />
<img src="https://img.shields.io/badge/Vite-20232a?style=for-the-badge&logo=vite" alt="Vite" />
<img src="https://img.shields.io/badge/Express-20232a?style=for-the-badge&logo=express" alt="Express" />
<img src="https://img.shields.io/badge/PostgreSQL-20232a?style=for-the-badge&logo=postgresql" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Supabase-20232a?style=for-the-badge&logo=supabase" alt="Supabase" />

<br/><br/>

<a href="https://good-habit.vercel.app"><img src="https://loli-mariscal.vercel.app/assets/GoodHabit/gh1.webp" width="100%" alt="GoodHabit dashboard with the monthly calendar" /></a>

<table>
<tr>
<td width="33%"><img src="https://loli-mariscal.vercel.app/assets/GoodHabit/gh2.webp" alt="Habits page" /></td>
<td width="33%"><img src="https://loli-mariscal.vercel.app/assets/GoodHabit/gh3.webp" alt="Daily reflections" /></td>
<td width="33%"><img src="https://loli-mariscal.vercel.app/assets/GoodHabit/gh4.webp" alt="Community" /></td>
</tr>
</table>

</div>

A full-stack habit tracker: create your own habits, tick them off every day, see your progress on a calendar, write a short daily reflection and, if you want, share it with the community.

**👉 Try it at [good-habit.vercel.app](https://good-habit.vercel.app)**

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### ✅ Habits & daily plan
Create, edit and delete habits with their own icon, add one-time tasks for a specific day, and mark everything as done from the daily plan.

### 📅 Progress calendar
A monthly calendar shows how each day went, with per-habit stats and your current streak.

### 😊 Mood & daily notes
Pick your mood for the day and write a short reflection. Your notes history is kept so you can look back.

</td>
<td width="50%" valign="top">

### 🌍 Community
Make your profile public to share your reflections, browse other users' public profiles and like their notes ❤️.

### 🔐 Accounts
Sign up with email and password or with **Google**, recover your password by email, and update your profile and avatar.

### 📱 Responsive
Designed for desktop and mobile, with a dedicated mobile day selector.

</td>
</tr>
</table>

---

## 🛠️ Tech highlights

| Area | How it's done |
|---|---|
| **Frontend** | React + Vite, React Router, React Bootstrap, Axios, form validation with Zod |
| **Backend** | Node.js + Express REST API, organized in modules (`routes → controller → DAL`) |
| **Database** | PostgreSQL with parameterized queries (`pg`) |
| **Auth** | JWT, passwords hashed with bcrypt, Google sign-in (`@react-oauth/google` + `google-auth-library`) |
| **Files & email** | Avatar uploads with Multer + Supabase Storage, password-reset emails with Nodemailer |
| **Security** | Helmet security headers, CORS and protected routes with JWT middleware |
| **Deployment** | Frontend and API on Vercel |

---

## 📡 API overview

| Resource | Endpoints |
|---|---|
| `/api/user` | register, login, Google login, forgot / reset password, profile, avatar, public profiles |
| `/api/habit` | list, create, update and delete habits; one-time tasks |
| `/api/progress` | toggle a habit for a day, progress by date range, stats per habit |
| `/api/note` | save / delete the daily note, likes |
| `/api/mood` | save / delete the mood for a day |

---

## 🚀 Run it locally

```bash
npm run install-all   # installs server and client dependencies
npm run dev           # starts the API and the React app together
```

You'll need a PostgreSQL database and a `.env` file in `server/` with `DATABASE_URL` (or `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`), `JWT_SECRET`, `FRONTEND_URL`, `SUPABASE_URL`, `SUPABASE_KEY`, `EMAIL_USER` and `EMAIL_PASS`. The client uses `VITE_API_URL` and `VITE_SERVER_URL`.

---

## 📁 Project structure

```text
GoodHabit/
├── client/                 # React + Vite frontend
│   └── src/
│       ├── components/     # Dashboard (calendar, mood, daily plan, note), habits, auth, UI
│       ├── pages/          # Dashboard, Habits, Notes, Profile, Community, auth pages
│       ├── contexts/       # Auth context
│       ├── routes/         # Public and private routes
│       └── helpers/        # Axios instance
├── server/                 # Express API
│   ├── modules/            # user, habit, progress, note, mood
│   ├── middlewares/        # JWT verification, file uploads
│   ├── config/             # PostgreSQL and Supabase clients
│   └── utils/              # JWT, bcrypt and email helpers
└── vercel.json             # Deployment config
```

---

<div align="center">

Made by **Loli Mariscal**
<br/>
[Portfolio](https://loli-mariscal.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/loli-mariscal-gonzalez-466416330) · [GitHub](https://github.com/LoliMG)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2dd4bf,50:134e4a,100:0e1322&height=100&section=footer" width="100%" alt="" />

</div>
