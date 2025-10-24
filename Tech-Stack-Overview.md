This page outlines the technologies, tools, and frameworks used in the TaskUp project. It covers frontend, backend, testing, deployment, and CI/CD setup.

---

## Frontend

- **Next.js**  
  A React-based framework for building fast, server-rendered, and statically-exported web applications.  
  Used for both the frontend and backend, thanks to its **full-stack capabilities**, built-in **App Router**, and **TypeScript** support.

- **React**  
  The core library for building the user interface using components and state management.

- **Tailwind CSS**  
  A utility-first CSS framework for rapid UI development with a highly customizable design system.

- **shadcn/ui**  
  A component library built on top of Tailwind CSS that provides accessible and reusable UI components for faster frontend development.

---

## Backend & Database

- **Next.js (App Router)**  
  Handles the backend side of the application through API routes and server components.  
  This enables a unified full-stack setup, with both client and server logic written in **TypeScript**.

- **Drizzle ORM**  
  A lightweight and type-safe ORM for managing the database schema and performing queries directly in TypeScript.

- **PostgreSQL**  
  A robust, open-source relational database system used to store all application data.

- **Neon**  
  A serverless, cloud-hosted PostgreSQL provider offering fast performance, branching, and scalable infrastructure.

---

## Testing

- **Vitest**  
  Unit testing framework optimized for Vite and TypeScript-based projects. Used for component and logic testing.

- **Playwright**  
  End-to-end testing framework that ensures the entire user flow works across different browsers and devices.

---

## Deployment & CI/CD

- **Vercel**  
  Hosting and deployment platform optimized for Next.js applications, supporting edge functions and serverless APIs.

- **GitHub Actions**  
  Used for continuous integration and delivery (CI/CD), running automated tests, builds, and release pipelines.

---

## Notes

- This stack allows rapid development with strong **TypeScript** integration across all layers (frontend, backend, and database).
- The **Next.js App Router** enables a unified architecture — combining server and client logic seamlessly.
- **Playwright** and **Vitest** ensure full test coverage (unit + E2E).
- **Drizzle + PostgreSQL + Neon** provide a modern, efficient, and type-safe approach to database management.