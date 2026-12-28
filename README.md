# MERN Inventory & Item Manager (`IT23732568-WMT_LabTest-`)

A full-stack inventory management web application built with the **MERN stack** (**MongoDB**, **Express.js**, **React**, **Node.js**) and **Vite** for managing items with full CRUD operations.

---

## Features

- **View Inventory (`/`)**: Browse all stored items in a card-based layout.
- **Add Items (`/add-item`)**: Create new items with validation for name, category, price, description, manufacture date, and optional image URL.
- **Edit & Delete Items (`/edit-item/:id`)**: Update existing item details or remove items from inventory.
- **RESTful API**: Express + Mongoose backend with schema validation and timestamps.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, React Router DOM, Axios, Vite |
| **Backend** | Node.js, Express.js, Mongoose, CORS, dotenv |
| **Database** | MongoDB |

---

## Project Structure

```text
IT23732568-WMT_LabTest-/
├── backend/
│   ├── controllers/
│   │   └── itemController.js
│   ├── models/
│   │   └── Item.js
│   ├── routes/
│   │   └── itemRoutes.js
│   ├── package.json
│   └── server.js
└── frontend/
    ├── src/
    │   ├── api/
    │   │   └── itemApi.js
    │   ├── components/
    │   ├── pages/
    │   ├── App.jsx
    │   └── main.jsx
    ├── .env.example
    ├── package.json
    └── vite.config.js
```

---

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- MongoDB (local instance or MongoDB Atlas connection string)

### 1. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` (from `.env.example` if present) and configure your MongoDB URI and port:

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

Start the backend development server:

```bash
npm run dev
```

### 2. Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
cp .env.example .env
```

Ensure `frontend/.env` points to the running backend API:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend development server:

```bash
npm run dev
```

---

## API Endpoints

Base path: `/api/items`

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | API health check |
| `GET` | `/api/items` | Get all items |
| `GET` | `/api/items/:id` | Get a single item by ID |
| `POST` | `/api/items` | Create a new item |
| `PUT` | `/api/items/:id` | Update an existing item |
| `DELETE` | `/api/items/:id` | Delete an item |

### Item Schema (`Item`)

- `name` (`String`, required)
- `category` (`String`, required)
- `price` (`Number`, required, minimum `0`)
- `description` (`String`, required)
- `imageUrl` (`String`, optional)
- `manufactureDate` (`Date`, required)
- `createdAt` / `updatedAt` (auto-managed via Mongoose timestamps)
