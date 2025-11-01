# 🚀 CareerForge — Your Ambition, Forged in AI 🤖

**CareerForge** is your personal **AI-powered career coach** designed to turn your potential into your profession.
Stop just looking for a job — **actively build your dream career** with personalized AI guidance, resume feedback, and interview prep.

---

## 📸 Project Showcase

![CareerForge Screenshot](./public/screenshot.png)

---

## ✨ Core Features

* 🦾 **AI-Powered Resume Builder** — Get intelligent, data-driven suggestions to enhance and tailor your resume for any role.
* ✉️ **Smart Cover Letters** — Instantly generate professional cover letters customized for specific job descriptions.
* 🧠 **Technical Interview Prep** — Practice with AI-generated quizzes and challenges based on your skills and industry.
* 📈 **Dynamic Industry Insights** — Access real-time data on salary ranges, trending skills, and market opportunities.
* 🔐 **Secure Authentication** — User accounts and sessions powered by **Clerk**.

---

## 🛠️ Tech Stack

| Category            | Technology                                                                     |
| ------------------- | ------------------------------------------------------------------------------ |
| **Framework**       | [Next.js (App Router)](https://nextjs.org/)                                    |
| **AI Integration**  | [Google Gemini API](https://ai.google.dev/gemini-api)                          |
| **Database**        | [PostgreSQL (via Neon)](https://neon.tech/)                                    |
| **ORM**             | [Prisma](https://www.prisma.io/)                                               |
| **Authentication**  | [Clerk](https://clerk.com/)                                                    |
| **Styling**         | [Tailwind CSS](https://tailwindcss.com/) + [Shadcn UI](https://ui.shadcn.com/) |
| **Background Jobs** | [Inngest](https://www.inngest.com/)                                            |
| **Form Management** | [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/)      |
| **Deployment**      | [Vercel](https://vercel.com/)                                                  |

---

## 🏁 Getting Started

Follow these steps to get a copy of the project running locally for development and testing.

### 1️⃣ Prerequisites

You’ll need free accounts for the following services:

* **[Neon](https://neon.tech/)** → PostgreSQL database
* **[Google AI Studio](https://makersuite.google.com/)** → Gemini API key
* **[Clerk](https://clerk.com/)** → User authentication

---

### 2️⃣ Clone the Repository

```bash
git clone https://github.com/Abhi-2516/CareerForge.git
cd CareerForge
```

---

### 3️⃣ Install Dependencies

```bash
npm install
```

---

### 4️⃣ Set Up Environment Variables

Create two files in the root directory: `.env` and `.env.local`

```bash
cp .env.example .env
cp .env.example .env.local
```

Then open both files and fill in your credentials:

```bash
# NEON DATABASE URL
DATABASE_URL="postgres://YourNeonUser:YourNeonPassword@your-neon-host/neondb?sslmode=require"

# CLERK AUTHENTICATION
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_..."
CLERK_SECRET_KEY="sk_test_..."

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

# GOOGLE GEMINI API KEY
GEMINI_API_KEY="Your-Google-AI-Studio-Key..."
```

---

### 5️⃣ Push the Database Schema

Sync your Prisma schema with your Neon database:

```bash
npx prisma db push
```

---

### 6️⃣ Run the Project

Start the development server:

```bash
npm run dev
```

Your app will be running at 👉 **[http://localhost:3000](http://localhost:3000)**

---

## 🚀 Deployment on Vercel

This project is optimized for **Vercel** deployment.

1. Push your code to **GitHub**
2. Import your repo into **Vercel**
3. Add all environment variables in **Vercel → Project Settings → Environment Variables**
4. Override the default build command:

```bash
npx prisma db push && next build
```

5. Click **Deploy** — and you’re live! 🎉

---

## 💡 Future Enhancements

* 🎯 AI-driven career path recommendations
* 💬 Real-time mock interview simulations
* 📊 Personalized portfolio analytics
* 🧹 Integration with LinkedIn and Indeed

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repo
2. Create a new branch (`feature/awesome-feature`)
3. Commit your changes
4. Push to the branch
5. Open a Pull Request 🚀

---

## 🛡️ License

This project is licensed under the **MIT License** — feel free to use and adapt it.

---

### 🌟 Star the Repo

If you find **CareerForge** helpful, please consider giving it a ⭐ on GitHub — it helps more developers discover it!

---

**Built with ❤️ by [Abhi-2516](https://github.com/Abhi-2516)**
