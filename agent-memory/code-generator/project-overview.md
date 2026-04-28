---
name: Project Overview
description: Herness Art Museum - pure frontend SPA art museum website demo
type: project
---

Herness Art Museum is a pure frontend SPA built with React 19, TypeScript, Vite 6, Tailwind CSS v4, React Router v7, and Lucide React icons.

**Why:** Demo project to showcase an art museum website with exhibitions, artworks, visitor info, bilingual support (zh/en), and responsive design.

**How to apply:** All data is static TS constants. No backend. Language switching via React Context + localStorage. Mobile nav via hamburger menu + slide-out drawer.

Key technical decisions:
- Tailwind CSS v4 with @tailwindcss/vite plugin (CSS-first config via @theme in globals.css)
- React Router v7 with createBrowserRouter
- Custom i18n via LanguageContext (not i18next)
- Image lazy loading via Intersection Observer hook
- Toast notifications via ToastContext
- Line-clamp utilities defined manually in globals.css (not a Tailwind plugin)
