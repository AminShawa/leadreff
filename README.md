# LeadReff

Multi-tenant CRM and lead-generation platform for service businesses (HVAC, roofing, personal-injury law).

**Status:** Live at [leadreff.com](https://leadreff.com)<br>
**Source:** Private (the platform holds client data)

## Overview

LeadReff combines two things: a CRM that businesses use to manage their leads, and a managed lead-generation service. Leads from advertising campaigns are delivered into each client's workspace, and clients can order additional leads from inside the platform.

## Features

- **CRM and pipeline:** lead tracking from first contact through closed job, with a drag-and-drop pipeline board
- **Forms and surveys:** shareable links that write responses directly into the CRM
- **Client portal:** separate workspace per business with role-based access
- **Billing:** per-client subscriptions, per-lead pricing, and custom invoices managed from an admin console; card and bank payments through Stripe
- **AI lead agent:** a Claude-based agent that drafts actions on incoming leads; every outbound action requires human approval, and each session has a spending cap

## Tech

React, TypeScript, Supabase (PostgreSQL, auth), Stripe, Claude API

## Screenshots

Marketing site

![LeadReff homepage](screenshots/leadreff-1-homepage.png)

Client portal

![LeadReff client portal](screenshots/leadreff-2-client-portal.png)
