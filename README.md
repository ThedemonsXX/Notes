# Notes App

A simple Notes App built with **HTML, CSS, and JavaScript**.

This project lets the user add notes, delete them, save them in **localStorage**, and load them again after refreshing the page.

---

## Features

* Add a new note
* Delete a note
* Save notes to `localStorage`
* Load saved notes automatically on page reload
* Clear all saved notes
* Each note has a unique `data-id`
* Uses **event delegation** for delete buttons

---

## Technologies Used

* HTML5
* CSS3 (`style.css`)
* JavaScript (DOM + localStorage)

---

## How It Works

### Add Note

When the user writes a note and clicks **Add**:

* a new `<li>` is created
* the note text is inserted
* a **Delete** button is added
* the note gets a unique `data-id`
* the note text is also stored in `data-text`

### Delete Note

When the user clicks **Delete**:

* the app uses event delegation on the `<ul>`
* `closest("li")` finds the correct note
* the selected note is removed
* notes are saved again

### Save Notes

When the user clicks **Save**:

* all notes are read from the DOM
* each note becomes an object like:

```js
{ id: 123456789, text: "My note" }
```

* all note objects are stored in an array
* the array is converted with `JSON.stringify()`
* then saved into `localStorage`

### Load Notes

When the page loads:

* the app reads the saved notes from `localStorage`
* converts them back using `JSON.parse()`
* recreates the `<li>` elements
* adds the Delete button to each one

### Clear Storage

When the user clicks **Clear storage**:

* saved notes are removed from `localStorage`
* all notes are removed from the page

---

## Project Structure

```text
notes-app/
│
├── index.html
├── style.css
└── README.md
```

---

## Concepts Practiced

This project practices important JavaScript DOM concepts:

* `getElementById()`
* `createElement()`
* `appendChild()`
* `removeChild()`
* `closest()`
* `dataset`
* `addEventListener()`
* event delegation
* `localStorage`
* `JSON.stringify()`
* `JSON.parse()`
* `DocumentFragment`

---

## Example Stored Data

Example of what is stored in `localStorage`:

```js
[
  { "id": 1712345678, "text": "Learn DOM" },
  { "id": 1712345689, "text": "Practice localStorage" }
]
```

---

## Possible Improvements

You can improve this project by adding:

* empty input validation
* edit note feature
* completed/done state
* dark mode toggle
* note counter
* search/filter notes
* better animations

---

## How to Run

1. Make sure `index.html` and `style.css` are in the same folder
2. Open `index.html` in your browser
3. Start writing notes

---

## Author

Souhaib
GitHub: ThedemonsXX
