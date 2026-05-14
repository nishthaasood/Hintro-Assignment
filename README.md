# Hintro Frontend Assignment

This project is a frontend assignment submitted for the Hintro Frontend Developer Internship process. It demonstrates a responsive dashboard UI with API integration and proper handling of real-world UI states.

---

## 🚀 Live Demo

https://hintro-assignment-nishtha.vercel.app/

---

## 📁 GitHub Repository

https://github.com/nishthaasood/Hintro-Assignment

---

## ✨ Features

- Pixel-perfect UI implementation based on the provided Figma design  
- Fully responsive design across mobile, tablet, and desktop  
- Dynamic data fetching using mock APIs (no hardcoded data)  
- Proper handling of application states:
  - Empty / New user state (u1)
  - Active user state with data (u2)
- Loading state while fetching data  
- Basic error handling for failed API requests  
- Clean and modular component structure  

---

## 🛠 Tech Stack



- React.js  

- TypeScript  

- Tailwind CSS  

- Axios  

- Zustand  

- Vercel (Deployment)

---

## 📂 Project Structure

src/
├── components/      # Reusable UI components
├── pages/           # Application pages/routes
├── services/        # API calls and integrations
├── assets/          # Images and static files
├── utils/           # Helper functions
├── App.js / main.jsx

---

## ⚙️ Installation & Setup

Clone the repository:

git clone https://github.com/nishthaasood/Hintro-Assignment.git

Navigate to the project directory:

cd Hintro-Assignment

Install dependencies:

npm install

Start development server:

npm run dev

Build for production:

npm run build

---

## 🔌 API Integration

- Uses mock APIs provided in the assignment  
- Data is fetched dynamically at runtime  
- UI updates based on API responses  
- Proper handling of:
  - Loading states  
  - Empty states  
  - Populated states  
- API logic is separated from UI components for better maintainability  

---

## 📌 Assumptions

- API response structure follows the assignment documentation  
- User state (u1 / u2) is determined from API response  
- No authentication system is required  
- UI is built strictly according to the Figma design  
