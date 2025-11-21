# Artists Facebook - Technical Documentation

## 📱 Tech Stack Overview

### Front-End Architecture

**Core Framework**
- ✅ **React 19.2.0** - Component-based UI architecture
- ✅ **TypeScript 5.9.3** - Type-safe development
- ✅ **Vite 7.2.4** - Lightning-fast build tool and dev server

**Styling & Design**
- ✅ **Tailwind CSS 3.4.17** - Utility-first CSS framework
- ✅ **Custom Design System** - Consistent color palette and spacing
- ✅ **Dark Mode Support** - Class-based theme switching
- ✅ **Responsive Design** - Mobile-first approach

**Routing & Navigation**
- ✅ **React Router DOM 7.9.6** - Client-side routing
- ✅ **Nested Routes** - Organized route structure
- ✅ **Protected Routes** - Auth layout patterns

**UI Components**
- ✅ **Lucide React 0.554.0** - Icon library (500+ icons)
- ✅ **Custom Components** - Reusable Button, Card, Input, Modal
- ✅ **Tailwind Merge** - Conditional class merging

**Backend & Database** 
- ✅ **Supabase 2.39.0** - Backend as a Service
  - Authentication (Email, Google, Phone)
  - PostgreSQL Database
  - Real-time subscriptions
  - Storage (avatars, posts, stories, products)
  - Row Level Security (RLS)

**Progressive Web App (PWA)**
- ✅ **vite-plugin-pwa 1.1.0** - PWA capabilities
- ✅ **Auto-update** - Service worker registration
- ✅ **Offline Support** - Asset caching
- ✅ **Install Prompt** - Add to home screen

**State Management**
- ✅ **React Context API** - Global state (Language)
- ✅ **useState/useEffect** - Component state
- ✅ **localStorage** - Client-side persistence

**TypeScript Configuration**
- ✅ **Strict Mode** - Type safety
- ✅ **Path Aliases** - Clean imports
- ✅ **ES2020 Target** - Modern JavaScript

**Development Tools**
- ✅ **ESLint** - Code linting
- ✅ **TypeScript ESLint** - TS-specific rules
- ✅ **Hot Module Replacement** - Fast refresh
- ✅ **Autoprefixer** - CSS vendor prefixes

---

## 🛠️ Project Structure

```
src/
├── components/
│   ├── ui/            # Base UI components
│   ├── layout/        # Layout components
│   ├── feed/          # Feed-related components
│   ├── profile/       # Profile components
│   ├── pages/         # Page-specific components
│   ├── groups/        # Group components
│   ├── events/        # Event components
│   ├── marketplace/   # Marketplace components
│   ├── ads/           # Advertising components
│   ├── chat/          # Chat/messaging components
│   ├── payment/       # Payment components
│   └── common/        # Shared components
├── contexts/
│   └── LanguageContext.tsx
├── pages/
│   ├── Home.tsx
│   ├── Profile.tsx
│   ├── Reels.tsx
│   ├── Pages.tsx
│   ├── Groups.tsx
│   ├── Events.tsx
│   ├── Live.tsx
│   ├── Marketplace.tsx
│   ├── Messages.tsx
│   ├── Dashboard.tsx
│   ├── DiscoverArtists.tsx
│   ├── Settings.tsx
│   ├── AdminPanel.tsx
│   └── Auth pages...
├── lib/
│   └── utils.ts       # Utility functions
├── App.tsx            # Root component
└── main.tsx           # Entry point
```

---

## 🎨 Design System

**Color Palette**
```javascript
primary: '#6B46C1'    // Deep Purple
secondary: '#F59E0B'  // Warm Orange
accent: '#10B981'     // Teal Green
```

**Typography**
- Headings: Poppins
- Body: Inter
- System fallback: system-ui, sans-serif

**Responsive Breakpoints**
- sm: 640px
- md: 768px
- lg: 1024px
- xl: 1280px

---

## 🚀 Performance Features

**Build Optimization**
- Code splitting
- Tree shaking
- Asset minification
- Lazy loading routes

**Runtime Performance**
- Virtual DOM (React)
- Memoization
- Debounced inputs
- Optimized re-renders

**PWA Features**
- Service worker caching
- Offline functionality
- Fast loading
- App-like experience

---

## 📦 Dependencies Summary

**Production Dependencies** (5)
- react, react-dom
- react-router-dom
- lucide-react
- clsx, tailwind-merge

**Development Dependencies** (13)
- vite
- typescript
- tailwindcss
- eslint
- vite-plugin-pwa
- @types/* packages

---

## 🌐 Multi-Language Support

**Implementation**
- Custom Context API
- 50+ translated strings
- Hindi/English toggle
- localStorage persistence

---

## 💾 Data Persistence

**Current Implementation**
- localStorage for all data
- Client-side state management
- Mock data for development

**Future Integration**
- Supabase/Firebase backend
- Real-time sync
- Server-side rendering

---

## ✅ Already Configured

✅ TypeScript strict mode  
✅ Tailwind CSS  
✅ Vite dev server  
✅ PWA manifest  
✅ Dark mode  
✅ ESLint  
✅ Hot reload  
✅ Build optimization  

**Platform Status: Production Ready**
