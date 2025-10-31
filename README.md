# SkyTask

Project name: SkyTask

Description
-----------
SkyTask is a full-stack MERN To-Do List App with React (frontend) and Express + MongoDB (backend).

Folder structure
----------------
- `frontend` → React + Vite app (UI)
- `backend` → Node.js + Express server (API)

Technologies used
-----------------
- React
- Node.js
- Express.js
- MongoDB
- Vite
- CSS

Future setup instructions
-------------------------
These commands assume you have Node.js and npm installed. Run them from the project root or the indicated folder.

1) Frontend (React + Vite)

   - Install dependencies:

     ```powershell
     cd frontend
     npm install
     ```

   - Start dev server (Vite):

     ```powershell
     npm run dev
     ```

2) Backend (Node.js + Express)

   - Install dependencies (example packages):

     ```powershell
     cd backend
     npm install express mongoose dotenv
     ```

   - Start server (simple):

     ```powershell
     node index.js
     ```

   - Or install nodemon for development and use it to auto-restart:

     ```powershell
     npm install --save-dev nodemon
     # then add a script in backend/package.json: "dev": "nodemon index.js"
     npm run dev
     ```

Notes
-----
- The `frontend` folder will hold the React + Vite source and build config.
- The `backend` folder will house the Express server, routes, models, and MongoDB connection code.
- Add an `.env` file in `backend` for configuration like MongoDB connection URI and secrets.

Next steps
----------
1. Create the React app in `frontend` (Vite).  
2. Implement Express server entrypoint (`backend/index.js`) and API routes.  
3. Wire up MongoDB (using `mongoose`) and add basic Todo CRUD endpoints.  
4. Connect the frontend to the backend API and style the app.

Happy coding!
