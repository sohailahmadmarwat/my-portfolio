# Project memory

## Product intent & audience

- Personal portfolio site for "Sohail Ahmad"; Hero introduces the owner, then featured project cards (first: "Inventory Control System").
- Audience: visitors reviewing the owner's work (recruiters/clients implied).

## Brand personality & voice

- Minimal, premium, restrained; changes are expected to be surgical and non-disruptive ("keep everything unchanged").

## Visual design & UX direction

- Hero: greeting line ("Hi, I'm"), name, professional headline, profile photo, CTA buttons; broad entrance animation existed and was refined into a staggered text reveal.
- Preferred motion language: smooth easing, subtle stagger, fade-in and gentle upward slide; load-triggered, plays once.
- Explicitly avoid: typewriter effects, flashing, bouncing, excessive movement.
- Motion must respect `prefers-reduced-motion` (reveal content immediately) and stay readable/responsive on desktop and mobile.
- Project cards include card imagery; asset files live alongside app code (e.g., imported image assets like `timber_image.png`).

## Decisions, constraints & rationale

- Hero text animation implemented by splitting greeting, name, and headline into independently animated segments, replacing the prior broad Hero entrance animation while preserving all content, layout, fonts, colors, photo, and buttons.
- User requires exact-asset replacements for imagery: only swap the image, no other modifications.
- Verify build succeeds after every change before considering the task complete.

## Open questions & assumptions

- Assumed the timber image should be a local asset (`timber_image.png`) rather than a remote URL.
- Other project cards' imagery/content assumed final unless requested.
- Assumed load-triggered animations should not replay on route navigation (no repeat behavior requested).