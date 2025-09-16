# Todo App

A modern, responsive todo application built with vanilla HTML, CSS, and JavaScript.

## Features

✅ **Core Functionality**
- Add new tasks
- Mark tasks as complete/incomplete
- Delete individual tasks
- Filter tasks (All, Active, Completed)
- Clear completed tasks
- Clear all tasks

✅ **User Experience**
- Responsive design for mobile and desktop
- Beautiful gradient UI design
- Smooth animations and transitions
- Local storage persistence
- Task statistics display
- Timestamp for each task
- Keyboard shortcuts
- Input validation and user feedback

✅ **Technical Features**
- Object-oriented JavaScript architecture
- Local storage for data persistence
- XSS protection with HTML escaping
- Confirmation dialogs for destructive actions
- Accessibility considerations

## How to Use

1. **Adding Tasks**: Type your task in the input field and click "Add Task" or press Enter
2. **Completing Tasks**: Click the circle checkbox next to a task to mark it complete
3. **Filtering**: Use the filter buttons to view All, Active, or Completed tasks
4. **Deleting**: Click the × button to delete individual tasks
5. **Bulk Actions**: Use "Clear Completed" or "Clear All" buttons for bulk operations

## Keyboard Shortcuts

- `Enter` - Add new task (when input is focused)
- `Ctrl/Cmd + Enter` - Focus input field
- `Escape` - Clear input and lose focus

## File Structure

```
todo-app/
├── index.html      # Main HTML structure
├── styles.css      # CSS styling and animations
├── script.js       # JavaScript functionality
└── README.md       # Documentation
```

## Browser Compatibility

- Chrome/Edge 60+
- Firefox 55+
- Safari 12+
- Modern mobile browsers

## Data Storage

The app uses localStorage to persist your tasks between browser sessions. Your data stays on your device and is not sent to any server.

## Getting Started

1. Open `index.html` in any modern web browser
2. Start adding your tasks!

No installation or build process required - just open and use!