# AI SaaS Platform

A modern, high-performance AI SaaS boilerplate built with **Next.js 15**, **Supabase**, **Prisma**, and **Google Gemini AI**.

## 🚀 Features

- **Auth & Database**: Built-in Supabase Auth (SSR) and Prisma (PostgreSQL).
- **AI Integration**: Powered by Google Gemini Pro.
- **Credit System**: Atomic credit deduction (1 per call) with atomic transactions.
- **Premium UI**: Dark-themed, responsive, and professional SaaS aesthetic.
- **Usage Tracking**: Monitor API usage per user.

## 🛠️ Tech Stack

- **Framework**: [Next.js](https://nextjs.org/) (App Router)
- **Database**: [Supabase](https://supabase.com/) & [Prisma v7](https://www.prisma.io/)
- **AI SDK**: [@google/generative-ai](https://www.npmjs.com/package/@google/generative-ai)
- **Styling**: Tailwind CSS
- **Notifications**: [Sonner](https://sonner.stevenlyui.com/)
- **Icons**: Lucide React

## 🏁 Getting Started

### 1. Clone & Install

```bash
git clone <your-repo>
cd ai_saas
npm install
```

### 2. Environment Setup

Copy `.env.example` to `.env.local` and fill in your keys:

```bash
cp .env.example .env.local
```

### 3. Database Initialization

```bash
npx prisma db push
npx prisma generate
```

### 4. Run Locally

```bash
npm run dev
```

## 📄 License

MIT
