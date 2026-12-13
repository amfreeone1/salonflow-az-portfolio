# SalonFlow AZ — Architecture and Validation Approach

This document describes the product at a conceptual level for a public portfolio. It is not a deployment diagram, security audit or guarantee of runtime behavior.

## Conceptual system shape

```mermaid
flowchart LR
    U[Customer or business user] --> UI[Web interface]
    UI --> A[Application logic]
    A --> D[(Data layer)]
```

The source project uses a React and TanStack web application, with Supabase/PostgreSQL and application-level validation. Technology references were checked against the source dependency manifest on 13 December 2026. The diagram deliberately omits operational topology and internal implementation details.

## Engineering objectives

- Present clear, localized customer journeys on mobile devices.
- Separate user-facing interactions from privileged operations.
- Validate input and enforce appropriate authorization at relevant boundaries.
- Preserve consistent appointment outcomes and actionable error messages.
- Review changes using explicit acceptance criteria and regression checks.

These are design objectives, not a claim that every control or workflow has been independently verified in production.

## Representative customer journey

| Step | Intended behavior |
| --- | --- |
| Discover | Find a suitable service or provider. |
| Choose | Select a service, specialist and available time. |
| Review | See appointment details before confirmation. |
| Confirm | Receive an accurate outcome, including clear feedback on failure. |
| Manage | Support appropriate appointment management by the business. |

The public directory interface was observed on 13 December 2026. The remaining journey is presented as intended product behavior, not proof of a completed real booking.

## Illustrative acceptance criteria

The following examples are design and test-planning material, not executed test cases or measured results.

| Scenario | Expected outcome |
| --- | --- |
| Valid appointment request | A clear result consistent with the accepted appointment state. |
| Missing required input | Actionable validation feedback. |
| Time no longer available | No misleading confirmation; appropriate feedback. |
| Unsuccessful request | No successful status is displayed. |

## AI-assisted verification workflow

I clarify requirements, review AI-generated implementation and test evidence, identify gaps, and coordinate corrective iterations. The source project contains build, lint, type-check and test scripts. A script's existence is not evidence of a passing run. Production readiness requires separate runtime evidence and review.

No private code, real customer records, credentials, detailed access rules or deployment configuration are included here.

[Return to case study](../README.md)
