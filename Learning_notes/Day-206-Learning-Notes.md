# Day 206 --- API Layer and Accessibility Pass

**Month 7: React Fundamentals (the Frontend Framework)**\
**Commit 206 of 365**\
**Date:** Wednesday, December 23

## Today's tasks

-   **Learn (30 min):** Building an API layer.
-   **Build & Commit (30 min):** Accessibility pass.

## 1. Project folder structure

``` text
movie-app/
├── .env
├── package.json
├── index.html
└── src/
    ├── components/
    │   ├── SearchBar.jsx
    │   ├── MovieCard.jsx
    │   └── MovieList.jsx
    ├── services/
    │   ├── api.js
    │   └── movieApi.js
    ├── App.jsx
    ├── App.css
    └── main.jsx
```

## 2. Environment variables

Create `.env` in the project root, next to `package.json`:

``` env
VITE_OMDB_API_KEY=YOUR_OMDB_API_KEY
```

Replace the placeholder with your OMDb API key.

**Security:** Vite exposes variables prefixed with `VITE_` to
browser-side code. Do not put private server secrets here.

## 3. API layer

An API layer separates backend/API communication from UI components.

### `src/services/api.js`

``` javascript
const BASE_URL = "https://www.omdbapi.com/";
const API_KEY = import.meta.env.VITE_OMDB_API_KEY;

export async function apiRequest(params) {
    if (!API_KEY) {
        throw new Error("API key is missing. Check your .env file.");
    }

    const url = new URL(BASE_URL);
    url.searchParams.set("apikey", API_KEY);

    Object.entries(params).forEach(([key, value]) => {
        url.searchParams.set(key, value);
    });

    const response = await fetch(url);

    if (!response.ok) {
        throw new Error(`HTTP Error: ${response.status}`);
    }

    const data = await response.json();

    if (data.Response === "False") {
        throw new Error(data.Error || "Something went wrong.");
    }

    return data;
}
```

### `src/services/movieApi.js`

``` javascript
import { apiRequest } from "./api";

export async function searchMovies(query, page = 1) {
    return apiRequest({
        s: query,
        type: "movie",
        page: String(page),
    });
}

export async function getMovieById(id) {
    return apiRequest({
        i: id,
        plot: "full",
    });
}
```

### Why two files?

-   `api.js` contains reusable request logic.
-   `movieApi.js` contains movie-specific API functions.
-   Components call these functions instead of building requests
    themselves.

## 4. Accessible React components

### `src/components/SearchBar.jsx`

``` jsx
function SearchBar({ query, setQuery, onSearch }) {
    function handleSubmit(event) {
        event.preventDefault();

        if (query.trim()) {
            onSearch();
        }
    }

    return (
        <form onSubmit={handleSubmit}>
            <label htmlFor="movie-search">
                Search for a movie
            </label>

            <input
                id="movie-search"
                type="search"
                value={query}
                onChange={(event) => setQuery(event.target.value)}
                placeholder="Enter movie name..."
            />

            <button type="submit">Search</button>
        </form>
    );
}

export default SearchBar;
```

### `src/components/MovieCard.jsx`

``` jsx
function MovieCard({ movie }) {
    return (
        <article className="movie-card">
            <img
                src={
                    movie.Poster !== "N/A"
                        ? movie.Poster
                        : "/placeholder.png"
                }
                alt={`Poster for ${movie.Title}`}
            />

            <h2>{movie.Title}</h2>
            <p>Year: {movie.Year}</p>
        </article>
    );
}

export default MovieCard;
```

### `src/components/MovieList.jsx`

``` jsx
import MovieCard from "./MovieCard";

function MovieList({ movies }) {
    if (movies.length === 0) {
        return <p>No movies found.</p>;
    }

    return (
        <section aria-label="Movie search results">
            <div className="movie-grid">
                {movies.map((movie) => (
                    <MovieCard
                        key={movie.imdbID}
                        movie={movie}
                    />
                ))}
            </div>
        </section>
    );
}

export default MovieList;
```

## 5. Main application

### `src/App.jsx`

``` jsx
import { useState } from "react";

import SearchBar from "./components/SearchBar";
import MovieList from "./components/MovieList";
import { searchMovies } from "./services/movieApi";

import "./App.css";

function App() {
    const [query, setQuery] = useState("");
    const [movies, setMovies] = useState([]);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState("");

    async function handleSearch() {
        setLoading(true);
        setError("");
        setMovies([]);

        try {
            const data = await searchMovies(query);
            setMovies(data.Search || []);
        } catch (err) {
            setError(err.message);
        } finally {
            setLoading(false);
        }
    }

    return (
        <main className="container">
            <h1>Movie Explorer</h1>

            <SearchBar
                query={query}
                setQuery={setQuery}
                onSearch={handleSearch}
            />

            {loading && (
                <p role="status">Searching for movies...</p>
            )}

            {error && (
                <p role="alert">{error}</p>
            )}

            {!loading && !error && (
                <MovieList movies={movies} />
            )}
        </main>
    );
}

export default App;
```

## 6. Styling and keyboard focus

### `src/App.css`

``` css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f5f5f5;
    color: #222;
}

.container {
    width: min(1100px, 90%);
    margin: 40px auto;
}

h1 {
    text-align: center;
}

form {
    display: flex;
    flex-direction: column;
    gap: 10px;
    max-width: 500px;
    margin: 30px auto;
}

input,
button {
    padding: 12px;
    font-size: 16px;
}

button {
    cursor: pointer;
    border: none;
    background: #222;
    color: white;
    border-radius: 6px;
}

button:hover {
    background: #444;
}

.movie-grid {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(180px, 1fr)
    );
    gap: 20px;
}

.movie-card {
    padding: 15px;
    background: white;
    border-radius: 10px;
}

.movie-card img {
    width: 100%;
    height: 260px;
    object-fit: cover;
}

button:focus-visible,
input:focus-visible {
    outline: 3px solid #1769e0;
    outline-offset: 3px;
}
```

## 7. React entry point

### `src/main.jsx`

``` jsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

ReactDOM.createRoot(
    document.getElementById("root")
).render(
    <React.StrictMode>
        <App />
    </React.StrictMode>
);
```

## 8. Accessibility concepts

  -----------------------------------------------------------------------
  Concept                 Meaning                 Example
  ----------------------- ----------------------- -----------------------
  Semantic HTML           Elements describe their `main`, `section`,
                          purpose                 `article`

  Labels                  Give form controls an   `label` connected to
                          accessible name         `input`

  Alternative text        Describe meaningful     `alt="Poster for..."`
                          images                  

  Keyboard access         Controls work without a Native form and button
                          mouse                   

  Focus indicator         Shows the focused       `:focus-visible`
                          control                 

  Status announcement     Announces changing      `role="status"`
                          information             

  Error announcement      Identifies important    `role="alert"`
                          errors                  

  Stable React keys       Helps React identify    `key={movie.imdbID}`
                          list items              
  -----------------------------------------------------------------------

### Accessibility checklist

-   Add useful `alt` text to meaningful images.
-   Use semantic HTML instead of clickable `div` elements.
-   Give every input a properly associated label.
-   Use descriptive button text.
-   Make controls usable with a keyboard.
-   Keep visible focus indicators.
-   Check text and background colour contrast.
-   Announce loading and error messages accessibly.
-   Use stable keys when rendering lists.

## 9. Run the project

``` bash
npm install
npm run dev
```

If dependencies are already installed:

``` bash
npm run dev
```

If you edit `.env`, restart the Vite development server.

## 10. GitHub commit

After testing:

``` bash
git add .
git commit -m "Day 206: Build API layer and improve accessibility"
git push
```

## 11. Completion checklist

-   [ ] Created the `services` folder.
-   [ ] Created a reusable `apiRequest()` function.
-   [ ] Separated movie API functions from UI components.
-   [ ] Added the API key through a Vite environment variable.
-   [ ] Used semantic HTML elements.
-   [ ] Added useful image alternative text.
-   [ ] Connected a label to the search input.
-   [ ] Added loading and error announcements.
-   [ ] Added visible keyboard focus styles.
-   [ ] Used stable React keys.
-   [ ] Tested the app and pushed the commit.

## 12. Check your understanding

Try answering these questions without looking at the notes:

1.  What is an API layer?
2.  What is the difference between `api.js` and `movieApi.js`?
3.  Why do we check `response.ok` after using `fetch()`?
4.  Why should we add an `alt` attribute to an image?
5.  What does `role="status"` do?
6.  Why do we use `key={movie.imdbID}` when rendering movies?
7.  Why should we not store private secrets in a Vite variable prefixed
    with `VITE_`?

**Today's main takeaway:** Keep API communication in service files and
make the interface usable through semantic HTML, labels, keyboard
navigation, visible focus, and accessible status messages.
