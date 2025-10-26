# Todo App Backend

Express.js backend with MongoDB for the Todo application.

## Features

- RESTful API for todo CRUD operations
- MongoDB database with Mongoose ODM
- CORS enabled for frontend integration
- Environment-based configuration

## Setup

1. Install dependencies:
```bash
npm install
```

2. Configure environment variables:
Create a `.env` file in the root directory with:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/todoapp
```

3. Make sure MongoDB is running on your system

4. Start the server:
```bash
# Development mode with auto-reload
npm run dev

# Production mode
npm start
```

## API Endpoints

### Get all todos
```
GET /api/todos
```

### Get single todo
```
GET /api/todos/:id
```

### Create new todo
```
POST /api/todos
Body: { "text": "Todo text" }
```

### Update todo
```
PUT /api/todos/:id
Body: { "text": "Updated text", "completed": true }
```

### Delete todo
```
DELETE /api/todos/:id
```

## Project Structure

```
backend/
├── config/
│   └── db.js           # Database connection
├── controllers/
│   └── todoController.js   # Todo CRUD logic
├── models/
│   └── Todo.js         # Todo Mongoose model
├── routes/
│   └── todoRoutes.js   # API routes
├── .env                # Environment variables
├── server.js           # Express app entry point
└── package.json
```
