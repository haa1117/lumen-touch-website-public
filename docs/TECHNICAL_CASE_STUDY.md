# Technical Case Study

## Context

We created the Lumen Touch website as the app's public home for product information and legal pages.

## Goal

Explain the product quickly and keep the legal pages available.

## Approach

Share the code base with the app and keep the site small.

## Key decisions

- **Showing an effect in the browser.** the page includes a phone frame that plays the effect.
- **One code base for app and site.** both are built from the same React project.
- **A form that resists spam.** a small sum puzzle and server-side handling sit in front of submissions.

## Technology

| Layer | Technology |
|---|---|
| Front end | React 19, TypeScript, TanStack Start, Tailwind CSS |
| Data | Supabase |
| Email | React Email |
