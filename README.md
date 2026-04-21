# Motion Interior Design Studio 🏛️

A premium, modern interior design platform built with **React**, **Vite**, **TypeScript**, and **Framer Motion**. This project features a fully dynamic frontend and a robust Admin Dashboard powered by **Supabase**.

![Motion Interior Design](https://images.unsplash.com/photo-1618221195710-dd6b41faaea6?auto=format&fit=crop&q=80&w=1200)

## ✨ Features

- **Cinematic Experience**: Immersive animations using Framer Motion.
- **Dynamic Content**: Every section (Hero, About, Services, Testimonials) is manageable via an Admin Panel.
- **Project Portfolio**: Categorized gallery with high-resolution image support and optimization.
- **Booking System**: Integrated consultation booking flow with real-time notifications.
- **Premium Admin Dashboard**:
  - Full Site Content Management.
  - Portfolio & Gallery control.
  - Testimonial management.
  - Global Branding & Logo settings.
  - Booking overview and status tracking.
- **Image Optimization**: Automatic compression for lightning-fast loading without compromising quality.

## 🚀 Tech Stack

- **Frontend**: React 19, TypeScript, Vite.
- **Styling**: Tailwind CSS, Lucide Icons.
- **Animation**: Framer Motion (`motion`).
- **Backend/Database**: Supabase (PostgreSQL).
- **Deployment**: Netlify (ready with `_redirects`).

## 🛠️ Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/rudranilchakraborty308-cloud/motion-interior-design.git
   cd motion-interior-design
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Environment Variables**:
   Create a `.env` file in the root directory and add your Supabase credentials:
   ```env
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Start Development Server**:
   ```bash
   npm run dev
   ```

## 📂 Project Structure

- `src/admin/`: All components and views for the Admin Portal.
- `src/components/`: Modular frontend components (Hero, Portfolio, etc.).
- `src/lib/`: Shared utilities and database configuration.
- `public/`: Static assets and deployment configurations.

## 🔐 Admin Access

The Admin Panel is accessible at `/admin`. Access is strictly restricted to authorized emails (configured in `src/admin/AdminApp.tsx`).

---

*Designed with ❤️ for luxury and performance.*
