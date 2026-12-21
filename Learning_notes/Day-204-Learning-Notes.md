# Day 204 -- List Performance (Keys) & Skeleton Loaders

**Date:** Monday, December 21, 2026\
**Month:** 7 -- React Fundamentals\
**Commit:** 204 of 365

------------------------------------------------------------------------

# Part 1: List Rendering in React

## 1. What is list rendering?

List rendering means displaying multiple items from an array in a React
application.

For example, imagine we have a list of movies:

``` javascript
const movies = [
    { id: 1, title: "Inception" },
    { id: 2, title: "Interstellar" },
    { id: 3, title: "Titanic" }
];
```

We want to display every movie on the screen.

React commonly uses JavaScript's `.map()` method to render lists.

``` jsx
function MovieList() {
    const movies = [
        { id: 1, title: "Inception" },
        { id: 2, title: "Interstellar" },
        { id: 3, title: "Titanic" }
    ];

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

Output:

``` text
Inception
Interstellar
Titanic
```

### How does map() work?

The `.map()` method:

1.  Goes through every item in an array.
2.  Executes a function for each item.
3.  Returns a new array containing the results.

In React, we commonly use it to convert data into JSX elements.

------------------------------------------------------------------------

## 2. What are React keys?

A key is a special attribute that helps React identify individual
elements in a list.

``` jsx
{movies.map((movie) => (
    <h2 key={movie.id}>{movie.title}</h2>
))}
```

Here, `key={movie.id}` provides a unique identifier for each movie.

React uses keys to understand which items have:

-   Been added.
-   Been removed.
-   Changed position.
-   Changed content.

Keys help React update lists correctly and efficiently.

------------------------------------------------------------------------

## 3. Why are keys important?

Imagine we have this list:

``` text
Before:
1. Inception
2. Interstellar
3. Titanic
```

Now we add another movie:

``` text
After:
1. Inception
2. Interstellar
3. Titanic
4. Avatar
```

React needs to identify the new item and update the rendered list.

Keys help React match each item with its corresponding element.

------------------------------------------------------------------------

## 4. Why should we use unique IDs as keys?

Recommended:

``` jsx
{movies.map((movie) => (
    <div key={movie.id}>
        {movie.title}
    </div>
))}
```

Avoid using the array index when the list can change:

``` jsx
{movies.map((movie, index) => (
    <div key={index}>
        {movie.title}
    </div>
))}
```

### Why avoid index keys?

Imagine removing the first movie. The indexes of the remaining movies
change.

React may then associate an existing component with a different movie.

This can cause problems, especially when list items contain:

-   Input fields.
-   Local component state.
-   Animations.
-   Interactive controls.

**Important:** Index keys can be acceptable for static lists that never
reorder, insert, or delete items and have no stateful item behaviour.
Stable unique IDs are generally preferable.

------------------------------------------------------------------------

## 5. Understanding reconciliation

Reconciliation is the process React uses to compare the previous
rendered UI with the new UI and determine what needs updating.

For example:

``` text
Previous list:
Inception
Interstellar
Titanic

Updated list:
Inception
Titanic
Avatar
```

Keys help React identify:

-   Inception: unchanged.
-   Interstellar: removed.
-   Titanic: still present.
-   Avatar: added.

This helps React preserve the correct component identity when lists
change.

**Key takeaway:** Keys help React identify list items across renders.

------------------------------------------------------------------------

## 6. What makes a good React key?

A good key should be:

1.  Unique among sibling elements.
2.  Stable between renders.
3.  Associated with the actual data item.

Good examples:

``` jsx
key={movie.id}
key={user.id}
key={product.id}
```

Avoid generating random keys during rendering:

``` jsx
key={Math.random()}
```

This creates a different key on each render, which makes React treat
elements as new components.

------------------------------------------------------------------------

# Part 2: Skeleton Loaders

## 7. What is a skeleton loader?

A skeleton loader is a temporary placeholder displayed while real
content is loading.

Instead of showing a blank screen or a loading message, we display
shapes that represent the expected content.

For example:

``` text
+-----------------------+
|                       |
|      IMAGE AREA       |
|                       |
+-----------------------+
| Movie title           |
| Genre                 |
| Release year          |
+-----------------------+
```

The placeholder disappears when the actual data becomes available.

Skeleton loaders improve the perceived loading experience by showing
users that content is on its way.

------------------------------------------------------------------------

## 8. Skeleton loader vs spinner

  -----------------------------------------------------------------------
  Skeleton Loader                     Spinner
  ----------------------------------- -----------------------------------
  Represents the structure of         Represents an ongoing loading
  upcoming content                    process

  Shows placeholder shapes            Shows an animated indicator

  Useful for cards and lists          Useful for short operations

  Gives users an idea of the page     Does not represent the content
  layout                              layout
  -----------------------------------------------------------------------

Both are useful depending on the situation.

------------------------------------------------------------------------

## 9. Creating a skeleton component

First, create a reusable component.

Create `MovieSkeleton.jsx`:

``` jsx
function MovieSkeleton() {
    return (
        <div className="movie-skeleton">
            <div className="skeleton-image"></div>
            <div className="skeleton-title"></div>
            <div className="skeleton-text"></div>
        </div>
    );
}

export default MovieSkeleton;
```

This component represents the structure of a movie card while its
information is loading.

------------------------------------------------------------------------

## 10. Styling the skeleton loader

Create CSS styles:

``` css
.movie-skeleton {
    padding: 15px;
    border-radius: 12px;
    background-color: #e5e5e5;
}

.skeleton-image {
    width: 100%;
    height: 200px;
    border-radius: 8px;
    background-color: #cccccc;
}

.skeleton-title {
    width: 70%;
    height: 20px;
    margin-top: 15px;
    border-radius: 5px;
    background-color: #cccccc;
}

.skeleton-text {
    width: 45%;
    height: 14px;
    margin-top: 10px;
    border-radius: 5px;
    background-color: #cccccc;
}
```

Now we have a basic skeleton movie card.

------------------------------------------------------------------------

## 11. Adding a loading animation

We can use CSS animations to create a shimmer effect.

``` css
.movie-skeleton div {
    background: linear-gradient(
        90deg,
        #e0e0e0 25%,
        #f5f5f5 50%,
        #e0e0e0 75%
    );

    background-size: 200% 100%;
    animation: shimmer 1.5s infinite;
}

@keyframes shimmer {
    0% {
        background-position: 200% 0;
    }

    100% {
        background-position: -200% 0;
    }
}
```

### Understanding the animation

-   `linear-gradient()` creates the moving colour pattern.
-   `background-size` controls the size of the background.
-   `animation` applies the shimmer animation.
-   `@keyframes` defines how the background moves.

The animation makes the skeleton look like a loading placeholder.

------------------------------------------------------------------------

## 12. Displaying multiple skeleton cards

Sometimes we need to display several placeholders while a list is
loading.

We can use `.map()` and `Array.from()`.

``` jsx
function MovieSkeletonList() {
    return (
        <div className="movie-grid">
            {Array.from({ length: 6 }).map((_, index) => (
                <MovieSkeleton key={index} />
            ))}
        </div>
    );
}

export default MovieSkeletonList;
```

### Understanding Array.from()

``` javascript
Array.from({ length: 6 })
```

Creates an array containing six positions.

We use `.map()` to render six skeleton cards.

The index is acceptable as a key here because these are fixed
placeholder positions, not changing data items.

------------------------------------------------------------------------

## 13. Connecting skeleton loaders to loading state

React applications often fetch data from APIs.

While the API request is running, we should display skeleton
placeholders.

``` jsx
import { useEffect, useState } from "react";
import MovieSkeletonList from "./MovieSkeletonList";

function MovieList() {
    const [movies, setMovies] = useState([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState("");

    useEffect(() => {
        async function fetchMovies() {
            try {
                const response = await fetch("/api/movies");

                if (!response.ok) {
                    throw new Error("Failed to fetch movies");
                }

                const data = await response.json();
                setMovies(data);
            } catch (error) {
                setError(error.message);
            } finally {
                setLoading(false);
            }
        }

        fetchMovies();
    }, []);

    if (loading) {
        return <MovieSkeletonList />;
    }

    if (error) {
        return <p>Could not load movies: {error}</p>;
    }

    if (movies.length === 0) {
        return <p>No movies found.</p>;
    }

    return (
        <div className="movie-grid">
            {movies.map((movie) => (
                <div key={movie.id}>
                    <h2>{movie.title}</h2>
                </div>
            ))}
        </div>
    );
}

export default MovieList;
```

### Understanding the loading logic

``` jsx
if (loading) {
    return <MovieSkeletonList />;
}
```

If the data is still loading, display skeleton cards.

After the request finishes, React displays the actual movie list or an
appropriate error/empty state.

### Understanding finally

``` javascript
finally {
    setLoading(false);
}
```

The `finally` block executes after the `try` and `catch` process
finishes.

This ensures that the loading state is turned off after the request
succeeds or fails.

**Important:** A production application should display an error message
if the request fails. An empty array alone should not represent both an
error and a successful empty response.

------------------------------------------------------------------------

# Part 3: Important concepts summary

  Concept              Purpose
  -------------------- ------------------------------------------
  `.map()`             Converts array items into JSX elements
  `key`                Identifies list elements
  Unique ID            Provides a stable key
  Reconciliation       Compares previous and new UI
  Component identity   Helps React track component instances
  Skeleton loader      Placeholder shown during loading
  Shimmer effect       Animated loading appearance
  `@keyframes`         Defines CSS animation steps
  `Array.from()`       Creates an array from a specified length
  `useState()`         Manages loading and data state
  `useEffect()`        Runs side effects such as API requests
  `fetch()`            Requests data from an API
  `finally`            Runs after the try/catch process

------------------------------------------------------------------------

# Part 4: Practical exercises

## Exercise 1 -- Render a list

Create an array containing five movies.

Use `.map()` to display the movie titles.

## Exercise 2 -- Add unique keys

Give every movie card a unique key using its ID.

## Exercise 3 -- Understand key behaviour

Add a new movie to the beginning of the array.

Observe what happens when you use:

-   Movie ID as the key.
-   Array index as the key.

## Exercise 4 -- Create a skeleton component

Create a reusable `MovieSkeleton` component.

Add:

-   Image placeholder.
-   Title placeholder.
-   Description placeholder.

## Exercise 5 -- Add shimmer animation

Use CSS `@keyframes` to animate the skeleton background.

## Exercise 6 -- Display multiple skeletons

Display six skeleton cards using `.map()` and `Array.from()`.

## Exercise 7 -- Connect loading state

Use a loading state to decide whether to display skeleton cards or
actual movie data.

------------------------------------------------------------------------

# Part 5: Day 204 summary

Today I learned:

-   What list rendering means in React.
-   How `.map()` renders arrays.
-   Why React needs keys.
-   Why stable and unique IDs are preferable.
-   What reconciliation means.
-   How React tracks component identity.
-   What skeleton loaders are.
-   The difference between skeleton loaders and spinners.
-   How to create reusable skeleton components.
-   How to create shimmer animations using CSS.
-   How to render multiple skeleton cards.
-   How to connect skeleton loaders to API loading states.

## Key takeaway

React keys help React identify list elements correctly when data
changes.

Skeleton loaders improve the loading experience by showing users the
expected content structure while data is being fetched.

**Day 204 of 365 -- Keep building, keep understanding.**
