# Next.js Coding Standards

A single-page, self-contained standards document for writing Next.js applications.

**Stack covered:** Next.js App Router · React Server Components · Route handlers

This document covers only what is **specific to Next.js**: the App Router, server versus
client components, data fetching and caching, environment variables, and the mistakes
that only appear when React runs on a server.

> All the general React rules — component design, state, hooks, forms, accessibility —
> still apply. Read the [React standards](https://github.com/henrywindson/react-guideline)
> alongside this document.

## Read it

| Method | Steps |
| --- | --- |
| Locally | Open [`index.html`](index.html) in a browser — no build step, no dependencies |
| Served | `npx serve .` then visit the printed URL |

The document is a single HTML file with inline CSS, a sticky sidebar for navigation, and
automatic light/dark theming via `prefers-color-scheme`.

## Rule levels

Every rule in the document is tagged with one of three levels:

| Level | Meaning |
| --- | --- |
| **MUST NOT** | Breaks the system or fails code review. No exceptions. |
| **SHOULD** | The expected way. Deviate only with a written reason in the pull request. |
| **TIP** | Helpful, not mandatory. |

When a rule does not fit your case, raise it *before* you deviate.

## Contents

1. How to use this document
2. App Router structure
3. Special files
4. Route groups & colocation
5. Server vs Client components
6. Placing the client boundary
7. Server-side data fetching
8. Client-side data fetching
9. Caching & revalidation
10. Route handlers
11. Server actions & mutations
12. Auth & protected routes
13. Navigation & params
14. Metadata & titles
15. Browser-only code
16. Environment variables
17. Images, fonts & static files
18. Styling & theming
19. Errors & not-found
20. Middleware
21. Performance
22. Build & deployment
23. Version upgrades
24. Building a page — the order of work
25. Review checklist — common mistakes

## Related standards

| Repository | Scope |
| --- | --- |
| [react-guideline](https://github.com/henrywindson/react-guideline) | Component design, state, hooks, forms, accessibility — **read this first** |
| [nodejs-guideline](https://github.com/henrywindson/nodejs-guideline) | Server-side layering, validation, responses, auth |

## Contributing

1. Edit [`index.html`](index.html) directly — keep the existing rule-level markup and
   section numbering intact.
2. Adding a section: add both the sidebar link and the section body so navigation stays
   in sync.
3. Keep React-general rules out of this document — they belong in `react-guideline`.
4. Open a pull request describing which rule changed and why.
