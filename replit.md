# Leo Exam - Police Sergeant Exam Training Application

## Overview

Leo Exam is a comprehensive web application designed for practicing Police Sergeant exam questions for the 2568 examination year. It's a single-user application featuring a minimal Instagram-style design with a clean white (#F5F5F5), light blue (#60A5FA), and gray (#D1D5DB) color scheme. 

### Recent Updates (January 2025)
The system has been completely upgraded to support flexible exam sets with custom category distributions:
- **Multiple Exam Sets**: Create unlimited exam configurations with custom question distributions
- **New Category Structure**: Updated for 2568 exam format with 6 subjects (150 total questions)
- **Advanced Admin Panel**: Complete CRUD operations for exam sets and questions
- **CSV Import/Export**: Enhanced with new format and detailed logging
- **Real-time Monitoring**: Import logs and system statistics

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React.js with TypeScript for type safety and better developer experience
- **Styling**: Tailwind CSS with a custom design system following Instagram-style minimalism
- **UI Components**: Radix UI components wrapped in a custom design system located in `/client/src/components/ui/`
- **Routing**: Wouter for client-side routing with pages for home, exam, results, answer review, profile, and admin
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Build Tool**: Vite for fast development and optimized production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules for modern JavaScript features
- **API Design**: RESTful API with endpoints for questions, exam results, and admin operations
- **Storage**: In-memory storage with an abstraction layer (IStorage interface) for easy database migration
- **Data Validation**: Zod schemas for runtime type checking and validation

### Database Schema Design
- **Questions Table**: Stores exam questions with multiple choice options, correct answers, explanations, categories, and difficulty levels
- **Exam Results Table**: Tracks user performance including scores, time spent, category breakdowns, and user answers
- **Schema Management**: Drizzle ORM with PostgreSQL dialect for type-safe database operations

### Design System
- **Typography**: Sarabun font family for Thai language support
- **Color Palette**: 
  - Primary: Light blue (#60A5FA)
  - Background: Off-white (#F5F5F5)
  - Gray tones: (#D1D5DB)
  - Success/Error states with appropriate color coding
- **Spacing**: Generous whitespace following minimalist design principles
- **Components**: Consistent card-based layout with subtle shadows and rounded corners

### Exam System
- **Question Categories**: 5 subjects (Criminal Law, General Knowledge, Thai Language, English Language, General Abilities)
- **Exam Format**: 150 questions total (30 per category) with 3-hour time limit
- **Timer System**: Real-time countdown with low-time warnings
- **Answer Tracking**: User selections stored and validated against correct answers
- **Progress Tracking**: Visual progress indicators and question navigation

### Admin Panel
- **Authentication**: Simple password-based access or skip option for single-user setup
- **Question Management**: Full CRUD operations with filtering, searching, and pagination
- **Data Import/Export**: CSV support for bulk question import and result export
- **Dashboard**: Overview of questions count and exam statistics

## External Dependencies

### Core Framework Dependencies
- **React Ecosystem**: React 18 with TypeScript, React Router alternative (Wouter)
- **State Management**: TanStack Query for server state, React hooks for local state
- **Form Handling**: React Hook Form with Hookform Resolvers for validation

### UI and Styling
- **CSS Framework**: Tailwind CSS with PostCSS for processing
- **Component Library**: Radix UI primitives for accessible components
- **Icons**: Lucide React for consistent iconography
- **Animations**: Class Variance Authority for dynamic styling

### Database and Backend
- **Database**: PostgreSQL with Neon Database serverless driver (@neondatabase/serverless)
- **ORM**: Drizzle ORM for type-safe database operations
- **Schema Validation**: Drizzle-Zod for schema-to-Zod type generation

### Development and Build Tools
- **Build System**: Vite with React plugin for fast development
- **TypeScript**: Full TypeScript support across frontend and backend
- **Development Server**: Express.js with Vite middleware for seamless development

### Charts and Data Visualization
- **Chart Library**: Recharts for rendering score performance charts
- **Date Handling**: date-fns for date manipulation and formatting

### Session and Security
- **Session Management**: Connect-pg-simple for PostgreSQL session storage
- **Authentication**: Simple password-based admin access

### Utilities
- **CSS Utilities**: clsx and tailwind-merge for dynamic class composition
- **UUID Generation**: Built-in crypto.randomUUID for unique identifiers
- **Command Palette**: cmdk for search and command interfaces