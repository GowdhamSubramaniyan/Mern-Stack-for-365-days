# Day 208 --- Deploying React Apps + Medium Article

**Month 7: React Fundamentals (the Frontend Framework)**\
**Commit 208 of 365**\
**Date:** Friday, December 25

## Today's tasks

-   **Learn (30 min):** Deploying React apps.
-   **Build & Commit (30 min):** Publish *MongoDB and Mongoose: Your
    First Database-Backed API*. Save the draft in `writing/` and link it
    in `README.md`.

------------------------------------------------------------------------

# Part 1 --- Deploying React apps

## 1. What is deployment?

Deployment means publishing an application so people can access it
through a public URL. During development, your Vite app usually runs
locally at `http://localhost:5173`. After deployment, it is hosted
online.

Typical workflow:

1.  Build and test the app locally.
2.  Create a production build.
3.  Push the code to GitHub.
4.  Connect the repository to a hosting platform such as Vercel.
5.  Configure build settings and environment variables.
6.  Deploy and test the public URL.

## 2. Development vs production

  Development                       Production
  --------------------------------- -------------------------------
  Used while building               Used by visitors
  Usually runs with `npm run dev`   Uses built output
  Runs locally                      Hosted at a public URL
  Development tools enabled         Assets optimised for delivery

## 3. Build your Vite app

Run in the project terminal:

``` bash
npm run build
```

Vite creates a `dist/` folder containing the production files. Fix any
build errors before deploying.

Preview the production build locally:

``` bash
npm run preview
```

## 4. Deploy to Vercel

1.  Push your project to GitHub.
2.  Sign in at [Vercel](https://vercel.com/) with GitHub.
3.  Select **Add New → Project**.
4.  Import your React repository.
5.  Check the settings:

  Setting            Value
  ------------------ -----------------
  Framework preset   Vite
  Build command      `npm run build`
  Output directory   `dist`
  Install command    `npm install`

6.  Add any required environment variables in Vercel's project settings.
7.  Select **Deploy**.
8.  Open the public URL and test the app.

## 5. Environment variables

Your local `.env` file is not automatically transferred to Vercel. Add
required variables under:

**Vercel → Project → Settings → Environment Variables**

Example:

``` env
VITE_API_BASE_URL=https://your-api.example.com
```

After changing an environment variable, trigger a new deployment.

**Security:** Vite variables prefixed with `VITE_` are included in
browser-side code and can be inspected by visitors. Never put private
credentials or server secrets in them. Keep sensitive secrets on a
backend.

## 6. React Router and refresh errors

If refreshing a nested React Router URL returns a 404 on Vercel, create
`vercel.json` in the project root:

``` json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/"
    }
  ]
}
```

This provides a single-page-app fallback. Add it only if your app needs
it.

## 7. Deployment checklist

-   [ ] App works locally.
-   [ ] `npm run build` succeeds.
-   [ ] Correct GitHub repository is connected.
-   [ ] Build command is `npm run build`.
-   [ ] Output directory is `dist`.
-   [ ] Required environment variables are configured.
-   [ ] No secrets are committed to GitHub.
-   [ ] Public URL opens.
-   [ ] Search, navigation, and other key features work.
-   [ ] Nested routes work after refresh.
-   [ ] No unexpected browser-console errors.

------------------------------------------------------------------------

# Part 2 --- Medium article draft

Save the article below as:

`writing/mongodb-mongoose-first-database-backed-api.md`

------------------------------------------------------------------------

# MongoDB and Mongoose: Your First Database-Backed API

Building an API that returns data is a useful first step in backend
development. But many beginner APIs use hardcoded data or temporary
arrays.

The next step is to connect an API to a real database.

In this article, we will build a simple task API using Node.js, Express,
MongoDB, and Mongoose.

## 1. What are we building?

Our API will allow users to:

-   Create a task.
-   View all tasks.
-   View one task by its ID.
-   Update a task.
-   Delete a task.

These operations are known as CRUD:

  Operation   HTTP method   Endpoint
  ----------- ------------- ------------------
  Create      POST          `/api/tasks`
  Read all    GET           `/api/tasks`
  Read one    GET           `/api/tasks/:id`
  Update      PUT           `/api/tasks/:id`
  Delete      DELETE        `/api/tasks/:id`

## 2. What is MongoDB?

MongoDB is a NoSQL document database. It stores records as documents,
usually grouped into collections.

A task document might look like this:

``` json
{
  "_id": "generated-document-id",
  "title": "Learn MongoDB",
  "completed": false
}
```

A collection called `tasks` can contain many task documents.

## 3. What is Mongoose?

Mongoose is an Object Data Modeling (ODM) library for MongoDB and
Node.js.

It helps us define schemas, create models, validate data, and query or
update documents.

Remember:

-   **MongoDB** is the database.
-   **Mongoose** is the library that helps our Node.js application work
    with MongoDB.

## 4. Project setup

``` bash
mkdir task-api
cd task-api
npm init -y
npm install express mongoose dotenv
npm install --save-dev nodemon
```

Create this structure:

``` text
task-api/
├── models/
│   └── Task.js
├── routes/
│   └── taskRoutes.js
├── .env
├── .gitignore
├── package.json
└── server.js
```

## 5. Configure environment variables

Create `.env` in the project root:

``` env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Replace the placeholder with your MongoDB connection string.

Add the following to `.gitignore`:

``` gitignore
node_modules/
.env
```

Do not commit your real database connection string to GitHub. It is a
server-side secret.

## 6. Connect Express to MongoDB

Create `server.js`:

``` javascript
const express = require("express");
const mongoose = require("mongoose");
require("dotenv").config();

const taskRoutes = require("./routes/taskRoutes");

const app = express();

app.use(express.json());
app.use("/api/tasks", taskRoutes);

app.get("/", (req, res) => {
    res.send("Task API is running");
});

async function startServer() {
    try {
        await mongoose.connect(process.env.MONGO_URI);
        console.log("Connected to MongoDB");

        const port = process.env.PORT || 5000;

        app.listen(port, () => {
            console.log(`Server running on port ${port}`);
        });
    } catch (error) {
        console.error("Database connection failed:", error.message);
        process.exit(1);
    }
}

startServer();
```

Important parts:

-   `express()` creates the Express application.
-   `express.json()` parses incoming JSON request bodies.
-   `mongoose.connect()` connects to MongoDB.
-   `app.use("/api/tasks", taskRoutes)` mounts our task routes.
-   The server starts listening after the database connection succeeds.

## 7. Create a Mongoose schema and model

Create `models/Task.js`:

``` javascript
const mongoose = require("mongoose");

const taskSchema = new mongoose.Schema(
    {
        title: {
            type: String,
            required: true,
            trim: true,
        },
        completed: {
            type: Boolean,
            default: false,
        },
    },
    {
        timestamps: true,
    }
);

const Task = mongoose.model("Task", taskSchema);

module.exports = Task;
```

Explanation:

-   `new mongoose.Schema()` defines the document structure.
-   `title` must be a string and is required.
-   `completed` is a Boolean that defaults to `false`.
-   `timestamps: true` adds `createdAt` and `updatedAt`.
-   `mongoose.model()` creates a model used to interact with the
    collection.

A schema describes the shape and validation rules for documents created
through this Mongoose model.

## 8. Create the CRUD routes

Create `routes/taskRoutes.js`:

``` javascript
const express = require("express");
const mongoose = require("mongoose");
const Task = require("../models/Task");

const router = express.Router();

// CREATE
router.post("/", async (req, res) => {
    try {
        const task = await Task.create({
            title: req.body.title,
        });

        res.status(201).json(task);
    } catch (error) {
        res.status(400).json({ message: error.message });
    }
});

// READ ALL
router.get("/", async (req, res) => {
    try {
        const tasks = await Task.find();
        res.status(200).json(tasks);
    } catch (error) {
        res.status(500).json({ message: error.message });
    }
});

// READ ONE
router.get("/:id", async (req, res) => {
    try {
        if (!mongoose.isValidObjectId(req.params.id)) {
            return res.status(400).json({ message: "Invalid task ID" });
        }

        const task = await Task.findById(req.params.id);

        if (!task) {
            return res.status(404).json({ message: "Task not found" });
        }

        res.status(200).json(task);
    } catch (error) {
        res.status(500).json({ message: error.message });
    }
});

// UPDATE
router.put("/:id", async (req, res) => {
    try {
        if (!mongoose.isValidObjectId(req.params.id)) {
            return res.status(400).json({ message: "Invalid task ID" });
        }

        const task = await Task.findByIdAndUpdate(
            req.params.id,
            {
                title: req.body.title,
                completed: req.body.completed,
            },
            {
                new: true,
                runValidators: true,
            }
        );

        if (!task) {
            return res.status(404).json({ message: "Task not found" });
        }

        res.status(200).json(task);
    } catch (error) {
        res.status(400).json({ message: error.message });
    }
});

// DELETE
router.delete("/:id", async (req, res) => {
    try {
        if (!mongoose.isValidObjectId(req.params.id)) {
            return res.status(400).json({ message: "Invalid task ID" });
        }

        const task = await Task.findByIdAndDelete(req.params.id);

        if (!task) {
            return res.status(404).json({ message: "Task not found" });
        }

        res.status(200).json({ message: "Task deleted successfully" });
    } catch (error) {
        res.status(500).json({ message: error.message });
    }
});

module.exports = router;
```

This demonstrates the basic CRUD flow. A production API should also
validate request bodies carefully, avoid passing uncontrolled fields
into database operations, and use consistent error handling.

## 9. Run the API

Add scripts to the `scripts` section of `package.json`:

``` json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

Keep the other fields already in your `package.json`; only add or update
the scripts.

Start the server:

``` bash
npm run dev
```

Test the endpoints using Postman or another HTTP client.

Example request:

``` http
POST http://localhost:5000/api/tasks
Content-Type: application/json
```

Request body:

``` json
{
  "title": "Understand Mongoose models"
}
```

The response should contain the created task document.

## 10. Understand the request flow

``` text
Client
  |
  | POST /api/tasks
  v
Express route
  |
  | Task.create(...)
  v
Mongoose model
  |
  | Database operation
  v
MongoDB
  |
  | Saved task document
  v
Express sends JSON response
  |
  v
Client
```

The route receives the HTTP request, Mongoose performs the database
operation, and Express sends the response.

## 11. What did we learn?

-   **Node.js** runs JavaScript outside the browser.
-   **Express** helps us create HTTP routes and APIs.
-   **MongoDB** stores application data.
-   **Mongoose** defines schemas and provides models for database
    operations.
-   **CRUD** describes the basic operations used to manage data.
-   **Environment variables** keep configuration outside source code.

A database-backed API stores and retrieves persistent information. The
data remains in the database after the server restarts.

## 12. What to practise next

1.  Add a `description` field to the task schema.
2.  Add a route to filter completed tasks.
3.  Add pagination to the GET route.
4.  Improve request-body validation.
5.  Move route handlers into controller files.
6.  Add tests for your API endpoints.

## Conclusion

Building a database-backed API is an important step in backend
development. MongoDB stores the data, Mongoose helps the application
work with that data, and Express exposes the functionality through HTTP
endpoints.

The best way to understand these concepts is to build the API yourself,
test each endpoint, and make small changes rather than simply copying
the code.

------------------------------------------------------------------------

# Part 3 --- Save the draft and link it in README

## 1. Create the writing folder

At the root of the repository:

``` text
your-project/
├── writing/
│   └── mongodb-mongoose-first-database-backed-api.md
├── src/
├── package.json
└── README.md
```

Save the article above in
`writing/mongodb-mongoose-first-database-backed-api.md`.

If you keep your learning articles in a separate repository, put the
`writing/` folder there instead.

## 2. Add a link to README.md

Add this section to your `README.md`:

``` markdown
## Writing

- [MongoDB and Mongoose: Your First Database-Backed API](writing/mongodb-mongoose-first-database-backed-api.md)
```

This relative link opens the draft in your repository.

After publishing on Medium, add the actual public URL:

``` markdown
- [Read on Medium](PASTE_YOUR_PUBLISHED_MEDIUM_URL_HERE)
```

Replace the placeholder only after publication.

## 3. Commit and push

Run from the repository root:

``` bash
git add writing/mongodb-mongoose-first-database-backed-api.md README.md
git commit -m "Day 208: Add MongoDB and Mongoose article draft"
git push
```

Committing the draft to GitHub does not publish it on Medium. Publish it
separately through your Medium account.

------------------------------------------------------------------------

# Day 208 completion checklist

## Learning

-   [ ] I understand development vs production.
-   [ ] I can explain what `npm run build` does.
-   [ ] I understand the purpose of `dist/`.
-   [ ] I know how to configure environment variables on a hosting
    platform.
-   [ ] I understand why frontend environment variables are public.

## Build and publish

-   [ ] I created the `writing/` folder.
-   [ ] I saved the article draft in the folder.
-   [ ] I reviewed the code and explanations.
-   [ ] I published the article on Medium.
-   [ ] I linked the draft in `README.md`.
-   [ ] I added the Medium URL after publication.
-   [ ] I committed and pushed the draft and README update.

## Check your understanding

1.  What is deployment?
2.  What is the difference between `npm run dev` and `npm run build`?
3.  What is the purpose of the `dist/` folder?
4.  What is MongoDB?
5.  What is Mongoose?
6.  What is the difference between a schema and a model?
7.  What does CRUD stand for?
8.  Why should a database connection string stay on the backend?
9.  What is the difference between committing a draft to GitHub and
    publishing it on Medium?

**Today's main takeaway:** A React app must be built and hosted to
become available online. A backend API becomes database-backed when it
stores and retrieves persistent data through a database such as MongoDB,
with Mongoose helping Node.js work with that data.
