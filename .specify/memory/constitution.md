<!--
Sync Impact Report
- Version change: unestablished -> 1.0.0 (initial constitution)
- Modified principles: None; all five template principle slots are defined.
- Added sections: Technical and Security Constraints; Delivery and Quality.
- Removed sections: None.
- Follow-up TODOs: None.
-->

# ContosoDashboard Constitution

## Core Principles

### I. Training-First, Offline-by-Default
The application MUST remain usable for its educational purpose without cloud services
or external runtime dependencies. Features MUST preserve the documented training-only
scope and MUST NOT describe mock authentication, sample data, or simplified controls as
production-ready. This keeps the project accessible for training and honest about its
limitations.

### II. Authorization Is Enforced at the Data Boundary
Protected pages and service operations MUST enforce authentication, role permissions,
and record-level access. Data returned or changed for a user MUST be scoped to that
user's authorized records; callers MUST NOT be trusted to supply their own access
decisions. Changes involving access control MUST consider cross-user access and
unauthorized direct object references. These checks are defense in depth for the
training implementation, not a substitute for production identity and security review.

### III. Keep Responsibilities Separated and Replaceable
Changes MUST follow the existing separation between UI, services, data access, and
models. Infrastructure that a feature may need to replace, such as file storage, MUST
be accessed through a focused interface when that abstraction is part of the feature
requirements. Business rules MUST remain in the appropriate service layer rather than
being duplicated across UI components. New abstraction layers require a concrete
feature need.

### IV. Verify Behavior, Especially Access and Data Integrity
Each change MUST be validated against its stated behavior and acceptance criteria.
New or fixed behavior MUST have focused automated tests where a suitable test setup
exists; otherwise, the change MUST include repeatable manual verification steps.
Authorization, user isolation, persistence, and failure paths MUST be included when
they are affected. Validation MUST use the narrowest relevant tests and build checks,
and failures MUST be reported rather than hidden.

### V. Prefer Small, Clear, Observable Changes
Implementation MUST follow established project conventions and solve the requested
problem with the smallest maintainable change. Unrelated refactoring and speculative
complexity MUST be avoided. Errors MUST be surfaced with useful context, and logs MUST
NOT expose credentials, secrets, or unnecessary personal data. User-facing behavior
and directly related documentation MUST remain consistent with the implementation.

## Technical and Security Constraints

- The application uses ASP.NET Core 10 and Blazor Server, with Entity Framework Core
  and SQL Server LocalDB for its training environment.
- Runtime behavior MUST work offline. Features MUST NOT introduce a required cloud
  account, cloud service, or external service dependency unless a separately approved
  specification explicitly changes this constraint.
- Mock authentication and authorization are training conveniences only. Production
  deployment requires a separately designed identity, security, privacy, and
  operational review; this constitution does not certify production readiness.
- Files and other sensitive user content MUST NOT be placed in web-accessible paths
  without an explicit authorization-checked serving mechanism. User-provided values
  MUST be validated before they are used in paths, queries, or persisted records.
- Feature specifications MUST state measurable performance or reliability targets
  when those qualities are material to the feature. Such targets MUST be verified
  rather than assumed.

## Delivery and Quality

- Feature work MUST have clear user outcomes and acceptance criteria before
  implementation. Plans and task breakdowns MUST remain traceable to those outcomes.
- Changes to persistence or data relationships MUST account for existing seed data and
  database initialization behavior, and must document any required update steps.
- Reviews MUST check scope, authorization impact, failure handling, data integrity,
  accessibility where UI changes apply, and consistency with this constitution.
- Documentation that describes changed behavior or limitations MUST be updated with
  the implementation.

## Governance

This constitution governs feature specifications, plans, implementation, and review.
When a feature appears to conflict with a principle, the conflict and its risks MUST be
documented in the feature specification or plan and approved by the project owner before
implementation. A feature-specific exception does not amend the constitution.

Amendments require a documented rationale and review of affected principles and active
work. The version MUST follow semantic versioning: MAJOR for incompatible governance
changes, MINOR for new principles or materially expanded requirements, and PATCH for
clarifications that do not change obligations. Contributors and reviewers MUST assess
compliance during planning and review; deviations MUST be made explicit rather than
silently treated as compliant.

**Version**: 1.0.0 | **Ratified**: 2026-12-22 | **Last Amended**: 2026-12-22
