# Library Management Backend# Library Management Backend


































Make sure MongoDB is accessible from the deployed environment (use MongoDB Atlas or similar).3. Set environment variables on Render as needed.2. Configure Render (or any hosting provider) to build and deploy the `index.js` file.1. Push code to GitHub repository.## Deployment- `GET /books/search?title=xyz&author=abc` - Search by title or author- `DELETE /books/:id` - Delete book- `PUT /books/:id` - Update book details- `GET /books/:id` - Get book by ID- `GET /books` - Get all books- `POST /books` - Add a new book## API Endpoints4. Run server: `npm run dev`   ```   PORT=<port>   MONGO_URI=<your mongo connection string>   ```3. Create a `.env` file with:2. Install dependencies: `npm install`1. Clone repository## Setup- Search books by title or author- Delete book records- Update book details- View all book records- Add new books## Functional RequirementsThis project is a Node.js/Express backend for a university library management system. It includes API endpoints for managing book records and supports CRUD operations and search functionality.
This project implements a RESTful API for managing books in a library.

## Features
- Add new books
- View all books
- Update book details
- Delete book records
- Search books by title or author

## Tech Stack
- Node.js
- Express.js
- MongoDB with Mongoose

## Setup
1. Clone repository
2. `npm install`
3. Create `.env` file with variables:
   ```
   MONGO_URI=your_mongo_connection_string
   PORT=3000
   ```
4. Run server: `npm run dev`

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/books` | Add new book |
| GET | `/books` | Get all books |
| GET | `/books/:id` | Get book by ID |
| PUT | `/books/:id` | Update book |
| DELETE | `/books/:id` | Delete book |
| GET | `/books/search?title=&author=` | Search by title/author |

## Deployment
- Push to GitHub repository
- Configure Render (or other hosting) with `npm start` command and environment variables


