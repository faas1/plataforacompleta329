# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. Its core purpose is to provide businesses with an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, a Notion-style workspace with rich editing and database functionalities, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), and PWA support with push notifications. The platform is built with a multi-tenant architecture to serve multiple organizations securely and efficiently.

## User Preferences
No specific user preferences were provided in the original `replit.md` file.

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend.

**Frontend:**
-   **Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern and responsive user interface.
-   **State Management & Routing:** React Query (TanStack) for data fetching and caching, React Router DOM for main routing, Wouter for sub-application routing.
-   **UI/UX:** The design emphasizes a professional appearance suitable for an executive platform, featuring a login page with biometric support and a clean layout. The application supports PWA installation and push notifications.
-   **Platform Detection:** Automatically detects mobile vs desktop and renders the appropriate UI (DesktopApp vs MobileApp) via `PlatformRouter`.

**Routing Architecture:**
The application uses a dual-router system:
1.  **Main Router (React Router DOM):** Handles primary routes at `/` level, including `/formulario/*` which renders `FormularioPage`.
2.  **Sub-Router (Wouter):** Handles routes within the Formulários Platform, with a base path of `/formulario`.

**Critical Routes:**
-   Formulários Page: `/formulario/admin/formularios`
-   Dashboard: `/dashboard`
-   Workspace: `/workspace`
-   Clientes: `/clientes` or `/clients`
-   WhatsApp: `/whatsapp`

**Backend:**
-   **Framework:** Express.js with TypeScript.
-   **Database:** PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based authentication.
-   **Architecture:** Multi-tenant design.
-   **Server Configuration:** Runs on port 5000, configured for Replit with `allowedHosts: ['all']`.
-   **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.

**Forms/Formulários System:**
-   **Active Implementation:** All forms functionality is handled by `server/routes/formularios-complete.ts`, which integrates with Supabase for forms and submissions.
-   **Supabase Integration:** Credentials stored in PostgreSQL `supabase_config` table, used by `getDynamicSupabaseClient()` and `getSupabaseClient()`. Supabase tables used include `forms`, `form_submissions`, `workspace_pages`, `workspace_databases`, and `workspace_boards`. Data flow prioritizes Supabase, falling back to local PostgreSQL if not configured. Configuration is available at `/configuracoes`.
-   **Unused File:** `server/routes/forms.ts` is **not** used and should not be modified.

**Deployment & Development:**
-   **Replit Environment:** Node.js 20, utilizing Replit's built-in PostgreSQL.
-   **Workflow:** `npm run dev` for development, `npm run build` for production build, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM is used for schema synchronization (`npm run db:push`).

## External Dependencies
The project integrates with several third-party services and APIs, many of which are optional and configurable via the application's UI:

-   **Supabase:** For synchronizing and storing form data, workspace pages, and boards.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks for financial data.
-   **Redis:** Recommended for caching (e.g., Upstash).
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.
-   **JWT_SECRET:** Essential for authentication, configured as a Replit Secret.
-   **SESSION_SECRET & DATABASE_URL:** Auto-configured by Replit.