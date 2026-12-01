# 📝 BlogSpace — Blogging Platform
**GLA University, Mathura | Group No. 7 | B.Tech CSE 3rd Year | 2025–2026**
**Supervisor: Mr. Akash Gupta**

**Live Demo:** https://blog-space-the-blogging-platform.vercel.app

## 👥 Team
| Name | Roll No | Branch | Role |
|------|---------|--------|------|
| Himanshu Choudhary | 2315000969 | `feature/backend-auth` | Backend Auth |
| Himanshu Rajput | 2315000972 | `feature/backend-middleware` | Backend Middleware + Routes |
| Jai Chaudhary (Leader) | 2315001004 | `feature/frontend-components` | Frontend Components |
| Ishu Srivastava | 2315001000 | `feature/frontend-ui` | Frontend Pages |
| Krati Agrawal | 2315001155 | `feature/integration-docs` | Integration + Docs |

## 🛠️ Tech Stack
- **Frontend:** React.js, Tailwind CSS, Axios, React Router v6
- **Backend:** Node.js, Express.js
- **Database:** MongoDB, Mongoose
- **Auth:** JWT, bcrypt

## 🚀 How to Run

### Prerequisites
- Node.js >= 18
- MongoDB (local instance or a [MongoDB Atlas](https://www.mongodb.com/atlas) connection string)

### Backend
```bash
cd server
npm install
cp .env.example .env   # Fill in your values
npm run dev            # http://localhost:5000
```

### Frontend
```bash
cd client
npm install
npm run dev            # http://localhost:5173
```

### Environment Variables (server/.env)
| Variable | Description | Default |
|----------|-------------|---------|
| `MONGO_URI` | MongoDB connection string | `mongodb://127.0.0.1:27017/bloggingdb` |
| `JWT_SECRET` | Secret used to sign JWT tokens | — |
| `PORT` | Port the API listens on | `5000` |

### Production build (frontend)
```bash
cd client
npm run build
```

- Frontend: http://localhost:5173
- Backend: http://localhost:5000

## ✅ Features
- User Registration & Login (JWT + bcrypt)
- Dark / Light Mode toggle
- Blog Post CRUD (Create, Read, Update, Delete)
- Protected Routes (login required)
- Admin Panel with user & post management
- Role-based access control
- Responsive UI

## 🔑 Make Admin User
1. Register → open MongoDB Compass → find your user
2. Change `"role": "user"` → `"role": "admin"` → Login again

## 🖼️ Screenshots
| | |
|---|---|
| ![Screenshot 1](screenshots/screenshot-1.png) | ![Screenshot 2](screenshots/screenshot-2.png) |
| ![Screenshot 3](screenshots/screenshot-3.png) | ![Screenshot 4](screenshots/screenshot-4.png) |
| ![Screenshot 5](screenshots/screenshot-5.png) | |

## 📂 Project Structure
```
BlogSpace_the_blogging_platform/
├── client/                 # React + Vite + Tailwind frontend
│   └── src/
│       ├── components/     # Reusable UI (Navbar, ProtectedRoute)
│       ├── context/        # Auth & Theme contexts
│       ├── pages/          # Login, Register, Dashboard, Posts, Admin...
│       └── api/            # Axios instance
├── server/                 # Node.js + Express + Mongoose backend
│   ├── models/             # User, Post schemas
│   ├── routes/             # auth, post, admin routes
│   ├── middleware/         # JWT auth middleware
│   ├── .env.example        # Environment variable template
│   └── server.js           # App entry point
└── screenshots/            # App screenshots
```

## License
Released under the [MIT License](LICENSE).
