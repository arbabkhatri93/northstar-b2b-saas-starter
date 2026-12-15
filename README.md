# Northstar — B2B SaaS Starter

**A downloadable Next.js + Supabase foundation for building multi-tenant B2B SaaS products.**

> This is a public product overview only. The application source code is not in this repository; it is available from the [Gumroad product page](https://arbakhatri.gumroad.com/l/eygptz).

[View the live demo](https://b2btemp.vercel.app) · [Get the source template](https://arbakhatri.gumroad.com/l/eygptz) · [Product Hunt launch](https://www.producthunt.com/products/northstar-b2b-saas-starter?launch=northstar-b2b-saas-starter) · [Tenant-scoped CRUD and Supabase RLS article](https://dev.to/arbabali93/a-practical-checklist-for-tenant-scoped-crud-with-supabase-rls-21nk)

## What’s included

- Next.js and TypeScript app foundation
- Supabase authentication and database migrations
- Organizations, workspace membership, and Owner/Admin/Member/Viewer roles
- Invitation links and a tenant-scoped Projects CRUD example
- API keys, notifications, and audit history
- Optional Stripe billing adapter and a mock billing path for development
- Focused pgTAP row-level security tests for core tenant isolation

Projects are an example tenant-owned resource to adapt, not a full project-management suite. The RLS tests are focused regression checks, not a complete security certification.

## Buyer setup

You create and configure your own Supabase project and credentials. OAuth providers, invitation email delivery, and production payment processing require your own provider accounts and configuration. Stripe is optional; this template does not include a Safepay integration or preconfigured live payments.

## Who it’s for

Developers who want a working starting point for a multi-tenant B2B app and plan to adapt its product workflows, limits, legal policies, and provider integrations for their own business.

## Get started

The source download includes setup and deployment documentation. Check the product page for current price, included files, and delivery details: [Northstar on Gumroad](https://arbakhatri.gumroad.com/l/eygptz).

Built and sold by **AZQ**.
