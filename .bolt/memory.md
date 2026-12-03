# Project memory

## Product intent & audience

- Personal portfolio site for "Sohail Ahmad"; Hero introduces the owner, then featured project cards (first: "Inventory Control System").
- Audience: visitors reviewing the owner's work (recruiters/clients implied).

## Brand personality & voice

- Minimal, premium, restrained; changes are expected to be surgical and non-disruptive ("keep everything unchanged").

## Visual design & UX direction

- Hero: greeting line ("Hi, I'm"), name, professional headline, profile photo, CTA buttons; Hero entrance animation is a staggered text reveal.
- Preferred motion language: smooth easing, subtle stagger, fade-in and gentle upward slide; load-triggered, plays once.
- Explicitly avoid: typewriter effects, flashing, bouncing, excessive movement.
- Motion must respect `prefers-reduced-motion` (reveal content immediately) and stay readable/responsive on desktop and mobile.
- Project cards include card imagery; asset files live alongside app code (e.g., imported image assets like `timber_image.png`).

## Decisions, constraints & rationale

- Hero text animation implemented by splitting greeting, name, and headline into independently animated segments, replacing the prior broad Hero entrance animation while preserving all content, layout, fonts, colors, photo, and buttons.
- User requires exact-asset replacements for imagery: only swap the image, no other modifications.
- Verify build succeeds after every change before considering the task complete.
- Deployment debugging workflow required by user: no stacking animation CSS without testing; verify latest animation code is in built files; confirm Vercel deploys correct GitHub repo/commit; check for CSS conflicts, delays, hidden parents, JS errors; add a temporarily obvious test animation first, then refine only after browser confirmation with fresh reload; never claim success from a passing build alone — report the actual cause and test result.
- Workspace limitation noted: project is a static Vite page; this workspace lacks Git metadata, Vercel project details, live URL, and browser tooling, so live deployment behavior cannot be verified locally — need user-provided live URL and repo details.

## Open questions & assumptions

- Live Vercel site still does not show the Hero animation; likely cause is Vercel serving a different repo or older deployment (source and built files locally do contain the animation; no local CSS/JS blockers found). Awaiting live URL and repo details to confirm.
- Assumed the timber image should be a local asset (`timber_image.png`) rather than a remote URL.
- Other project cards' imagery/content assumed final unless requested.
- Assumed load-triggered animations should not replay on route navigation (no repeat behavior requested).