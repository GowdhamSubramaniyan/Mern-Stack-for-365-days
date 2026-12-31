# Day 214 --- Login Endpoint + JWT

**Thursday, December 31, 2026**\
**Month 8: Your First Full-Stack App + Authentication**\
**Commit 214 of 365**

## Today's objectives

-   Learn to build a reusable API layer with Axios.
-   Build a login endpoint using bcrypt and JSON Web Tokens (JWT).
-   Understand how to protect backend routes using JWT verification
    middleware.

------------------------------------------------------------------------

# Part 1 --- Learn: Building an API layer with Axios

## 1. What is Axios?

Axios is a JavaScript library for making HTTP requests. React can use it
to communicate with your Express backend.

It supports: - `GET` --- retrieve data. - `POST` --- submit data. -
`PUT` and `PATCH` --- update data. - `DELETE` --- remove data.

## 2. Install Axios

Open a terminal inside your React `client` folder:

``` bash
cd client
npm install axios
```

## 3. Create a reusable API client

Create `client/src/services/api.js`:

``` javascript
import axios from "axios";

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || "http://localhost:5000/api",
  headers: {
    "Content-Type": "application/json"
  }
});

export default api;
```

Create `client/.env`:

``` env
VITE_API_URL=http://localhost:5000/api
```

Restart Vite after changing environment variables. Remember: variables
beginning with `VITE_` are exposed in browser code. Never put JWT
secrets, database passwords or private credentials in the client `.env`.

## 4. Use the API client

``` javascript
import api from "./services/api";

// GET request
const usersResponse = await api.get("/users");

// POST request
const loginResponse = await api.post("/auth/login", {
  email: "user@example.com",
  password: "ExamplePassword123"
});

console.log(loginResponse.data);
```

Axios automatically converts ordinary JavaScript objects into JSON
request bodies and parses JSON responses.

A typical Axios response includes:

``` javascript
{
  data: {},       // Response body
  status: 200,    // HTTP status
  headers: {},
  config: {}
}
```

## 5. Handle errors

``` javascript
try {
  const response = await api.post("/auth/login", {
    email,
    password
  });

  console.log(response.data);
} catch (error) {
  const message =
    error.response?.data?.message ||
    "Unable to connect to the server.";

  console.error(message);
}
```

-   `error.response`: the server returned an HTTP error response.
-   `error.request`: a request was sent but no response arrived.
-   Other errors may relate to request setup or application code.

------------------------------------------------------------------------

# Part 2 --- Build: Login endpoint + JWT

## 1. What happens during login?

The user enters an email and password in React. The frontend sends them
to Express.

The backend:

1.  Validates the submitted fields.
2.  Finds the user by email.
3.  Loads the stored password hash.
4.  Compares the entered password using bcrypt.
5.  Creates a signed JWT if the credentials are valid.
6.  Returns the token and safe user details.

``` text
React login form
       |
       | POST /api/auth/login
       v
Express authentication route
       |
       v
Login controller
       |
       | Find user and compare password
       v
MongoDB
       |
       | Credentials valid?
       v
Create signed JWT
       |
       v
Return token + safe user details
```

## 2. What is JWT?

JWT means **JSON Web Token**. It is a signed token that carries claims
about an authenticated user.

A JWT has three sections separated by dots:

``` text
HEADER.PAYLOAD.SIGNATURE
```

-   **Header:** describes the token type and signing algorithm.
-   **Payload:** contains claims, such as the user's ID and token
    expiry.
-   **Signature:** lets the server verify that the token has not been
    altered and was signed using the expected secret.

A JWT is usually signed, not encrypted. Never put passwords or sensitive
personal information in its payload.

## 3. Install jsonwebtoken

From the `server` folder:

``` bash
npm install jsonwebtoken
```

## 4. Add a JWT secret

Update `server/.env`:

``` env
PORT=5000
MONGO_URI=YOUR_MONGODB_CONNECTION_STRING
CLIENT_URL=http://localhost:5173
JWT_SECRET=REPLACE_WITH_A_LONG_RANDOM_SECRET
JWT_EXPIRES_IN=1d
```

Generate a strong random secret using Node.js:

``` bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

Put the generated value in the backend `.env`. Never commit this secret
or expose it in React. If it is exposed, replace it.

## 5. Check the User model from Day 212

Your `server/models/User.js` should include:

``` javascript
userSchema.methods.comparePassword = async function (candidatePassword) {
  return bcrypt.compare(candidatePassword, this.password);
};
```

The password field should use `select: false`:

``` javascript
password: {
  type: String,
  required: true,
  minlength: 8,
  select: false
}
```

Because the password hash is excluded by default, login must explicitly
request it:

``` javascript
const user = await User.findOne({ email }).select("+password");
```

## 6. Add the login controller

Open `server/controllers/authController.js`. Keep your existing
`registerUser` function from Day 213. Add this function:

``` javascript
const jwt = require("jsonwebtoken");
const User = require("../models/User");

async function loginUser(req, res) {
  try {
    const { email, password } = req.body;

    if (
      typeof email !== "string" ||
      typeof password !== "string" ||
      !email.trim() ||
      !password
    ) {
      return res.status(400).json({
        message: "Email and password are required."
      });
    }

    const user = await User.findOne({
      email: email.trim().toLowerCase()
    }).select("+password");

    // Use the same message for unknown email and wrong password.
    if (!user) {
      return res.status(401).json({
        message: "Invalid email or password."
      });
    }

    const passwordIsValid = await user.comparePassword(password);

    if (!passwordIsValid) {
      return res.status(401).json({
        message: "Invalid email or password."
      });
    }

    if (!process.env.JWT_SECRET) {
      throw new Error("JWT_SECRET is not configured.");
    }

    const token = jwt.sign(
      { userId: user._id.toString() },
      process.env.JWT_SECRET,
      { expiresIn: process.env.JWT_EXPIRES_IN || "1d" }
    );

    return res.status(200).json({
      message: "Login successful.",
      token,
      user: {
        id: user._id,
        name: user.name,
        email: user.email
      }
    });
  } catch (error) {
    console.error("Login error:", error.message);

    return res.status(500).json({
      message: "Something went wrong while logging in."
    });
  }
}

module.exports = { registerUser, loginUser };
```

**Important when combining with Day 213:** Do not duplicate the `User`
import or export statements. Keep one `const User = require(...)` at the
top of the file, keep both controller functions, and export both using:

``` javascript
module.exports = { registerUser, loginUser };
```

## 7. Add the login route

Update `server/routes/authRoutes.js`:

``` javascript
const express = require("express");
const {
  registerUser,
  loginUser
} = require("../controllers/authController");

const router = express.Router();

router.post("/register", registerUser);
router.post("/login", loginUser);

module.exports = router;
```

Your login endpoint is:

``` text
POST http://localhost:5000/api/auth/login
```

## 8. Test the login endpoint

Start your backend:

``` bash
cd server
node server.js
```

First register a user using the Day 213 endpoint. Then send a POST
request to:

``` text
http://localhost:5000/api/auth/login
```

In Postman, choose **Body → raw → JSON**:

``` json
{
  "email": "gowdham@example.com",
  "password": "ExamplePassword123"
}
```

Expected successful response:

**HTTP status: `200 OK`**

``` json
{
  "message": "Login successful.",
  "token": "YOUR_SIGNED_JWT",
  "user": {
    "id": "YOUR_DATABASE_USER_ID",
    "name": "Gowdham",
    "email": "gowdham@example.com"
  }
}
```

The real token, ID and user details are generated by your application.

### Test cases

  Test                                       Expected status
  ---------------------------- -----------------------------
  Correct email and password                        `200 OK`
  Missing email or password                `400 Bad Request`
  Unknown email                           `401 Unauthorized`
  Incorrect password                      `401 Unauthorized`
  Unexpected server error        `500 Internal Server Error`

Using the same generic `401` message for unknown email and incorrect
password avoids revealing which email addresses have accounts.

------------------------------------------------------------------------

# Part 3 --- Protect a route using JWT middleware

## 1. Create authentication middleware

Create `server/middleware/authMiddleware.js`:

``` javascript
const jwt = require("jsonwebtoken");

function protect(req, res, next) {
  try {
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith("Bearer ")) {
      return res.status(401).json({
        message: "Authentication required."
      });
    }

    const token = authHeader.split(" ")[1];
    const decoded = jwt.verify(token, process.env.JWT_SECRET);

    req.userId = decoded.userId;

    next();
  } catch (error) {
    return res.status(401).json({
      message: "Invalid or expired token."
    });
  }
}

module.exports = protect;
```

This middleware: 1. Reads the `Authorization` header. 2. Checks for the
`Bearer` prefix. 3. Verifies the token's signature and expiry. 4. Stores
the verified user ID on `req.userId`. 5. Calls `next()` to continue to
the protected route.

## 2. Add a protected endpoint

In `server/server.js`, import the middleware and User model:

``` javascript
const protect = require("./middleware/authMiddleware");
const User = require("./models/User");
```

Add this endpoint:

``` javascript
app.get("/api/auth/me", protect, async (req, res) => {
  try {
    const user = await User.findById(req.userId).select("-password");

    if (!user) {
      return res.status(404).json({
        message: "User not found."
      });
    }

    return res.json({
      user: {
        id: user._id,
        name: user.name,
        email: user.email
      }
    });
  } catch (error) {
    return res.status(500).json({
      message: "Could not retrieve user."
    });
  }
});
```

Call the endpoint with this HTTP header:

``` text
Authorization: Bearer YOUR_JWT
```

A valid token should return the authenticated user's safe details.

This is a learning example. A production system also needs a deliberate
token storage and revocation strategy, rate limiting, and other security
controls.

------------------------------------------------------------------------

# Part 4 --- Use Axios for login in React

Create `client/src/services/authService.js`:

``` javascript
import api from "./api";

export async function loginUser(email, password) {
  const response = await api.post("/auth/login", {
    email,
    password
  });

  return response.data;
}
```

A simple login component:

``` jsx
import { useState } from "react";
import { loginUser } from "../services/authService";

export default function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [message, setMessage] = useState("");

  async function handleSubmit(event) {
    event.preventDefault();
    setMessage("");

    try {
      const data = await loginUser(email, password);
      setMessage(data.message);
      console.log("Authenticated user:", data.user);
    } catch (error) {
      setMessage(
        error.response?.data?.message ||
        "Unable to connect to the server."
      );
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <h1>Login</h1>

      <label htmlFor="email">Email</label>
      <input
        id="email"
        type="email"
        autoComplete="email"
        value={email}
        onChange={event => setEmail(event.target.value)}
        required
      />

      <label htmlFor="password">Password</label>
      <input
        id="password"
        type="password"
        autoComplete="current-password"
        value={password}
        onChange={event => setPassword(event.target.value)}
        required
      />

      <button type="submit">Login</button>
      {message && <p role="status">{message}</p>}
    </form>
  );
}
```

This demonstrates the API request and response. It deliberately does not
persist the JWT.

## 1. Where should a JWT be stored?

Token storage is a security design decision:

-   `localStorage` is accessible to JavaScript. An XSS vulnerability
    could allow an injected script to steal tokens.
-   An `HttpOnly`, `Secure`, appropriately configured `SameSite` cookie
    cannot be read by JavaScript, but cookie-based authentication needs
    CSRF protections and correct CORS/credential settings.

For production browser applications, a secure `HttpOnly` cookie-based
session/token approach is often preferable. Do not automatically save
every token in localStorage.

------------------------------------------------------------------------

# Part 5 --- Important concepts

  -----------------------------------------------------------------------
  Concept                             Meaning
  ----------------------------------- -----------------------------------
  Axios                               Library for making HTTP requests

  API layer                           Central place for API configuration
                                      and reusable requests

  JWT                                 Signed token containing claims

  Header                              First section of a JWT

  Payload                             Claims carried by a JWT

  Signature                           Allows the server to verify token
                                      integrity

  `jwt.sign()`                        Creates a signed token

  `jwt.verify()`                      Verifies a token and checks expiry

  Bearer token                        Token sent in the HTTP
                                      Authorization header

  Middleware                          Function that can verify a request
                                      before a route runs

  `401 Unauthorized`                  Authentication is missing or
                                      invalid
  -----------------------------------------------------------------------

## Part 6 --- Git commit

From the main project directory:

``` bash
git status
git add .
git commit -m "Day 214: Add login endpoint and JWT authentication"
git push
```

Check that backend `.env` files and secrets are not staged or committed.

------------------------------------------------------------------------

# Day 214 --- 60-minute schedule

## Learn --- 30 minutes

-   10 min: Understand Axios and HTTP methods.
-   10 min: Create a reusable Axios API client.
-   10 min: Learn how JWT header, payload and signature work.

## Build --- 30 minutes

-   5 min: Install `jsonwebtoken` and configure `JWT_SECRET`.
-   10 min: Create the login controller and route.
-   10 min: Test login and verify the JWT.
-   5 min: Review security and commit changes.

## Day 214 completion checklist

-   [ ] I understand what Axios does.
-   [ ] I installed Axios in the React client.
-   [ ] I created a reusable `services/api.js` file.
-   [ ] I understand what a JWT is.
-   [ ] I added `JWT_SECRET` to the backend `.env`.
-   [ ] I created the login controller.
-   [ ] I added the `POST /api/auth/login` route.
-   [ ] I tested a successful login.
-   [ ] I tested incorrect credentials.
-   [ ] I understand how bcrypt compares passwords.
-   [ ] I understand how `jwt.sign()` creates a token.
-   [ ] I understand how `jwt.verify()` checks a token.
-   [ ] I created authentication middleware.
-   [ ] I tested a protected endpoint.
-   [ ] I kept secrets out of Git.
-   [ ] I committed and pushed the work.

## Quick self-test

Try answering these without looking at the notes:

1.  What is Axios, and why create a shared API client?
2.  What are the three parts of a JWT?
3.  Why do we use `select("+password")` during login?
4.  What does `bcrypt.compare()` do?
5.  What is the difference between `jwt.sign()` and `jwt.verify()`?
6.  What does `Bearer` mean in an Authorization header?
7.  Why must the JWT secret stay on the backend?
8.  Why is a signed JWT not the same as an encrypted JWT?
9.  What is the purpose of authentication middleware?

## Key takeaway

Axios gives React a reusable way to communicate with the backend. The
login endpoint finds the user, checks the submitted password against the
bcrypt hash, and issues a signed JWT when authentication succeeds. The
backend must verify that token before allowing access to protected
routes.

**Today's main lesson:** authentication means verifying who the user is;
authorisation means deciding what that authenticated user is allowed to
access.
