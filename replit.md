# AKANI STUDIO Portfolio

## Overview

AKANI STUDIO Portfolio is a dark-themed portfolio website featuring WebGL liquid background effects, multi-language support (Portuguese/English), and responsive design. The application showcases graphic design and video editing work with an immersive, grunge aesthetic. It includes an interactive image gallery with modal popups, parallax text movement effects, keyboard navigation shortcuts, and mobile-responsive design.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **UI Components**: Radix UI components with shadcn/ui design system for consistent, accessible interface elements
- **State Management**: React hooks (useState, useCallback, useEffect) for local component state
- **Routing**: Single-page application with section-based navigation (About, Projects, Contact)

### Design System
- **Theme**: Dark mode with grunge aesthetic using CSS custom properties
- **Typography**: Inter for body text, Playfair Display for headings, with custom font loading
- **Color Scheme**: Dark background (#0a0a0a), paper color (#1a1a1a), white ink (#ffffff), accent blue (#6366f1)
- **Responsive Design**: Mobile-first approach with Tailwind responsive utilities
- **Component Library**: shadcn/ui components for consistent styling and behavior

### Interactive Features
- **WebGL Canvas**: Custom liquid background shader with mouse interaction and deformation effects
- **Image Gallery**: Dynamic image loading with fallback format detection (.png → .jpg → .webp)
- **Parallax Effects**: Mouse-driven text movement for desktop users with requestAnimationFrame optimization
- **Keyboard Shortcuts**: 
  - 'L' for language toggle
  - 'P' for section navigation
  - 'Esc' for modal/menu closure

### Internationalization
- **Multi-language Support**: Portuguese and English translations
- **Language Toggle**: Custom hook (useLanguage) for managing language state
- **Content Management**: Centralized translation object with key-value pairs for all text content

### Performance Optimizations
- **Image Loading**: Progressive image format fallback system
- **Animation**: RequestAnimationFrame for smooth parallax effects
- **Mobile Optimization**: Conditional feature disabling on mobile devices
- **Code Splitting**: Vite's built-in code splitting for optimal loading

### Backend Architecture
- **Server**: Express.js with TypeScript
- **Database**: PostgreSQL with Drizzle ORM for type-safe database interactions
- **Session Management**: Connect-pg-simple for PostgreSQL session storage
- **Development**: Hot module replacement with Vite integration in development mode

### Data Layer
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Schema**: User authentication schema with username/password fields
- **Migrations**: Drizzle Kit for database schema management
- **Type Safety**: Full TypeScript integration with database schema types

### Asset Management
- **Static Assets**: Project images stored in `/public/assets/projects/` directory
- **Dynamic Loading**: Automatic image format detection and fallback loading
- **Build Process**: Vite handles asset optimization and bundling for production

## External Dependencies

### Core Framework Dependencies
- **React**: Frontend framework with React DOM for rendering
- **Vite**: Build tool and development server with hot module replacement
- **TypeScript**: Type safety across frontend and backend code
- **Express.js**: Backend web server framework

### UI and Styling
- **Tailwind CSS**: Utility-first CSS framework with PostCSS processing
- **Radix UI**: Accessible component primitives (@radix-ui/react-*)
- **shadcn/ui**: Pre-built component library with consistent design patterns
- **Lucide React**: Icon library for consistent iconography
- **class-variance-authority**: Component variant management
- **clsx**: Conditional className utility

### Database and ORM
- **Drizzle ORM**: Type-safe ORM for PostgreSQL database interactions
- **@neondatabase/serverless**: Serverless PostgreSQL database connection
- **Drizzle Kit**: Database migration and schema management tool
- **connect-pg-simple**: PostgreSQL session store for Express sessions

### Development Tools
- **@replit/vite-plugin-runtime-error-modal**: Development error overlay
- **@replit/vite-plugin-cartographer**: Development tooling for Replit environment
- **PostCSS**: CSS processing with Autoprefixer for browser compatibility

### Utilities and Helpers
- **@tanstack/react-query**: Server state management and caching
- **React Hook Form**: Form handling with @hookform/resolvers for validation
- **date-fns**: Date manipulation utilities
- **nanoid**: Unique ID generation
- **zod**: Runtime type validation and schema parsing

### WebGL and Canvas
- Custom WebGL shader implementation for liquid background effects with mouse interaction
- Canvas API for real-time graphics rendering and animation loops

### Font and Asset Loading
- Google Fonts integration for typography (Inter, Playfair Display, Architects Daughter)
- Custom asset loading system with format detection and fallbacks