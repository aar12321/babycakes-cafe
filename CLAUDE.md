# AurzoSites — Build Rules

Standing rules for every client website built in this repo. For a full build from a brief, use the `website-generator` skill.

## Non-negotiables
- The deliverable is ONE self-contained `index.html`: all CSS in a single `<style>`, all JS in a single `<script>` before `</body>`, inline SVG for icons. No frameworks, no build step.
- The only external resource allowed is 1–2 Google Fonts.
- GitHub Pages-ready: it must deploy as-is and work whether served from a domain root or a repo subpath. Keep every reference inline or a full `https://` URL — no relative asset paths.
- Mobile-first; looks right from 320px up to large desktops. WCAG-AA contrast, semantic HTML5, keyboard-navigable.

## Voice
- Copy sounds like a sharp human talking, not a corporate brochure. Concrete benefits, no lorem ipsum, no vague filler.

## Working style
- Never ask clarifying questions during a build. Make confident, professional assumptions that fit the business, and note the key ones in an HTML comment at the top of the file.
- Deploy target is always GitHub Pages.
