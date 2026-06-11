<h1 align="center">Timelyx Frontend 🎓</h1>

<p align="center">
  <strong>The modern React client for the Timelyx Lecture Hall Management System.</strong>
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB"/>
  <img alt="Vite" src="https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white"/>
  <img alt="TailwindCSS" src="https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white"/>
</p>

## 📖 Overview

Timelyx Frontend is a blazing-fast, responsive web interface built to seamlessly manage university lecture halls, schedules, and bookings. Designed with a focus on user experience, it features role-based access, intuitive dashboards, and robust authentication mechanisms including SSO.

## ✨ Features

- **Role-Based Interfaces**: Tailored dashboards for Students, Technical Officers (TO), and Heads of Departments (HOD).
- **Secure Authentication**: Traditional Email/Password flow alongside Google & Microsoft OAuth integration.
- **Dynamic Scheduling**: Interactive UI to view and book lecture halls seamlessly.
- **Dark Mode Support**: Context-driven theme selection powered by Tailwind CSS.

## 🛠️ Technology Stack

- **Framework**: React 19
- **Build Tool**: Vite
- **Styling**: Tailwind CSS v4
- **Routing**: React Router v7
- **HTTP Client**: Axios
- **Icons & UI**: Lucide React / React Icons

## 🚀 Getting Started

### Prerequisites

Ensure you have [Node.js](https://nodejs.org/) installed on your machine.

### Installation

1. **Clone the repository**
2. **Install dependencies**
   ```bash
   npm install
   ```
3. **Configure Environment Variables**
   Copy the example environment file and update the variables accordingly:
   ```bash
   cp .env.example .env
   ```
   *Required Variables:*
   - `VITE_API_BASE_URL` (default: `http://localhost:3000`)

4. **Run the Development Server**
   ```bash
   npm run dev
   ```

## 📂 Project Structure

```text
src/
├── components/   # Reusable UI components
├── context/      # React Context (Auth, Theme)
├── layouts/      # Role-specific page layouts
├── pages/        # Route-level components
└── services/     # API integration layer
```

## 📜 Scripts

- `npm run dev` - Start the development server
- `npm run build` - Create a production-ready build
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint for code quality checks
