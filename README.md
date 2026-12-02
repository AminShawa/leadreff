# LeadReff: AI-Enabled CRM & Lead-Gen Platform

> 🔒 **Showcase repo.** LeadReff is a live product with real client data, so the source code is private. This page covers what I built and how it works. I'm happy to walk through the code in an interview.

🌐 **Live:** [leadreff.com](https://leadreff.com)

## The problem
Small service businesses (HVAC, roofing, personal-injury law) pay for leads, then lose them in spreadsheets, voicemail, and inboxes. They need someone to bring in the leads and a simple system to work them.

## What I built
LeadReff is both a **CRM** and a **done-for-you lead-generation service**. I run the ads, the leads land in each client's CRM, and clients can order more leads from inside the platform.

- **CRM & pipelines:** track every lead from first contact to closed job
- **Forms & surveys:** shareable links that feed responses straight into the CRM
- **Client portal:** each business logs into its own workspace (multi-tenant, role-based access)
- **Custom billing:** per-client subscriptions, per-lead pricing, and custom invoices, managed from a super-admin console
- **AI lead agent:** an agent built on Claude that works incoming leads, with a **human-approval gate** before it takes action and a **per-session budget cap**, so it's safe to run against real customer data

## My role
Everything: discovery with clients, product design, full-stack engineering, deployment, ad campaigns, and onboarding. It's the full forward-deployed loop: **discover → build → deploy → own the outcome**.

## Tech
React · TypeScript · Supabase (PostgreSQL, auth) · Claude API · Stripe

## Screenshots
**Marketing site** ([leadreff.com](https://leadreff.com))

![LeadReff homepage](screenshots/leadreff-1-homepage.png)

**Client portal**: lead credits, pipeline stats, and new leads at a glance

![LeadReff client portal](screenshots/leadreff-2-client-portal.png)
