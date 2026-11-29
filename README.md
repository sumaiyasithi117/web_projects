# web projects

# Smart Library – Digital Book Browsing and Management System

<p align="center">
  <img src="https://img.shields.io/badge/Project-Smart%20Library-blue">
  <img src="https://img.shields.io/badge/HTML5-orange">
  <img src="https://img.shields.io/badge/CSS3-blue">
  <img src="https://img.shields.io/badge/JavaScript-yellow">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen">
</p>

## Overview

Smart Library is a browser-based digital library application designed to make book discovery and management easier and more convenient. It provides an interactive platform where users can browse books, search by title, filter by category, sort collections, and manage their favourite books and cart.

The application includes a simple login system, responsive book cards, pagination, dark mode, and interactive overlays for favourites and cart items. User-specific information, including login status, favourites, and cart items, is maintained using browser LocalStorage.

Built entirely with HTML, CSS, and JavaScript, Smart Library demonstrates how essential digital library functionalities can be implemented using front-end technologies without requiring a backend server or database.

## Project Objectives

- Develop a clean and user-friendly digital library interface.
- Enable users to browse and discover books efficiently.
- Implement search, filtering, sorting, and pagination.
- Provide personalized favourites and cart management.
- Implement login functionality and browser-based data persistence.
- Support responsive layouts and dark mode.
- Demonstrate practical front-end web development concepts.

## Key Features

### User Management
- Simple login interface.
- User-specific favourites and cart.
- Login status management using LocalStorage.
- Logout functionality.

### Book Browsing
- Dynamic book rendering.
- Book cards with images, titles, categories, and prices.
- Search books by title.
- Filter books by category.
- Sort book collections.
- Pagination for navigating book lists.

### Favourites and Cart
- Add or remove books from favourites.
- Add books to cart.
- View favourites and cart in separate overlay windows.
- Preserve saved items after page refresh.

### Rent and Buy
- Rent and buy options for books.
- Confirmation dialogs before performing actions.

### User Interface
- Modern glassmorphism-inspired design.
- Responsive grid layout.
- Dark and light mode switching.
- Interactive hover animations.
- Popup login interface and overlay windows.

## System Workflow

1. User opens the Smart Library homepage.
2. User logs in through the login popup.
3. Book browsing controls become active.
4. Books are displayed with pagination.
5. User searches, filters, or sorts books.
6. User adds books to favourites or cart.
7. User can choose rent or buy options with confirmation prompts.
8. User logs out when finished.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling, responsive layout, animations, and dark mode |
| JavaScript | Application logic and interactivity |
| DOM Manipulation | Dynamic book rendering and UI updates |
| LocalStorage | Browser-based data persistence |

## Implementation Highlights

- **Dynamic Rendering:** JavaScript DOM manipulation is used to display book information dynamically.
- **Search and Filtering:** JavaScript array operations support book searching and category filtering.
- **Sorting:** Book collections can be organized using sorting logic.
- **Pagination:** Array slicing is used to display books across multiple pages.
- **LocalStorage:** Stores login status, favourites, and cart information in the browser.
- **Event Handling:** Handles user interactions across book cards, controls, and overlays.
- **Dark Mode:** Allows users to switch between light and dark themes.

## Performance Analysis

| Aspect | Implementation |
|---|---|
| Data Storage | Local JavaScript objects |
| Book Collection | 13 book objects |
| Search and Filtering | JavaScript array operations |
| Pagination | Page-based array slicing |
| Data Persistence | Browser LocalStorage |
| UI Responsiveness | Mobile, tablet, and desktop layouts |

The application performs smoothly because the book collection is relatively small and all operations are processed locally in the browser.

## Project Results

The completed Smart Library application successfully demonstrates an interactive digital book browsing and management experience.

The major outcomes include:

- Functional login and logout interface.
- Dynamic book browsing.
- Search, filter, and sorting capabilities.
- Pagination for book navigation.
- Persistent favourites and cart.
- Rent and buy confirmation dialogs.
- Responsive user interface.
- Dark mode support.

<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/3f6b77cb-7d26-4768-b9c4-f4a7affaa629" />
<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/5d8c6228-1cb6-45d3-b06b-7d884274fa1c" />
<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/33957c4a-0d74-43a1-861a-ac613d19002e" />
<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/9a07a96e-fd12-4f2f-b061-6e1fba5ccf64" />
<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/dd824f95-5502-4f40-ad54-46b0211cdb57" />
<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/b9c1aca4-7f88-4b50-833c-9720a4cef67c" />
<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/a9d6f8be-2c2d-4a40-b68c-1942feb970f5" />
<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/92d956b6-0238-42cc-b653-3ef121946cc9" />
<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/9c49699c-7267-4b5c-a4ce-c70ad5291fbb" />
<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/5bb3f76f-1bac-4b28-a0aa-0ac7169a4462" />

## Limitations

- No backend server or database integration.
- User information is stored locally in the browser.
- The login system is basic and does not provide secure authentication.
- Book information is hardcoded in JavaScript.
- Renting and buying are simulated through confirmation dialogs.
- No real-time book availability or transaction processing.

## Future Improvements

- Integrate a backend using Node.js, PHP, or Python.
- Add MySQL or MongoDB for database management.
- Implement secure authentication and password hashing.
- Introduce administrator access for book management.
- Add book reviews and rating functionality.
- Include borrowing history and due-date reminders.
- Integrate a PDF viewer for digital reading.
- Support larger book collections through APIs or cloud storage.

## Author

**Most. Sumaiya Akter Sithi**

Department of Computer Science and Engineering  
Daffodil International University  
Dhaka, Bangladesh

## Academic Information

| Field | Details |
|---|---|
| Project Name | Smart Library |
| Course Code | CSE416 |
| Course Title | Web Engineering Lab |
| Institution | Daffodil International University |
| Project Type | Individual Mini Lab Project |
| Submission Date | November 4, 2025 |

---

<p align="center">
  <strong>Making Digital Book Discovery Simpler and Smarter.</strong>
</p>
