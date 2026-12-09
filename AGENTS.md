# REXAR — Agent Instructions

## Mission
Build REXAR as a real bilingual custom-software company platform, not merely a marketing mockup. Work in this repository, preserve existing work, and deliver in small verifiable stages.

## Product
- Brand: REXAR
- Tagline: BUILD BEYOND LIMITS.
- Positioning: We transform ideas into powerful digital products.
- Audience: individuals and businesses
- Commercial focus: custom software development and delivery

## Required experience
Public pages: Home, About, Services, Projects/Portfolio, How We Work, Request a Project, Contact, FAQ.
Services: Website Development, Web Application Development, Desktop Software, Mobile Applications, Business Management Systems, Custom Software, AI Solutions, API Development & Integrations.
Internal roles: Admin, Project Manager, Developer, Client.
Core workflow: client request → review/clarification → quotation → client acceptance → project/milestones/tasks → QA → delivery/support.

## Engineering rules
- Inspect the existing repository before making changes.
- Never replace the project wholesale or delete working features without a clear reason.
- Never invent customers, testimonials, completed projects, prices, certifications, or business contact details. Label concept work as concept work.
- Do not claim that a form, login, payment, upload, notification, or dashboard works unless it is connected to a real backend and tested.
- Enforce authorization on the server, not only in the UI. Validate inputs server-side and isolate each client's data.
- Never commit secrets, API keys, credentials, or private customer data.
- Prefer free tiers, but verify current limits. Do not enable paid services or create billable resources without explicit approval.
- Do not implement real payment collection until a provider and guardian-approved business arrangements are configured. Manual payment records can be added later.
- Keep Arabic RTL and English LTR complete and consistent.
- Add tests and run lint, typecheck, tests, and production build before claiming success.
- Use feature branches and pull requests where repository state allows. Keep commits focused.
- Document setup, environment variables, deployment, migrations, security assumptions, and manual steps.

## Staged delivery
1. Public bilingual responsive website and accessible design system.
2. Backend, database schema/migrations, secure authentication, and authorization.
3. Project request intake and client portal.
4. Admin review and quotation management.
5. Project manager and developer workspaces.
6. Messages, notifications, files, support, and finance records.
7. Security review, automated tests, CI/CD, deployment, and operational documentation.

## Current baseline
The repository was initially empty. Start with the public website. Clearly identify all backend-dependent features as not yet connected. Do not fabricate functionality to make a demo look complete.
