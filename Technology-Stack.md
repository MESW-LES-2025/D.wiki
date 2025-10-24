## 🛠️ Overview
This document outlines the complete technology stack used in TaskUp, including frameworks, libraries, tools, and infrastructure. The stack is built around **Next.js** as a full-stack framework, providing unified TypeScript integration across all layers.

---

## 📊 Technology Overview

**Primary Language**: TypeScript  
**Architecture Approach**: Full-stack TypeScript with Next.js App Router for seamless client-server integration.

---

## 💻 Frontend Technologies

### Core Framework
- **Framework**: Next.js 16
- **Why chosen**: Server-rendered and statically-exported React applications with built-in App Router, full-stack capabilities, and excellent TypeScript support

### Language
- **TypeScript**
  - Configuration: Strict mode enabled with path aliases
  - Benefits: Type safety across frontend, backend, and database; better IDE support; improved maintainability

### UI Libraries & Components
- **Component Library**: shadcn/ui
  - Built on top of Radix UI primitives
  - Provides accessible and reusable UI components
  - Fully customizable with Tailwind CSS
- **Styling Solution**: Tailwind CSS
  - Utility-first CSS framework
  - Highly customizable design system
  - Rapid UI development
- **Icons**: Tabler Icons
  - Open source icon library
  - Consistent design system
  - Over 5000+ icons

### State Management
- **Library**: React Hooks + Context API
- **Server State**: Next.js Server Components and Actions
- **Pattern**: Server-first architecture with client-side hydration

### Routing
- **Library**: Next.js App Router
- **Features**: File-based routing, layouts, server components, streaming

---

## 🔧 Backend Technologies

### Runtime & Framework
- **Runtime**: Node.js
- **Framework**: Next.js 16 (App Router)
- **Why chosen**: Unified full-stack setup with both client and server logic in TypeScript

### Database
- **Primary Database**: PostgreSQL
- **Hosting**: Neon (Serverless PostgreSQL)
- **ORM**: Drizzle ORM
  - Lightweight and type-safe
  - TypeScript-first schema definition
  - SQL-like query syntax
  - Zero runtime overhead

### API Design
- **Architecture**: REST via Next.js API Routes
- **Server Actions**: Type-safe server mutations with Next.js Server Actions

---

## 🔐 Authentication & Authorization
- **Auth Library**: Better Auth
  - Open source authentication library
  - Type-safe and modern
  - Built for Next.js
- **Password Hashing**: bcrypt
- **Session Management**: Secure session handling with Better Auth

---

## 🧪 Testing

### Unit Testing
- **Framework**: Vitest
- **Why chosen**: Optimized for Vite and TypeScript projects
- **Use Cases**: Component testing, business logic, utility functions

### End-to-End Testing
- **Framework**: Playwright
- **Why chosen**: Cross-browser testing, excellent TypeScript support
- **Test Environment**: Chromium, Firefox, WebKit
- **Use Cases**: Complete user flows, critical paths, integration scenarios

---

## 📦 Build & Development Tools

### Package Manager
- **Manager**: npm / pnpm (recommended)

### Build Tool
- **Tool**: Next.js built-in (Turbopack/Webpack)
- **Configuration**: Optimized for production builds with code splitting and tree shaking

### Code Quality
- **Linter**: ESLint
  - Next.js recommended config
  - Custom rules for TypeScript
- **Formatter**: Prettier
  - Integrated with ESLint
  - Auto-format on save
- **Type Checking**: TypeScript compiler (strict mode)

---

## ☁️ Infrastructure & Deployment

### Hosting
- **Frontend & Backend Hosting**: Vercel
  - Optimized for Next.js applications
  - Edge functions and serverless APIs
  - Automatic preview deployments
  - Global CDN

### Database Hosting
- **Provider**: Neon
  - Serverless PostgreSQL
  - Fast performance with connection pooling
  - Database branching for development
  - Scalable infrastructure

### CI/CD
- **Platform**: GitHub Actions
- **Pipeline Stages**:
  1. **Lint & Format**: ESLint and Prettier checks
  2. **Type Check**: TypeScript compilation
  3. **Unit Tests**: Vitest test suite
  4. **E2E Tests**: Playwright critical paths
  5. **Build**: Next.js production build
  6. **Deploy**: Automatic deployment to Vercel

### Monitoring & Logging
- **Application Monitoring**: Vercel Dashboard
- **Database Monitoring**: Neon Dashboard

---

## 🛡️ Security

### Security Measures
- HTTPS/TLS encryption (enforced by Vercel)
- Environment variable management (Vercel Environment Variables)
- SQL injection prevention (Drizzle ORM parameterized queries)
- CSRF protection via Next.js
- Input validation via zod
- Role-based access control (RBAC)

---

## 🔄 Related Documentation
- [Vision and Domain Analysis](./Vision-and-Domain-Analysis)
- [User Stories](./User-Stories)
- [Acceptance Test Cases](./Acceptance-Test-Cases)
- [Project Setup](./Project-Setup)
