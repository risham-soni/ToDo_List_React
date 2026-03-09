# React To-Do List Application

A simple and interactive To-Do List web application built using **React** and **Vite**. This project allows users to manage their daily tasks efficiently with a clean and intuitive interface.

## 🚀 Features

- **Add New Tasks:** Easily add new tasks to your to-do list.
- **Delete Tasks:** Remove individual tasks when they are no longer needed.
- **Mark as Done:** Cross out specific tasks once they are completed.
- **Mark All as Done:** A convenient button to mark every task in the list as completed at once.
- **Unique IDs:** Uses the `uuid` library to ensure every task has a unique identifier for reliable rendering and deletion.
- **Dynamic State:** Built entirely with React functional components and the `useState` hook.

## 🛠️ Technology Stack

- **React 19** - Frontend library for building user interfaces.
- **Vite** - Next-generation frontend tooling for fast builds and hot module replacement.
- **JavaScript (ES6+)** - Core programming language.
- **CSS** - For custom styling.
- **uuid** - For generating unique task identifiers.

## 📂 Project Structure

- `src/App.jsx` - The main application container.
- `src/TodoList.jsx` - The core component handling all the to-do list logic and rendering.
- `src/index.css` & `src/App.css` - Stylesheets for the application.

## 💻 Getting Started

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Installation

1. Open your terminal in the project directory.
2. Install the necessary dependencies:
   ```bash
   npm install
   ```

### Running the App Locally

To start the development server, run:
```bash
npm run dev
```
Then, open the provided local URL (usually `http://localhost:5173`) in your web browser.

## 🤝 Contributing

Feel free to fork this repository and add your own features like:
- Local Storage support to save tasks after refreshing.
- Task editing capabilities.
- Categorizing tasks.
- A Dark Mode UI.
