# Student management REST API (Express + Sequelize)

A small REST API for managing student records, built with **Node.js**, **Express** and **Sequelize** on **MySQL**. Passwords are hashed with bcrypt before they are saved. One of my early backend projects (2024).

## Endpoints

All routes are under `/api/students`.

| Method | Path | Action |
| --- | --- | --- |
| `GET` | `/api/students` | List all students |
| `GET` | `/api/students/:id` | Get one student |
| `POST` | `/api/students` | Create a student (`name`, `email`, `password`) |
| `PUT` | `/api/students/:id` | Update a student |
| `DELETE` | `/api/students/:id` | Delete a student |

## Run locally

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file:

   ```ini
   PORT=3000
   DATABASE=students_db
   Data=your-db-username
   PASSWORD=your-db-password
   HOST=localhost
   DIALECT=mysql
   ```

   The database port is set to `8889` (MAMP's default) in `config/database.js`; change it if your MySQL runs elsewhere.

3. Start the server (tables are created automatically with `sequelize.sync()`):

   ```bash
   node server.js
   ```

## Project structure

```
server.js                         app entry point
config/database.js                Sequelize connection
models/student.js                 Student model
controllers/studentController.js  CRUD handlers
routes/studentRoutes.js           routes
```
