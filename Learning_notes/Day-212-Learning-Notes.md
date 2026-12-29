# Day 212 --- Backend: User Model

**Tuesday, December 29, 2026**\
**Month 8: Your First Full-Stack App + Authentication**\
**Commit 212 of 365**

## Today's objectives

-   Understand CORS and configure it for React + Express.
-   Create a Mongoose `User` model.
-   Hash passwords instead of storing plain-text passwords.
-   Connect Express to MongoDB and commit the work.

------------------------------------------------------------------------

## Part 1 --- Learn: CORS in practice

### 1. What is CORS?

CORS means **Cross-Origin Resource Sharing**. Browsers use the
same-origin policy to restrict JavaScript from reading responses from a
different origin unless the server allows it.

An origin consists of the protocol, hostname and port.

``` text
React:   http://localhost:5173
Express: http://localhost:5000
```

These are different origins because their ports differ.

CORS is a browser security mechanism. It is not authentication and does
not stop requests made using tools such as curl or Postman.

### 2. Install and configure CORS

From the `server` directory:

``` bash
npm install cors
```

In `server.js`, configure CORS before defining routes:

``` javascript
const express = require("express");
const cors = require("cors");

const app = express();

app.use(cors({
  origin: "http://localhost:5173"
}));

app.use(express.json());

// Define routes after the middleware.
```

This allows browser JavaScript served from your Vite development origin
to read responses from the Express API.

### 3. Create a test endpoint

Add this to `server.js`:

``` javascript
app.get("/api/test", (req, res) => {
  res.json({
    message: "React successfully connected to Express!"
  });
});

app.listen(5000, () => {
  console.log("Backend running on port 5000");
});
```

Start the backend:

``` bash
node server.js
```

Open `http://localhost:5000/api/test` in your browser.

### 4. Call the endpoint from React

Create or update a React component:

``` jsx
import { useEffect, useState } from "react";

export default function App() {
  const [message, setMessage] = useState("Connecting...");

  useEffect(() => {
    async function connectToBackend() {
      try {
        const response = await fetch("http://localhost:5000/api/test");

        if (!response.ok) {
          throw new Error("The API request failed");
        }

        const data = await response.json();
        setMessage(data.message);
      } catch (error) {
        setMessage(error.message);
      }
    }

    connectToBackend();
  }, []);

  return <h1>{message}</h1>;
}
```

If configured correctly, React displays:

``` text
React successfully connected to Express!
```

### 5. Understand the request

1.  `useEffect()` runs after the component renders.
2.  `fetch()` sends an HTTP GET request.
3.  Express handles `/api/test`.
4.  `res.json()` sends a JSON response.
5.  `response.json()` parses the response body.
6.  `setMessage()` updates React state.

### 6. What is a preflight request?

For some cross-origin requests, the browser first sends an `OPTIONS`
request. This is called a **preflight request**. It checks which methods
and headers the server allows. The `cors` package handles common
preflight requests when configured correctly.

### 7. CORS in production

Do not blindly allow every origin in production. Configure the exact
frontend origin, for example:

``` javascript
const allowedOrigins = [
  process.env.CLIENT_URL,
  "http://localhost:5173"
].filter(Boolean);

app.use(cors({
  origin: allowedOrigins
}));
```

Set `CLIENT_URL` to your deployed frontend origin in production.

Cookie-based authentication needs additional configuration:
`credentials: true` on the server, `credentials: "include"` in browser
requests, an exact allowed origin, and suitable cookie settings. Do not
enable credentials unless your app needs them.

### 8. Common CORS problems

  Problem                   What to check
  ------------------------- ----------------------------------------
  Wrong origin              Match protocol, hostname and port
  Wrong port                Check Vite and Express terminal output
  Middleware after routes   Put `app.use(cors(...))` before routes
  Backend not running       Start the Express server
  Preflight fails           Check allowed methods and headers
  Production fails          Add the deployed frontend origin

------------------------------------------------------------------------

## Part 2 --- Build: Backend User Model

### 1. What is a model?

A **model** defines the structure and behaviour of data stored in a
database. We will use MongoDB and Mongoose.

A user account can contain:

  Field         Purpose
  ------------- -------------------------
  `name`        User's display name
  `email`       Unique login identifier
  `password`    Hashed password
  `createdAt`   Account creation time
  `updatedAt`   Last update time

### 2. Install dependencies

From the `server` directory:

``` bash
npm install mongoose bcryptjs dotenv
```

-   `mongoose`: works with MongoDB using schemas and models.
-   `bcryptjs`: hashes passwords and compares submitted passwords.
-   `dotenv`: loads environment variables from `.env`.

### 3. Create the backend structure

``` text
server/
├── models/
│   └── User.js
├── routes/
├── controllers/
├── middleware/
├── server.js
├── package.json
└── .env
```

### 4. Configure environment variables

Create `server/.env`:

``` env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/day212_fullstack
CLIENT_URL=http://localhost:5173
```

This example assumes a local MongoDB server. If you use MongoDB Atlas,
use your Atlas connection string for `MONGO_URI`.

Make sure `.env` is ignored by Git:

``` gitignore
node_modules/
.env
dist/
```

Never commit database credentials or secrets to GitHub.

### 5. Create `server/models/User.js`

``` javascript
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: [true, "Name is required"],
      trim: true,
      minlength: 2,
      maxlength: 50
    },

    email: {
      type: String,
      required: [true, "Email is required"],
      unique: true,
      lowercase: true,
      trim: true,
      maxlength: 254
    },

    password: {
      type: String,
      required: [true, "Password is required"],
      minlength: 8,
      select: false
    }
  },
  {
    timestamps: true
  }
);

// Hash a new or changed password before saving.
userSchema.pre("save", async function () {
  if (!this.isModified("password")) return;

  const salt = await bcrypt.genSalt(12);
  this.password = await bcrypt.hash(this.password, salt);
});

// Compare a login password with the stored hash.
userSchema.methods.comparePassword = async function (candidatePassword) {
  return bcrypt.compare(candidatePassword, this.password);
};

const User = mongoose.model("User", userSchema);

module.exports = User;
```

### 6. Understand the model

-   `mongoose.Schema()` defines the fields and validation rules.
-   `required` makes a field mandatory.
-   `trim` removes whitespace at the start and end of a string.
-   `lowercase` normalises email addresses.
-   `unique` creates a unique index; it is not a normal Mongoose
    validator. Handle duplicate-key database errors in your application.
-   `select: false` excludes the password hash from query results by
    default.
-   `timestamps: true` adds `createdAt` and `updatedAt`.

When checking a password during login, explicitly request the password
hash:

``` javascript
const user = await User.findOne({ email }).select("+password");
```

Then compare it:

``` javascript
const isMatch = await user.comparePassword(password);
```

The `pre("save")` hook hashes a password only when it is new or has
changed. It does not hash it again when an unrelated field is updated.

**Security note:** Never store plain-text passwords. This model is a
foundation, not a complete authentication system. Registration, login,
rate limiting, token/session handling, input validation and
authorisation will be built separately.

------------------------------------------------------------------------

## Part 3 --- Connect MongoDB to Express

Update `server/server.js`:

``` javascript
require("dotenv").config();

const express = require("express");
const cors = require("cors");
const mongoose = require("mongoose");

const app = express();

app.use(cors({
  origin: process.env.CLIENT_URL || "http://localhost:5173"
}));

app.use(express.json());

app.get("/api/test", (req, res) => {
  res.json({
    message: "React successfully connected to Express!"
  });
});

async function startServer() {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    console.log("MongoDB connected");

    const PORT = process.env.PORT || 5000;

    app.listen(PORT, () => {
      console.log(`Server running on port ${PORT}`);
    });
  } catch (error) {
    console.error("Unable to start server:", error.message);
    process.exit(1);
  }
}

startServer();
```

This connects to MongoDB before starting Express, so the server does not
accept requests before the database is ready.

Run:

``` bash
node server.js
```

Expected terminal messages:

``` text
MongoDB connected
Server running on port 5000
```

If using local MongoDB, make sure the MongoDB service is running.
Otherwise, use a valid Atlas connection string.

------------------------------------------------------------------------

## Part 4 --- Git commit

From the main project directory:

``` bash
git status
git add .
git commit -m "Day 212: Add User model and configure CORS"
git push
```

Check that `.env` is not included in the files being committed.

------------------------------------------------------------------------

## Part 5 --- Important concepts

  Concept                Meaning
  ---------------------- -------------------------------------------------------
  CORS                   Browser mechanism for controlling cross-origin access
  Origin                 Protocol + hostname + port
  Preflight              Preliminary browser `OPTIONS` request
  Mongoose               Object Data Modeling library for MongoDB
  Schema                 Defines document fields and rules
  Model                  Interface for working with a MongoDB collection
  Hashing                One-way transformation used to protect passwords
  Salt                   Random data used as part of password hashing
  Middleware             Function that runs during the request-response cycle
  Environment variable   Configuration stored outside source code

## Today's 60-minute schedule

### Learn --- 30 minutes

-   10 min: Understand same-origin policy and CORS.
-   10 min: Configure CORS in Express.
-   10 min: Test a React-to-Express request.

### Build --- 30 minutes

-   5 min: Install Mongoose, bcryptjs and dotenv.
-   10 min: Create `models/User.js`.
-   10 min: Connect MongoDB to Express.
-   5 min: Review `.gitignore` and commit your work.

## Day 212 completion checklist

-   [ ] I understand why CORS is needed.
-   [ ] I know what an origin is.
-   [ ] I configured CORS before my API routes.
-   [ ] I tested a request from React to Express.
-   [ ] I understand the difference between a schema and a model.
-   [ ] I created `models/User.js`.
-   [ ] I understand why passwords must be hashed.
-   [ ] I added `.env` to `.gitignore`.
-   [ ] I connected Express to MongoDB.
-   [ ] I committed and pushed my work.

## Quick self-test

Try answering these without looking at the notes:

1.  Why are `localhost:5173` and `localhost:5000` different origins?
2.  Does CORS authenticate a user?
3.  What is the difference between a Mongoose schema and a model?
4.  Why should a password be hashed instead of stored as plain text?
5.  Why do we use `select: false` on the password field?
6.  Why should `.env` not be pushed to GitHub?

## Key takeaway

Today you learned two backend foundations:

1.  **CORS** allows your browser-based React application to read
    responses from an Express API when the backend permits the
    frontend's origin.
2.  **The User model** defines how user account data is stored and
    provides a foundation for safe password handling.

Your next step is to build a registration endpoint using this model.
That is where the authentication workflow begins.
