# Integrating the `login-1` component

## 1. Check project prerequisites

This component needs a **Next.js + TypeScript + Tailwind + shadcn** project (it uses
`next/image` and the shadcn `@/components/ui` alias convention).

**If you don't have a project yet:**
```bash
npx create-next-app@latest my-app --typescript --tailwind --eslint
cd my-app
npx shadcn@latest init
```

**If you have a project but haven't run shadcn's CLI yet**, run `npx shadcn@latest init`.
This matters even though this component isn't a shadcn-registry component itself: shadcn's
init sets up the `@/components/ui` path alias (in `tsconfig.json` / `components.json`) and
the CSS variable / Tailwind theming convention this component's classes rely on
(`bg-[var(--color-bg)]`, etc.). Without that alias, the `import Component from
"@/components/ui/login-1"` in `demo.tsx` will fail to resolve.

**Confirm your components path.** Check `components.json` (created by shadcn init) for:
```json
{ "aliases": { "components": "@/components", "ui": "@/components/ui" } }
```
If it points somewhere other than `components/ui`, either update the alias or place the
files at that path instead — keeping components under a single, predictable `ui` folder is
what makes the shadcn-style copy-paste workflow work.

## 2. Add the files

Copy these into your project (already prepared in this folder):
- `components/ui/login-1.tsx` — the component (bug fixed: `onSubmit` now correctly
  receives the event instead of referencing an undefined `e`)
- `components/ui/demo.tsx` — usage example

## 3. Install dependencies

```bash
npm install next
```
(`next` is almost certainly already installed if this is a Next.js app — only needed if
you're dropping this into a non-Next React app, in which case swap `next/image` for a
plain `<img>` tag instead.)

No extra icon library is required — the social icons are inline SVGs already, so
`lucide-react` isn't needed for this component.

## 4. Add the theme tokens

Append `app/theme-tokens.css`'s contents to your `app/globals.css` (Tailwind v4). If
you're on Tailwind v3, drop the two `@import` lines and merge the `:root` / `.dark`
variables into your existing `globals.css` or reference them via `tailwind.config.js`
`theme.extend.colors`.

`tw-animate-css` isn't used by this component directly, but it's part of the supplied
CSS block — install it if you don't already have it:
```bash
npm install tw-animate-css
```

## 5. Use it

```tsx
import { DemoOne } from "@/components/ui/demo";

export default function Page() {
  return <DemoOne />;
}
```

## Notes / things you may want to adjust

- **Image asset**: the right-side panel uses a Pexels stock photo URL directly. If your
  Next.js config restricts `next/image` to specific domains, add `images.pexels.com` to
  `images.remotePatterns` in `next.config.js`, or swap in your own asset.
- **Props**: `Page` (the default export) takes no props today — it's a self-contained
  screen. If you want to wire up real auth, you'll want to lift the email/password state
  out of `AppInput` (currently uncontrolled) and pass `onSubmit`/`value`/`onChange` in.
- **Responsive behavior**: the right-hand image panel is hidden below the `lg` breakpoint
  (`hidden lg:block`), so on mobile you get just the centered form — no changes needed
  there.
- **Where to mount it**: typically as the page component for `/login` or `/sign-in`
  (`app/login/page.tsx`), rendered standalone without your normal app chrome/nav.
