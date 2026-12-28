# Day 211 --- Set up structure, repository and README

**Monday, December 28, 2026**\
**Month 8: Your First Full-Stack App**

## Today's objectives

-   Learn how React communicates with an Express backend.
-   Understand API endpoints, HTTP requests and JSON responses.
-   Create a clean full-stack project structure.
-   Set up the repository, README and `.gitignore`.

## Part 1 --- Learn: Wiring React to your Express API

### 1. Frontend, backend, API and database

-   **Frontend:** The user interface. In this project, it is React.
-   **Backend:** The server-side application that handles requests and
    application logic. Here, it is Express running on Node.js.
-   **API:** The interface through which frontend and backend
    communicate.
-   **Database:** Stores application data persistently.

``` text
React frontend
     |
     | HTTP request (fetch)
     v
Express API endpoint
     |
     | Processes request
     v
Database (when connected)
     |
     | JSON response
     v
React updates the interface
```

### 2. What is an API endpoint?

An endpoint is a URL and HTTP method that identify an operation provided
by an API.

  Method   Endpoint            Purpose
  -------- ------------------- ----------------------------
  GET      `/api/students`     Get all students
  GET      `/api/students/1`   Get one student
  POST     `/api/students`     Create a student
  PUT      `/api/students/1`   Replace/update a student
  PATCH    `/api/students/1`   Partially update a student
  DELETE   `/api/students/1`   Delete a student

### 3. Create a basic Express API

From your main project directory:

``` bash
mkdir day-211-fullstack
cd day-211-fullstack
mkdir server
cd server
npm init -y
npm install express cors
```

Create `server.js` inside `server/`:

``` javascript
const express = require("express");
const cors = require("cors");

const app = express();

app.use(cors());
app.use(express.json());

const students = [
  { id: 1, name: "Gowdham" },
  { id: 2, name: "Arun" }
];

app.get("/api/students", (req, res) => {
  res.json(students);
});

app.listen(5000, () => {
  console.log("Server running on port 5000");
});
```

Run the server:

``` bash
node server.js
```

Open `http://localhost:5000/api/students` in your browser. Expected
response:

``` json
[
  { "id": 1, "name": "Gowdham" },
  { "id": 2, "name": "Arun" }
]
```

**Module note:** This example uses CommonJS (`require`). If your
`package.json` contains `"type": "module"`, use
`import express from "express"` and `import cors from "cors"` instead.

### 4. Connect React to the Express API

Create `Students.jsx` in your React app:

``` jsx
import { useEffect, useState } from "react";

function Students() {
  const [students, setStudents] = useState([]);
  const [error, setError] = useState("");

  useEffect(() => {
    async function getStudents() {
      try {
        const response = await fetch(
          "http://localhost:5000/api/students"
        );

        if (!response.ok) {
          throw new Error("Failed to fetch students");
        }

        const data = await response.json();
        setStudents(data);
      } catch (err) {
        setError(err.message);
      }
    }

    getStudents();
  }, []);

  return (
    <section>
      <h1>Students</h1>
      {error && <p role="alert">{error}</p>}
      {students.map((student) => (
        <p key={student.id}>{student.name}</p>
      ))}
    </section>
  );
}

export default Students;
```

Use it in `App.jsx`:

``` jsx
import Students from "./Students";

export default function App() {
  return <Students />;
}
```

### 5. Understand the React code

1.  `useState([])` creates state to store the students.
2.  `useEffect()` runs the request after the component first renders.
3.  `fetch()` sends an HTTP GET request to Express.
4.  `response.ok` checks whether the HTTP response was successful.
5.  `response.json()` parses the JSON response into JavaScript data.
6.  `setStudents(data)` updates React state.
7.  `map()` creates one paragraph for each student.

The empty dependency array `[]` means this effect runs after the initial
mount, rather than after every render.

------------------------------------------------------------------------

## Part 2 --- Build: Set up the project structure

Create this structure:

``` text
day-211-fullstack/
├── client/
│   └── React application
├── server/
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   ├── middleware/
│   ├── server.js
│   └── package.json
├── .gitignore
└── README.md
```

  Folder           Responsibility
  ---------------- ------------------------------------------------
  `routes/`        Defines API paths and HTTP methods
  `controllers/`   Contains request-handling functions
  `models/`        Defines data structures and database models
  `middleware/`    Contains reusable request-processing functions
  `server.js`      Configures and starts the Express server

### Step 1: Create the React frontend

From the main project directory:

``` bash
npm create vite@latest client -- --template react
cd client
npm install
npm run dev
```

### Step 2: Prepare the backend folders

From the main project directory:

``` bash
mkdir -p server/routes server/controllers server/models server/middleware
```

If your terminal does not support `mkdir -p`, create the folders
manually in VS Code.

### Step 3: Create `.gitignore`

Create `.gitignore` in the main project directory:

``` gitignore
node_modules/
.env
dist/
.DS_Store
```

This prevents dependencies, environment files and build output from
being committed.

### Step 4: Create `README.md`

Create `README.md` in the main project directory:

``` markdown
# My First Full-Stack Application

## About

This project is part of my 365-day coding journey.
I am learning how to connect a React frontend with
an Express backend.

## Technologies

- React
- JavaScript
- Node.js
- Express.js
- HTML and CSS
- Git and GitHub

## Project Structure

- `client/` — React frontend
- `server/` — Express backend

## Learning Objectives

- Understand frontend and backend communication.
- Build REST APIs using Express.
- Fetch API data using React.
- Understand HTTP methods and JSON.
- Learn full-stack application architecture.

## How to Run

### Frontend

```bash
cd client
npm install
npm run dev
```

### Backend

``` bash
cd server
npm install
node server.js
```

## Progress

Day 211 of 365 --- Project structure and frontend/backend communication.


    ### Step 5: Initialise Git and push to GitHub

    Run these commands from the main project directory:

    ```bash
    git init
    git add .
    git commit -m "Day 211: Set up full-stack project structure"

Create an empty repository on GitHub, then connect it:

``` bash
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with your actual repository URL.

------------------------------------------------------------------------

## Part 3 --- Important concepts

  Concept     Meaning
  ----------- --------------------------------------------------------------
  Frontend    What users see and interact with
  Backend     Handles application logic and requests
  API         Communication interface
  Endpoint    A specific API address and method
  HTTP        Protocol used for web communication
  JSON        Common data exchange format
  `fetch()`   Browser function for making HTTP requests
  CORS        Browser security mechanism controlling cross-origin requests
  Express     Web framework for Node.js

## Today's 60-minute schedule

### Learning --- 30 minutes

-   10 min: Understand frontend versus backend.
-   10 min: Understand API endpoints and HTTP methods.
-   10 min: Understand React `fetch()` and `useEffect()`.

### Building --- 30 minutes

-   10 min: Create the project folders.
-   10 min: Set up React and Express.
-   5 min: Create README and `.gitignore`.
-   5 min: Push the initial repository to GitHub.

## Day 211 completion checklist

-   [ ] I understand how React communicates with Express.
-   [ ] I understand what an API endpoint is.
-   [ ] I created the `client` folder.
-   [ ] I created the `server` folder.
-   [ ] I created the `README.md` file.
-   [ ] I created the `.gitignore` file.
-   [ ] I initialised Git and pushed to GitHub.

## Key takeaway

React sends a request to an Express endpoint. Express processes the
request and returns a response, commonly in JSON format. React reads
that response, stores the data in state and renders the updated
interface.

Do not focus only on copying the code. Make sure you can explain how the
request travels from React to Express and how the response gets back to
React.
