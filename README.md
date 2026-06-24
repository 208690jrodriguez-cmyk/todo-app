# To-Do List Application 📝

A fully functional to-do list application with **local storage persistence**, built with vanilla JavaScript, HTML5, and CSS3.

## Features ✨

### Core Functionality
- ✅ **Add Tasks** - Easily add new tasks with input validation
- ✅ **Delete Tasks** - Remove individual tasks
- ✅ **Mark Complete** - Check off completed tasks with visual feedback
- ✅ **Edit Tasks** - Modify existing task text
- ✅ **Task Filtering** - View All, Active, or Completed tasks
- ✅ **Clear Actions** - Clear completed tasks or all tasks at once

### Local Storage Features
- 💾 **Automatic Saving** - Tasks are automatically saved to browser's local storage
- 🔄 **Persistence** - Tasks survive page refreshes and browser restarts
- 📊 **Data Management** - Store tasks with timestamps and completion status
- 🛡️ **Error Handling** - Graceful handling of storage errors
- 🧹 **Clear Storage** - Options to clear completed or all tasks

### User Interface
- 🎨 **Modern Design** - Clean, gradient-based UI
- 📱 **Responsive** - Works perfectly on desktop and mobile
- ⌨️ **Keyboard Support** - Press Enter to add tasks
- 📊 **Live Statistics** - View total, active, and completed task counts
- 🎯 **Visual Feedback** - Completed tasks show with strikethrough

## How to Use

### Getting Started
1. **Open the app** - Open `index.html` in your web browser
2. **Add a task** - Type in the input field and click "Add Task" or press Enter
3. **Manage tasks** - Check, edit, or delete tasks as needed
4. **Filter tasks** - Click the filter buttons to view specific task categories

### Task Management
| Action | How |
|--------|-----|
| **Add Task** | Type in input field + Click "Add Task" or Press Enter |
| **Complete Task** | Click the checkbox next to the task |
| **Edit Task** | Click "Edit" button and enter new text |
| **Delete Task** | Click "Delete" button to remove task |
| **Filter Tasks** | Click "All", "Active", or "Completed" buttons |
| **Clear Completed** | Click "Clear Completed" to remove done tasks |
| **Clear All** | Click "Clear All" to delete everything |

## Local Storage Implementation 💾

### How It Works

The app uses the **Web Storage API** with JSON serialization:

```javascript
// Saving tasks
localStorage.setItem('todoTasks', JSON.stringify(tasks));

// Loading tasks
const stored = localStorage.getItem('todoTasks');
tasks = JSON.parse(stored);

// Removing tasks
localStorage.removeItem('todoTasks');
```

### Data Structure

Each task is stored as an object:

```javascript
{
    id: 1234567890,           // Unique timestamp-based ID
    text: "Buy groceries",    // Task description
    completed: false,         // Completion status
    createdAt: "6/24/2026..."  // Creation timestamp
}
```

### Storage Details
- **Storage Key**: `todoTasks`
- **Storage Type**: JSON array of task objects
- **Max Size**: ~5-10MB per domain (browser dependent)
- **Persistence**: Until user clears browser data

### Check Your Data
Open browser DevTools (F12) and run:
```javascript
// View all tasks
console.log(JSON.parse(localStorage.getItem('todoTasks')));

// Check storage size
alert(localStorage.getItem('todoTasks').length + ' characters');
```

## Project Structure

```
todo-app/
├── index.html      # HTML structure with semantic markup
├── style.css       # Complete styling (mobile responsive)
├── script.js       # JavaScript with local storage logic
└── README.md       # This file
```

## Technical Details

### JavaScript Functions

**Local Storage:**
- `saveTasks()` - Saves tasks array to localStorage
- `loadTasks()` - Retrieves tasks from localStorage on app start
- `clearAllTasks()` - Removes all data from localStorage

**Task Management:**
- `addTask()` - Creates new task object and saves to storage
- `deleteTask(id)` - Removes task by ID and updates storage
- `toggleTask(id)` - Marks task complete/incomplete
- `editTask(id)` - Modifies task text via prompt dialog
- `clearCompleted()` - Removes all completed tasks

**UI & Filtering:**
- `getFilteredTasks()` - Returns tasks based on current filter
- `render()` - Renders tasks to DOM
- `updateStats()` - Updates task counters
- `escapeHtml()` - Prevents XSS attacks

### Browser Compatibility
- ✅ Chrome/Edge 4+
- ✅ Firefox 3.5+
- ✅ Safari 4+
- ✅ Opera 10.5+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

### Performance
- ⚡ Instant rendering
- 💨 Efficient DOM updates
- 🚀 Minimal localStorage operations
- 📦 Lightweight (< 10KB total)

## Future Enhancements 🚀

- [ ] Due dates for tasks
- [ ] Priority levels (High, Medium, Low)
- [ ] Categories/Tags
- [ ] Task descriptions and notes
- [ ] Recurring tasks
- [ ] Dark mode toggle
- [ ] Export/Import tasks (JSON/CSV)
- [ ] Cloud sync (Firebase/AWS)
- [ ] Multiple lists/projects
- [ ] Notifications/Reminders
- [ ] Undo/Redo functionality
- [ ] Collaborative lists (shared with others)

## Tips & Tricks 💡

1. **Keyboard Shortcuts**: Press Enter instead of clicking "Add Task"
2. **Quick Delete**: Delete all completed tasks with one click
3. **Filter by Status**: Switch between views without losing data
4. **Browser Storage**: Check DevTools → Application → Local Storage
5. **Data Backup**: Your data is stored locally - it's safe!

## Troubleshooting 🔧

**Q: My tasks disappeared!**
- A: Check if you cleared your browser cache/data. Tasks are stored in browser local storage.

**Q: Can I access tasks on another device?**
- A: Local storage is device-specific. Consider using cloud sync for multi-device access.

**Q: How much can I store?**
- A: Most browsers allow ~5-10MB of local storage per domain.

**Q: Can I export my tasks?**
- A: Open DevTools, copy the output of `localStorage.getItem('todoTasks')`, and save to a .json file.

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Flexbox, gradients, animations, media queries
- **JavaScript ES6** - Arrow functions, template literals, array methods
- **Web Storage API** - localStorage for data persistence
- **DOM API** - Dynamic element manipulation

## License

Free to use for personal and learning projects!

## Credits

Created as a learning project to demonstrate:
- Local storage implementation
- JavaScript DOM manipulation
- CSS3 styling and responsiveness
- User interaction handling

---

**Happy task tracking! 🎯📝**

For questions or issues, check the GitHub repository: [@208690jrodriguez-cmyk/todo-app](https://github.com/208690jrodriguez-cmyk/todo-app)
