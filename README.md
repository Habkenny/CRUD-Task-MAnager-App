# Task Manager - Full CRUD React Application

A modern, feature-rich task management application built with React and Vite, featuring full CRUD operations and local storage persistence.

## 🚀 Features

- **Create** - Add new tasks with title, description, priority, and category
- **Read** - View all tasks with detailed information
- **Update** - Edit existing tasks
- **Delete** - Remove tasks with confirmation
- **Local Storage** - All tasks persist in browser's local storage
- **Task Completion** - Toggle task completion status
- **Priority Levels** - Low, Medium, High priority indicators
- **Categories** - Organize tasks by General, Work, Personal, Shopping, Health
- **Advanced Search** - Search tasks by title or description
- **Smart Filtering** - Filter by status (All/Pending/Completed), category, and priority
- **Flexible Sorting** - Sort by newest, oldest, priority, or alphabetically
- **Bulk Actions** - Clear all completed tasks at once
- **Export/Import** - Backup and restore tasks via JSON files
- **Statistics Dashboard** - View total, completed, pending, and filtered task counts
- **Character Counter** - Track title (100 chars) and description (500 chars) length
- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI** - Beautiful gradient background with smooth animations
- **Empty State Handling** - Helpful messages for empty states and filtered results

## 📦 Installation

1. Install dependencies:

```bash
npm install
```

2. Start the development server:

```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

## 🛠️ Built With

- **React 18** - UI library
- **Vite** - Build tool and dev server
- **CSS3** - Styling with modern features
- **LocalStorage API** - Data persistence

## 📱 Usage

### Adding a Task

1. Fill in the task title (required, max 100 characters)
2. Optionally add a description (max 500 characters)
3. Select priority level (Low, Medium, High)
4. Choose a category
5. Click "Add Task"

### Searching and Filtering

1. **Search**: Type in the search box to filter by title or description
2. **Status Filter**: Click All/Pending/Completed to filter by status
3. **Category Filter**: Select a category from the dropdown
4. **Priority Filter**: Select a priority level from the dropdown
5. **Sort**: Choose how to sort tasks (newest, oldest, priority, or alphabetically)

### Editing a Task

1. Click the edit (✏️) button on any task
2. Modify the task details in the form
3. Click "Update Task" to save changes
4. Click "Cancel" to abort editing

### Completing a Task

- Click the checkbox next to any task to toggle its completion status
- Completed tasks will be styled differently (strikethrough text, reduced opacity)

### Deleting Tasks

1. **Single Task**: Click the delete (🗑️) button on any task
2. **Bulk Delete**: Click "Clear Completed" to remove all completed tasks at once
3. Confirm the deletion in the popup dialog

### Export and Import

- **Export**: Click the "Export" button to download all tasks as a JSON file
- **Import**: Click the "Import" button and select a previously exported JSON file
- Great for backing up your tasks or transferring between devices

## 🎨 Features Details

### Task Properties

Each task includes:

- Title (required, max 100 characters)
- Description (optional, max 500 characters)
- Priority (Low/Medium/High)
- Category (General/Work/Personal/Shopping/Health)
- Completion status
- Created timestamp
- Updated timestamp (when edited)

### Advanced Search & Filters

- **Real-time Search**: Instantly filter tasks by title or description
- **Status Filters**: View All, only Pending, or only Completed tasks
- **Category Filters**: Filter by specific categories
- **Priority Filters**: Show tasks by priority level
- **Multiple Sorting Options**: Sort by newest, oldest, priority, or alphabetically
- **Visual Indicators**: Active filters highlighted, filtered count displayed

### Statistics Dashboard

Real-time statistics showing:

- Total number of tasks
- Number of completed tasks
- Number of pending tasks
- Number of filtered results (when filters are active)

### Bulk Operations

- **Clear Completed**: Remove all completed tasks with one click
- **Export Tasks**: Download all tasks as a JSON backup file
- **Import Tasks**: Restore tasks from a JSON file

### Local Storage

- All tasks are automatically saved to browser's local storage
- Tasks persist across browser sessions
- No backend or database required

## 📂 Project Structure

```
CRUD-App/
├── public/
├── src/
│   ├── components/
│   │   ├── TaskForm.jsx      # Form component for add/edit
│   │   ├── TaskList.jsx      # List component to display tasks
│   │   └── FilterControls.jsx # Search, filter, and sort controls
│   ├── App.jsx               # Main application component
│   ├── App.css               # Application styles
│   ├── index.css             # Global styles
│   └── main.jsx              # Application entry point
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## 🎯 Key Functionalities

### CRUD Operations

- **Create**: `addTask()` - Adds new task with unique ID and timestamp
- **Read**: Tasks displayed in `TaskList` component with search/filter/sort
- **Update**: `updateTask()` - Updates existing task and adds update timestamp
- **Delete**: `deleteTask()` - Removes task with confirmation
- **Bulk Delete**: `clearCompleted()` - Removes all completed tasks

### Advanced Features

- **Search**: Real-time filtering by title or description
- **Filters**: Status, category, and priority filters
- **Sorting**: Multiple sort options (date, priority, alphabetical)
- **Export**: `exportTasks()` - Downloads tasks as JSON file
- **Import**: `importTasks()` - Restores tasks from JSON file

### State Management

- Uses React's `useState` hook for state management
- `useEffect` hooks for local storage synchronization
- Automatic save on every state change
- Efficient filtering and sorting algorithms

### Data Persistence

- Tasks are saved to `localStorage` on every change
- Tasks are loaded from `localStorage` on app initialization
- Data survives page refreshes and browser restarts

## 🌈 Styling Features

- Modern gradient background
- Card-based UI design with smooth shadows
- Hover effects and smooth transitions
- Slide-in animations for task items
- Priority-based color coding (red/yellow/green)
- Category badges with emojis
- Responsive grid layouts
- Mobile-friendly design with touch-optimized controls
- Visual feedback for active filters
- Character count indicators
- Loading and empty state handling

## 🔧 Development

Build for production:

```bash
npm run build
```

Preview production build:

```bash
npm run preview
```

## 📄 License

This project is open source and available for personal and educational use.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements.

## 📞 Support

For issues or questions, please open an issue in the repository.

---

**Enjoy managing your tasks efficiently! 📝✨**
# CRUD-Task-MAnager-App
