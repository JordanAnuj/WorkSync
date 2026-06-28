# WorkSync 🚀

**AI-powered Employee Management System**

WorkSync is a full-stack employee management platform designed to streamline HR workflows with the help of AI-driven insights. Built as a monorepo with a React frontend, an Express/Node backend, and (planned) Python AI services.

## ✨ Features

> _Update this section as features ship._
- Employee records management
- Role-based access (planned)
- AI-assisted insights and reporting (planned)

## 🛠 Tech Stack

| Layer     | Technology                          |
|-----------|--------------------------------------|
| Frontend  | React 19 + TypeScript + Tailwind CSS + Vite |
| Backend   | Node.js + Express 5 + Mongoose       |
| AI        | Python + FastAPI *(planned)*         |
| Database  | MongoDB                              |

## 📁 Project Structure

```
Work-Sync/
├── frontend/     # React + TypeScript + Tailwind client
├── backend/      # Express REST API
└── ai/           # Python FastAPI service (planned)
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB (local or Atlas)

### 1. Clone the repo
```bash
git clone https://github.com/<your-username>/WorkSync.git
cd WorkSync
```

### 2. Backend setup
```bash
cd backend
npm install
npm run dev
```
Create a `.env` file inside `backend/` with:
```
MONGODB_URI=your_mongodb_connection_string
PORT=5000
```

### 3. Frontend setup
```bash
cd frontend
npm install
npm run dev
```

The frontend runs on `http://localhost:5173` and the backend on `http://localhost:5000` by default.

## 🤝 Contributing

Contributions are welcome! Please open an issue or submit a pull request.

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes
4. Push and open a PR

## 📄 License

All rights reserved. This code is publicly visible for portfolio/demo purposes, but is not licensed for reuse, modification, or distribution without permission.

## 👥 Team

- Frontend
- Backend
- AI / ML