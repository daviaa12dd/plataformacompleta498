# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration, PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## User Preferences
Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
-   **Frontend Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
-   **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
-   **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and universal browser-based printing (works with any printer without external software).

### Technical Implementations
-   **Backend Framework:** Express.js with TypeScript.
-   **Database:** Supabase PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based, designed for multi-tenant isolation.
-   **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
-   **Form System:** Multi-page wizard for public forms with page-level validation, progress tracking, and customizable pages.
-   **CPF Compliance Consultant System:** Utilizes a dual Supabase setup for workspace data and a global, multi-tenant CPF compliance cache. Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption, and automatic cost tracking. Includes PDF download functionality for individual and bulk compliance reports, with secure tenant isolation.
-   **CPF Compliance → WhatsApp Label Sync:** Automatic polling system that monitors CPF compliance status changes (approved/rejected) in Supabase Master and updates WhatsApp lead labels accordingly. Runs every 3 minutes via `cpfCompliancePoller.ts`, similar to the form submission sync pattern. Labels include "CPF aprovado" (Rosa) and "CPF reprovado" (Ciano/Turquesa).
-   **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Printing System:** 100% browser-based printing for any printer (thermal, inkjet, laser) via PDFKit + bwip-js for server-side PDF generation with embedded barcodes/QR codes, triggering the browser's print dialog. No external software required.
-   **Revendedora Feature Export System:** Comprehensive export configuration for the revendedora feature module, including all admin, reseller, and public pages, hooks, components, services, contexts, and layouts, integrated into the main application.

### System Design Choices
-   **Deployment Environment:** Node.js 20 on Replit.
-   **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
-   **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.
-   **Configuration Storage:** Supabase credentials can be stored in the database, a local file (`data/supabase-config.json`), or environment variables, with a defined priority for retrieval.

## Recent Changes
- **December 02, 2025:** Fixed critical encryption bug in Supabase credentials
  - **Issue:** Supabase credentials were being saved WITHOUT encryption but read WITH decryption, causing WhatsApp label sync to fail
  - **Fix:** Modified `server/routes/credentials.ts` to encrypt Supabase URL and anon key before database insertion (matching Evolution API pattern)
  - **Backward compatibility:** Added fallback mechanism in `credentialsDb.ts` and `supabaseClient.ts` to handle legacy unencrypted data
  - **Result:** Credentials configured via `/configuracoes` now work correctly for all integrations

- **December 02, 2025:** Major navigation restructuring completed
  - **Admin functionality moved to Produto page:** All revendedora admin routes now accessible via `/produto/admin/*`
  - **Revendedora redirects to reseller dashboard:** Removed admin/reseller selection screen - goes directly to reseller dashboard
  - **Produto sidebar updated:** Added "Plataforma de Vendas" section with 9 admin navigation items (Dashboard, Produtos, Pedidos, Revendedores, Solicitações, Comissões, Analytics, Personalização, Gamificação)
  - **Clean separation:** Admin features in Produto, Reseller features in Revendedora
  - All 12 admin pages preserved under new routes with CompanyProvider context

- **December 02, 2025:** Initial project setup completed
  - Installed all npm dependencies
  - Configured PostgreSQL database with Drizzle ORM
  - Applied database migrations (`npm run db:push`)
  - Successfully started development server on port 5000
  - Application is running with JWT authentication configured
  - System is operational in core mode with optional integrations disabled (Supabase, Redis, Sentry)

## Current Status
- **Application State:** Running and operational
- **Server:** Express + Vite development server on port 5000
- **Database:** PostgreSQL configured with all tables created
- **Authentication:** JWT_SECRET configured
- **Default Login:** admin@example.com (password generated on first startup - check server logs)

## Setup Instructions for New Users
1. The JWT_SECRET has been configured in Replit Secrets
2. Database tables have been initialized automatically
3. Run `npm run dev` to start the development server
4. Access the application at the Replit webview URL
5. Login with admin@example.com (check server logs for generated password)

## Optional Integrations (Currently Disabled)
The application runs in core mode with fallbacks. These integrations can be configured later:
-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching (currently using in-memory cache).
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.