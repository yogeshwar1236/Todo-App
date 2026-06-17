# Todo List App

A modern, responsive todo list application built with React and Vite. Manage your daily tasks efficiently with persistent storage and a clean, intuitive user interface.

## Features

- ✅ **Add Todos** - Create new tasks with ease
- ✏️ **Edit Todos** - Update existing tasks
- 🗑️ **Delete Todos** - Remove completed or unwanted tasks
- ✔️ **Toggle Complete** - Mark tasks as completed or incomplete
- 💾 **Persistent Storage** - Your todos are saved in browser localStorage
- 📱 **Responsive Design** - Works seamlessly on desktop and mobile devices
- 🎨 **Modern UI** - Clean and intuitive interface with Tailwind CSS

## Tech Stack

- **React 19** - UI library for building interactive components
- **Vite** - Lightning-fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Context API** - State management solution
- **localStorage** - Browser-based data persistence

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository or navigate to the project directory:
   ```bash
   cd ToDoList
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and navigate to `http://localhost:5173` (or the URL shown in your terminal)

## Available Scripts

- `npm run dev` - Start the development server with hot module reloading (HMR)
- `npm run build` - Build the project for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint to check code quality

## Project Structure

```
ToDoList/
├── src/
│   ├── assets/
│   │   └── components/
│   │       ├── TodoForm.jsx     # Form for adding new todos
│   │       ├── TodoItem.jsx     # Individual todo item component
│   │       └── index.js
│   ├── Context/
│   │   ├── TodoContext.js       # Context API setup
│   │   └── index.js
│   ├── App.jsx                  # Main app component
│   ├── App.css                  # App styling
│   ├── index.css                # Global styles
│   └── main.jsx                 # App entry point
├── public/                      # Static assets
├── package.json                 # Project dependencies
├── vite.config.js              # Vite configuration
├── eslint.config.js            # ESLint configuration
└── README.md                    # This file
```

## How to Use

1. **Add a Todo**: Type your task in the input field and click "Add" or press Enter
2. **Complete a Todo**: Click the checkbox next to a todo to mark it as complete
3. **Edit a Todo**: Click the edit button to modify an existing task
4. **Delete a Todo**: Click the delete button to remove a task

Your todos are automatically saved to your browser's localStorage, so they'll persist even after you close the application.

## Component Overview

### App.jsx
The main component that manages the todo state and provides context to child components. Handles:
- Adding new todos
- Updating existing todos
- Deleting todos
- Toggling completion status
- localStorage synchronization

### TodoForm.jsx
Form component for creating new todos. Collects user input and passes it to the parent component.

### TodoItem.jsx
Individual todo item component. Displays a single todo with options to edit, delete, and toggle completion.

### TodoContext.js
Context setup for managing global todo state across components using React Context API.

## Browser Compatibility

Works on all modern browsers that support:
- React 19
- ES6+ JavaScript
- localStorage API

## Performance

- Fast build times with Vite
- Hot Module Replacement (HMR) for instant updates during development
- Optimized bundle size for production builds
- Efficient state management with Context API

## Future Enhancements

- [ ] Add categories or tags for todos
- [ ] Implement priority levels
- [ ] Add due dates and reminders
- [ ] Implement todo search and filtering
- [ ] Add dark/light theme toggle
- [ ] Export todos to CSV

## License

This project is open source and available for personal use.

## Contributing

Contributions are welcome! Feel free to fork the repository and submit pull requests with improvements.
# Todo-App
