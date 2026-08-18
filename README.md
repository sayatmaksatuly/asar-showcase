# ASAR

### Bilingual mutual-aid platform for Kazakhstan

> **Public portfolio showcase.** The production/source repository is private. This repository contains product documentation and interface screenshots only — no application source code, database schema, private API logic, or credentials.

ASAR is a social platform designed to connect people who need everyday non-emergency help with people nearby who are ready to volunteer. The product focuses on clear workflows, trust, privacy, accessibility, and respectful interaction.

## Product highlights

- **Help-request marketplace** — publish and discover requests for everyday assistance
- **Volunteer workflow** — respond to a request and participate in a structured help flow
- **Privacy-oriented design** — public request information is separated from sensitive participant context
- **Trust and reputation** — reviews, verification signals, achievements, and reputation concepts
- **Moderation & disputes** — reporting and administrative safety workflows
- **Accessibility controls** — reading-size and high-contrast options
- **RU / Қазақша** bilingual experience
- **Community pages** — product mission, principles, and FAQ
- **Authentication and onboarding**
- **Responsive web experience** for desktop and mobile-oriented layouts

## Product preview

### Landing page
<img src="assets/screenshots/01-home.png" alt="ASAR landing page" width="100%" />

### Accessibility controls
<img src="assets/screenshots/02-accessibility.png" alt="ASAR accessibility controls" width="100%" />

### Authentication
<img src="assets/screenshots/03-sign-in.png" alt="ASAR sign in" width="100%" />

### Product mission
<img src="assets/screenshots/04-about.png" alt="ASAR about page" width="100%" />

### Platform principles
<img src="assets/screenshots/05-principles.png" alt="ASAR principles" width="100%" />

### FAQ
<img src="assets/screenshots/06-faq.png" alt="ASAR FAQ" width="100%" />

### Help-request catalogue
<img src="assets/screenshots/07-requests.png" alt="ASAR requests catalogue" width="100%" />

## High-level architecture

```text
Responsive Next.js / React Experience
                 │
                 ▼
       Server-side application layer
 validation · moderation · safe workflows
                 │
                 ▼
        Supabase / PostgreSQL
       Auth · RLS · RPC · Storage
                 │
        ┌────────┴────────┐
        ▼                 ▼
 Privacy boundary      Trust / admin
 private context       moderation flows
```

Only the high-level architecture is shown publicly. Internal schema, sensitive workflow rules, moderation logic, authorization policies, and deployment configuration remain private.

## Technology profile

**Frontend:** Next.js, React, TypeScript, responsive UI  
**Backend & data:** Supabase, PostgreSQL, server routes, Row Level Security, RPC workflows  
**Security:** authenticated sessions, privacy-oriented data boundaries, admin authorization concepts  
**Quality:** automated test and CI foundations  
**Product:** RU/KK localization and accessibility controls

## What this project demonstrates

- full-stack product architecture
- authentication and authorization
- privacy-sensitive workflows
- relational data modelling
- moderation and administration concepts
- bilingual Kazakhstan-focused product development
- accessibility-aware interface design
- responsive social-product UX

## Project status

**Release candidate / active pre-production.**

The main product experience and core architecture are implemented. Production launch still requires environment-specific security checks, staging validation, infrastructure configuration, and final QA.

## More information

- [Product overview](docs/PRODUCT_OVERVIEW.md)
- [Architecture overview](docs/ARCHITECTURE.md)
- [Portfolio / usage notice](NOTICE.md)

## Author

**Sayat Maksatuly**  
Astana, Kazakhstan  
GitHub: [@sayatmaksatuly](https://github.com/sayatmaksatuly)

---

**Source code is private.** This repository is intended only to demonstrate the product, design, architecture, and implemented capabilities.
