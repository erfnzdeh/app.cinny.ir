# app.cinny.ir

![license](https://img.shields.io/github/license/erfnzdeh/app.cinny.ir) ![fork of](https://img.shields.io/badge/fork_of-Cinny-blueviolet) ![language](https://img.shields.io/badge/language-TypeScript-3178C6?logo=typescript&logoColor=white) ![focus](https://img.shields.io/badge/focus-resilience_+_فارسی-green)

A resilience-focused Persian fork of the [Cinny](https://cinny.in) Matrix client, forked from [cinnyapp/cinny](https://github.com/cinnyapp/cinny).

Deployed in Iran at [app.cinny.ir](https://app.cinny.ir) so that Iranian users can sign in to a Matrix homeserver and chat even when international internet connectivity is severed. The companion landing page at [cinny.ir](https://cinny.ir) lives in the parent repository and helps non-technical users discover this client.

## Why this exists

Iran's government routinely imposes full internet blackouts to suppress protests and control information flow. The [2026 Internet blackout](https://en.wikipedia.org/wiki/2026_Internet_blackout_in_Iran), beginning January 8, cut the country to as low as 1% of normal connectivity for weeks, costing the economy $35.7 million per day and leaving tens of millions without access to communication tools.

During these shutdowns, websites and apps hosted outside Iran become completely unreachable, and people are forced to rely on state-owned messaging platforms that are controlled by the Islamic Republic and have no regard for user privacy. This has pushed more Iranians to seek out decentralized, self-hosted alternatives. Matrix in particular is gaining traction in Iran as people learn that no single government can shut it down or read their messages.

This fork exists to make Cinny usable for Iranian users without relying on any service hosted abroad. By serving the client from Iranian infrastructure, in Persian, with right-to-left layout and self-hosted fonts, the app stays reachable during blackouts and works correctly with the Persian script.

## What changed from upstream

This fork tracks `cinnyapp/cinny`'s `dev` branch and applies a small set of patches on top. The goal is to keep the diff narrow so upstream changes can be pulled in regularly. See the [original repository](https://github.com/cinnyapp/cinny) for everything else.

### Cherry-picked from upstream

A couple of upstream PRs cover work we needed for Persian users but had not landed in `dev` yet. We cherry-picked them onto our branch instead of merging the PR branches, because both had been rebased onto a much newer upstream `dev` and a real merge would have pulled in dozens of unrelated upstream changes (chore commits, package-lock churn, even reverting our custom auth screen).

- [PR #2839 — Add RTL support for Markdown](https://github.com/cinnyapp/cinny/pull/2839): commits `97ce7d1` (fix bidi direction for RTL paragraphs) and `07b0627` (fix RTL markers for markdown quotes and lists).
- [PR #2841 — Add Vazirmatn font fallback for Arabic/Persian](https://github.com/cinnyapp/cinny/pull/2841): commit `c8f0874`.

The remaining changes in the sections below are fork-local.

### Auth flow (sign-in / register / reset-password)

The auth screens are the only part of the app a brand-new user sees before they have an account, so the localization effort is concentrated there.

- All auth UI text translated to Persian (`AuthLayout`, `AuthFooter`, `Login`, `Register`, `ResetPassword`, `PasswordLoginForm`, `PasswordRegisterForm`, `PasswordResetForm`, `TokenLogin`, `SSOLogin`, `OrDivider`).
- The homeserver picker (`ServerPicker`) is simplified to a single input field with no dropdown of suggested servers, since the upstream server list is not useful for Iranian users and adds visual noise. The placeholder is `example.ir`.
- The discovery debounce is removed so the homeserver lookup fires on every keystroke; this matters because Iranian connections are often slow and the debounce made it feel broken.
- An optional `authNotice` prop is read from `config.json` and rendered above the server picker. It explains, in Persian, what Matrix is, that this site is only a client, and how to ask their homeserver admin for an address. This text is the single biggest piece of onboarding for users who have never heard of federation.
- A custom `auth-font.css` declares a `VazirmatnAuth` `@font-face` so the auth screen uses Vazirmatn even before the main app stylesheet loads.

### Right-to-left support

Cinny does not have first-class RTL support upstream, so the fork patches the message layout and HTML renderer to make Persian and Arabic content readable. The HTML-parser and CustomHtml changes here are cherry-picked from upstream [PR #2839](https://github.com/cinnyapp/cinny/pull/2839) (still open at time of writing) rather than waiting for it to merge.

- `message/layout/Base.tsx` and `layout.css.ts` flip the message header, sender name and timestamp for RTL paragraphs.
- `react-custom-html-parser.tsx` detects RTL paragraphs in incoming messages and sets `dir="rtl"` on them, so quoted text, lists and inline code render in the correct direction without affecting LTR messages in the same room. (from [PR #2839](https://github.com/cinnyapp/cinny/pull/2839))
- `CustomHtml.css.ts` adds RTL-aware styling for blockquote markers and ordered/unordered list markers (the bullet/number sits on the right for RTL paragraphs). (from [PR #2839](https://github.com/cinnyapp/cinny/pull/2839))
- `room-card/style.css.ts` and `room-topic-viewer/style.css.ts` add `unicode-bidi` rules so room topics with mixed Persian/English content render predictably.
- `RoomIntro.tsx` adjusts the room intro layout for RTL.

### Typography

The global Arabic/Persian font fallback in `src/index.css` is cherry-picked from upstream [PR #2841](https://github.com/cinnyapp/cinny/pull/2841). The auth-screen `VazirmatnAuth` setup is fork-local and predates that PR.

- Self-hosted [Vazirmatn](https://github.com/rastikerdar/vazirmatn) added under `public/font/vazirmatn/` (Regular, Medium, Bold, plus the OFL license). Fonts are self-hosted rather than loaded from any CDN because external CDNs are unreachable during blackouts. (from [PR #2841](https://github.com/cinnyapp/cinny/pull/2841))
- `src/index.css` registers Vazirmatn `@font-face` declarations scoped to the Arabic / Persian / Arabic Presentation Forms unicode ranges, so Latin text continues to use Inter and only Persian/Arabic glyphs fall back to Vazirmatn. This keeps the upstream typography intact for non-Persian content. (from [PR #2841](https://github.com/cinnyapp/cinny/pull/2841))
- `--font-secondary` is updated to include `'Vazirmatn'` after `'InterVariable'` in both light and dark themes. (from [PR #2841](https://github.com/cinnyapp/cinny/pull/2841))

### Configuration

- `config.json` is trimmed: `homeserverList` is empty (no curated list is appropriate for Iranian users), `featuredCommunities` is empty, and a long Persian `authNotice` string is added to drive the onboarding text described above.
- `useClientConfig.ts` exposes the new `authNotice` field.

## Files

| File | What changed |
|---|---|
| `config.json` | Empty homeserver list and featured communities, Persian `authNotice` added |
| `public/font/vazirmatn/` | Self-hosted Vazirmatn woff2 (Regular, Medium, Bold) + OFL license |
| `public/font/Vazirmatn-{Regular,Medium}.woff2` | Auth-screen copies of Vazirmatn used before the main bundle loads |
| `src/index.css` | Vazirmatn `@font-face` scoped to Arabic/Persian unicode ranges, font stack updated |
| `src/app/hooks/useClientConfig.ts` | Exposes the `authNotice` config value |
| `src/app/pages/auth/*` | Persian translation of all auth screens, simplified `ServerPicker`, debounce removed, `authNotice` rendered, `auth-font.css` added |
| `src/app/components/message/layout/Base.tsx` + `layout.css.ts` | RTL-aware message header layout |
| `src/app/components/room-card/style.css.ts` | `unicode-bidi` for room card text |
| `src/app/components/room-intro/RoomIntro.tsx` | RTL-aware room intro layout |
| `src/app/components/room-topic-viewer/style.css.ts` | `unicode-bidi` for room topics |
| `src/app/plugins/react-custom-html-parser.tsx` | Detects RTL paragraphs and sets `dir="rtl"` on rendered HTML |
| `src/app/styles/CustomHtml.css.ts` | RTL-aware blockquote and list marker positioning |

## Local development

This section mirrors upstream. We recommend a Node version manager (nvm on Linux/macOS, nvm-windows on Windows). The currently recommended Node version is the same as upstream — Krypton LTS (v24.13.1).

```sh
npm ci      # Install dependencies
npm start   # Start the development server
npm run build  # Build into dist/
```

## Deployment

The official `app.cinny.ir` instance runs the standard Cinny Docker image built from this fork on Iranian infrastructure. There is nothing fork-specific about the deployment beyond the build inputs — see the [upstream README](https://github.com/cinnyapp/cinny#self-hosting) for self-hosting, redirect configuration and Docker instructions.

## Known follow-ups

- Two slightly redundant Vazirmatn copies live in `public/font/`: the auth-only `Vazirmatn-{Regular,Medium}.woff2` (used by `auth-font.css` as the `VazirmatnAuth` family) and the global `vazirmatn/Vazirmatn-{Regular,Medium,Bold}.woff2` (used by `src/index.css` as the `Vazirmatn` family). To clean this up, either:
  - point `src/app/pages/auth/auth-font.css` at the `public/font/vazirmatn/` paths and delete the auth-only copies; or
  - drop `auth-font.css` / `VazirmatnAuth` entirely and let the global Arabic-range fallback handle Persian glyphs on the auth screen too (Latin would render in Inter, which is fine).

## Credits

- Original Cinny client by [Ajay Bura (ajbura)](https://github.com/ajbura) and the [Cinny contributors](https://github.com/cinnyapp/cinny/graphs/contributors) — [cinnyapp/cinny](https://github.com/cinnyapp/cinny)
- Persian fork by [Pourya Erfanzadeh](https://github.com/erfnzdeh)
- Font: [Vazirmatn](https://github.com/rastikerdar/vazirmatn) by Saber Rastikerdar (OFL-1.1)
