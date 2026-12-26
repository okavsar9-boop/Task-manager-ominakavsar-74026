# Task Manager

**Ominakavsar Abduganieva · Student ID 74026**

A universe-themed task manager in a single HTML file (HTML, CSS and JavaScript, no libraries).

## Requirements covered

| Requirement | How |
|---|---|
| Text input for a task title | Input at the top of the list |
| "Add Task" button | Button next to the input (Enter also works) |
| List of all saved tasks | Shown under the input |
| Persistent storage | `localStorage` |
| Tasks remain after refresh and restart | Saved on every change, loaded when the page opens |

Extra: edit, mark as done, delete, and animated planets for unfinished tasks.

## How to run

Download `index.html` and open it in a web browser. Nothing to install.

## How it works

The tasks are kept in an array. Every change updates the array, saves it with `JSON.stringify`, and redraws the list. On page load the saved text is read back with `JSON.parse`.

Project deployed using GitHub Pages.
