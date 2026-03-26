# Meal Prep Companion

A distraction-free cooking assistant that guides users step-by-step through recipes with built-in timers and a clean, minimal interface.
This project is designed to provide a focused cooking experience while demonstrating full-stack development, system design, and product thinking.

---
## Features
- User Authentication (JWT-based login & signup)
- Dashboard with recipe collection
- Preloaded recipe library (static JSON)
- Add custom recipes
- Step-by-step cooking mode
- Timer for each cooking step
- Achievement tracking (recipes completed)
- Installable as a PWA (Progressive Web App)
---

## User Flow
1. User signs up or logs in  
2. Lands on the dashboard  
3. Views preloaded or personal recipes  
4. Adds a new recipe (optional)  
5. Selects a recipe  
6. Enters cooking mode  
7. Follows step-by-step instructions with timers  
8. Completes recipe → achievement count increases  
---

## Tech Stack
Frontend:
- Next.js
- React
Backend:
- Node.js
- Express.js

## Database
- MongoDB (MongoDB Atlas)

## Authentication
- JWT (JSON Web Tokens)
- bcrypt.js

## Deployment
- Frontend: Vercel
- Backend: Render / Railway

---

## Architecture
Client (Next.js) > Server (Express API) > MongoDB Database

## Project Structure
meal-prep-companion/
│
├── client/ # Next.js frontend
├── server/ # Express backend
└── README.md

---
## Goals of This Project
- Build a production-ready full-stack application  
- Implement clean backend architecture  
- Design a smooth and minimal user experience  
- Demonstrate real-world development workflow  
- Deploy a fully functional web application  

---

## Screenshots

_(To be added after UI development)_

---

## Live Demo

_(To be added after deployment)_

---

## Future Improvements
- AI cooking assistant  
- Voice-guided cooking  
- Advanced analytics  
- Media integration (Spotify / YouTube)
- More Animations Section 

---

## Learnings

_(Will be updated during development)_

---

### 1. Clone the repository

git clone https://github.com/Likhitha-H/meal-prep-companion.git


### 2. Install dependencies

#### Backend
cd server
npm install


#### Frontend
cd client
npm install


### 3. Add environment variables
Create a `.env` file in `/server`:
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key


### 4. Run the app
#### Backend
npm run dev
#### Frontend
npm run dev

---

## Status
Currently in development

---

## Contribution
This is a personal project, but suggestions are welcome!

---

## License

This project is for educational and portfolio purposes.
