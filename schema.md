# Content Schema (Prototype)

## Purpose
Define a minimal, enforceable structure for enterprise documentation so it can be:
- validated automatically
- localized reliably
- published predictably
- filtered by audience

## Required front-matter fields
These fields must exist on every document:

- title: string
- product: string
- version: string (e.g. 2025.1)
- audience: enum (system-admin | operator | installer)
- lastUpdated: date (YYYY-MM-DD)
- lifecycleState: enum (draft | reviewed | published | deprecated | archived)

## Optional front-matter fields
- securityLevel: enum (low | medium | high)
- validUntil: date (YYYY-MM-DD)
- tags: list of strings

## Content body requirements
Every document must include these headings:

- ## Overview
- ## Prerequisites
- ## Procedure
- ## Security Considerations
- ## Notes

## Terminology rules (prototype)
- Prefer “camera device” over “device” when referring to cameras
- Avoid vague phrases like:
  - “make sure everything is set correctly”
  - “as needed”
  - “etc.”

## Validation Logic (CI/CD-style)

The following rules would be enforced automatically in a content
publishing pipeline:

### Hard fail (publishing blocked)
- Any required front-matter field is missing
- `audience` or `lifecycleState` contains an invalid value
- One or more required content sections are missing

### Soft warning (publishing allowed, review required)
- Terminology inconsistency (e.g. "device" instead of "camera device")
- Vague or non-actionable language detected
- Missing optional metadata such as `tags` or `securityLevel`

### Lifecycle checks
- `deprecated` content triggers a warning banner
- `archived` content is excluded from publishing
- `validUntil` in the past triggers a warning

### Ownership
AI-assisted validation flags issues, but final approval
remains with a human reviewer.
