# Day 213 --- Register Endpoint + bcrypt

**Wednesday, December 30, 2026**\
**Month 8: Your First Full-Stack App + Authentication**\
**Commit 213 of 365**

## Today's objectives

**Learn (30 min):** Understand MERN project structure.\
**Build (30 min):** Create a user registration endpoint with Express,
Mongoose and bcrypt password hashing.

------------------------------------------------------------------------

## Part 1 --- Learn: MERN project structure

### 1. What does MERN mean?

  Letter   Technology   Responsibility
  -------- ------------ ------------------------------------------
  M        MongoDB      Stores application data
  E        Express.js   Handles backend routes and HTTP requests
  R        React        Builds the frontend user interface
  N        Node.js      Runs JavaScript on the backend

React sends HTTP requests to the Express API. Express processes the
requests and interacts with MongoDB through Mongoose.

### 2. Recommended project structure

``` text
my-fullstack-app/
├── client/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       ├── context/
│       ├── hooks/
│       ├── App.jsx
│       └── main.jsx
├── server/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   └── authController.js
│   ├── middleware/
│   ├── models/
│   │   └── User.js
│   ├── routes/
│   │   └── authRoutes.js
│   ├── .env
│   ├── package.json
│   └── server.js
├── .gitignore
└── README.md
```

### 3. What does each backend folder do?

  Folder/file      Responsibility
  ---------------- ------------------------------------------------------
  `config/`        Database and application configuration
  `controllers/`   Functions that handle requests and responses
  `middleware/`    Functions that run during the request-response cycle
  `models/`        Mongoose schemas and models
  `routes/`        Maps URLs and HTTP methods to controller functions
  `server.js`      Configures Express and starts the server
  `.env`           Local configuration and secrets; do not commit it

A route defines the endpoint:

``` javascript
router.post("/register", registerUser);
```

The controller contains the logic that handles the request.

### 4. Registration request flow

``` text
React registration form
        |
        | POST /api/auth/register
        | JSON: name, email, password
        v
Express authentication route
        |
        v
Registration controller
        |
        | Validate input and check email
        v
Mongoose User model
        |
        | Hash password before saving
        v
MongoDB users collection
        |
        | Return safe user details
        v
React displays success
```

### 5. Important terms

-   **Route:** Defines where an HTTP request should go.
-   **Controller:** Contains request-handling logic.
-   **Model:** Defines how application data is represented in the
    database.
-   **Middleware:** Runs during the request-response cycle.
-   **Request body:** Data sent by the client, commonly as JSON.
-   **HTTP status code:** Communicates the result, such as `201 Created`
    or `400 Bad Request`.

------------------------------------------------------------------------

## Part 2 --- Build: Register endpoint + bcrypt

### 1. What is a registration endpoint?

A registration endpoint allows a new user to create an account.

We will create:

``` text
POST /api/auth/register
```

The frontend sends:

``` json
{
  "name": "Gowdham",
  "email": "gowdham@example.com",
  "password": "ExamplePassword123"
}
```

The backend validates the data, hashes the password and saves the user.
Never store a plain-text password.

### 2. Install the required packages

Run this inside the `server` folder:

``` bash
npm install express mongoose bcryptjs dotenv cors
```

### 3. Check your User model

You created `server/models/User.js` on Day 212. It should contain a
password hashing hook similar to this:

``` javascript
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true,
      trim: true,
      minlength: 2,
      maxlength: 50
    },
    email: {
      type: String,
      required: true,
      unique: true,
      lowercase: true,
      trim: true
    },
    password: {
      type: String,
      required: true,
      minlength: 8,
      select: false
    }
  },
  { timestamps: true }
);

userSchema.pre("save", async function () {
  if (!this.isModified("password")) return;

  const salt = await bcrypt.genSalt(12);
  this.password = await bcrypt.hash(this.password, salt);
});

userSchema.methods.comparePassword = async function (candidatePassword) {
  return bcrypt.compare(candidatePassword, this.password);
};

const User = mongoose.model("User", userSchema);
module.exports = User;
```

**Important:** The User model hashes the password in its `pre("save")`
hook. The registration controller should pass the original password to
`new User(...)` and call `.save()`. Do not hash it again in the
controller, or you will double-hash it and password comparison will
fail.

### 4. Create the registration controller

Create `server/controllers/authController.js`:

``` javascript
const User = require("../models/User");

async function registerUser(req, res) {
  try {
    const { name, email, password } = req.body;

    // Check required fields.
    if (!name || !email || !password) {
      return res.status(400).json({
        message: "Name, email and password are required."
      });
    }

    // Normalise input.
    const cleanName = name.trim();
    const cleanEmail = email.trim().toLowerCase();

    if (cleanName.length < 2 || cleanName.length > 50) {
      return res.status(400).json({
        message: "Name must be between 2 and 50 characters."
      });
    }

    const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

    if (!emailPattern.test(cleanEmail)) {
      return res.status(400).json({
        message: "Please provide a valid email address."
      });
    }

    if (typeof password !== "string" || password.length < 8) {
      return res.status(400).json({
        message: "Password must be at least 8 characters long."
      });
    }

    // Check whether the email already exists.
    const existingUser = await User.findOne({ email: cleanEmail });

    if (existingUser) {
      return res.status(409).json({
        message: "An account with this email already exists."
      });
    }

    // The User model's pre-save hook hashes the password.
    const user = new User({
      name: cleanName,
      email: cleanEmail,
      password
    });

    await user.save();

    // Never return the password or password hash.
    return res.status(201).json({
      message: "Account created successfully.",
      user: {
        id: user._id,
        name: user.name,
        email: user.email,
        createdAt: user.createdAt
      }
    });
  } catch (error) {
    // Handles a duplicate-key error, including concurrent requests.
    if (error.code === 11000) {
      return res.status(409).json({
        message: "An account with this email already exists."
      });
    }

    console.error("Registration error:", error.message);

    return res.status(500).json({
      message: "Something went wrong while creating the account."
    });
  }
}

module.exports = { registerUser };
```

### 5. Understand the controller

1.  `req.body` contains the JSON sent by the frontend.
2.  The controller checks that the required fields exist.
3.  It trims the name and converts the email to lowercase.
4.  It validates the name, email and password.
5.  It checks whether the email is already registered.
6.  It creates a Mongoose User document.
7.  `user.save()` triggers the User model's password hashing hook.
8.  The backend returns `201 Created` and safe user details.

`unique: true` creates a unique database index; it is not a normal
Mongoose validator. The duplicate-key error check handles a database
conflict if two requests attempt to register the same email at nearly
the same time.

### 6. Create the authentication route

Create `server/routes/authRoutes.js`:

``` javascript
const express = require("express");
const { registerUser } = require("../controllers/authController");

const router = express.Router();

router.post("/register", registerUser);

module.exports = router;
```

### 7. Connect the route to Express

Update `server/server.js`:

``` javascript
require("dotenv").config();

const express = require("express");
const cors = require("cors");
const connectDB = require("./config/db");
const authRoutes = require("./routes/authRoutes");

const app = express();

app.use(cors({
  origin: process.env.CLIENT_URL || "http://localhost:5173"
}));

app.use(express.json());

// Authentication endpoints start with /api/auth.
app.use("/api/auth", authRoutes);

app.get("/api/health", (req, res) => {
  res.json({
    message: "Backend is working!",
    status: "success"
  });
});

const PORT = process.env.PORT || 5000;

async function startServer() {
  try {
    await connectDB();

    app.listen(PORT, () => {
      console.log(`Server running on port ${PORT}`);
    });
  } catch (error) {
    console.error("Server startup failed:", error.message);
    process.exit(1);
  }
}

startServer();
```

This assumes your `config/db.js` exports the `connectDB` function
created on Day 212.

Your complete registration endpoint is:

``` text
POST http://localhost:5000/api/auth/register
```

### 8. Test the registration endpoint

Start your backend:

``` bash
cd server
node server.js
```

Use Postman or another API client to send a POST request to:

``` text
http://localhost:5000/api/auth/register
```

Choose **Body → raw → JSON** and send:

``` json
{
  "name": "Gowdham",
  "email": "gowdham@example.com",
  "password": "ExamplePassword123"
}
```

Expected successful response:

**HTTP status:** `201 Created`

``` json
{
  "message": "Account created successfully.",
  "user": {
    "id": "YOUR_DATABASE_USER_ID",
    "name": "Gowdham",
    "email": "gowdham@example.com",
    "createdAt": "DATABASE_TIMESTAMP"
  }
}
```

The database generates the actual ID and timestamp.

### 9. Test these cases

  Test                                               Expected status
  ------------------------------------ -----------------------------
  Valid registration                                   `201 Created`
  Missing name, email or password                  `400 Bad Request`
  Invalid email format                             `400 Bad Request`
  Password shorter than 8 characters               `400 Bad Request`
  Email already registered                            `409 Conflict`
  Unexpected server/database error       `500 Internal Server Error`

Use a new email for the successful registration test. Reusing that email
should trigger the duplicate-email response.

### 10. Verify password hashing

Open MongoDB Compass or your database viewer and inspect the `users`
collection.

The password field should contain a bcrypt hash, not the original
password. A bcrypt hash commonly starts with a prefix such as:

``` text
$2b$12$...
```

Do not publish or share real password hashes. They are sensitive
authentication data.

------------------------------------------------------------------------

## Part 3 --- Understand bcrypt

### 1. What is bcrypt?

bcrypt is a password-hashing algorithm designed to make password
guessing computationally expensive.

Hashing is not encryption. It is one-way: the application verifies an
entered password against the stored hash instead of decrypting the hash.

### 2. Hashing example

``` javascript
const bcrypt = require("bcryptjs");

async function hashPassword(password) {
  const salt = await bcrypt.genSalt(12);
  const hashedPassword = await bcrypt.hash(password, salt);

  return hashedPassword;
}
```

### 3. Password comparison example

``` javascript
const isPasswordCorrect = await bcrypt.compare(
  enteredPassword,
  storedHash
);

if (isPasswordCorrect) {
  console.log("Password is correct");
} else {
  console.log("Incorrect password");
}
```

In this project, use the `comparePassword()` method on the User model
after loading the password hash.

### 4. Why use a salt?

A salt is random data used as part of password hashing. bcrypt stores
the salt information inside its encoded hash. Two users with the same
password will normally have different hashes.

### 5. Security rules

-   Never store plain-text passwords.
-   Never return passwords or password hashes in API responses.
-   Never commit `.env` or database credentials.
-   Do not log passwords.
-   Validate data on the backend, even if React also validates the form.
-   Use HTTPS in production.
-   Add rate limiting and abuse protection before exposing registration
    publicly.
-   Do not hash the password in both the controller and the User model.

------------------------------------------------------------------------

## Part 4 --- Git commit

From the main project directory:

``` bash
git status
git add .
git commit -m "Day 213: Add user registration endpoint with bcrypt"
git push
```

Before committing, check that `.env` is not staged.

If you accidentally staged `server/.env`, unstage it:

``` bash
git restore --staged server/.env
```

This does not delete your local `.env` file. Make sure `.gitignore`
includes `.env`.

------------------------------------------------------------------------

## Part 5 --- Today's 60-minute schedule

### Learn --- 30 minutes

-   10 min: Understand the MERN architecture.
-   10 min: Learn routes, controllers, models and middleware.
-   10 min: Follow the registration request flow.

### Build --- 30 minutes

-   5 min: Check the User model and installed packages.
-   10 min: Create `authController.js` and `authRoutes.js`.
-   10 min: Mount the route and test registration.
-   5 min: Review password handling and commit.

------------------------------------------------------------------------

## Day 213 completion checklist

-   [ ] I understand what MERN stands for.
-   [ ] I understand the purpose of routes.
-   [ ] I understand the purpose of controllers.
-   [ ] I understand the purpose of models.
-   [ ] I created `controllers/authController.js`.
-   [ ] I created `routes/authRoutes.js`.
-   [ ] I connected the authentication route to Express.
-   [ ] I created the `POST /api/auth/register` endpoint.
-   [ ] I tested a successful registration.
-   [ ] I tested missing fields and invalid input.
-   [ ] I tested duplicate email handling.
-   [ ] I confirmed the password is stored as a hash.
-   [ ] I checked that the API response does not contain the password.
-   [ ] I committed and pushed my work.

## Quick self-test

Try answering these without looking at the notes:

1.  What does MERN stand for?
2.  What is the difference between a route and a controller?
3.  What does `req.body` contain?
4.  Why do we return HTTP status `201` after successful registration?
5.  Why should the backend validate data even when React validates the
    form?
6.  What does bcrypt do?
7.  Why should you not hash the password in both the controller and the
    User model?
8.  Why do we return `409 Conflict` for an already registered email?
9.  Why must the password be excluded from the response?

## Key takeaway

A registration request travels from the React frontend to an Express
route, then to a controller. The controller validates the data and saves
a new User document. The Mongoose model hashes the password before
saving it to MongoDB.

**Today's main lesson:** keep routes, controllers and models separate,
and make sure passwords are hashed before they reach the database.
