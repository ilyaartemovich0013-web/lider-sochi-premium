# lider-sochi-premium
{
  "name": "lider-sochi-premium",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "14.2.3",
    "react": "18.2.0",
    "react-dom": "18.2.0",
    "framer-motion": "^10.16.4"
  }
}
export const metadata = {
  title: "Lider Sochi",
  description: "Ремонт квартир в Сочи под ключ",
};

export default function RootLayout({ children }) {
  return (
    <html lang="ru">
      <body className="bg-slate-950 text-white">{children}</body>
    </html>
  );
}
"use client";
import { motion } from "framer-motion";

export default function Home() {
  return (
    <main>

      {/* HERO */}
      <section className="h-screen flex items-center justify-center text-center bg-gradient-to-br from-blue-900 to-black">
        <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
          <h1 className="text-6xl font-bold bg-gradient-to-r from-blue-400 to-blue-700 bg-clip-text text-transparent">
            Ремонт квартир в Сочи под ключ
          </h1>
          <p className="mt-6 opacity-80">
            Гарантия качества • Бесплатный выезд • Лучшие цены
          </p>
          <button className="mt-8 px-8 py-4 bg-blue-600 rounded-xl hover:scale-105 transition">
            Заказать
          </button>
        </motion.div>
      </section>

      {/* SERVICES */}
      <section className="py-20 px-6 text-center">
        <h2 className="text-4xl mb-10 font-bold">Услуги</h2>

        <div className="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
          {["Ремонт квартир", "Дома", "Дизайн"].map((s, i) => (
            <div key={i} className="p-6 bg-white/5 rounded-xl">
              {s}
            </div>
          ))}
        </div>
      </section>

      {/* CONTACT */}
      <section className="py-20 text-center bg-slate-900">
        <h2 className="text-3xl mb-6">Контакты</h2>
        <p>+7 (862) XXX-XX-XX</p>
      </section>

    </main>
  );
}
module.exports = {
  content: ["./app/**/*.{js,ts,jsx,tsx}"],
  theme: { extend: {} },
  plugins: [],
};
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};
@tailwind base;
@tailwind components;
@tailwind utilities;
