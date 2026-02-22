# 🕌 সিদ্দিক আকবর (র) ফাউন্ডেশন - Siddique Akbar (R) Foundation

A complete, production-ready website for a local Islamic welfare organization that collects Zakat during Ramadan.

## ✨ Features

- **Full Bangla language** interface
- **Islamic Green & Gold** themed design
- **Live Zakat Dashboard** with animated counters
- **Lantern Visualization** showing donation progress
- **Donor List** with anonymous donor support
- **Impact Section** with progress tracking
- **Donation Information** (bKash, Nagad, Bank details)
- **Admin Panel** with password protection
- **Mobile-first responsive** design
- **Smooth animations** and Islamic geometric patterns

## 🚀 Quick Start

### Prerequisites
- Node.js 18 or higher
- npm

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd <project-folder>

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📦 Deploying to Vercel

### Method 1: GitHub Integration (Recommended)

1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "Add New Project"
4. Import your GitHub repository
5. **Important Settings:**
   - Framework Preset: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Node.js Version: **20.x** (Settings → General → Node.js Version)
6. Click "Deploy"

### Method 2: Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# For production
vercel --prod
```

### ⚠️ Important: Node.js Version on Vercel

This project uses **Vite 7** which requires **Node.js 18+**. If you get build errors on Vercel:

1. Go to your Vercel project → **Settings** → **General**
2. Scroll to **Node.js Version**
3. Select **20.x** (recommended) or **18.x**
4. Re-deploy

The `.nvmrc` file is included to hint the Node version, but you may need to set it manually in Vercel settings.

## 🔐 Admin Panel

Access the admin panel by clicking the **lock icon** (🔒) at the bottom-right corner.

- **Default Password:** `siddique2025`
- **Features:**
  - Add new donations (name, amount, anonymous toggle)
  - View all donations
  - Confirmation messages

To change the admin password, edit the `ADMIN_PASSWORD` variable in `src/db.ts`.

## 🗂 Project Structure

```
├── index.html                        # Entry HTML
├── vercel.json                       # Vercel configuration
├── .nvmrc                            # Node.js version hint
├── package.json                      # Dependencies
├── vite.config.ts                    # Vite configuration
├── tsconfig.json                     # TypeScript configuration
├── src/
│   ├── main.tsx                      # React entry point
│   ├── App.tsx                       # Main app component
│   ├── index.css                     # Tailwind CSS + animations
│   ├── db.ts                         # localStorage database
│   ├── utils/
│   │   └── cn.ts                     # className utility
│   └── components/
│       ├── Navbar.tsx                # Sticky navigation
│       ├── HeroSection.tsx           # Hero with Bismillah
│       ├── AnimatedCounter.tsx       # Number animation
│       ├── DashboardSection.tsx      # Live stats dashboard
│       ├── VisualizationSection.tsx   # Lantern SVG visualization
│       ├── DonorListSection.tsx      # Donor table
│       ├── ImpactSection.tsx         # Progress & explanation
│       ├── DonationInfoSection.tsx   # Payment methods
│       ├── Footer.tsx                # Site footer
│       └── AdminPanel.tsx            # Protected admin panel
```

## 📝 Data Storage

This project uses **localStorage** for data persistence:
- Data persists per browser (survives page reloads)
- Pre-loaded with 8 seed donations for demonstration
- Admin can add new donations via the admin panel
- Data is per-user/per-browser (not shared between users)

**For a production setup with shared data**, you would need to:
1. Add a backend API (e.g., Next.js API routes)
2. Use a database (e.g., SQLite, PostgreSQL)
3. Deploy the backend alongside the frontend

## 🎨 Customization

### Payment Details
Edit `src/components/DonationInfoSection.tsx` to update:
- bKash number
- Nagad number
- Bank account details

### Contact Information
Edit `src/components/Footer.tsx` and `src/components/DonationInfoSection.tsx`

### Target Amount
Edit the `TARGET_AMOUNT` constant in:
- `src/components/VisualizationSection.tsx`
- `src/components/ImpactSection.tsx`

### Admin Password
Edit `ADMIN_PASSWORD` in `src/db.ts`

## 🛠 Tech Stack

- **React 19** — UI framework
- **Vite 7** — Build tool
- **TypeScript** — Type safety
- **Tailwind CSS 4** — Styling
- **localStorage** — Client-side data persistence

## 📄 License

© 2025 সিদ্দিক আকবর (র) ফাউন্ডেশন। সর্বস্বত্ব সংরক্ষিত।
