# Booknotes Application

A full-stack web application for creating, reading, updating, and deleting notes about books. This project demonstrates CRUD operations by interacting with a PostgreSQL database and a public API to fetch book-related information.

## Features

- **Create:** Add new book notes, including a title and content.
- **Read:** View a list of all saved notes.
- **Update:** Edit existing notes.
- **Delete:** Remove notes from the database.
- **API Integration:** Fetch additional book details from a public API.

## Technologies Used

* **Frontend:**
    * HTML, CSS, JavaScript
    * EJS (Embedded JavaScript) for templating
* **Backend:**
    * Node.js
    * Express.js
* **Database:**
    * PostgreSQL
    * `pgAdmin4` for database management
* **APIs & Libraries:**
    * Axios for making HTTP requests
    * `dotenv` for managing environment variables
    * `nodemon` for development

## Getting Started

Follow these steps to get the application up and running on your local machine.

### Prerequisites

You need the following software installed:
* [Node.js](https://nodejs.org/) (v14 or higher)
* [PostgreSQL](https://www.postgresql.org/)
* [pgAdmin4](https://www.pgadmin.org/)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <your_repository_url>
    cd my_booknotes_app
    ```

2.  **Install dependencies:**
    ```bash
    npm i
    ```

### Database Setup

1.  Open **pgAdmin4** and create a new database.
2.  Name the database `booknotes_db`.
3.  Execute the following SQL command to create the `notes` table:
    ```sql
    CREATE TABLE notes (
        id SERIAL PRIMARY KEY,
        title VARCHAR(255) NOT NULL,
        content TEXT NOT NULL,
        created_at TIMESTAMP DEFAULT NOW()
    );
    ```

### Configuration

1.  Create a `.env` file in the project's root directory.
2.  Add your database credentials to the file:
    ```env
    DB_USER=your_username
    DB_HOST=localhost
    DB_DATABASE=booknotes_db
    DB_PASSWORD=your_password
    DB_PORT=5432
    ```

### Running the Application

1.  In your terminal, start the server using Nodemon:
    ```bash
    npm start
    ```
2.  The application will be accessible at:
    `http://localhost:3000`