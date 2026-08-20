# Employee Management System

A responsive Employee Management System built with React and Tailwind CSS, featuring separate dashboards for Admins and Employees.

The system allows an Admin to create and manage tasks for employees, while employees can log in and track their assigned tasks.

## 🚀 Live Demo

[Employee Management System](https://employee-management-system-mocha-eta.vercel.app/)

## 📌 Features

### Admin

* Admin login
* View employee information
* Create and assign tasks to employees
* Track task status
* Manage employee tasks

### Employee

* Employee login
* View assigned tasks
* View task statistics
* Accept new tasks
* Complete tasks
* Mark tasks as failed

### Other Features

* Role-based dashboard rendering
* React Context API for state management
* Local Storage for data persistence
* Responsive UI
* Component-based architecture
* Task status management

## 🛠️ Tech Stack

* React.js
* JavaScript
* Tailwind CSS
* Context API
* Local Storage
* Vite
* HTML5

## 🔐 Demo Credentials

### Admin

Email:
`admin@example.com`

Password:
`123`

### Employee

Email:
`e@e.com`

Password:
`123`

Other employee accounts are available in the application's local storage data.

> **Note:** These are demo credentials for this project only. This project uses Local Storage for demonstration purposes and does not implement production-level authentication.

## 📂 Project Structure

```text
src/
│
├── assets/
│
├── components/
│   ├── Auth/
│   │   └── Login.jsx
│   │
│   ├── Dashboard/
│   │   ├── AdminDashboard.jsx
│   │   └── EmployeeDashboard.jsx
│   │
│   └── other/
│       ├── AllTask.jsx
│       ├── CreateTask.jsx
│       ├── Header.jsx
│       ├── TaskListNumbers.jsx
│       │
│       └── TaskList/
│           ├── AcceptTask.jsx
│           ├── CompleteTask.jsx
│           ├── FailedTask.jsx
│           ├── NewTask.jsx
│           └── TaskList.jsx
│
├── context/
├── utils/
├── App.jsx
├── App.css
├── index.css
└── main.jsx
```

## 🔄 Application Flow

```text
                    Login
                      │
          ┌───────────┴───────────┐
          │                       │
        Admin                  Employee
          │                       │
          ▼                       ▼
 Admin Dashboard          Employee Dashboard
          │                       │
          ▼                       ▼
 Create / Assign Tasks     View Assigned Tasks
          │                       │
          └───────────┬───────────┘
                      ▼
                Task Management
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
        Active     Completed     Failed
```

## 💾 Data Management

This project uses:

* React Context API for sharing employee data across components.
* Local Storage for storing employee/admin data and login information.
* React State and Hooks for managing UI and application state.

## ⚙️ Installation

Clone the repository:

```
git clone https://github.com/rounakbhardwaj01/employee-management-system.git
```

Navigate to the project:

```
cd employee-management-system
```

Install dependencies:

```
npm install
```

Start the development server:

```
npm run dev
```

The application will run on the local development server provided by Vite.


## 🎯 What I Learned

While building this project, I practiced:

* React component architecture
* Props and state management
* React Hooks
* Context API
* Conditional rendering
* Array `.map()` rendering
* Form handling
* Local Storage
* Role-based UI rendering
* Task management logic
* Responsive design with Tailwind CSS
* Deploying a React application using Vercel

## 🔮 Future Improvements

* Add a real backend API
* Add MongoDB database integration
* Implement JWT authentication
* Add password hashing
* Add employee creation/deletion
* Add task editing
* Add task deadlines and notifications
* Add production-level authentication and authorization

## 👨‍💻 Author

Rounak Bhardwaj

GitHub: [rounakbhardwaj01](https://github.com/rounakbhardwaj01)
