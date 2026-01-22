## **Lab: Capstone - Developing and Presenting a Full-Stack Task Manager App**

**Prerequisites:**

* Node.js and npm installed
* Basic understanding of Express.js, REST APIs, and JavaScript
* Familiarity with JSON, HTTP methods (GET, POST, PUT, DELETE)
* Optional: Basic React or front-end framework knowledge

**Lab Objectives:**
By the end of this lab, students will be able to:

1. Build a back-end API for a Task Manager app using Node.js and Express.
2. Connect the API to a database (SQLite or JSON file for simplicity).
3. Implement basic CRUD operations for tasks.
4. Deploy the application locally or to a cloud platform (like Render or Vercel).
5. Document the API and present a working demo of the app.

---

### **Step 0: Setup**

* Create a project folder: `task-manager-capstone`.
* Initialize Node.js:

  ```bash
  npm init -y
  npm install express body-parser nodemon
  ```
* Create basic file structure:

  ```
  task-manager-capstone/
  ├─ server.js
  ├─ routes/
  │   └─ tasks.js
  ├─ data/
  │   └─ tasks.json
  └─ README.md
  ```

---

### **Step 1: Build the Back-End API**

**1. Create a simple Express server (`server.js`):**

```javascript
const express = require('express');
const bodyParser = require('body-parser');
const tasksRouter = require('./routes/tasks');

const app = express();
app.use(bodyParser.json());

app.use('/api/tasks', tasksRouter);

const PORT = 3000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

**2. Implement CRUD routes (`routes/tasks.js`):**

* Use an in-memory array or JSON file for storing tasks.
* Each task should have: `id`, `title`, `description`, `status` ("pending"/"completed").

```javascript
const express = require('express');
const router = express.Router();
let tasks = []; // Or load from JSON file

// GET all tasks
router.get('/', (req, res) => res.json(tasks));

// POST a new task
router.post('/', (req, res) => {
  const newTask = { id: tasks.length + 1, ...req.body };
  tasks.push(newTask);
  res.status(201).json(newTask);
});

// PUT update task
router.put('/:id', (req, res) => {
  const task = tasks.find(t => t.id == req.params.id);
  if (!task) return res.status(404).send('Task not found');
  Object.assign(task, req.body);
  res.json(task);
});

// DELETE a task
router.delete('/:id', (req, res) => {
  tasks = tasks.filter(t => t.id != req.params.id);
  res.sendStatus(204);
});

module.exports = router;
```

---

### **Step 2: Simple Front-End**

* Create `index.html` that fetches tasks from `/api/tasks` and displays them.
* Provide simple forms for creating, updating, and deleting tasks using `fetch()` API.

---

### **Step 3: Deploy and Test**

* Students can test locally using Postman or the browser.
* Deployment options:

  * Render (free tier)
  * Vercel for front-end (optional)
* Verify that API endpoints work and tasks can be managed remotely.

---

### **Step 4: Documentation & Presentation**

* Students should document:

  * Endpoints (GET, POST, PUT, DELETE)
  * Example requests and responses
  * How to run the app locally
* Prepare a short 2–3 minute demo:

  * Show the API working (Postman/browser)
  * Demonstrate CRUD functionality
  * Share URL of deployed app (if deployed)

---

### **Deliverables:**

1. A working Task Manager back-end API with basic front-end (optional).
2. README documentation explaining setup, API endpoints, and usage.
3. Short demo/presentation to the instructor.

I can also **create a ready-made starter template with all the boilerplate** so students can complete this lab entirely in an hour without struggling with setup.

Do you want me to prepare that starter template?
