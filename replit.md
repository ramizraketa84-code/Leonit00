# TrimoO Community Hub

## Overview
A stunning professional landing page for streamer TrimoO, featuring an engaging welcome experience, social media integration, and sponsor showcases. Built with modern web technologies and optimized for visual excellence.

## Project Purpose
This website serves as the central hub for TrimoO's streaming community, providing:
- A welcoming first-visit experience asking visitors where they heard about TrimoO
- Easy access to all streaming platforms (Twitch, YouTube, TikTok, Kick)
- Professional sponsor showcase for OperaGX and Skinsplace
- Beautiful, responsive design with smooth animations

## Tech Stack
- **Frontend**: React 18, TypeScript, Tailwind CSS
- **UI Components**: Shadcn UI, Framer Motion
- **Icons**: React Icons (platform logos), Lucide React
- **Fonts**: Inter (body), Space Grotesk (headings)
- **Backend**: Express.js (static serving)
- **Build Tool**: Vite

## Key Features

### Welcome Modal
- Appears on first visit to ask "Where did you hear about TrimoO?"
- Features all four streaming platforms with official logos
- Stores selection in localStorage
- Beautiful backdrop blur and gradient effects

### Hero Section
- Animated gradient background with pulsing orbs
- Large profile avatar with gradient glow effect
- Prominent TrimoO branding with gradient text
- Smooth entrance animations using Framer Motion

### Platform Links
- Interactive cards for Twitch, YouTube, TikTok, and Kick
- Brand-accurate colors and logos for each platform
- Hover effects with scale and glow
- Staggered entrance animations
- Direct links to all channels

### Sponsors Section
- Dedicated showcase for OperaGX and Skinsplace
- Glass-morphism card effects
- Hover interactions with shadow and scale
- Professional presentation

## Design System

### Colors
- **Background**: Deep dark blue-gray (220 15% 8%)
- **Primary**: Vibrant purple (280 85% 65%)
- **Secondary**: Electric cyan (200 95% 55%)
- **Platform Colors**: Official brand colors for each platform

### Typography
- **Headings**: Space Grotesk (bold, gaming-friendly)
- **Body**: Inter (clean, readable)
- **Scale**: Responsive from mobile to desktop

### Animations
- Entrance animations with stagger effects
- Smooth hover transitions
- Gradient background animations
- Pulsing glow effects

## File Structure
```
client/
├── src/
│   ├── pages/
│   │   └── Home.tsx          # Main landing page
│   ├── components/ui/         # Shadcn components
│   ├── App.tsx                # App root with routing
│   └── index.css              # Global styles & utilities
├── index.html                 # HTML entry with SEO meta tags
server/
├── routes.ts                  # Express routes
└── index.ts                   # Server entry
```

## Recent Changes
- 2025-10-18: Initial implementation
  - Created stunning landing page with all sections
  - Implemented welcome modal with platform selection
  - Added animated gradient backgrounds
  - Integrated Framer Motion for smooth animations
  - Configured design system with proper colors and fonts
  - Added SEO meta tags and Open Graph properties

## Development

### Running Locally
The project uses a workflow named "Start application" which runs:
```bash
npm run dev
```

This starts both the Vite dev server (frontend) and Express server (backend) on the same port.

### Design Guidelines
All UI follows the specifications in `design_guidelines.md`:
- Dark theme only
- Consistent spacing and typography
- Proper use of Shadcn components
- Beautiful animations and transitions
- Fully responsive design

## User Preferences
- Dark mode only (gaming/streaming aesthetic)
- Professional but energetic visual style
- Emphasis on brand colors and platform identity
- Smooth, delightful interactions throughout
