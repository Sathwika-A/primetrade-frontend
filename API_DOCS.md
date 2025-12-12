API Documentation — Frontend Developer Task

Base URL

http://localhost:5000/api

POST /auth/register



Request Body

{

&nbsp; "name": "John Doe",

&nbsp; "email": "john@example.com",

&nbsp; "password": "123456"

}



Response

{

&nbsp; "message": "User registered successfully",

&nbsp; "user": {

&nbsp;   "id": "65abc...",

&nbsp;   "name": "John Doe",

&nbsp;   "email": "john@example.com"

&nbsp; },

&nbsp; "token": "jwt\_token\_here"

}



POST /auth/login



Request Body

{

&nbsp; "email": "john@example.com",

&nbsp; "password": "123456"

}



Response

{

&nbsp; "message": "Login successful",

&nbsp; "user": {

&nbsp;   "id": "65abc...",

&nbsp;   "name": "John Doe",

&nbsp;   "email": "john@example.com"

&nbsp; },

&nbsp; "token": "jwt\_token\_here"

}



GET /user/profile



Headers

Authorization: Bearer <jwt\_token>



Response

{

&nbsp; "id": "65abc...",

&nbsp; "name": "John Doe",

&nbsp; "email": "john@example.com"

}



POST /tasks



Headers

Authorization: Bearer <jwt\_token>



Request Body

{

&nbsp; "title": "Buy groceries",

&nbsp; "description": "Milk, Eggs, Bread"

}

Response

{

&nbsp; "\_id": "65def...",

&nbsp; "title": "Buy groceries",

&nbsp; "description": "Milk, Eggs, Bread",

&nbsp; "status": "pending",

&nbsp; "user": "65abc...",

&nbsp; "createdAt": "...",

&nbsp; "updatedAt": "..."

}



GET /tasks



Headers

Authorization: Bearer <jwt\_token>



Response

\[

&nbsp; {

&nbsp;   "\_id": "65def...",

&nbsp;   "title": "Buy groceries",

&nbsp;   "description": "Milk, Eggs, Bread",

&nbsp;   "status": "pending",

&nbsp;   "user": "65abc..."

&nbsp; }

]

PUT /tasks/:id



Headers

Authorization: Bearer <jwt\_token>



Request Body (any field can be updated)

{

&nbsp; "title": "Buy groceries (updated)",

&nbsp; "description": "Milk, Eggs, Bread, Butter",

&nbsp; "status": "completed"

}

Response

{

&nbsp; "\_id": "65def...",

&nbsp; "title": "Buy groceries (updated)",

&nbsp; "description": "Milk, Eggs, Bread, Butter",

&nbsp; "status": "completed",

&nbsp; "user": "65abc..."

}



DELETE /tasks/:id



Headers

Authorization: Bearer <jwt\_token>



Response

{

&nbsp; "message": "Task removed"

}

