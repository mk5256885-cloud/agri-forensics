# Agri Forensics Prototype

## Overview

This is a professional web application prototype for agricultural forensic case management - the Crop Failure Surveillance System (CFSS). It provides functionality for tracking agricultural failure cases, generating AI-powered analysis reports, and displaying dashboard statistics. The application is built as a full-stack TypeScript application with a React frontend and Express backend.

Key features:
- Dashboard with case statistics and system status
- New case submission with farmer and crop details
- Automated report generation with AI analysis data
- Bilingual support (English/Hindi) with global language toggle
- Professional government-style UI (marked clearly as "Prototype")

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state
- **Styling**: Tailwind CSS with custom theme variables
- **UI Components**: shadcn/ui component library (Radix primitives)
- **Charts**: Recharts for data visualization
- **Forms**: React Hook Form with Zod validation

The frontend follows a pages-based structure under `client/src/pages/` with shared components in `client/src/components/`. Custom hooks handle data fetching (`use-agri-data.ts`) and internationalization (`use-language.tsx`).

### Backend Architecture
- **Framework**: Express 5 on Node.js
- **Language**: TypeScript with ESM modules
- **Build**: esbuild for server, Vite for client
- **API Pattern**: RESTful endpoints under `/api/`

Routes are defined in `server/routes.ts` with typed schemas from `shared/routes.ts`. The storage layer (`server/storage.ts`) abstracts database operations.

### Data Storage
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Schema**: Defined in `shared/schema.ts` using Drizzle's table definitions
- **Migrations**: Managed via `drizzle-kit push`
- **Connection**: PostgreSQL via `pg` Pool, requires `DATABASE_URL` environment variable

Main tables:
- `cases`: Stores farmer information, crop details, and case status
- `reports`: Stores AI analysis reports with JSONB for flexible structured data

### Shared Code
The `shared/` directory contains code used by both frontend and backend:
- `schema.ts`: Database table definitions and Zod validation schemas
- `routes.ts`: API route definitions with input/output types

## External Dependencies

### Database
- **PostgreSQL**: Primary database (requires DATABASE_URL environment variable)
- **connect-pg-simple**: Session storage for Express sessions

### UI/Component Libraries
- **Radix UI**: Full suite of accessible primitives (dialog, dropdown, select, etc.)
- **shadcn/ui**: Pre-built components using Radix and Tailwind
- **Lucide React**: Icon library
- **Recharts**: Charting library for dashboard visualizations

### Build & Development
- **Vite**: Frontend dev server and build tool
- **esbuild**: Server bundling for production
- **Replit plugins**: Runtime error overlay, cartographer, dev banner

### Form & Validation
- **React Hook Form**: Form state management
- **Zod**: Schema validation (shared between frontend and backend)
- **drizzle-zod**: Generates Zod schemas from Drizzle tables