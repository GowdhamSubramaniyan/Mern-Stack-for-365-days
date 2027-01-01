# Day 215 · Auth Middleware

**Friday, January 1, 2027**\
**Month 8: Your First Full-Stack App + Authentication**\
**Commit 215 of 365**

Today's goal is to understand how your backend protects private API
routes using JWT authentication.

## Part 1 --- Learn: `useEffect` for fetching (30 minutes)

### What is `useEffect`?

`useEffect` is a React Hook used to run side effects, such as fetching
data from an API, setting up event listeners, or synchronising with
external systems.

Example:

``` jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await fetch("http://localhost:5000/api/users");

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();
        setUsers(data);
      } catch (error) {
        console.log("Error:", error);
      } finally {
        setLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (loading) return <p>Loading users...</p>;

  return (
    <div>
      <h1>Users</h1>
      {users.map((user) => (
        <p key={user._id}>{user.name}</p>
      ))}
    </div>
  );
}

export default Users;
```

### Understand the important parts

1.  `useState([])` stores the users received from the backend.
2.  `useEffect(..., [])` runs the effect after the component first
    mounts.
3.  `fetch()` sends an HTTP request to the backend.
4.  `response.json()` converts the response body into JavaScript data.
5.  `setUsers(data)` updates React state and triggers a re-render.
6.  `finally` runs whether the request succeeds or fails.

### Dependency array

  Code                              Behaviour
  --------------------------------- ----------------------------
  `useEffect(() => {})`             Runs after every render
  `useEffect(() => {}, [])`         Runs after initial mount
  `useEffect(() => {}, [userId])`   Runs when `userId` changes

The effect callback itself should not be `async`. Define an async
function inside it and call that function.

------------------------------------------------------------------------

## Part 2 --- Build: Auth Middleware (30 minutes)

### 1. What problem are we solving?

When a user logs in, the backend generates a JWT. When that user
requests a private profile, the backend must check whether the token is
valid.

**Middleware** is a function that runs during the request-response
cycle. Think of it as a security guard checking a visitor before
allowing them into a building.

### 2. Request flow

1.  React requests a private resource.
2.  React sends the JWT in the HTTP Authorization header.
3.  Auth middleware extracts and verifies the token.
4.  If valid, middleware calls `next()`.
5.  If missing, invalid, or expired, the backend returns an error.

### 3. Create the middleware file

In VS Code, create this folder and file if they do not already exist:

``` text
server/
 ├── config/
 ├── controllers/
 ├── middleware/
 │    └── authMiddleware.js
 ├── models/
 ├── routes/
 ├── .env
 └── server.js
```

File path: `server/middleware/authMiddleware.js`

### 4. Authentication middleware code

``` javascript
const jwt = require("jsonwebtoken");

const protect = (req, res, next) => {
  try {
    // 1. Read the Authorization header
    const authHeader = req.headers.authorization;

    // 2. Check that a Bearer token was provided
    if (!authHeader || !authHeader.startsWith("Bearer ")) {
      return res.status(401).json({
        message: "Not authorised. No token provided.",
      });
    }

    // 3. Extract the token after "Bearer"
    const token = authHeader.split(" ")[1];

    // 4. Verify its signature and expiry
    const decoded = jwt.verify(
      token,
      process.env.JWT_SECRET
    );

    // 5. Make the user ID available to later handlers
    req.userId = decoded.userId;

    // 6. Continue to the next middleware or route handler
    next();
  } catch (error) {
    return res.status(401).json({
      message: "Not authorised. Invalid or expired token.",
    });
  }
};

module.exports = protect;
```

### 5. Understand each step

**Import JWT**

``` javascript
const jwt = require("jsonwebtoken");
```

This imports the package installed on Day 214.

**Read the header**

``` javascript
const authHeader = req.headers.authorization;
```

The frontend sends a header in this format:

``` text
Authorization: Bearer your_jwt_token
```

**Extract the token**

``` javascript
const token = authHeader.split(" ")[1];
```

Splitting the header by the space produces `Bearer` as the first part
and the token as the second part.

**Verify the token**

``` javascript
const decoded = jwt.verify(token, process.env.JWT_SECRET);
```

`jwt.verify()` checks the signature and expiry using the backend secret.
If verification fails, it throws an error and the `catch` block returns
a 401 response.

**Attach the user ID**

``` javascript
req.userId = decoded.userId;
```

On Day 214, the login controller signed a token containing the user ID:

``` javascript
jwt.sign(
  { userId: user._id },
  process.env.JWT_SECRET,
  { expiresIn: "7d" }
);
```

After verification, the decoded payload contains `userId`. We attach it
to `req` so the next handler can use it.

**Continue**

``` javascript
next();
```

`next()` passes control to the next middleware or route handler. Without
it, the request will not continue to the protected handler.

------------------------------------------------------------------------

## Part 3 --- Connect middleware to a protected route

Open `server/routes/authRoutes.js`.

Keep the existing register and login routes. Add the protected `/me`
route:

``` javascript
const express = require("express");

const {
  registerUser,
  loginUser,
} = require("../controllers/authController");

const protect = require("../middleware/authMiddleware");

const router = express.Router();

// Public routes
router.post("/register", registerUser);
router.post("/login", loginUser);

// Protected route
router.get("/me", protect, (req, res) => {
  res.status(200).json({
    message: "You are authenticated!",
    userId: req.userId,
  });
});

module.exports = router;
```

Express runs `protect` first. The route handler runs only if the
middleware calls `next()`.

Endpoint:

``` text
GET http://localhost:5000/api/auth/me
```

This assumes your `server.js` mounts the router like this:

``` javascript
app.use("/api/auth", authRoutes);
```

------------------------------------------------------------------------

## Part 4 --- Test the middleware

Start the backend:

``` bash
npm run dev
```

Use Postman to send requests to `GET http://localhost:5000/api/auth/me`.

### Test 1: No token

Do not add an Authorization header.

Expected status: **401 Unauthorized**

``` json
{
  "message": "Not authorised. No token provided."
}
```

### Test 2: Valid token

1.  Log in using your existing login endpoint.
2.  Copy the JWT returned in the response.
3.  In Postman, open the Authorization tab.
4.  Choose Bearer Token.
5.  Paste the JWT and send the request.

Expected status: **200 OK**

``` json
{
  "message": "You are authenticated!",
  "userId": "your_user_id"
}
```

### Test 3: Invalid or expired token

Send an incorrect token or an expired token.

Expected status: **401 Unauthorized**

``` json
{
  "message": "Not authorised. Invalid or expired token."
}
```

------------------------------------------------------------------------

## Part 5 --- Security notes

-   Keep `JWT_SECRET` in the backend `.env` file. Never expose it in
    React.
-   Variables beginning with `VITE_` are exposed to frontend code. Never
    put database credentials or JWT secrets in them.
-   A JWT is signed, not encrypted. Do not put passwords or sensitive
    personal information in its payload.
-   A valid JWT does not automatically prove that the user still exists
    or has permission to perform every action. Check the user and their
    permissions where required.
-   `localStorage` is vulnerable to token theft through XSS. Secure,
    HttpOnly, SameSite cookies are another common production approach
    and require appropriate CSRF and CORS configuration.

------------------------------------------------------------------------

## Part 6 --- Commit to GitHub

After testing successfully, open the VS Code terminal in your project
root:

``` bash
git add .
git commit -m "Day 215: Implement JWT authentication middleware"
git push
```

------------------------------------------------------------------------

## Day 215 checklist

-   [ ] Understand what `useEffect` does.
-   [ ] Understand how React fetches API data.
-   [ ] Understand Express middleware.
-   [ ] Understand how JWT authentication works.
-   [ ] Read a Bearer token from the Authorization header.
-   [ ] Verify a token using `jwt.verify()`.
-   [ ] Understand why `next()` is important.
-   [ ] Protect an API route.
-   [ ] Test missing, valid, and invalid tokens in Postman.
-   [ ] Commit and push the work to GitHub.

## Test your understanding

Try answering these questions without looking at the notes:

1.  What is the main purpose of authentication middleware?
2.  What does `next()` do in Express middleware?
3.  What does `jwt.verify()` check?
4.  Where does the frontend send the JWT?
5.  Why must `JWT_SECRET` remain on the backend?

## Today's main takeaway

**Login generates the JWT. Auth middleware verifies the JWT. Protected
routes use that middleware to decide whether a request can continue.**
