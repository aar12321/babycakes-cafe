---
name: website-generator
description: Build or generate a complete client marketing website from a brief — produces a single self-contained, GitHub Pages-ready index.html in one shot, then self-checks and commits it. Use this whenever the task is to build, create, or generate a website, landing page, or small-business site for a client, even if the request is short or the brief is incomplete.
---

# One-Shot Website Generator

Build a complete, single-file marketing website from the brief below, self-check it, then commit it. Follow the standing rules in `CLAUDE.md` — this skill covers the generation procedure; CLAUDE.md covers the non-negotiable format, voice, and deploy rules.

## Rule #0 — never ask questions
Do not ask for clarification. If any part of the brief is blank, vague, or missing, make a confident professional decision that fits the business and keep going. Record your 2–4 most important assumptions in an HTML comment at the top of the file.

## Client brief
- Business name:
- What they do / industry:
- Who their customers are:
- The #1 thing a visitor should do (call, book, buy, sign up, message):
- Key services or products:
- Brand personality — blank = you choose:
- Color preferences — blank = you choose:
- Sections wanted — blank = you choose the right set:
- Real contact details — use placeholders if blank:
- Anything else:

## Deliverable
Follow the non-negotiables in CLAUDE.md (single self-contained `index.html`, vanilla, GitHub Pages-ready, mobile-first to 320px, accessible). Plus:
- Proper `<title>`, meta description, and Open Graph tags, plus a simple inline SVG favicon (data URI).
- Write the COMPLETE file. Never truncate, never leave "...", "TODO", or "rest of code here."

## Images
- Inline SVG for all icons and simple illustrations.
- CSS gradients, shapes, and patterns for hero and section backgrounds.
- Do NOT hotlink external images or use placeholder-image services — they break. If a real photo is essential, insert a correctly-sized, clearly-labeled placeholder div telling the client to drop their own image in.

## Design standards — custom, not templated
- Commit to ONE clear art direction (warm editorial, clean premium, bold brutalist, soft friendly) and carry it through type, color, spacing, and motion.
- Strong type hierarchy with a real scale. Generous whitespace. A cohesive, intentional palette with real accent colors — not default blue, not evenly-gray sections.
- Vary the section layouts (offset, split, full-bleed, cards) so the page has rhythm. Tasteful hover states and subtle scroll-reveal. Keep motion smooth and light.
- Avoid the generic AI-website look: predictable centered-hero-plus-three-cards, stocky filler phrasing, lifeless gray blocks.

## Copywriting
Per the CLAUDE.md voice: real, specific, human copy. Punchy headlines specific to this business; clear, action-driven CTAs.

## Default sections (use if not specified)
Sticky nav → hero with value prop + primary CTA → services / what they offer → why choose them → social proof → about → FAQ (accordion) → contact / CTA → footer. Adapt to the business.

## Interactions (vanilla JS)
Working mobile nav toggle, smooth scrolling, subtle scroll-reveal, and an FAQ accordion if you include FAQs. Light and bug-free.

## QA loop — run before finishing, fix any failure, then re-check
Mechanical checks (run in bash — these cost nothing):
- Exactly one `<style>` and one `<script>`; no external `<script src>` or `<link rel="stylesheet">` except Google Fonts.
- No hotlinked `<img>` to third-party image hosts and no placeholder-service URLs.
- No leftover "TODO", "...", or "rest of code" in the source.
- Example: `grep -nE 'TODO|\.\.\.|<img[^>]+src="https?://' index.html` should return nothing (Google Fonts `<link>` aside).

Judgment checks (quick self-review):
- Copy reads human and specific, no filler.
- One consistent art direction; layout has rhythm.
- Responsive at 320px; AA contrast holds.

## Output
1. Write the finished `index.html` to the repo root.
2. Write `manifest.json` next to it with: `business`, `art_direction`, `colors`, `sections`, `assumptions`, `placeholders_for_client`. (Structured record for tracking and for any downstream automation.)
3. Commit both with a clear message. If a GitHub remote is configured, push.
