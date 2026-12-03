# MERN MyExpense

MERN MyExpense is a full-stack expense and income tracking application built with MongoDB, Express.js, React, and Node.js.

## Features

- User registration and login
- Add income and expense transactions
- Edit and delete transactions
- Filter transactions by recent time periods or a custom date range
- Filter transactions by type
- Responsive React interface with Ant Design components

## Tech Stack

**Frontend:** React 18, Vite, React Router, Redux, Axios, Ant Design, Styled Components

**Backend:** Node.js, Express.js, Mongoose

**Database:** MongoDB

## Project Structure

```text
MERN-MyExpense/
├── client/                 # React and Vite frontend
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── App.jsx
│       └── index.jsx
├── models/                 # Mongoose models
├── routes/                 # Express API routes
├── server.js               # Express server entry point
├── dist/                   # Production build output
└── package.json
```

## Prerequisites

- Node.js 16 or newer
- npm
- A MongoDB database (MongoDB Atlas or local MongoDB)

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Dawarayoub/MERN-MyExpense.git
cd MERN-MyExpense
```

2. Install backend dependencies:

```bash
npm install
```

3. Install frontend dependencies:

```bash
cd client
npm install
cd ..
```

## Environment Configuration

Create a `.env` file in the project root:

```env
PORT=8080
MONGO_URI=your_mongodb_connection_string
ACCESS_SECURITY_KEY=your_secret_key
```

> Update `server.js` to read the MongoDB connection string from `MONGO_URI` instead of committing database credentials directly in source code.

## Running the Application

Start the backend server:

```bash
npm run server
```

The API runs at `http://localhost:8080`.

In a second terminal, start the React development server:

```bash
npm run client
```

The frontend is available at the URL printed by Vite, typically `http://localhost:5173`.

You can also run both processes from the root directory:

```bash
npm run dev
```

## Available Root Scripts

| Command | Description |
|---|---|
| `npm start` | Start the backend with nodemon |
| `npm run server` | Start `server.js` with Node.js |
| `npm run client` | Start the Vite frontend |
| `npm run dev` | Start the backend and frontend concurrently |

## API Endpoints

### Users

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/users/register` | Register a user |
| POST | `/api/v1/users/login` | Log in a user |

### Transactions

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/transactions/add-transaction` | Create a transaction |
| POST | `/api/v1/transactions/get-transaction` | Get filtered transactions |
| PUT | `/api/v1/transactions/edit-transaction` | Edit a transaction |
| PUT | `/api/v1/transactions/delete-transaction` | Delete a transaction |

## Security Notes

The current project stores passwords and database credentials in application source/configuration. Before deploying, use password hashing (for example, bcrypt), JWT or session authentication, environment variables for secrets, and remove committed credentials from Git history.

## License

ISC
