# Changelog

## 2.0.0 — 2027-01-01

- Rebuild the skill for Tinder and Bumble and rename it to `dating-profile-optimizer`. The Hinge version stays available upstream at b1rdmania/hinge-profile-optimizer.
- Choose the rules by app: the user names it, a screenshot shows it, or the skill asks.
- Replace the Hinge prompt list and settings with one bio file and one settings file per app.
- Cover Bumble's messaging rules of August 2026: either person writes first, 72 hours.
- New audit weights: photos 50, bio and prompts 25, completeness 10, signaling 15, with separate text and completeness tables per app.
- Photo guidance for full-screen crops without captions.
- Reply in the user's language, with German examples and writing advice.
- Correct three claims wrongly attributed to Tyson et al. (2016).

## 1.2.1 — 2026-09-01

- Use the supported OpenAI plugin category `Entertainment` instead of the unsupported `Lifestyle` value.

## 1.2.0 — 2026-09-01

- Package the skill for Claude Code, Codex, and the OpenAI Plugins Directory.
- Add ChatGPT/Codex interface metadata, submission materials, and a buildable plugin archive.
- Add privacy, honest-presentation, and photo-analysis boundaries.
- Preserve the repository-root standalone skill while generating a self-contained plugin copy.

## 1.1.0

- Scale filtering advice to the thickness of the user's realistic dating pool.
