# FoodTruckWeb: Web Application for Food Truck Management

**Project for the Web Technologies course**, developed using **PHP** and **Vanilla JavaScript** following a **multi-tier (client-server) architecture**.

---

## Core Concept

This project is a complete web platform for managing a food truck service, designed for a university campus context.  
The goal is to provide a simple and intuitive interface for ordering food with delivery within the campus.

The platform models interactions between two main roles:

- **Seller User:** Manages the product catalog (menu), views and updates order status in real-time, and handles communication with customers.  
- **Customer User:** Can register, browse the menu, compose personalized products (e.g., sandwiches), place an order for a specific time slot, and receive notifications about order status.  

---

## Software Architecture (Multi-Tier)

The application follows a **multi-tier architecture**, separating responsibilities into distinct logical components:

- **Presentation Tier (Client):** The user interface runs in the browser, built with HTML5, CSS3, and JavaScript. Responsible for displaying data and capturing user interactions.  
- **Application Tier (Server):** The "brain" of the application, written in PHP. Handles requests from the client, applies business logic (e.g., total calculation, credential verification, order updates), and communicates with the database.  
- **Data Tier (Database):** The persistence layer, implemented with MySQL/MariaDB. Stores all information securely and in a structured manner: users, products, orders, messages, and notifications.  

---

## Patterns and Practices Used

The software design incorporates several practices to improve **structure** and **maintainability**:

- **Template View:** PHP pages include common files (e.g., `header.php`, `footer.php`) as templates. Ensures consistent layout across the site and centralizes interface changes.  
- **API Endpoints:** Specific PHP files (e.g., `admin_actions.php`, `manage_account.php`) return JSON responses instead of HTML. Enables clean communication with JavaScript for AJAX functionalities.  
- **Event Delegation (JavaScript):** A single listener is attached to a parent container instead of individual buttons, improving efficiency in dynamic lists like orders, messages, and notifications.  

---

## Technologies and Key Features

### Languages

- **PHP (Server-side):** Backend logic and database interaction.  
- **JavaScript (Client-side):** Vanilla JS for interactivity, form validation, and AJAX calls.  
- **HTML5 Semantic:** Use of tags like `<main>`, `<section>`, `<nav>`, and `<aside>` for logical and accessible structure.  
- **CSS3:** For styling and responsive design.  

### Features and Techniques

- **AJAX (Fetch API):** Provides a smooth, reactive user experience by avoiding page reloads for actions like:  
  - Updating the shopping cart in real-time.  
  - Updating order status.  
  - Managing messages and notifications.  
  - Changing passwords.  
- **Responsive Design:** Layout adapts to different screen sizes, from desktop to mobile, using CSS Media Queries.  
- **Secure Password Management:** User passwords are hashed with salt using PHP’s `password_hash()` and `password_verify()`.  
- **Brute-Force Protection:** Login system temporarily blocks accounts after excessive failed login attempts.  

---

## Contatti

* Alessio Bifulco: `alessio.bifulco@studio.unibo.it`
