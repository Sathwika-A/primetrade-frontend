\#  Full-Stack MERN Web App — Authentication + Dashboard + CRUD



This project is built as part of the \*\*Frontend Developer Intern Assignment\*\*.  

It includes a full MERN stack implementation with authentication, protected routes, CRUD operations, and basic dashboard UI.



---



\##  Features



\###  Authentication

\- User Registration  

\- User Login  

\- JWT-based authentication  

\- Protected dashboard route  

\- Persistent login (localStorage)



\###  Dashboard (Protected)

\- Display logged-in user profile

\- Create, Read, Update, Delete (CRUD) operations on Tasks

\- Search tasks

\- Filter by task status (pending / completed / all)

\- Edit tasks via modal

\- Toggle task completion status



\###  Security

\- Password hashing (bcrypt)

\- JWT token validation middleware

\- Protected APIs



---



\##  Tech Stack



\### \*\*Frontend\*\*

\- React.js  

\- TailwindCSS  

\- Axios  

\- React Router  



\### \*\*Backend\*\*

\- Node.js  

\- Express.js  

\- MongoDB + Mongoose  

\- JWT Authentication  

\- Bcrypt Password Hashing  



---



\##  Folder Structure

project/

├── backend/

│ ├── controllers/

│ ├── routes/

│ ├── models/

│ ├── middleware/

│ ├── utils/

│ ├── server.js

│ └── .env

└── frontend/

├── src/

│ ├── pages/

│ ├── context/

│ ├── utils/

│ ├── App.js

│ └── index.js

└── tailwind.config.js



Install dependencies:

npm install



Create a .env file:



MONGO\_URI=mongodb://127.0.0.1:27017/frontendtask

JWT\_SECRET=your\_secret\_key

PORT=5000



Run the backend:

node server.js





Backend will start at:



http://localhost:5000



Frontend

Navigate to frontend folder:

cd frontend



&nbsp;Install dependencies:

npm install



&nbsp;Start frontend:

npm start





Frontend runs at:



http://localhost:3000





API documentation is available in:



API\_DOCS.md



