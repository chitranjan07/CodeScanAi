#  CodeScan AI — AI-Powered Code Review Assistant

A full-stack production-ready web application that uses OpenAI GPT-4 to analyze your code for bugs, security vulnerabilities, performance issues, and best practice violations.

---

##  Architecture Overview

```
ai-code-review/
├── backend/                    # Node.js + Express API
│   ├── config/
│   │   └── database.js         # MongoDB connection
│   ├── controllers/
│   │   ├── authController.js   # Signup / Login / Me
│   │   ├── reviewController.js # AI code review
│   │   ├── historyController.js# Review history + stats
│   │   └── userController.js   # Profile management
│   ├── middleware/
│   │   ├── auth.js             # JWT protect middleware
│   │   └── upload.js           # Multer file upload
│   ├── models/
│   │   ├── User.js             # User schema
│   │   └── Review.js           # Review schema
│   ├── routes/
│   │   ├── auth.js             # POST /api/auth/signup|login
│   │   ├── review.js           # POST /api/review
│   │   ├── history.js          # GET/DELETE /api/history
│   │   └── user.js             # GET/PUT /api/user/profile
│   ├── utils/
│   │   ├── openaiService.js    # GPT-4 integration + prompt
│   │   └── jwt.js              # Token generation
│   ├── server.js               # Express app entry point
│   ├── package.json
│   └── .env.example
│
└── frontend/                   # React + Tailwind CSS
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── components/
    │   │   └── shared/
    │   │       └── Layout.js   # Top nav + wrapper
    │   ├── context/
    │   │   └── AuthContext.js  # Global auth state
    │   ├── pages/
    │   │   ├── LoginPage.js
    │   │   ├── SignupPage.js
    │   │   ├── DashboardPage.js
    │   │   ├── EditorPage.js   # Monaco editor + upload
    │   │   ├── ReviewPage.js   # AI results display
    │   │   └── HistoryPage.js
    │   ├── services/
    │   │   └── api.js          # Axios + all API calls
    │   ├── App.js              # Routes + auth guards
    │   ├── index.js
    │   └── index.css           # Tailwind + custom styles
    ├── tailwind.config.js
    └── package.json
```

---

##  Quick Start

### Prerequisites
- Node.js v18+
- MongoDB (local or [MongoDB Atlas](https://www.mongodb.com/atlas))
- OpenAI API key ([get one here](https://platform.openai.com/api-keys))

---

### 1. Clone & Install

```bash
# Backend
cd ai-code-review/backend
npm install

# Frontend
cd ../frontend
npm install
```

---

### 2. Configure Environment Variables

**Backend** — create `backend/.env`:
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/ai-code-review
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production_32chars
JWT_EXPIRES_IN=7d
OPENAI_API_KEY=sk-your-openai-api-key-here
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
```

**Frontend** — create `frontend/.env`:
```env
REACT_APP_API_URL=http://localhost:5000/api
```

---

### 3. Run the Application

**Terminal 1 — Backend:**
```bash
cd backend
npm run dev
# Server starts on http://localhost:5000
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm start
# App opens on http://localhost:3000
```

---

##  API Reference

| Method | Endpoint              | Auth | Description                    |
|--------|-----------------------|------|--------------------------------|
| POST   | /api/auth/signup      | ❌    | Register new user              |
| POST   | /api/auth/login       | ❌    | Login, returns JWT             |
| GET    | /api/auth/me          | ✅    | Get current user               |
| POST   | /api/review           | ✅    | Submit code for AI review      |
| GET    | /api/review/:id       | ✅    | Get single review              |
| GET    | /api/history          | ✅    | Paginated review history       |
| GET    | /api/history/stats    | ✅    | Aggregate stats                |
| GET    | /api/history/:id      | ✅    | Full review by ID              |
| DELETE | /api/history/:id      | ✅    | Delete a review                |
| GET    | /api/user/profile     | ✅    | Get user profile               |
| PUT    | /api/user/profile     | ✅    | Update profile                 |

---

##  AI Review Response Format

```json
{
  "summary": "Brief overall assessment",
  "score": 72,
  "bugs": [
    {
      "line": 14,
      "severity": "high",
      "message": "SQL injection vulnerability — user input concatenated directly",
      "suggestion": "Use parameterized queries or a prepared statement"
    }
  ],
  "optimizations": [...],
  "security_issues": [...],
  "suggestions": [...],
  "improved_code": "// full refactored version..."
}
```

---

##  Features

-  JWT Authentication (signup / login / protected routes)
-  GPT-4 powered code analysis
-  Monaco Editor (same as VS Code) with syntax highlighting
-  File upload support (.js .py .java .cpp .ts .go .rb .php …)
-  Bug detection with line numbers & severity
-  Security vulnerability scanning
-  Performance optimization suggestions
-  Best practice recommendations
-  Full refactored "improved code" output
-  Dashboard with stats & charts
-  Paginated review history
-  Copy-to-clipboard for improved code
-  Dark mode UI throughout
-  Fully responsive design

---

##  Security Features

- Passwords hashed with bcrypt (12 rounds)
- JWT tokens with expiry
- Rate limiting on all API routes (stricter on /review)
- Input validation via express-validator
- File type whitelist for uploads
- File size limit (5MB)
- CORS configured for frontend origin only

---

##  Production Deployment

### Backend (Railway / Render / Fly.io)
1. Set all env vars in your hosting dashboard
2. Use MongoDB Atlas for the database
3. `npm start`

### Frontend (Vercel / Netlify)
1. Set `REACT_APP_API_URL` to your backend URL
2. `npm run build`
3. Deploy the `build/` folder

---

##  Tech Stack

| Layer     | Technology                          |
|-----------|-------------------------------------|
| Frontend  | React 18, Tailwind CSS, Monaco Editor, React Router v6 |
| Backend   | Node.js, Express 4, Multer, express-validator |
| Database  | MongoDB with Mongoose ODM           |
| Auth      | JWT + bcryptjs                      |
| AI        | OpenAI GPT-4o API                   |
| HTTP      | Axios (frontend) + node-fetch (backend) |
