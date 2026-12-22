# CRUD Shopping List

A simple and interactive shopping list application built using HTML, CSS, and JavaScript. It allows users to manage shopping items through basic CRUD operations.

## Features

- Add new shopping items.
- Edit existing item names.
- Mark items as completed.
- Filter items by All, Completed, and Incomplete.
- Delete individual items.
- Clear all items or only completed items.
- Automatically save items using browser localStorage.
- Simple and responsive user interface.

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla)
- Remix Icons
- Google Fonts (Poppins)

## Getting Started

### Prerequisites

- A modern web browser.
- Visual Studio Code (optional).

### Installation

Clone the repository:

```bash
git clone https://github.com/sandeshkhatribct35/Crudapp.git
```

Navigate to the project directory:

```bash
cd Crudapp
```

### Run the Application

Open `index.html` directly in your browser.

Alternatively, use the Live Server extension in Visual Studio Code.

## Project Structure

```text
Crudapp/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Data Storage

The application uses browser `localStorage` to save shopping list items.

Items remain saved even after refreshing the browser. However, the data is stored locally on the user's browser and is not synchronized across different devices.

## Future Improvements

- Implement drag-and-drop item reordering.
- Add a search feature.
- Add confirmation before clearing all items.
- Introduce backend integration for persistent cloud storage.

## License

No license has been specified yet.
