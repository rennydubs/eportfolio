# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Personal portfolio site for Oliver Dubois. Single-page Next.js 13 App Router site deployed on Vercel. One route (`app/page.tsx`) composed of section components; all content lives in `lib/data.ts`.

Note: `CLAUDE.md` is listed in `.gitignore`, so this file is intentionally local-only.

## Commands

```bash
npm run dev      # next dev — local dev server (http://localhost:3000)
npm run build    # next build — production build
npm run start    # next start — run the production build
npm run lint     # next lint (extends next/core-web-vitals)
```

No test runner is configured. TypeScript is checked as part of `next build`; run `npx tsc --noEmit` for a standalone type check.

The contact form requires `RESEND_API_KEY` in `.env.local` for `actions/sendEmail.ts` to succeed in dev.

## Architecture

**Rendering model.** Next.js 13 App Router with `experimental.serverActions: true` (see `next.config.js`). `app/layout.tsx` is the only server entry; everything interactive is a `"use client"` component. The page tree is flat: `app/page.tsx` imports section components in display order (Intro → AboutGrid → Experience → Projects → Skills → Contact).

**Path alias.** `@/*` maps to the repo root (`tsconfig.json`). Use `@/components/...`, `@/lib/...`, `@/context/...`, `@/public/...` — never relative imports across top-level dirs.

**Content is data-driven.** `lib/data.ts` is the single source of truth for nav links, experiences, projects, and skills. React-icon elements are constructed eagerly via `React.createElement(...)` in this file (not JSX) so it can stay a plain `.ts` module. The `links` array is declared `as const` and its `name` union is re-exported as `SectionName` from `lib/types.ts` — add a nav section by appending to `links` and `SectionName` flows through automatically.

**Scroll-spy state.** Active nav section is tracked via two coordinated pieces:
- `context/active-section-context.tsx` — holds `activeSection` + `timeOfLastClick`.
- `lib/hooks.ts::useSectionInView(sectionName, threshold)` — each section component calls this; it wires up `react-intersection-observer` and only updates `activeSection` when `Date.now() - timeOfLastClick > 1000`. The 1s guard prevents the observer from clobbering a user's click-through to another section while the smooth scroll is still animating. When adding a new section, call `useSectionInView("NewName")` and spread the returned `ref` onto the section root.

**Smooth scrolling.** `components/smooth-scroll.tsx` initializes Lenis once at the root layout. Because Lenis hijacks the scroll loop, raw `window.scrollY` / native scroll events may not behave as expected — prefer IntersectionObserver (via the hook above) for scroll-driven UI.

**Theming.** `context/theme-context.tsx` toggles the `dark` class on `<html>` and persists to `localStorage`. The root layout hardcodes `className="dark"` on `<html>` so the initial server render is dark; the provider reconciles on mount. Tailwind is configured with `darkMode: "class"` — always pair colors with `dark:` variants.

**Server Actions.** `actions/sendEmail.ts` is a `"use server"` module used by `components/contact.tsx` via a form action. It validates with `lib/utils.ts::validateString`, then calls Resend with a React email template from `email/contact-form-email.tsx` (rendered through `@react-email/components`). Errors are returned as `{ error }` rather than thrown — the client uses `react-hot-toast` to surface them.

**Styling conventions.**
- Tailwind with custom `space` font variable (Space Grotesk, loaded in `app/layout.tsx` alongside Inter).
- Custom keyframes `aurora` and `shimmer` are defined in `tailwind.config.js` and consumed by `components/ui/aurora-background.tsx`.
- Use `lib/utils.ts::cn(...)` (clsx + tailwind-merge) when composing conditional class strings; it resolves Tailwind conflicts correctly.
- `components/ui/` holds primitive/presentational wrappers (`aurora-background`, `fade-in`, `glass-card`); section components live directly under `components/`.

**Metadata & OG.** SEO metadata and Open Graph config live in `app/layout.tsx`'s exported `metadata`. `app/opengraph-image.png` and `app/icon.png` are the Next.js convention files for favicon/OG.

## Conventions to preserve

- Every interactive component begins with `"use client"`. `lib/data.ts` is deliberately *not* a client module — keep it free of hooks/JSX.
- Adding a nav item: update `links` in `lib/data.ts`, create the section component with a matching `id={hash}` and `useSectionInView("Name")`, then slot it into `app/page.tsx`.
- Images in `public/` are imported as modules (e.g. `import project1Img from "@/public/project1.png"`) for `next/image` optimization — don't reference them by string path.
- `eslint-config-next` is the only lint config; `react/no-unescaped-entities` is disabled, so apostrophes in JSX text are fine.
