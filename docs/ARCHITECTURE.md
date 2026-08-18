# ASAR — Architecture Overview

This document intentionally describes only the public, high-level architecture.

## Layers

### 1. Web experience
A responsive Next.js / React application serves public product pages, authentication, request discovery, and authenticated user workflows.

### 2. Server-side application layer
Server-side routes coordinate validation, moderation, account operations, and workflow actions rather than trusting sensitive state directly from the browser.

### 3. Data layer
Supabase/PostgreSQL stores account, request, assignment, trust, moderation, and operational data. Sensitive access is designed around authenticated sessions, Row Level Security, and trusted database/server operations.

### 4. Privacy boundary
Public request information is conceptually separated from private participant context such as sensitive contact/location details.

### 5. Trust and administration
Administrative and trust-related flows cover moderation, disputes, verification concepts, auditability, and platform oversight.

## Private implementation boundary

The following are intentionally not published here:

- application source code
- database schema and migrations
- API route implementation
- trust/reputation formulas
- moderation rules and internal workflows
- authorization policy definitions
- production credentials and deployment secrets

The purpose of this repository is portfolio demonstration, not source distribution.
