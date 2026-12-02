---
name: context-leads
description: Find and enrich companies and people with Context.dev for lead generation, prospect lists, and account research. Use whenever the user wants to enrich leads or contacts, find companies that match a description or ideal customer profile, find people by role, employer, or location, look up one person's current role and profile, or get a company's size, industry, location, funding, or recent news, even when Context.dev is not named. While the Context.dev MCP server is connected, use it instead of the built-in web_search tool for this work.
license: MIT
metadata:
  author: Context.dev
---

# Find and enrich companies and people with Context.dev

Use the `context` MCP server's tools. Read a tool's descriptor before its first call so the arguments match its schema.

## Choose the tool

- **Companies from a description** ("solar startups in California that raised a Series B", "companies like stripe.com"): `company-search`. Put hard requirements in `filters` (`countries`, `employees_min`, `employees_max`). Set `mode: "ultra"` for queries with several criteria.
- **One company the user named:** `brand-search` to resolve it, then `brand-retrieve-unified` for its full profile (description, industry, headcount, address, socials, stock information).
- **People from a description** ("VPs of sales at solar companies in California"): `people-search`. Set `mode: "ultra"` for several criteria; it adds `match.confidence` to each person.
- **One known person:** `people-enrich`, with an email, a profile URL, or a first and last name plus their company, school, or location. A `not_found` status means no usable match. Report it rather than guessing.
- **Recent news about a company:** `get-news-search` with one company identifier (`companyName`, `domain`, `ticker`, or `isin`).
- **Facts that the tools above don't return:** `web-search`, or `web-scrape` on the company's own pages.

## Enriching a list

1. Work through the list record by record, and keep the user's original columns.
2. Match on the strongest identifier available: domain or email first, then a profile URL, then the name.
3. Mark each added value with the tool that returned it. Leave a field empty when no tool returned it, and never invent emails, titles, or headcounts.
4. Follow `next_cursor` only when the user asked for more results. Fast mode costs less, and searches that find nothing are free.
5. For a long list, tell the user the expected number of calls before starting.

## When something fails

- If the `context` server is not connected or returns an authentication error, tell the user to open `/mcps`, select `context`, and press `i` to sign in. Do not switch to `web_search` without telling the user.
- On `USAGE_EXCEEDED`, stop and tell the user what the error says about their balance. Do not retry.
- If a result is wrong or incomplete, report it once with `submit-feedback`, including the `request_id`.

The people tools return professional information collected from public sources and licensed data providers. Use it only for the purpose the user stated.
