# World 2070 Environmental Crisis System

## Overview

World 2070 is a full-stack React application built for a dystopian environmental monitoring scenario. Set in the year 2070, the application simulates an atmospheric crisis where oxygen levels have critically dropped worldwide. The system provides real-time environmental monitoring, oxygen level tracking, AI-powered crisis judgment capabilities, news feeds, and a visual gallery of the world's condition. The application is designed as an immersive experience with a dark, futuristic theme that reflects the severity of the environmental situation.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
The application uses a modern React-based architecture with TypeScript for type safety. The frontend leverages the Vite build system for fast development and optimized production builds. The user interface is built using shadcn/ui components with Radix UI primitives, providing a comprehensive set of accessible UI components. The styling system uses Tailwind CSS with custom dark theme variables and a futuristic design system featuring fonts like Orbitron for headers and Inter for body text.

State management is handled through React Query (TanStack Query) for server state synchronization, providing optimized data fetching, caching, and real-time updates. Client-side routing is implemented using Wouter for lightweight navigation between different sections of the application. The frontend includes animations and interactive elements using Framer Motion to enhance the user experience.

### Backend Architecture
The backend is built with Express.js using TypeScript and follows an ESM module structure. The server architecture implements a simple REST API with authentication capabilities. The application includes middleware for request logging, error handling, and JSON parsing. Routes are organized in a modular structure with separate handlers for authentication, oxygen readings, and AI judgment functionality.

The server uses an in-memory storage implementation by default, which can be easily swapped for a database implementation. This design pattern allows for rapid development and testing while maintaining the flexibility to scale to persistent storage solutions.

### Data Storage Solutions
The application is configured to use Drizzle ORM with PostgreSQL for production environments. The database schema defines three main entities: users (with role-based access), oxygen readings (with geolocation and environmental data), and AI judgments (for crisis decision tracking). The Drizzle configuration uses the Neon serverless PostgreSQL adapter for cloud deployment.

For development and demonstration purposes, the application includes a memory-based storage implementation that provides the same interface as the database layer, ensuring consistency across different environments.

### Authentication and Authorization
The authentication system implements a simple username/password mechanism with role-based access control. Users have different access levels (administrator, monitor) that determine their permissions within the system. Session management is handled through client-side storage with proper logout functionality.

### External Dependencies
The application integrates several key external services and libraries:

- **Neon Database**: Serverless PostgreSQL hosting for production data storage
- **shadcn/ui & Radix UI**: Component library providing accessible UI primitives
- **TanStack React Query**: Server state management and data synchronization
- **Framer Motion**: Animation library for enhanced user interactions
- **Tailwind CSS**: Utility-first CSS framework for styling
- **React Hook Form**: Form handling with validation
- **Zod**: Runtime type validation and schema validation
- **Wouter**: Lightweight client-side routing
- **Drizzle ORM**: TypeScript ORM for database operations

The frontend consumes mock external data sources for news feeds and environmental imagery to simulate real-world integrations. The oxygen calculation system uses environmental factors like temperature, altitude, and pollution indices to generate realistic readings.

The application is designed to be deployable on Replit with integrated development tools and can be easily extended to integrate with real environmental monitoring APIs, news services, and image galleries for production use.