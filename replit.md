# Islamic Quran Application

## Overview

This is a comprehensive Islamic web application built with React, TypeScript, Express, and Drizzle ORM. The application provides an integrated platform for reading and listening to the Quran, practicing daily adhkar (remembrances), using an electronic tasbih (prayer counter), and reading prophetic stories. The application features a bilingual interface with Arabic as the primary language and supports both RTL (right-to-left) and LTR layouts. It emphasizes reverent design principles with Islamic aesthetics including geometric patterns and a green/gold color scheme.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server with HMR (Hot Module Replacement)
- Wouter for lightweight client-side routing instead of React Router
- TanStack Query (React Query) for server state management and data fetching

**UI Component System**
- Shadcn/ui component library with Radix UI primitives for accessible, headless components
- Tailwind CSS for utility-first styling with custom Islamic-themed design tokens
- CSS variables for theming with light/dark mode support
- Custom Arabic typography system using Google Fonts (Amiri, Cairo, Tajawal, Noto Naskh Arabic)

**State Management**
- React Context API for theme management (ThemeProvider)
- TanStack Query for server state with aggressive caching (staleTime: Infinity)
- Local component state with React hooks for UI interactions

**Design System**
- RTL-first layout supporting Arabic language
- Islamic color palette: Primary green (150° hue), accent gold/amber (42° hue)
- Responsive design with mobile-first approach
- Bottom navigation for mobile, top navigation for desktop
- Custom elevation system using box shadows and opacity overlays

### Backend Architecture

**Server Framework**
- Express.js for HTTP server with middleware pipeline
- Node.js HTTP server wrapper for potential WebSocket support
- Custom request logging middleware tracking response times and status codes

**API Design**
- RESTful API endpoints under `/api` prefix
- Proxy pattern to external Quran API (api.alquran.cloud/v1)
- Endpoints transform and normalize external API responses
- Static file serving for production builds via express.static

**Data Layer**
- Drizzle ORM configured for PostgreSQL (via Neon serverless driver)
- Database migrations managed via drizzle-kit
- Schema-first approach with TypeScript types derived from Drizzle schemas
- In-memory storage fallback (MemStorage class) for development/testing

### External Dependencies

**Third-Party APIs**
- Al Quran Cloud API (https://api.alquran.cloud/v1) for Quran text, translations, and audio recitations
- API provides surah metadata, ayah text in Uthmani script, and reciter information

**Database**
- PostgreSQL database via Neon serverless (@neondatabase/serverless)
- Connection pooling handled by Neon's serverless driver
- Database URL configured via environment variable (DATABASE_URL)

**Font Services**
- Google Fonts CDN for Arabic typography (Amiri, Cairo, Tajawal, Noto Naskh Arabic)
- Preconnect optimization for faster font loading

**Build & Development Tools**
- Replit-specific plugins for development banner, error overlay, and cartographer
- ESBuild for server-side bundling with selective dependency bundling
- PostCSS with Tailwind CSS and Autoprefixer for CSS processing

**Authentication & Session Management**
- Basic user schema defined but authentication not fully implemented
- Session storage prepared (connect-pg-simple for PostgreSQL sessions)
- Password hashing and JWT libraries included but not actively used

**UI Enhancement Libraries**
- Framer Motion for animations (tasbih ripple effects, page transitions)
- Embla Carousel for touch-friendly carousels
- CMDK for command palette functionality
- React Hook Form with Zod validation for future form implementations