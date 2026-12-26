# Day 209 --- Accessibility in React + Final Polish

**Month 7: React Fundamentals (the Frontend Framework)**\
**Commit 209 of 365**\
**Date:** Saturday, December 26

## Today's tasks

-   **Learn (30 min):** Accessibility in React.
-   **Build & Commit (30 min):** Final polish and commit.

## Part 1 --- Accessibility in React

### 1. What is accessibility?

Accessibility (a11y) means building websites and applications that
people with different abilities can use. Some users rely on keyboards,
screen readers, clear contrast, or reduced motion.

### 2. Semantic HTML

Use HTML elements according to their purpose.

Avoid:

``` jsx
<div onClick={handleSearch}>Search</div>
```

Prefer:

``` jsx
<button onClick={handleSearch}>Search</button>
```

Native buttons support keyboard interaction and are recognised correctly
by assistive technology.

Other useful semantic elements include `header`, `nav`, `main`,
`section`, `article`, and `footer`.

### 3. Accessible form inputs

Every input should have an associated label.

``` jsx
function SearchBar() {
    return (
        <div>
            <label htmlFor="movie-search">Search movies</label>
            <input
                id="movie-search"
                type="text"
                placeholder="Enter movie name"
            />
        </div>
    );
}

export default SearchBar;
```

`htmlFor` connects the label to the input's `id`. A placeholder is not a
replacement for a label.

### 4. Image accessibility

Give meaningful images useful alternative text:

``` jsx
<img
    src={movie.Poster}
    alt={`Movie poster for ${movie.Title}`}
/>
```

For purely decorative images, use `alt=""`.

### 5. ARIA attributes

ARIA means Accessible Rich Internet Applications. ARIA adds
accessibility information when native HTML semantics are not sufficient.

Example toggle button:

``` jsx
function FavouriteButton({ isFavourite, onToggle }) {
    return (
        <button
            type="button"
            aria-pressed={isFavourite}
            onClick={onToggle}
        >
            {isFavourite ? "Remove favourite" : "Add favourite"}
        </button>
    );
}
```

`aria-pressed` communicates the toggle state. An icon-only button should
have an accessible name, for example `aria-label="Close movie details"`.

Prefer native HTML elements and avoid unnecessary ARIA.

### 6. Keyboard accessibility

Users should be able to operate your app without a mouse.

  Key           Typical action
  ------------- --------------------------------------
  Tab           Move to the next interactive element
  Shift + Tab   Move backwards
  Enter         Activate a focused link or button
  Space         Activate a focused button
  Escape        Close many dialogs and popovers

Add visible focus styles:

``` css
button:focus-visible,
input:focus-visible,
a:focus-visible {
    outline: 3px solid #1769e0;
    outline-offset: 3px;
}
```

Do not remove focus outlines without an accessible replacement.

### 7. Loading and error announcements

``` jsx
{loading && (
    <p role="status">Loading movies...</p>
)}

{error && (
    <p role="alert">{error}</p>
)}
```

-   `role="status"` announces informational updates.
-   `role="alert"` announces important messages that need attention.

### 8. Colour contrast

WCAG 2.2 AA minimum contrast ratios:

  Content                                         Minimum contrast
  --------------------------------------------- ------------------
  Normal text                                                4.5:1
  Large text                                                   3:1
  Important graphical controls and indicators                  3:1

Do not communicate information using colour alone. For example, show an
error message as well as using red.

------------------------------------------------------------------------

## Part 2 --- Final polish of your Movie Explorer

Do not rebuild the app. Improve and test what you have already created.

### 1. Review your project structure

A possible structure:

``` text
movie-app/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── SearchBar.jsx
│   │   ├── MovieCard.jsx
│   │   ├── MovieList.jsx
│   │   └── Navbar.jsx
│   ├── pages/
│   │   ├── HomePage.jsx
│   │   ├── MovieDetailsPage.jsx
│   │   └── FavouritesPage.jsx
│   ├── services/
│   │   ├── api.js
│   │   └── movieApi.js
│   ├── context/
│   │   └── FavouritesContext.jsx
│   ├── hooks/
│   │   └── useFetch.js
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── .env
├── .gitignore
├── package.json
└── README.md
```

This is a reference structure. Keep your existing filenames and routing
if they work.

### 2. Final review checklist

**Accessibility** - \[ \] Inputs have associated labels. - \[ \]
Meaningful images have appropriate alt text. - \[ \] Buttons have
descriptive names. - \[ \] Keyboard navigation works. - \[ \] Focus
indicators are visible. - \[ \] Loading and errors are announced. - \[
\] Text and controls have sufficient contrast.

**Functionality** - \[ \] Movie search works. - \[ \] Movie details page
works. - \[ \] Back navigation works. - \[ \] Favourites work. - \[ \]
Favourites persist after refresh. - \[ \] Filters work. - \[ \] Dark
mode works.

**Quality** - \[ \] No unnecessary console errors. - \[ \] No broken
images. - \[ \] Responsive layout works. - \[ \] Unused code is
removed. - \[ \] README is updated. - \[ \] Production build succeeds.

### 3. Test the production build

In your VS Code terminal:

``` bash
npm run build
```

If successful, Vite creates the `dist` folder.

Preview the production build:

``` bash
npm run preview
```

Open the URL shown in the terminal and test the production version.

### 4. Commit your final work

Check your changes:

``` bash
git status
```

Then commit and push:

``` bash
git add .
git commit -m "Day 209: Final polish and accessibility improvements"
git push
```

Do not commit your `.env` file or private credentials.

------------------------------------------------------------------------

## Part 3 --- Check your understanding

Try answering without looking at the notes:

1.  What does accessibility mean in web development?
2.  Why is semantic HTML important?
3.  Why do form inputs need labels?
4.  What does alternative text do?
5.  What are ARIA attributes?
6.  Why does keyboard navigation matter?
7.  What does `:focus-visible` do?
8.  What is the difference between `role="status"` and `role="alert"`?
9.  Why do we check colour contrast ratios?
10. Why should you test a production build before considering a project
    finished?

## Day 209 completion checklist

-   [ ] I understand the meaning of accessibility.
-   [ ] I can explain semantic HTML.
-   [ ] I checked form labels and image alt text.
-   [ ] I checked keyboard navigation.
-   [ ] I verified visible focus indicators.
-   [ ] I checked loading and error announcements.
-   [ ] I checked colour contrast.
-   [ ] I tested the Movie Explorer features.
-   [ ] I checked the responsive layout.
-   [ ] `npm run build` succeeds.
-   [ ] I updated my README if necessary.
-   [ ] I committed and pushed my changes.

## Today's main takeaway

Accessibility makes an application usable by more people. Use semantic
HTML, meaningful labels, appropriate alternative text, keyboard-friendly
controls, visible focus indicators, and clear status messages.

**Day 209 goal:** Finish your React project with a careful accessibility
and quality review, test the production build, and push a clean final
commit to GitHub.
