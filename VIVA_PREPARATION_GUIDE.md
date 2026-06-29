# Habit Tracker - Complete Viva Preparation Guide

## 📚 Table of Contents
1. [Project Overview](#project-overview)
2. [Technology Stack Explained](#technology-stack-explained)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Data Flow & Application Lifecycle](#data-flow--application-lifecycle)
5. [Component Deep Dive](#component-deep-dive)
6. [API Integration & Backend](#api-integration--backend)
7. [Key Concepts & Features](#key-concepts--features)
8. [Common Viva Questions (Basic to Advanced)](#common-viva-questions-basic-to-advanced)
9. [How to Run the Project](#how-to-run-the-project)

---

## Project Overview

### What is this Project?
This is a **Habit Tracker Application** - a full-stack web application that helps users:
- Create and manage daily habits
- Track progress with streaks
- Monitor completion dates
- Set targets and view statistics

### Project Type
- **Full-Stack Development (FSD)** Project
- **Frontend**: React.js (Modern JavaScript library for building user interfaces)
- **Backend**: JSON Server (Mock REST API using JSON file)

---

## Technology Stack Explained

### Frontend Technologies

#### 1. **React** (^18.2.0)
- **What is it?** A JavaScript library for building user interfaces
- **Why React?** 
  - Component-based architecture (reusable UI pieces)
  - Virtual DOM (fast updates)
  - Large ecosystem and community
- **Key Features Used:**
  - Functional Components
  - Hooks (useState, useEffect)
  - JSX (JavaScript XML for writing HTML-like syntax)

#### 2. **Vite** (^5.0.8)
- **What is it?** A build tool and development server
- **Why Vite?**
  - Very fast development server
  - Quick hot module replacement (HMR)
  - Optimized production builds
- **What it does:**
  - Starts development server
  - Compiles React code
  - Bundles files for production

#### 3. **React Router DOM** (^6.20.0)
- **What is it?** Library for navigation/routing in React apps
- **Why needed?** Enables multiple pages without page refreshes (SPA - Single Page Application)
- **Routes in this project:**
  - `/` - Home page (list all habits)
  - `/add` - Add new habit page
  - `/edit/:id` - Edit existing habit
  - `/details/:id` - View habit details

#### 4. **Axios** (^1.6.2)
- **What is it?** HTTP client library for making API requests
- **Why Axios?** 
  - Easier than native fetch API
  - Automatic JSON data transformation
  - Better error handling
- **Usage:** Makes GET, POST, PUT, DELETE requests to backend

#### 5. **Tailwind CSS** (^3.3.6)
- **What is it?** Utility-first CSS framework
- **Why Tailwind?**
  - Rapid UI development
  - No custom CSS files needed
  - Responsive design built-in
- **Example:** `bg-indigo-600 text-white px-4 py-2` (background, text color, padding)

#### 6. **React Toastify** (^9.1.3)
- **What is it?** Notification/toast message library
- **Usage:** Shows success/error messages to users

#### 7. **Lucide React** (^0.263.1)
- **What is it?** Icon library for React
- **Usage:** Provides icons like TrendingUp, Plus, Edit2, etc.

### Backend Technologies

#### 1. **JSON Server**
- **What is it?** A fake REST API server using JSON file
- **How it works:**
  - Reads from `db.json` file
  - Creates REST endpoints automatically
  - Runs on `http://localhost:3001`
- **Endpoints created:**
  - `GET /habits` - Get all habits
  - `GET /habits/:id` - Get single habit
  - `POST /habits` - Create habit
  - `PUT /habits/:id` - Update habit
  - `DELETE /habits/:id` - Delete habit

---

## Project Structure & Architecture

### Folder Structure Explained

```
FSD PROJECT/
│
├── backend/
│   └── db.json          # Database file (stores all habits data)
│
└── frontend/
    ├── index.html       # Entry HTML file
    ├── package.json     # Project dependencies and scripts
    ├── vite.config.js   # Vite configuration
    ├── tailwind.config.js # Tailwind CSS configuration
    │
    └── src/             # Source code directory
        ├── main.jsx     # Application entry point
        ├── App.jsx      # Main app component (routing setup)
        ├── index.css    # Global styles
        │
        ├── components/  # Reusable UI components
        │   ├── Navigation.jsx    # Top navigation bar
        │   ├── HabitCard.jsx     # Card showing single habit
        │   └── HabitForm.jsx     # Form for add/edit habit
        │
        ├── pages/       # Page components (routes)
        │   ├── HomePage.jsx          # List all habits
        │   ├── AddHabitPage.jsx      # Create new habit
        │   ├── EditHabitPage.jsx     # Edit existing habit
        │   └── HabitDetailsPage.jsx  # View habit details
        │
        └── services/    # API service layer
            └── api.js   # All API calls to backend
```

### Architecture Flow

```
User Interaction
       ↓
React Components (UI)
       ↓
API Service Layer (api.js)
       ↓
HTTP Requests (Axios)
       ↓
Backend Server (JSON Server)
       ↓
Database (db.json)
       ↓
Response Back to Frontend
       ↓
State Update (useState)
       ↓
UI Re-renders
```

---

## Data Flow & Application Lifecycle

### 1. Application Startup Flow

```
1. User opens browser → index.html loads
       ↓
2. main.jsx executes
       ↓
3. React renders <App /> component
       ↓
4. App.jsx sets up Router and Routes
       ↓
5. Navigation component shows on all pages
       ↓
6. HomePage loads by default (path="/")
       ↓
7. HomePage fetches habits from API
       ↓
8. Habits displayed as cards
```

### 2. Creating a Habit Flow

```
1. User clicks "Add Habit" button
       ↓
2. Navigate to /add route
       ↓
3. AddHabitPage renders HabitForm
       ↓
4. User fills form (name, category, frequency, target)
       ↓
5. User clicks "Create Habit"
       ↓
6. handleSubmit called
       ↓
7. habitAPI.createHabit() sends POST request
       ↓
8. Backend adds habit to db.json
       ↓
9. Success toast shown
       ↓
10. Navigate back to home page
       ↓
11. HomePage fetches updated habits list
```

### 3. Marking Habit as Done Flow

```
1. User clicks "Mark Done" on HabitCard
       ↓
2. handleMarkDone() called in HomePage
       ↓
3. Check if already completed today
       ↓
4. habitAPI.markHabitDone() called
       ↓
5. API calculates:
   - Adds today's date to completionDates
   - Increments currentStreak
   - Updates lastCompleted date
       ↓
6. PUT request to backend
       ↓
7. db.json updated
       ↓
8. Success toast shown
       ↓
9. fetchHabits() refreshes the list
       ↓
10. UI updates with new streak count
```

### 4. Editing a Habit Flow

```
1. User clicks Edit button on HabitCard
       ↓
2. Navigate to /edit/:id route
       ↓
3. EditHabitPage loads
       ↓
4. useEffect fetches habit data by ID
       ↓
5. HabitForm receives initialData
       ↓
6. Form pre-filled with existing values
       ↓
7. User modifies fields
       ↓
8. handleSubmit called
       ↓
9. habitAPI.updateHabit() sends PUT request
       ↓
10. Backend updates db.json
       ↓
11. Navigate to home
       ↓
12. Updated habit appears in list
```

---

## Component Deep Dive

### 1. **main.jsx** - Application Entry Point
```jsx
// This is where React app starts
ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

**Key Concepts:**
- `ReactDOM.createRoot()`: Creates React root (React 18 way)
- `document.getElementById('root')`: Finds div in index.html
- `React.StrictMode`: Development mode for catching problems
- Renders `<App />` component into the DOM

**Viva Questions:**
- **Q: What is ReactDOM?**
  - A: It's the library that renders React components into the browser DOM
- **Q: What is StrictMode?**
  - A: Development tool that identifies potential problems (doesn't affect production)

### 2. **App.jsx** - Main Application Component
```jsx
function App() {
  return (
    <Router>
      <div className="min-h-screen bg-gray-50">
        <Navigation />
        <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/add" element={<AddHabitPage />} />
          <Route path="/edit/:id" element={<EditHabitPage />} />
          <Route path="/details/:id" element={<HabitDetailsPage />} />
        </Routes>
        <ToastContainer />
      </div>
    </Router>
  );
}
```

**Key Concepts:**
- `<Router>`: Wraps entire app for routing
- `<Routes>`: Container for all routes
- `<Route>`: Defines URL path and component to show
- `:id`: URL parameter (dynamic route)
- `<Navigation />`: Shows on all pages
- `<ToastContainer />`: Shows notifications

**Viva Questions:**
- **Q: What is BrowserRouter?**
  - A: Router that uses browser history API for navigation
- **Q: What does `:id` mean in route?**
  - A: It's a URL parameter that can be accessed using `useParams()` hook
- **Q: Why Navigation is outside Routes?**
  - A: To show it on all pages consistently

### 3. **Navigation.jsx** - Top Navigation Bar
```jsx
const Navigation = () => {
  return (
    <nav className="bg-gradient-to-r from-indigo-600 to-purple-600">
      <Link to="/">Habit Tracker</Link>
      <Link to="/add">Add Habit</Link>
    </nav>
  );
};
```

**Key Concepts:**
- Functional component (arrow function)
- `<Link>`: React Router component for navigation (no page reload)
- Tailwind classes for styling

**Viva Questions:**
- **Q: Difference between `<Link>` and `<a>` tag?**
  - A: `<Link>` does client-side navigation (faster, no reload), `<a>` reloads entire page
- **Q: What is a functional component?**
  - A: A component defined as a function (modern React way)

### 4. **HomePage.jsx** - Main Page

**State Management:**
```jsx
const [habits, setHabits] = useState([]);  // Stores list of habits
const [loading, setLoading] = useState(true); // Loading state
```

**useEffect Hook:**
```jsx
useEffect(() => {
  fetchHabits();
}, []); // Empty array = runs once on mount
```

**Data Fetching:**
```jsx
const fetchHabits = async () => {
  try {
    const data = await habitAPI.getAllHabits();
    setHabits(data); // Updates state
  } catch (error) {
    toast.error('Failed to fetch habits');
  }
};
```

**Key Concepts:**
- `useState`: Hook to manage component state
- `useEffect`: Hook to run side effects (API calls, subscriptions)
- `async/await`: Modern way to handle promises
- Conditional rendering: `{habits.length === 0 ? ... : ...}`

**Viva Questions:**
- **Q: What is useState?**
  - A: Hook that returns [value, setValue] to manage state in functional components
- **Q: What is useEffect?**
  - A: Hook to perform side effects like API calls when component mounts/updates
- **Q: What does empty array [] mean in useEffect?**
  - A: Effect runs only once when component mounts (componentDidMount equivalent)
- **Q: Why async/await instead of .then()?**
  - A: More readable, cleaner code, easier error handling

### 5. **HabitCard.jsx** - Habit Display Card

**Props:**
```jsx
const HabitCard = ({ habit, onMarkDone, onDelete, isCompletedToday }) => {
```

**Progress Calculation:**
```jsx
const getProgressPercentage = () => {
  return Math.min((habit.currentStreak / habit.targetCount) * 100, 100);
};
```

**Key Concepts:**
- **Props**: Data passed from parent to child component
- **Event Handlers**: Functions passed as props for parent-child communication
- **Conditional Styling**: Dynamic className based on state

**Viva Questions:**
- **Q: What are props?**
  - A: Properties/data passed from parent component to child component (one-way data flow)
- **Q: How do child components communicate with parent?**
  - A: By calling functions passed as props (like `onMarkDone`, `onDelete`)
- **Q: What is `useNavigate`?**
  - A: React Router hook to programmatically navigate to different routes

### 6. **HabitForm.jsx** - Form Component

**Controlled Components:**
```jsx
const [formData, setFormData] = useState({
  name: '',
  category: 'Health',
  frequency: 'Daily',
  targetCount: 30,
});

<input
  value={formData.name}
  onChange={(e) => setFormData({ ...formData, name: e.target.value })}
/>
```

**Key Concepts:**
- **Controlled Component**: Input value controlled by React state
- **Spread Operator (`...`)**: Copies existing object and updates specific property
- **Form Validation**: Checks before submission

**Viva Questions:**
- **Q: What is a controlled component?**
  - A: Input where value is controlled by React state, making React the "single source of truth"
- **Q: Why use spread operator in setState?**
  - A: To keep other properties unchanged while updating one property
- **Q: What is event object `e`?**
  - A: Contains information about the event (like `e.target.value` for input value)

### 7. **api.js** - API Service Layer

**Axios Instance:**
```jsx
const api = axios.create({
  baseURL: 'http://localhost:3001',
  headers: { 'Content-Type': 'application/json' },
});
```

**API Functions:**
```jsx
getAllHabits: async () => {
  const response = await api.get('/habits');
  return response.data;
}
```

**Key Concepts:**
- **Axios Instance**: Configured HTTP client with base URL
- **REST API Methods**: GET (read), POST (create), PUT (update), DELETE (remove)
- **Async Functions**: Return promises

**Viva Questions:**
- **Q: Why create axios instance instead of using axios directly?**
  - A: To configure base URL and headers once, reuse everywhere
- **Q: What is REST API?**
  - A: Architectural style using HTTP methods (GET/POST/PUT/DELETE) for CRUD operations
- **Q: Difference between POST and PUT?**
  - A: POST creates new resource, PUT updates existing resource

---

## API Integration & Backend

### Backend Setup (JSON Server)

**What is JSON Server?**
- A tool that creates a REST API from a JSON file
- Perfect for prototyping and development
- No backend coding needed

**How to Run:**
```bash
# Install json-server globally
npm install -g json-server

# Run the server
json-server --watch backend/db.json --port 3001
```

### API Endpoints

| Method | Endpoint | Description | Request Body |
|--------|----------|-------------|--------------|
| GET | `/habits` | Get all habits | None |
| GET | `/habits/:id` | Get single habit | None |
| POST | `/habits` | Create habit | Habit object |
| PUT | `/habits/:id` | Update habit | Updated habit object |
| DELETE | `/habits/:id` | Delete habit | None |

### Data Structure

**Habit Object:**
```json
{
  "id": "1",
  "name": "Morning Exercise",
  "category": "Health",
  "frequency": "Daily",
  "targetCount": 30,
  "currentStreak": 6,
  "completionDates": ["2024-11-25", "2024-11-26"],
  "lastCompleted": "2024-11-26"
}
```

**Field Explanations:**
- `id`: Unique identifier
- `name`: Habit name
- `category`: Type of habit (Health, Study, Work, etc.)
- `frequency`: How often (Daily, Weekly)
- `targetCount`: Goal number of days
- `currentStreak`: Current consecutive days completed
- `completionDates`: Array of dates when completed
- `lastCompleted`: Most recent completion date

---

## Key Concepts & Features

### 1. **State Management**
- **Local State**: Each component manages its own state using `useState`
- **Lifting State**: Sharing state between components via props
- **State Updates**: Using setter functions triggers re-renders

### 2. **Component Communication**
```
Parent (HomePage)
    ↓ props
Child (HabitCard)
    ↓ callback functions
Parent (HomePage)
```

### 3. **Routing**
- **Client-Side Routing**: No page refreshes
- **Dynamic Routes**: `/edit/:id` - `id` extracted using `useParams()`
- **Navigation**: Using `<Link>` or `useNavigate()` hook

### 4. **Async Operations**
- **Promises**: Async operations return promises
- **async/await**: Modern syntax for handling promises
- **Error Handling**: try-catch blocks for error management

### 5. **Form Handling**
- **Controlled Inputs**: React controls input values
- **Form Validation**: Check before submission
- **Two-way Binding**: Value ↔ State connection

### 6. **Conditional Rendering**
```jsx
{loading ? <Spinner /> : <Content />}
{habits.length === 0 ? <EmptyState /> : <HabitList />}
{isCompletedToday ? 'Done' : 'Mark Done'}
```

### 7. **List Rendering**
```jsx
{habits.map((habit) => (
  <HabitCard key={habit.id} habit={habit} />
))}
```
- `map()`: Transforms array to JSX elements
- `key`: Unique identifier for React's virtual DOM

---

## Common Viva Questions (Basic to Advanced)

### BASIC LEVEL QUESTIONS

#### 1. **What is this project about?**
**Answer:**
"This is a Habit Tracker application - a full-stack web application that helps users create, manage, and track their daily habits. Users can set targets, track streaks, mark completions, and view their progress over time."

#### 2. **What technologies did you use?**
**Answer:**
- **Frontend**: React.js for UI, Vite as build tool, Tailwind CSS for styling
- **Backend**: JSON Server for mock REST API
- **Libraries**: React Router for routing, Axios for API calls, React Toastify for notifications

#### 3. **What is React?**
**Answer:**
"React is a JavaScript library developed by Facebook for building user interfaces. It uses component-based architecture where UI is broken into reusable pieces. React uses Virtual DOM for efficient updates."

#### 4. **What is a component?**
**Answer:**
"A component is a reusable piece of UI code. Like building blocks - you create small components and combine them to build complex interfaces. In this project, HabitCard, HabitForm, and Navigation are all components."

#### 5. **What is JSX?**
**Answer:**
"JSX is JavaScript XML - it allows writing HTML-like syntax in JavaScript. It's not HTML but a syntax extension that React compiles to JavaScript. For example, `<div>Hello</div>` in JSX becomes `React.createElement('div', null, 'Hello')`."

#### 6. **What is state in React?**
**Answer:**
"State is data that can change over time. When state changes, React re-renders the component to show updated UI. In this project, `habits` array is state - when we add/delete a habit, the state updates and UI reflects the change."

#### 7. **What is props?**
**Answer:**
"Props (properties) are data passed from parent component to child component. It's one-way data flow - parent to child. For example, HabitCard receives `habit` data as prop from HomePage."

#### 8. **What is useEffect?**
**Answer:**
"useEffect is a React hook that runs side effects like API calls, after component renders. For example, when HomePage loads, useEffect calls fetchHabits() to load data from backend."

#### 9. **What is routing?**
**Answer:**
"Routing allows navigation between different pages without page refresh (Single Page Application). React Router handles this - when URL changes, different component renders. We have routes like /, /add, /edit/:id."

#### 10. **How does the app fetch data?**
**Answer:**
"Using Axios library, we make HTTP requests to backend API. For example, `habitAPI.getAllHabits()` sends GET request to `http://localhost:3001/habits`. Backend returns JSON data which we store in state."

---

### INTERMEDIATE LEVEL QUESTIONS

#### 11. **Explain the data flow in your application.**
**Answer:**
"1. User interacts with UI → 2. Event handler called → 3. API service function called → 4. Axios sends HTTP request → 5. Backend processes request → 6. Response returns to frontend → 7. State updated with setState → 8. Component re-renders with new data → 9. UI updates automatically."

#### 12. **How does component communication work?**
**Answer:**
"Parent-child communication via props. For example, HomePage passes `onMarkDone` function as prop to HabitCard. When user clicks button in HabitCard, it calls `onMarkDone()`, which executes in HomePage. This is 'lifting state up' pattern."

#### 13. **What is async/await?**
**Answer:**
"async/await is modern JavaScript syntax for handling promises. `async` makes function return promise, `await` pauses execution until promise resolves. It's cleaner than .then() chains. Example: `const data = await habitAPI.getAllHabits()`"

#### 14. **How does marking habit as done work?**
**Answer:**
"1. User clicks 'Mark Done' → 2. Check if already completed today → 3. Get today's date → 4. Add date to completionDates array → 5. Increment currentStreak → 6. Update lastCompleted → 7. Send PUT request to backend → 8. Update state → 9. UI refreshes showing new streak."

#### 15. **What is controlled component?**
**Answer:**
"A controlled component is form input where value is controlled by React state. Input's value comes from state, onChange updates state. This gives React full control over form data. HabitForm uses controlled components."

#### 16. **Explain the routing structure.**
**Answer:**
"We use React Router's BrowserRouter. Routes defined in App.jsx:
- `/` → HomePage (list all habits)
- `/add` → AddHabitPage (create new)
- `/edit/:id` → EditHabitPage (edit existing, :id is dynamic parameter)
- `/details/:id` → HabitDetailsPage (view details)

Dynamic routes use useParams() hook to get :id value."

#### 17. **What is the purpose of api.js?**
**Answer:**
"api.js is the service layer that centralizes all API calls. It creates configured Axios instance with base URL, exports functions for each API operation (getAllHabits, createHabit, etc.). This separates API logic from components, making code cleaner and reusable."

#### 18. **How does JSON Server work?**
**Answer:**
"JSON Server reads db.json file and automatically creates REST API endpoints. It simulates a backend server without writing server code. When we make GET /habits, it reads habits array from JSON file. POST adds to array, PUT updates, DELETE removes."

#### 19. **What is Virtual DOM?**
**Answer:**
"Virtual DOM is React's representation of real DOM in memory. When state changes, React creates new Virtual DOM, compares with previous (diffing), and updates only changed parts in real DOM. This makes updates fast and efficient."

#### 20. **Explain useState hook.**
**Answer:**
"useState is React hook that adds state to functional components. Returns array: [value, setValue]. First element is current state value, second is function to update it. Calling setValue triggers re-render. Example: `const [habits, setHabits] = useState([])`"

---

### ADVANCED LEVEL QUESTIONS

#### 21. **Why did you choose this architecture?**
**Answer:**
"I separated concerns into layers:
- **Components**: UI presentation
- **Pages**: Route-specific containers
- **Services**: API communication layer
- **Backend**: Data persistence

This separation makes code maintainable, testable, and scalable. Changes in API don't affect components directly."

#### 22. **How would you handle errors in production?**
**Answer:**
"Currently using try-catch with toast notifications. For production, I'd add:
- Global error boundary component
- Retry logic for failed requests
- Loading states for better UX
- Error logging service (like Sentry)
- User-friendly error messages"

#### 23. **What are the limitations of current backend?**
**Answer:**
"JSON Server limitations:
- No authentication/authorization
- No validation
- No relationships between data
- Data lost on file corruption
- Not scalable for production
- Single file storage

For production, I'd use Node.js/Express with MongoDB or PostgreSQL."

#### 24. **How would you implement authentication?**
**Answer:**
"I'd add:
- Login/Register pages
- JWT tokens for sessions
- Protected routes using React Router
- Token storage in localStorage/HttpOnly cookies
- Backend middleware to verify tokens
- User context to share auth state across app"

#### 25. **Explain the re-rendering process.**
**Answer:**
"React re-renders when:
- State changes (setState called)
- Props change (parent passes new props)
- Parent re-renders (children re-render too)

React uses:
1. Virtual DOM diffing (compare old vs new)
2. Reconciliation (determine what changed)
3. Batch updates (group multiple updates)
4. Update real DOM (only changed elements)

React.memo can prevent unnecessary re-renders."

#### 26. **How would you optimize this app?**
**Answer:**
"Optimizations:
- **Code splitting**: Lazy load routes
- **Memoization**: React.memo for components, useMemo for calculations
- **Debouncing**: For search/filter inputs
- **Pagination**: For large habit lists
- **Caching**: Store API responses
- **Bundle size**: Remove unused dependencies
- **Images**: Lazy loading, optimization
- **Service Workers**: For offline functionality"

#### 27. **What is the difference between state and props?**
**Answer:**
"**State**: 
- Managed within component
- Can be changed with setState
- Causes re-render when changed
- Private to component

**Props**:
- Passed from parent
- Read-only (immutable)
- Changes cause child re-render
- Shared between parent-child

State is 'local memory', props are 'parameters'."

#### 28. **How does React Router work internally?**
**Answer:**
"React Router uses:
- **Browser History API**: Manipulates browser URL without reload
- **Context API**: Provides routing info to components
- **Event listeners**: Detects URL changes
- **Route matching**: Matches URL to route config

When URL changes, Router updates context, components using hooks (useNavigate, useParams) re-render with new route info."

#### 29. **What are React Hooks? Why were they introduced?**
**Answer:**
"Hooks let functional components use React features (state, lifecycle) that were class-only before. Introduced because:
- Simpler code (no classes)
- Reusable logic (custom hooks)
- Better performance
- Easier to understand

Examples: useState, useEffect, useContext, useParams, useNavigate"

#### 30. **How would you implement real-time updates?**
**Answer:**
"Options:
- **WebSockets**: Real-time bidirectional communication
- **Server-Sent Events**: Server pushes updates
- **Polling**: Periodic API calls (simple but inefficient)

Implementation:
1. WebSocket connection on app start
2. Server sends updates on habit changes
3. Frontend receives and updates state
4. UI automatically re-renders

Libraries: Socket.io, WebSocket API"

---

## How to Run the Project

### Prerequisites
- Node.js installed (v16 or higher)
- npm (comes with Node.js)

### Step-by-Step Instructions

#### 1. **Setup Backend**
```bash
# Navigate to project root
cd "FSD PROJECT"

# Install json-server globally (if not already installed)
npm install -g json-server

# Start JSON server (in one terminal)
json-server --watch backend/db.json --port 3001
```

#### 2. **Setup Frontend**
```bash
# Navigate to frontend folder (in new terminal)
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

#### 3. **Access Application**
- Frontend: `http://localhost:5173` (or port shown in terminal)
- Backend API: `http://localhost:3001`

### Build for Production
```bash
cd frontend
npm run build
# Creates 'dist' folder with optimized production files
```

---

## Key Points to Remember for Viva

1. **Project Purpose**: Habit tracking with streak counting
2. **Architecture**: Frontend-Backend separation
3. **Tech Stack**: React, Vite, Tailwind, JSON Server
4. **Key Features**: CRUD operations, routing, state management
5. **Data Flow**: User → Component → API → Backend → Database → Response
6. **Components**: Reusable, props-based communication
7. **Hooks**: useState for state, useEffect for side effects
8. **Routing**: React Router for navigation
9. **API**: RESTful endpoints via Axios

---

## Additional Tips

### During Viva:
- **Be Confident**: You built this, you know it
- **Explain Simply**: Start with basics, then go deeper
- **Show Understanding**: Explain 'why' not just 'what'
- **Be Honest**: If you don't know, say so (but show willingness to learn)
- **Code Examples**: Refer to actual code in your project
- **Think Aloud**: Explain your thought process

### Common Mistakes to Avoid:
- ❌ Saying "I don't know" immediately
- ❌ Memorizing without understanding
- ❌ Getting defensive about limitations
- ❌ Not explaining the 'why'

### Good Practices to Mention:
- ✅ Component reusability
- ✅ Separation of concerns
- ✅ Error handling
- ✅ User feedback (toasts)
- ✅ Clean code structure

---

## Project Highlights

### Strengths:
1. ✅ Clean component architecture
2. ✅ Proper separation of concerns
3. ✅ Modern React practices (hooks)
4. ✅ User-friendly UI with Tailwind
5. ✅ Error handling and notifications
6. ✅ Responsive design
7. ✅ RESTful API integration

### Areas for Improvement (if asked):
1. Add user authentication
2. Implement real database (MongoDB/PostgreSQL)
3. Add unit tests
4. Implement search/filter functionality
5. Add charts/analytics
6. Mobile app version
7. Offline support

---

**Good luck with your viva! You've got this! 🎉**


