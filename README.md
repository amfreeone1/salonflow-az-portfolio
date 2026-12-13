# SalonFlow AZ — Public Product & Engineering Case Study

An independent, AI-assisted SaaS project for appointment booking and business management in Azerbaijan's beauty and personal-care sector.

- **Role:** Founder / AI-assisted product development
- **Status:** In development and validation; public web interface available
- **Website:** [salonflowaz.com](https://salonflowaz.com/)
- **Public discovery interface:** [Salon and specialist directory](https://salonflowaz.com/salonlar)
- **Contact:** [LinkedIn](https://www.linkedin.com/in/hafiz-shafiyev/)

This repository is a public case study, not the private product source or a certification of production readiness.

## Product problem

Small beauty businesses often coordinate appointments across calls, messages and manual notes. SalonFlow AZ aims to simplify service discovery, appointment selection and appointment management in a localized digital product.

## Product scope and evidence

| Area | What this case study establishes |
| --- | --- |
| Service discovery | The directory interface was observed on 13 December 2026, with search/filter controls, provider listings and profile links. |
| Appointment booking | Intended customer journey: choose a service, specialist and available time, then receive a clear outcome. End-to-end production behavior is not certified here. |
| Business operations | Intended owner workflows include managing appointments, services and working hours. Current production coverage is not independently established by this case study. |
| Additional workflows | Recovery, waitlist and notification capabilities are development and validation areas; availability is not asserted. |

The directory observation was made in an existing browser session, not an independent anonymous-user test. No real booking or payment was created for this portfolio review. No claim of paying users, customer adoption, revenue, complete feature availability or release readiness is made.

## My contribution and AI-assisted workflow

As the founder, I define product requirements and priorities, coordinate AI-assisted implementation and integrations, review generated deliverables, and organize validation and defect analysis. I use AI extensively for implementation, debugging and test-related work. This is independent project experience, not employment as a full-stack engineer or a claim of unaided coding.

One important challenge is preventing a failed or invalid appointment request from being presented to a customer as successful. My approach is to define expected behavior, consider failure cases, review implementation and test evidence, and distinguish verified outcomes from assumptions.

## Technology

The following technology families were confirmed against the product's dependency manifest on 13 December 2026. This does not establish the deployed build version or runtime health.

- TypeScript and React 19
- TanStack Router / TanStack Start and Vite 8
- Supabase / PostgreSQL
- Tailwind CSS 4 and Nitro
- Zod for validation

See [Architecture and validation approach](docs/ARCHITECTURE.md) for a high-level explanation.

## How I approach quality

- Define acceptance criteria before reviewing implementation.
- Check positive and negative paths, and distinguish planned tests from actual results.
- Review defects and regression risks; avoid treating a successful build as proof of production readiness.
- Keep privileged data and operational details outside public portfolio material.

The source project has build, lint, type-check and test scripts. This case study does not publish or independently certify their current results.

## Portfolio boundary

The product source and internal engineering records remain private. This public case study intentionally excludes proprietary code, credentials, real customer data and operational configuration. I can discuss the product problem, my contributions and validation approach in a technical interview without exposing confidential materials.
