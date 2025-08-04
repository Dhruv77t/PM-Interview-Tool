# Overview

This is a PM Interview Practice application - an AI-powered feedback tool designed to help product management candidates improve their interview responses. The application allows users to input interview questions and their answers, then provides detailed AI feedback including scoring, strengths, improvements, and actionable recommendations.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript in a Single Page Application (SPA) structure
- **Build Tool**: Vite for fast development and optimized production builds
- **UI Framework**: shadcn/ui components built on Radix UI primitives with Tailwind CSS for styling
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Form Handling**: React Hook Form with Zod validation for type-safe form management

## Backend Architecture
- **Runtime**: Node.js with Express.js server framework
- **Language**: TypeScript with ES modules
- **API Structure**: RESTful API with `/api` prefix routing
- **Development Setup**: Hot reloading with Vite integration for full-stack development

## Data Storage
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Database Provider**: Neon Database (serverless PostgreSQL)
- **Schema Management**: Drizzle Kit for migrations and schema management
- **Current Storage**: In-memory storage implementation (MemStorage) as placeholder for database integration
- **Schema**: Basic user authentication schema with username/password fields

## Styling and UI
- **CSS Framework**: Tailwind CSS with custom design system variables
- **Component Library**: Comprehensive shadcn/ui component collection including forms, dialogs, cards, and feedback components
- **Design System**: Neutral color palette with light/dark mode support through CSS custom properties
- **Typography**: Inter font family for modern, readable interface
- **Icons**: Lucide React for consistent iconography

## Development and Build Process
- **Development**: TypeScript compilation with path aliases for clean imports
- **Build Process**: Vite for frontend bundling, esbuild for backend compilation
- **Code Organization**: Monorepo structure with shared types and schemas between client and server
- **Asset Handling**: Vite asset pipeline with support for static file serving

# External Dependencies

## Database and ORM
- **@neondatabase/serverless**: Serverless PostgreSQL database connection
- **drizzle-orm**: Type-safe ORM for database operations
- **drizzle-zod**: Integration between Drizzle schemas and Zod validation

## UI and Styling
- **@radix-ui/***: Complete set of accessible UI primitives (dialogs, forms, navigation, etc.)
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Type-safe variant API for component styling
- **clsx**: Conditional class name utility

## State Management and Data Fetching
- **@tanstack/react-query**: Server state management and caching
- **react-hook-form**: Form state management
- **@hookform/resolvers**: Form validation resolvers

## Development Tools
- **@replit/vite-plugin-runtime-error-modal**: Development error overlay
- **@replit/vite-plugin-cartographer**: Replit-specific development tooling
- **tsx**: TypeScript execution for development server

## Utilities and Helpers
- **zod**: Runtime type validation and schema definition
- **date-fns**: Date manipulation and formatting
- **nanoid**: Unique ID generation
- **cmdk**: Command palette component
- **embla-carousel-react**: Carousel/slider functionality