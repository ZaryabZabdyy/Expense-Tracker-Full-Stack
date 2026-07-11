# 📊 Zabdy's Fintech - Expense Tracker

A sleek, premium, and modern full-stack web application built to log, monitor, and optimize your daily expenses with seamless authentication and responsive database tracking.

[![Node.js Version](https://img.shields.io/badge/Node.js-v18+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-v4.x-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![SQLite3](https://img.shields.io/badge/SQLite3-Database-003B57?logo=sqlite&logoColor=white)](https://sqlite.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

---

## ✨ Core Features

*   **Secure User Authentication:** Built-in dynamic Login and Signup system mapping secure sessions for individuals.
*   **Intuitive Transaction Logging:** Easily record expenses detailing descriptions, strategic categories, and exact monetary amounts.
*   **Dynamic Categorization:** Dedicated modules for Food 🍔, Travel 🚗, Education 📚, Utilities ⚡, and Entertainment 🎬.
*   **Live Metrics Calculations:** Real-time client-side calculation showing aggregate total expense balances dynamically.
*   **Persistent Modern Storage:** Structured database relations ensuring your logged history remains safely stored permanently.

---

## 🛠️ Tech Stack & Architecture

*   **Frontend Architecture:** Modern Semantics HTML5, Dynamic UI/UX Custom Embedded Vanilla JavaScript, and Luxury Glassmorphism CSS3 Stylesheets.
*   **Backend Server Runtime:** Node.js with Express.js REST API Architecture framework.
*   **Database Engine:** SQLite3 relational schema utilizing cascade deletion parameters.

---

## 🚀 Getting Started & Local Installation

Follow these quick manual steps to clone, configure, and execute the repository locally on your personal machine.

### 1. Prerequisites
Make sure you have **Node.js** runtime environment installed on your operating system. Download it from [nodejs.org](https://nodejs.org/).

### 2. Install Project Dependencies
Open your system terminal or command prompt inside the project directory and run the following command to download core node modules:
npm install express sqlite3
3. Initialize the Local Server
Boot up the Node.js backend engine by running your main server script configuration:

Bash
node server.js
4. Launch the Web Application
Once the terminal successfully logs Connected to SQLite Database, launch your favorite web browser and copy-paste or open the following local host connection address:

Plaintext
http://localhost:5000

---
## 📊 Database Schema Blueprint
The background local workspace operates dynamically using two structurally connected relational models inside Expense-Tracker.db:

* **Users Table:** Stores absolute internal primary user parameters mapping registration data (User_ID, username, Password).

* **Expenses Table:** Tracks unique individual records with mapped parameters (Expense_ID, description, amount, category, created_at, User_ID) utilizing an integrated foreign key constraint linked to user accounts.

---
## 🔮 Upcoming Technical Enhancements
Here are upcoming feature additions slated to release in future application optimization phases:

* **Visual Data Analytics Charts:** Integrating interactive responsive pie charts and dynamic bar graphs to depict categorical monthly spending visually.
* **Custom Date Range Filtering:** Adding granular filter inputs to query historical database items between custom dates.
* **JWT Web Session Tokens:** Enhancing API route security layers using proper JSON Web Token authentication protocols.

* **Currency Conversion Engine:** Adding dynamic toggle systems to view financial records interchangeably across diverse world currencies.


