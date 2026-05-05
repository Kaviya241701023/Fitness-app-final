# FitVerse AI
Starter project

# 🏋️‍♀️ FitVerse AI – Full Stack Fitness Web App

Transform your fitness journey with an intelligent, all-in-one platform that helps you **plan workouts, track calories, monitor BMI, and stay motivated** using AI-driven insights.

---

# 🚀 Live Demo

https://fitflow-ai-forge.lovable.app/dashboard

---

# 📌 Overview

**FitVerse AI** is a modern full-stack fitness web application designed to provide a **complete health tracking ecosystem**. It combines workout planning, calorie tracking, BMI analysis, and AI-powered recommendations into one seamless experience.

---

# ✨ Features

## 🔐 Authentication

* Secure user registration & login (JWT-based)
* Password encryption using bcrypt
* Forgot password functionality
* Social login support (optional)

---

## 📊 Dashboard

* Personalized welcome section
* Daily calorie intake & burn tracking
* BMI display
* Weekly progress charts
* Workout streak tracking
* Water intake monitor
* AI fitness suggestions

---

## 🏋️ Workout Planner

* Weekly planner (Monday–Sunday)
* Custom workouts (sets, reps, duration)
* Categories: Cardio, Strength, HIIT, Yoga
* Mark workouts as completed
* Smart adaptive planner (auto-adjust missed workouts)

---

## ⚖️ BMI Calculator

* Real-time BMI calculation
* Category classification:

  * Underweight
  * Normal
  * Overweight
  * Obese
* Historical BMI tracking
* Health recommendations

---

## 🔥 Calorie Tracker

### Daily Tracking:

* Breakfast / Lunch / Dinner / Snacks
* Macronutrients: Protein, Carbs, Fat
* Water intake

### Weekly Summary:

* Total calories consumed
* Calories burned
* Deficit / Surplus calculation
* Visual analytics (charts)
* Downloadable reports (PDF)

---

## 🧠 AI-Powered Features

* AI workout recommendations
* AI meal suggestions
* Mood-based workout generator
* Smart weekly plan adjustments

---

## 📝 Blog System

* Fitness articles & guides
* Categories & search
* Comment system
* Admin-controlled publishing

---

## 🏆 Unique Features

### 🎮 Gamification

* XP points for workouts
* Level system (Beginner → Beast Mode)
* Achievement badges

### 🏅 Challenges

* 30-day fitness challenges
* Progress tracking

### 🌐 Community

* Share transformations
* Like & comment system
* Leaderboards

### 🤖 AI Coach Chatbot

* Interactive assistant for:

  * Workouts
  * Diet plans
  * Motivation

---

# 🛠️ Tech Stack

## Frontend

* React.js / Next.js
* Tailwind CSS
* Framer Motion
* Chart.js
* Redux Toolkit

## Backend

* Node.js
* Express.js

## Database

* MongoDB

## Authentication

* JWT (JSON Web Tokens)
* bcrypt.js

## Cloud & Services

* Cloudinary (image uploads)
* Firebase (optional auth/notifications)

---

# 📁 Project Structure

```
FitVerse-AI/
│
├── client/                 # Frontend (React)
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── utils/
│   │   └── App.js
│
├── server/                 # Backend (Node + Express)
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── server.js
│
├── .env
├── package.json
└── README.md
```

---

# 🗄️ Database Models

## User

* name
* email
* password
* age
* gender
* height
* weight
* fitnessGoal
* bmiHistory
* calorieLogs
* workoutPlans
* achievements
* moodLogs

## Blog

* title
* content
* category
* image
* author

## Challenge

* userId
* type
* progress

---

# 🔌 API Endpoints

## Auth

* POST `/api/auth/register`
* POST `/api/auth/login`

## User

* GET `/api/user/profile`
* PUT `/api/user/update`

## Workout

* POST `/api/workout/add`
* GET `/api/workout/week`
* PUT `/api/workout/update`

## Calories

* POST `/api/calories/add`
* GET `/api/calories/weekly`

## BMI

* POST `/api/bmi/calculate`

## Blog

* GET `/api/blogs`
* POST `/api/blogs` (Admin)

---

# ⚙️ Installation & Setup

## 1. Clone Repository

```bash
git clone https://github.com/your-username/fitverse-ai.git
cd fitverse-ai
```

## 2. Install Dependencies

### Backend:

```bash
cd server
npm install
```

### Frontend:

```bash
cd client
npm install
```

---

## 3. Environment Variables

Create a `.env` file in the **server folder**:

```
PORT=5000
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
CLOUDINARY_URL=your_cloudinary_url
```

---

## 4. Run the App

### Backend:

```bash
npm run server
```

### Frontend:

```bash
npm start
```

---

# 🚀 Deployment

## Frontend:

* Vercel / Netlify

## Backend:

* Render / Railway / Cyclic

## Database:

* MongoDB Atlas

---

# 🔐 Security Features

* Password hashing
* JWT authentication
* Protected routes
* Input validation
* Secure API handling

---

# 📈 Future Enhancements

* Wearable device integration
* Real-time fitness tracking
* AI-based injury prevention
* Voice-enabled workout assistant
* Multi-language support

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repo
2. Create a new branch
3. Commit changes
4. Open a pull request

---

# 📜 License

This project is licensed under the MIT License.

---

# 💡 Inspiration

Built to combine the best features of modern fitness apps into a **single powerful platform**.

---


