# 🌍 World Atlas: A Dynamic React 19 Explorer

Explore the world with this future-proof, high-performance web application built using the latest features of **React 19**. This project showcases modern web development practices, including dynamic routing, real-time API integration, and the revolutionary new hooks introduced in the latest version of React.

![React 19](https://img.shields.io/badge/React-19.0.0--RC-blue?style=for-the-badge&logo=react)
![Vite](https://img.shields.io/badge/Vite-Latest-646CFF?style=for-the-badge&logo=vite)
![React Router](https://img.shields.io/badge/React_Router-6.4+-CA4245?style=for-the-badge&logo=react-router)

---

## 🚀 Key Features

### 1. **Future-Proof React 19 Architecture**
*   **Form Actions:** Implements the new React 19 `action` attribute in the Contact Form, allowing data handling without complex `useState` or `onChange` boilerplate.
*   **useTransition Hook:** Used for smooth UI updates during heavy data fetching/sorting to ensure a non-blocking user experience.
*   **Optimized Performance:** Leverages the latest React 19 rendering optimizations.

### 2. **Dynamic Country Explorer**
*   **Real-time API Integration:** Fetches live data from the [REST Countries API](https://restcountries.com/) using **Axios**.
*   **Advanced Search & Filtering:** Search for countries by name and filter them by region (Africa, Americas, Asia, Europe, Oceania).
*   **Dynamic Sorting:** Toggle between Ascending and Descending order for country lists.

### 3. **Interactive UI/UX**
*   **Responsive Design:** Fully mobile-friendly navbar and grid layouts.
*   **Dynamic Routing:** Utilizes `createBrowserRouter` and `Outlet` for seamless Single Page Application (SPA) navigation.
*   **Individual Detail Pages:** Each country has its own dynamic route (e.g., `/country/:id`) displaying native names, currencies, languages, and borders.
*   **Custom Error Handling:** A personalized 404 error page using the `useRouteError` hook.

---

## 🛠️ Technologies & Frameworks

*   **Core Library:** React 19 (Release Candidate)
*   **Build Tool:** Vite
*   **Routing:** React Router DOM v6.4+
*   **HTTP Client:** Axios (for API requests)
*   **Icons:** React Icons (Font Awesome, Material Design)
*   **Styling:** Custom CSS3 (utilizing CSS Variables, Flexbox, and CSS Grid)
*   **API:** REST Countries API & Custom JSON Fact API

---

## 📂 Project Structure

```text
src/
├── api/              # Axios instance and API call functions
├── components/       # Reusable UI components (Headers, Footers, Layouts)
│   ├── layout/       # App layout wrapper with Outlets
│   └── ui/           # Specific UI elements like Cards and Loaders
├── pages/            # Page components (Home, About, Country, Contact, Error)
├── App.jsx           # Routing configuration
└── main.jsx          # Entry point
```

---

## 🚦 Getting Started

### Prerequisites
*   Node.js (Latest version recommended)
*   npm or yarn

### Installation
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/react-19-world-atlas.git
    cd react-19-world-atlas
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Upgrade to React 19 (if not already installed):**
    ```bash
    npm install react@rc react-dom@rc
    ```

4.  **Run the development server:**
    ```bash
    npm run dev
    ```

---

## 📝 New React 19 Features Used

### Zero-Boilerplate Forms
In the Contact page, instead of manually managing every input with `useState`, we use the new `action` method:
```javascript
const handleFormSubmit = (formData) => {
  const formInputData = Object.fromEntries(formData.entries());
  console.log(formInputData); // All form data in one object!
};
```

### UI Transition Management
In the Country page, we use `useTransition` to handle loading states while sorting or filtering without freezing the browser:
```javascript
const [isPending, startTransition] = useTransition();
// isPending automatically manages the loader state
```

*Developed with ❤️ for the React Community.*
