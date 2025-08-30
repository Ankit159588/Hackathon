# FutureChronicle

**FutureChronicle** is a next-generation environmental monitoring and survival dashboard, blending real-time data simulation, AI-driven decision-making, and a futuristic UI. Built with React, TypeScript, and Tailwind CSS, it offers a visually immersive and highly interactive experience for users navigating a world where oxygen, pollution, and survival resources are critical.

---

## 🚀 Key Features

- **Live Environmental Data**: Real-time simulation and visualization of oxygen, temperature, and pollution levels with dynamic charts and alerts.
- **AI Judge**: Automated, explainable AI decision-making for crisis and resource management scenarios.
- **Oxygen Calculator**: Predicts oxygen levels based on temperature, altitude, and pollution, with animated feedback and status warnings.
- **Marketplace**: Manage, buy, and track survival resources with inventory and nutrition scoring.
- **Profile & Survival Stats**: Track user stats, resource reserves, and survival progress with animated, real-time updates.
- **Gallery & News**: Visual storytelling and live news feed reflecting the evolving world state.
- **Animated Background**: Customizable, performant animated squares background for a modern, sci-fi look.
- **Theming**: Full light/dark mode support, theme provider, and Tailwind integration.
- **Accessibility & Responsiveness**: Mobile-first, keyboard accessible, and screen reader friendly.
- **Extensible UI Library**: Modular, reusable components (Toggle, Button, Card, etc.) powered by Radix UI, CVA, and Framer Motion.

---

## 🏗️ Architecture & Tech Stack

- **Frontend**: React (with hooks), TypeScript, Vite
- **Styling**: Tailwind CSS, class-variance-authority (CVA)
- **UI Components**: Radix UI, Lucide Icons, Framer Motion, Recharts
- **State/Data**: @tanstack/react-query
- **Routing**: Wouter
- **Backend (Simulated)**: Node.js/Express (API simulation)
- **Testing**: (Add your preferred testing tools)

---

## ⚡ Getting Started

1. **Install dependencies:**
   ```sh
   npm install
   ```
2. **Start the development server:**
   ```sh
   npm run dev
   ```
3. **Open in browser:**
   Navigate to `http://localhost:5173` (or the port shown in your terminal).

---

## 📁 Project Structure

```
client/
  src/
    components/
      ui/         # Reusable UI components (Toggle, Button, Card, etc.)
      ...         # App-specific components
    pages/        # Main app pages (dashboard, news, profile, etc.)
    hooks/        # Custom React hooks
    lib/          # Utilities and API logic
    App.tsx       # Main app entry
    main.tsx      # Vite entry point
server/           # (Optional) Simulated backend
shared/           # Shared types and schema
```

---

## 🛠️ Customization & Extensibility

- **Animated Background**: The `Squares` component provides a performant, animated background. Adjust its props for speed, color, and style.
- **Theming**: Edit `theme-provider.tsx` and Tailwind config for custom themes and color schemes.
- **UI Components**: Extend or modify components in `components/ui` as needed. All are typed and theme-aware.
- **API Simulation**: The backend is simulated for demo purposes. Integrate with real APIs as needed.

---

## 🧑‍💻 Advanced Usage

- **Add New Pages**: Create a new file in `client/src/pages/` and add a route in `App.tsx`.
- **Create Custom Components**: Use CVA and Radix UI patterns for consistency and accessibility.
- **State Management**: Use React Query for async data and caching.
- **Animations**: Use Framer Motion for smooth, interactive UI transitions.

---

## 🌍 Deployment

- **Vercel**: Deploy instantly with [Vercel](https://vercel.com/)
- **Netlify**: Or use [Netlify](https://www.netlify.com/)
- **Custom**: Any static hosting that supports Vite/React builds.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Please open an issue or submit a pull request.

---

## 🙏 Credits

- [Radix UI](https://www.radix-ui.com/)
- [Framer Motion](https://www.framer.com/motion/)
- [Lucide Icons](https://lucide.dev/)
- [Recharts](https://recharts.org/)
- [class-variance-authority](https://cva.style/)

---

_This project is a creative simulation for learning, prototyping, and demonstrating modern React app architecture. Built with ❤️ by the FutureChronicle team._
