# Day 205 -- Environment Variables in Vite & Refactoring the API Layer

**Date:** Tuesday, December 22, 2026\
**Month:** 7 -- React Fundamentals\
**Commit:** 205 of 365

------------------------------------------------------------------------

# Part 1: Environment Variables in Vite

## 1. What is an environment variable?

An environment variable is a value stored outside the main application
code. It lets us configure an application without hardcoding settings in
multiple places.

Examples include:

-   API base URLs.
-   Application configuration.
-   Feature settings.
-   Public service identifiers.

For example, instead of writing an API URL directly in several
components, we can store it in an environment file and read it when the
application runs.

**Important:** Environment variables included in frontend code are not
secret. Anything bundled into a browser application can be inspected by
users.

## 2. What is Vite?

Vite is a frontend build tool and development server commonly used to
create React applications.

Vite provides access to client-side environment variables through:

``` javascript
import.meta.env
```

For example:

``` javascript
console.log(import.meta.env.MODE);
```

This reads the current Vite mode.

## 3. Creating an environment file

In the root of your Vite project, create a file named `.env`.

The root is the same directory that contains `package.json`.

Example project structure:

``` text
movie-app/
├── public/
├── src/
│   ├── components/
│   ├── services/
│   ├── App.jsx
│   └── main.jsx
├── .env
├── .gitignore
├── index.html
├── package.json
└── vite.config.js
```

Inside `.env`, add:

``` env
VITE_API_BASE_URL=https://api.example.com
```

Vite only exposes variables prefixed with `VITE_` to client-side code by
default.

## 4. Accessing environment variables

Use `import.meta.env` to access a Vite environment variable.

``` javascript
const apiBaseUrl = import.meta.env.VITE_API_BASE_URL;

console.log(apiBaseUrl);
```

The value can then be used when making API requests:

``` javascript
const response = await fetch(
    `${import.meta.env.VITE_API_BASE_URL}/movies`
);
```

The template literal combines the base URL and endpoint.

## 5. Why do we use the VITE\_ prefix?

Vite exposes variables with the `VITE_` prefix to browser-side code.

Example:

``` env
VITE_API_BASE_URL=https://api.example.com
```

This can be accessed in React:

``` javascript
import.meta.env.VITE_API_BASE_URL
```

A variable without the prefix is not exposed through `import.meta.env`
by default.

**Security warning:** Never put passwords, private API keys, database
credentials, access tokens, or other secrets in a `VITE_` variable.
These values can become visible in the built frontend files. Keep
secrets on a backend server.

## 6. Common Vite environment files

Vite supports different environment files.

  File                       Purpose
  -------------------------- --------------------------------------------
  `.env`                     Loaded in all modes
  `.env.local`               Local settings; normally excluded from Git
  `.env.development`         Settings for development mode
  `.env.production`          Settings for production mode
  `.env.development.local`   Local development overrides
  `.env.production.local`    Local production overrides

Example:

``` env
# .env.development
VITE_API_BASE_URL=http://localhost:8000
```

``` env
# .env.production
VITE_API_BASE_URL=https://api.example.com
```

The same application can use a different API URL in development and
production.

If you change an environment file, restart the Vite development server
so the new values are loaded.

## 7. Protecting local environment files

Check your `.gitignore` file.

It is common to exclude local environment files:

``` gitignore
.env.local
.env.*.local
```

You can commit a safe `.env.example` file to explain which variables the
project needs.

Example `.env.example`:

``` env
VITE_API_BASE_URL=
```

Do not put real secrets in `.env.example`.

------------------------------------------------------------------------

# Part 2: Refactoring the API Layer

## 8. What is an API?

API stands for Application Programming Interface.

An API allows different software systems to communicate.

For example, a React movie application can request movie information
from a backend API.

``` text
React Application
       |
       | HTTP request
       v
    Backend API
       |
       | Data response
       v
React Application
```

The React application might request:

``` text
GET /movies
```

The backend responds with movie data, often in JSON format.

## 9. What is an API layer?

An API layer is a separate part of an application responsible for
communicating with backend APIs.

Instead of writing `fetch()` requests inside many React components, we
place API request logic in dedicated service files.

Without an API layer:

``` text
MovieList.jsx
  └── fetch movies

MovieDetails.jsx
  └── fetch movie details

Search.jsx
  └── fetch search results
```

Each component contains its own request logic.

With an API layer:

``` text
src/
├── components/
│   ├── MovieList.jsx
│   ├── MovieDetails.jsx
│   └── Search.jsx
│
└── services/
    └── movieApi.js
```

The components call functions from `movieApi.js`.

This makes the application easier to maintain and test.

## 10. What does refactoring mean?

Refactoring means improving the internal structure of existing code
without intentionally changing its external behaviour.

For example, we might move repeated API request logic out of React
components and into a service file.

Before refactoring:

``` jsx
useEffect(() => {
    fetch("https://api.example.com/movies")
        .then((response) => response.json())
        .then((data) => setMovies(data));
}, []);
```

After refactoring:

``` jsx
useEffect(() => {
    getMovies().then(setMovies);
}, []);
```

The request logic is now kept in a separate module.

## 11. Create an API service file

Inside `src`, create a folder named `services`.

Inside it, create `movieApi.js`.

Example:

``` javascript
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL;

export async function getMovies() {
    const response = await fetch(`${API_BASE_URL}/movies`);

    if (!response.ok) {
        throw new Error("Failed to fetch movies");
    }

    return response.json();
}
```

### Understanding the code

**Step 1: Read the base URL**

``` javascript
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL;
```

Reads the API base URL from the Vite environment configuration.

**Step 2: Make the request**

``` javascript
const response = await fetch(`${API_BASE_URL}/movies`);
```

Sends an HTTP request to the movies endpoint.

**Step 3: Check the response**

``` javascript
if (!response.ok) {
    throw new Error("Failed to fetch movies");
}
```

`fetch()` does not automatically reject its Promise for HTTP error
statuses such as 404 or 500. Checking `response.ok` lets us handle those
responses.

**Step 4: Read the JSON data**

``` javascript
return response.json();
```

Converts the response body from JSON into JavaScript data.

## 12. Using the API service inside a React component

Now the component can import the function.

Example `MovieList.jsx`:

``` jsx
import { useEffect, useState } from "react";
import { getMovies } from "../services/movieApi";

function MovieList() {
    const [movies, setMovies] = useState([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState("");

    useEffect(() => {
        async function loadMovies() {
            try {
                const data = await getMovies();
                setMovies(data);
            } catch (error) {
                setError(error.message);
            } finally {
                setLoading(false);
            }
        }

        loadMovies();
    }, []);

    if (loading) {
        return <p>Loading movies...</p>;
    }

    if (error) {
        return <p>{error}</p>;
    }

    return (
        <div>
            {movies.map((movie) => (
                <h2 key={movie.id}>{movie.title}</h2>
            ))}
        </div>
    );
}

export default MovieList;
```

The component is now responsible for UI state and rendering.

The API service is responsible for making the request and returning
data.

## 13. Creating a reusable request helper

If an application has several API functions, we can centralise common
request handling.

Create `src/services/api.js`:

``` javascript
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL;

export async function apiRequest(endpoint, options = {}) {
    const response = await fetch(`${API_BASE_URL}${endpoint}`, options);

    if (!response.ok) {
        throw new Error(`Request failed: ${response.status}`);
    }

    return response.json();
}
```

Then create `src/services/movieApi.js`:

``` javascript
import { apiRequest } from "./api";

export function getMovies() {
    return apiRequest("/movies");
}

export function getMovieById(id) {
    return apiRequest(`/movies/${id}`);
}
```

Now different movie API functions reuse the same request helper.

This approach becomes more useful as an application grows.

## 14. Benefits of separating the API layer

  -----------------------------------------------------------------------
  Benefit                             Explanation
  ----------------------------------- -----------------------------------
  Reusability                         Multiple components can use the
                                      same API function

  Maintainability                     Request logic is kept in one place

  Readability                         Components focus more on the user
                                      interface

  Consistency                         Shared request handling behaves
                                      consistently

  Easier testing                      API functions can be tested
                                      separately

  Easier configuration                The API base URL can be changed
                                      through environment configuration
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Part 3: Important Concepts Summary

  -----------------------------------------------------------------------
  Concept                             Purpose
  ----------------------------------- -----------------------------------
  Environment variable                Stores configuration outside
                                      application code

  Vite                                Frontend build tool and development
                                      server

  `import.meta.env`                   Accesses Vite environment values

  `VITE_` prefix                      Exposes a variable to client-side
                                      code

  `.env`                              Stores environment configuration

  `.env.example`                      Documents required environment
                                      variable names

  `fetch()`                           Sends an HTTP request

  API layer                           Separates backend communication
                                      from UI components

  Service file                        Contains reusable API functions

  `async/await`                       Works with asynchronous operations

  `response.ok`                       Indicates whether the HTTP status
                                      is successful

  `response.json()`                   Reads a JSON response body

  Refactoring                         Improves code structure without
                                      intentionally changing behaviour
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Part 4: Practical Exercises

## Exercise 1 -- Environment Variables

1.  Create a `.env` file in the project root.
2.  Add `VITE_API_BASE_URL`.
3.  Read it using `import.meta.env`.
4.  Display or log the value during development.
5.  Restart the Vite server after changing the file.

## Exercise 2 -- Protect Configuration

1.  Check your `.gitignore`.
2.  Exclude local environment files where appropriate.
3.  Create a `.env.example` file.
4.  Make sure it contains no real secrets.

## Exercise 3 -- Create an API Layer

1.  Create a `services` folder inside `src`.
2.  Create `movieApi.js`.
3.  Move the movie-fetching request out of your React component.
4.  Export a reusable `getMovies()` function.

## Exercise 4 -- Refactor the Component

1.  Import `getMovies()` into `MovieList.jsx`.
2.  Call it inside `useEffect()`.
3.  Store the returned data using `useState()`.
4.  Handle loading and error states.
5.  Render the movie list using `.map()` and stable keys.

## Exercise 5 -- Add Another API Function

Create a function called `getMovieById(id)`.

It should request:

``` text
/movies/:id
```

Use the same API service structure.

------------------------------------------------------------------------

# Part 5: Day 205 Summary

Today I learned:

-   What environment variables are.
-   What Vite is.
-   How to create and read `.env` files.
-   Why Vite uses the `VITE_` prefix for client-side variables.
-   Why frontend environment variables must not contain secrets.
-   How development and production environment files work.
-   How to protect local environment files using `.gitignore`.
-   What an API layer is.
-   What refactoring means.
-   How to move API requests into service files.
-   How to create reusable API functions.
-   How to handle HTTP errors using `response.ok`.
-   How to separate API logic from React UI components.

## Key Takeaway

Environment variables allow an application to use configurable values
without hardcoding them throughout the source code.

An API layer separates backend communication from UI components, making
a React application more organised, reusable and maintainable.

**Day 205 of 365 -- Keep building, keep understanding.**
