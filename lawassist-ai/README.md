# ⚖️ LawAssist AI

**Your Intelligent Legal Assistant powered by Google Gemini 2.0 Flash.**

LawAssist AI is a modern legal tech application designed to simplify case management and legal research. It allows users to create cases, chat with an AI legal assistant to draft messages and get solutions, and export legal advice to PDF.

## 🚀 Features

*   **🤖 Advanced AI Legal Aid**: Powered by **Google Gemini 2.0 Flash**, capable of understanding complex legal queries and providing structured solutions.
*   **📂 Case Management**: Organize your legal inquiries into specific "Cases" to keep context separate.
*   **💬 Interactive Chat**: WhatsApp-style chat interface for natural conversation with the AI.
*   **📄 PDF Export**: Generate professional PDF reports of the AI's legal advice with one click.
*   **🔐 Secure Authentication**: Integrated with **NextAuth.js** and **Google OAuth** for secure user access.
*   **⚡ Real-time Performance**: Built on **Next.js 16** for blazing fast performance and SEO optimization.
*   **🎨 Modern UI**: Beautifully designed with **Tailwind CSS** and **shadcn/ui**.

## 🛠️ Tech Stack

*   **Framework**: [Next.js 16](https://nextjs.org/) (App Router)
*   **Language**: [TypeScript](https://www.typescriptlang.org/)
*   **Database**: [MongoDB](https://www.mongodb.com/) (Mongoose)
*   **AI Model**: [Google Gemini API](https://ai.google.dev/) (`gemini-flash-latest`)
*   **Styling**: [Tailwind CSS](https://tailwindcss.com/)
*   **Auth**: [NextAuth.js](https://next-auth.js.org/)
*   **PDF Generation**: `jspdf` & `html2canvas`

## ⚙️ Getting Started

### Prerequisites
*   Node.js 18+
*   MongoDB Atlas Account
*   Google Cloud Project (for OAuth & Gemini API)

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/Ayushkr2736/lawAssist_Ai.git
    cd lawAssist_Ai
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Environment Setup**
    Create a `.env.local` file in the root directory:
    ```env
    # NextAuth Config
    NEXTAUTH_URL=http://localhost:3000
    NEXTAUTH_SECRET=your_super_secret_key

    # Google OAuth (from Google Cloud Console)
    GOOGLE_CLIENT_ID=your_google_client_id
    GOOGLE_CLIENT_SECRET=your_google_client_secret

    # MongoDB (Atlas Connection String)
    MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/lawassist

    # AI Config (Google AI Studio)
    GEMINI_API_KEY=your_gemini_api_key
    ```

4.  **Run the development server**
    ```bash
    npm run dev
    ```

5.  Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📜 License

This project is licensed under the MIT License.
