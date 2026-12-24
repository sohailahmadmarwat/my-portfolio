# Project memory

## Product intent & audience

- Personal portfolio site for "Sohail Ahmad"; Hero introduces the owner, then featured project cards (first: "Inventory Control System"; also "SkillSwap" and a "HIDS Dashboard" card).
- Audience: visitors reviewing the owner's work (recruiters/clients implied).

## Brand personality & voice

- Minimal, premium, restrained; changes are expected to be surgical and non-disruptive ("keep everything else unchanged").

## Visual design & UX direction

- Hero: greeting line ("Hi, I'm"), name, professional headline, profile photo, CTA buttons; entrance animation is a staggered text reveal.
- Preferred motion language: smooth easing, subtle stagger, fade-in and gentle upward slide; load-triggered, plays once.
- Explicitly avoid: typewriter effects, flashing, bouncing, excessive movement.
- Motion must respect `prefers-reduced-motion` (reveal immediately) and stay readable/responsive on desktop and mobile.
- Project card imagery: asset files live alongside app code as imported image assets (e.g., `timber_image.png`, SkillSwap thumbnail).
- Project card imagery convention: full-bleed thumbnails — `display:block; width:100%; height:100%; object-fit:cover; object-position:center`, no inner wrapper padding or gaps, image spans the full card edge-to-edge, border radius and overflow matching the HIDS Dashboard card (the reference standard for all project thumbnails); responsive on all screen sizes; no stretching, inset spacing, or contain-style fitting.

## Decisions, constraints & rationale

- Hero text animation implemented by independently animating greeting, name, and headline segments, replacing the prior Hero entrance while preserving all content, layout, fonts, colors, photo, and buttons.
- SkillSwap thumbnail was first fit with `object-fit: contain`, but the user rejected the resulting inset spacing; it was reworked to a full-bleed cover layout exactly matching the HIDS Dashboard thumbnail (same dimensions, alignment, spacing, height, radius, overflow). Only the thumbnail changed — titles, descriptions, badges, and other cards untouched.
- User requires exact-asset/exact-reference replacements: use the designated reference card (HIDS Dashboard) as the visual standard; swap only what's asked.
- Verify build succeeds after every change before considering the task complete.
- Deployment debugging workflow required by user: no stacking animation CSS without testing; verify latest code is in built files; confirm Vercel deploys the correct GitHub repo/commit; check for CSS conflicts, delays, hidden parents, JS errors; add a temporarily obvious test animation first, refine only after browser confirmation with fresh reload; never claim success from a passing build alone — report the actual cause and test result.
- Workspace limitation: static Vite page; no Git metadata, Vercel details, live URL, or browser tooling locally — live deployment behavior can't be verified; need user-provided live URL and repo details.

## Open questions & assumptions

- Live Vercel site previously did not show the Hero animation; likely cause was Vercel serving a different repo or older deployment (local source/built files contained the animation). Awaiting live URL and repo details to confirm.
- Assumed attached images should be local imported assets rather than remote URLs.
- Other project cards' imagery/content assumed final unless requested.
- Assumed load-triggered animations should not replay on route navigation.