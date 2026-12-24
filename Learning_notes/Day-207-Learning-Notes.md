# Day 207 --- React Folder Structure and Vercel Deployment

**Month 7: React Fundamentals (the Frontend Framework)**\
**Commit 207 of 365**\
**Date:** Thursday, December 24

## Today's tasks

-   **Learn (30 min):** React folder structure.
-   **Build & Commit (30 min):** Deploy to Vercel.

------------------------------------------------------------------------

## Part 1 --- React folder structure

A folder structure organises your project's files so they are easier to
find, understand, maintain, and extend.

### 1. Recommended structure

``` text
movie-app/
├── public/
│   └── placeholder.png
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── MovieCard.jsx
│   │   ├── MovieList.jsx
│   │   └── SearchBar.jsx
│   ├── pages/
│   │   ├── HomePage.jsx
│   │   ├── MovieDetailsPage.jsx
│   │   └── FavouritesPage.jsx
│   ├── services/
│   │   ├── api.js
│   │   └── movieApi.js
│   ├── context/
│   ├── hooks/
│   ├── utils/
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── .env
├── .gitignore
├── index.html
├── package.json
└── README.md
```

You do not need to create every folder immediately. Add folders when
your project needs them.

### 2. What each folder does

  -----------------------------------------------------------------------
  Folder/file                         Responsibility
  ----------------------------------- -----------------------------------
  `components/`                       Reusable UI pieces such as cards,
                                      buttons, and search bars

  `pages/`                            Full screens or route-level
                                      components

  `services/`                         API requests and external service
                                      communication

  `context/`                          Context providers for shared state

  `hooks/`                            Reusable custom React hooks

  `utils/`                            Helper functions that are not UI
                                      components

  `assets/`                           Imported images, icons, and other
                                      assets

  `public/`                           Static files served directly

  `App.jsx`                           Main application component and
                                      high-level composition

  `main.jsx`                          Entry point that mounts React into
                                      the HTML page

  `.env`                              Local environment variables

  `package.json`                      Project dependencies and scripts
  -----------------------------------------------------------------------

### 3. Components vs pages

A **component** is usually a reusable part of the interface.

Examples: `MovieCard.jsx`, `SearchBar.jsx`, `Navbar.jsx`.

A **page** represents a complete screen, often connected to a route.

Examples: `HomePage.jsx`, `FavouritesPage.jsx`, `MovieDetailsPage.jsx`.

A page can combine multiple components:

``` jsx
import SearchBar from "../components/SearchBar";
import MovieList from "../components/MovieList";

function HomePage() {
    return (
        <main>
            <h1>Movie Explorer</h1>
            <SearchBar />
            <MovieList />
        </main>
    );
}

export default HomePage;
```

This is a structural example. Your actual components may require props
and state.

### 4. Why separate API logic?

Keep API communication out of large UI components where possible.

-   `api.js` contains reusable request logic.
-   `movieApi.js` contains movie-specific API functions.
-   `MovieList.jsx` focuses on displaying movie results.

This separation makes code easier to maintain and test.

### 5. Avoid over-organising

Do not create folders just to make the project look advanced. A small
app can have a simple structure. Add organisation as the project grows.

------------------------------------------------------------------------

## Part 2 --- Deploy your React app to Vercel

Deployment means publishing your application so people can access it
through a public URL.

### 1. Prepare the project

Before deploying:

1.  Make sure the app runs locally.
2.  Fix errors.
3.  Check that images and routes work.
4.  Make sure your latest code is committed.
5.  Confirm that the production build works.

Run:

``` bash
npm run build
```

Vite normally creates a `dist/` folder after a successful build.

To preview the production build locally:

``` bash
npm run preview
```

### 2. Push the project to GitHub

If your project is already connected to GitHub:

``` bash
git add .
git commit -m "Day 207: Prepare React app for deployment"
git push
```

If Git is not set up yet, initialise it:

``` bash
git init
git add .
git commit -m "Initial React app"
```

Then create a GitHub repository and follow GitHub's instructions to add
its remote and push the code.

### 3. Protect environment variables

Do not commit your real `.env` file or API keys. Check that `.env` is
included in `.gitignore`.

Example `.gitignore` entries:

``` gitignore
node_modules
dist
.env
.env.*
!.env.example
```

You can create `.env.example` with placeholder values:

``` env
VITE_OMDB_API_KEY=your_api_key_here
```

**Important:** Variables beginning with `VITE_` are included in
client-side code and can be seen by users. Do not put private server
secrets in them. An API key used in a frontend app is not secret; use a
backend to protect sensitive credentials.

### 4. Deploy using Vercel

1.  Open [Vercel](https://vercel.com/).
2.  Sign in using GitHub.
3.  Select **Add New → Project**.
4.  Import your React project's GitHub repository.
5.  Check the project settings.

For a standard Vite React app, use:

  Setting            Value
  ------------------ -----------------
  Framework preset   Vite
  Build command      `npm run build`
  Output directory   `dist`
  Install command    `npm install`

6.  If your app needs environment variables, add them in the Vercel
    project's **Environment Variables** settings.
7.  Add the variable name and value, for example `VITE_OMDB_API_KEY`.
8.  Select **Deploy**.
9.  Wait for the deployment to finish.
10. Open the Vercel URL and test your app.

Your local `.env` file is not automatically uploaded to Vercel.

### 5. Environment variables on Vercel

In the Vercel dashboard, open:

**Project → Settings → Environment Variables**

Add the required variable name and value. After changing an environment
variable, trigger a new deployment so the new value is included in the
build.

Remember: a `VITE_` variable is public in the browser. Never use it for
private credentials.

### 6. Test the deployed app

-   [ ] The public Vercel URL opens.
-   [ ] The home page loads without errors.
-   [ ] Movie search works.
-   [ ] Movie posters load.
-   [ ] Detail pages work, if your app has them.
-   [ ] Favourites work, if your app has them.
-   [ ] Refreshing a nested route works.
-   [ ] No missing environment-variable errors appear.
-   [ ] The browser console has no unexpected errors.

### 7. React Router note

If your app uses React Router and refreshing a nested URL returns a 404
on Vercel, add `vercel.json` in the project root:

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

This rewrite lets the client-side router handle the route. Add it only
if your app needs this single-page-app fallback.

------------------------------------------------------------------------

## Part 3 --- GitHub commit

After deploying and testing:

``` bash
git add .
git commit -m "Day 207: Organise React structure and deploy to Vercel"
git push
```

If Vercel is connected to your GitHub repository, pushing a new commit
will normally trigger another deployment automatically.

## Day 207 completion checklist

### React folder structure

-   [ ] I understand the purpose of `components/`.
-   [ ] I understand the purpose of `pages/`.
-   [ ] I understand the purpose of `services/`.
-   [ ] I understand the purpose of `hooks/` and `context/`.
-   [ ] I can explain the difference between `App.jsx` and `main.jsx`.
-   [ ] I organised only the folders my project needs.

### Vercel deployment

-   [ ] `npm run build` succeeds locally.
-   [ ] My project is pushed to GitHub.
-   [ ] My `.env` file is not committed.
-   [ ] I imported my repository into Vercel.
-   [ ] I configured the build command and output directory.
-   [ ] I added required environment variables in Vercel.
-   [ ] My app is live at its Vercel URL.
-   [ ] I tested the deployed app.
-   [ ] I committed and pushed the final changes.

## Check your understanding

Try answering without looking at the notes:

1.  What is the difference between a component and a page?
2.  Why do we keep API functions inside `services/`?
3.  What is the responsibility of `main.jsx`?
4.  What does `npm run build` do?
5.  Why does Vite create a `dist/` folder?
6.  What is deployment?
7.  Why configure environment variables separately in Vercel?
8.  Why should `.env` usually be added to `.gitignore`?

## Today's main takeaway

A good React folder structure keeps related code organised and makes an
application easier to maintain. Deployment publishes your local
application online so other people can use it.

**Day 207 goal:** Understand where your React code belongs, deploy your
app successfully, test the live URL, and push your final changes to
GitHub.
