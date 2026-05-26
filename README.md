# 🚀 AI & Full-Stack Projects Workspace

Welcome to the central repository for multiple AI-powered applications and full-stack projects. This workspace contains modern, high-performance web applications built with Next.js, Gemini AI, Supabase, MongoDB, and more.

---

## 📂 Repository Structure

This workspace is organized into separate standalone projects:

```text
.
├── ⚡ ai_saas/           # Modern AI SaaS Boilerplate (Next.js 15, Prisma, Supabase)
├── ⚖️ lawassist-ai/     # Intelligent Legal Assistant (Next.js 16, MongoDB, NextAuth)
└── 📦 mern-fs/          # Workspace placeholder for MERN stack projects
```

---

## 🌟 Projects Overview

### 1. [AI SaaS Platform](file:///c:/Users/ap775/OneDrive/Desktop/ai_saas-main/OneDrive/Desktop/ai_saas/README.md) (`ai_saas`)
A modern, high-performance AI SaaS boilerplate designed for rapid development. It features a complete credit-based system, atomic transactions, and a premium dark-themed UI.

*   **Key Features:**
    *   **Auth & Database:** Built-in Supabase Auth (SSR) and Prisma (PostgreSQL).
    *   **AI Integration:** Powered by Google Gemini Pro.
    *   **Credit System:** Atomic credit deduction (1 per call) with atomic transactions.
    *   **Usage Tracking:** Complete API usage tracking per user.
    *   **UI/UX:** Responsive, dark-themed premium SaaS interface.
*   **Tech Stack:** Next.js 15 (App Router), Supabase, Prisma v7, Tailwind CSS, Lucide Icons, Sonner.
*   **Getting Started:**
    ```bash
    cd ai_saas
    npm install
    # Setup your .env.local file
    npx prisma db push
    npm run dev
    ```

---

### 2. [LawAssist AI](file:///c:/Users/ap775/OneDrive/Desktop/ai_saas-main/OneDrive/Desktop/lawassist-ai/README.md) (`lawassist-ai`)
An intelligent legal tech application designed to simplify case management and legal research. It features conversational AI, context-separated cases, and document exporting.

*   **Key Features:**
    *   **Advanced AI Legal Aid:** Powered by Google Gemini 2.0 Flash for structured legal query resolution.
    *   **Case Management:** Separate chat contexts structured by case.
    *   **Interactive Chat:** Modern WhatsApp-style conversational interface.
    *   **PDF Export:** Export AI-generated legal advice to PDF in one click.
    *   **Authentication:** Secure access via NextAuth.js and Google OAuth.
*   **Tech Stack:** Next.js 16 (App Router), TypeScript, MongoDB (Mongoose), Tailwind CSS, shadcn/ui, jsPDF.
*   **Getting Started:**
    ```bash
    cd lawassist-ai
    npm install
    # Setup your .env.local file
    npm run dev
    ```

---

### 3. **MERN Full Stack** (`mern-fs`)
A workspace placeholder for MERN (MongoDB, Express, React, Node.js) full-stack development projects.

---

## 🛠️ Global Prerequisites

Before running any project, ensure you have the following installed:
*   [Node.js](https://nodejs.org/) (v18+)
*   [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
*   A running PostgreSQL database or Supabase account (for [ai_saas](file:///c:/Users/ap775/OneDrive/Desktop/ai_saas-main/OneDrive/Desktop/ai_saas/README.md))
*   A MongoDB Atlas connection string (for [lawassist-ai](file:///c:/Users/ap775/OneDrive/Desktop/ai_saas-main/OneDrive/Desktop/lawassist-ai/README.md))
*   Google Gemini API Key (from [Google AI Studio](https://aistudio.google.com/))
