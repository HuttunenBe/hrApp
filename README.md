# 🧑‍🤝‍🧑 HR App

A human resources management app built as the final project for the React course at Business College Helsinki. The app lets you manage employee profiles, view about page and add and edit new employees.
<br></br>

<img src="hrAppImage.png" alt="app Screenshot">

## 🌐 Live Demo
[**HR App on Vercel**](https://hr-app-dun.vercel.app/)
 
> **Note:** Employee tickets might download slow

---

## ✅ Features
* 📋 Display a list of employees 
* 📄 Detailed employee information including years of service, department images and personalized reminders
* ✏️ Edit employee details
* 📝 Form to add new employees
* ℹ️ Information page about the app
* 🧭 Header and footer with navigation links to different pages
* 🏢 Department images that change based on the department
* 📱 Desktop and mobile friendly menu
* 📐 Responsive design for different screen sizes
* 🔄 Moving logo that takes you back to about page
* ⬆️ Back to top button

## 🛠️ Tech Stack

**Frontend:** React, JavaScript, Vite, CSS, HTML, Axios, React Router, React Burger Menu

**Backend:** [hrAppBackend](https://github.com/HuttunenBe/hrAppBackend)

---

## 📦 Getting Started

### 1. Clone the repository

git clone https://github.com/HuttunenBe/hrApp.git
cd hrApp

### 2. Install dependencies

npm install

### 3. Start the backend

Run the [backend](https://github.com/HuttunenBe/hrAppBackend) following its README.

Or use the local mock API with json-server:

npm run server

The mock API runs at `http://localhost:3005`.

### 4. Start the frontend

npm run dev


## ☁️ Deployment
 
- **Frontend:** Vercel
- **Backend API:** Render


## 💻 What I learned 

I learned so much through this project. I got to experience what it’s like to work with the React framework and manage multiple files. It really makes things easier especially when it comes to keeping the code clean. I spent a lot of time on CSS and I’m pretty happy how it turned out. 

* UseState : Adding state to components
* UseEffect: Running side effects like fetching employee data when the app loads
* UseNavigate:  Navigating after adding an employee
* Routes, BrowserRouter: Switching between pages
* Conditional rendering: Show or hide components like mobile menu
* Date and time calculator: Calculating years of service from start date
* Date.now():  Generating unique IDs
* Props:  Pass data to components
* Event handling: Handling input changes and form submission
* State lifting: Sharing data from child to parent component

---




