# Dating Profile Optimizer

**A research-backed Agent Skill for rebuilding a Tinder or Bumble profile in about 45 minutes**

> **Auf Deutsch:** Dieses Repository ist eine Anleitung, mit der eine KI wie Claude dein Tinder- oder Bumble-Profil verbessert: Bewertung, Interview, Fotos, Bio, Prompts, Einstellungen und die ersten vier Wochen. Die Anleitung selbst ist auf Englisch, die KI antwortet aber in deiner Sprache und schreibt deine Texte auf Deutsch. Zum Start lädst du Screenshots deines Profils hoch und schreibst: „Das ist für Bumble“ oder „Das ist für Tinder“. Die KI richtet sich dann nach den Regeln dieser App.

[![Plugin checks](https://github.com/poojizzel/hinge-profile-optimizer/actions/workflows/check-plugin-skill.yml/badge.svg)](https://github.com/poojizzel/hinge-profile-optimizer/actions/workflows/check-plugin-skill.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<p align="center">
  <img src="claude-bots-love.svg" alt="Two bots in love" width="280">
</p>

---

Everyone has something. The way they think, what they care about, their weird specific interests, how they show up for people, what makes them laugh.

Most dating profiles bury this under generic bios and bad photo choices.

This skill finds it and puts it where people can see it.

It can audit profile screenshots, choose and order photos, interview you for better material, write a bio and prompt answers in your voice, review settings, or diagnose weak match quality. Use the full process or ask for one part.

> Independent, unofficial project. Not affiliated with or endorsed by Tinder, Match Group or Bumble. This is a Tinder and Bumble adaptation of [b1rdmania/hinge-profile-optimizer](https://github.com/b1rdmania/hinge-profile-optimizer) (MIT).

## Start here

1. Say which app it is for: Tinder or Bumble. For both, you get a separate version for each.
2. Upload your current profile screenshots or candidate photos. Crop or blur names, workplaces, exact locations, children, and unrelated faces if they are not needed.
3. Say what you want to change: more matches, better-fit matches, stronger photos, a better bio, or a complete rebuild.
4. The skill will either start the full process or jump directly to the relevant phase.

---

## Time

**45 minutes.**

Not a quick fix. Not "5 tips for a better bio."

This is the full process: honest audit, proper interview, photo strategy, copy that sounds like you, settings cleanup, and help putting it live.

Whether you want a life partner, a good date, or something casual, the profile should still be recognisably yours.

---

## This Isn't Copy-Paste Advice

Most "profile tips" give you a template and send you on your way. Generic bio, generic results.

This is a **structured 8-phase process** that actually gets to know you first:

| Phase | What Happens |
|-------|--------------|
| [Setup](SKILL.md#phase-0-setup--framing) | Frame the process, understand your situation |
| [Audit](references/audit-criteria.md) | Score your current profile (skip if starting fresh) |
| [Discovery](references/discovery-questions.md) | The big interview - find what actually makes you *you* |
| [Reality Check](SKILL.md#phase-3-reality-check) | Honest market math - who are you competing for? |
| [Photos](references/photo-guidelines.md) | Evaluate, order, identify gaps |
| [Copy](references/copy-principles.md) | Write the bio and prompts using *your* material, not templates |
| Bio and fields: [Tinder](references/tinder-bio-and-prompts.md), [Bumble](references/bumble-bio-and-prompts.md) | What the app offers, limits, structure, examples |
| Settings: [Tinder](references/tinder-settings.md), [Bumble](references/bumble-settings.md) | Optimize visibility, hide the clutter |
| [Implementation](SKILL.md#phase-7-implementation) | Put it live together |
| [Algorithm](SKILL.md#phase-8-algorithm-strategy) | What to do in weeks 1-4 |

**Why it works:** The discovery phase is the key. Most advice is generic because it doesn't know you. This spends real time understanding your humor, opinions, relationships, weird rituals — then uses those as ingredients. Your 92-year-old great uncle who dominates pub quiz? That's going in the profile.

---

## The Research

This isn't vibes. It's grounded in published research from actual journals, data from dating platforms, and practical experience — and we're honest about which is which.

**People decide fast, and mostly from photos.** Users spend seconds on a profile, and most of that time goes to photos (Brand et al., 2012). Photos drive the swipe. But text matters on Tinder too: male test profiles with a bio got about four times as many matches from women as those without (Tyson et al., 2016). And creative, original profiles are independently rated as more attractive, even controlling for photos (Fiore et al., 2008).

**Specific language beats generic language.** This is one of the strongest findings. "Jazz Cafe on a weeknight" works better than "live music" — and we know why. Toma & Hancock (2012) found that specific, concrete language is a linguistic marker of honesty. Vague, abstract phrasing is a marker of deception. Readers pick up on this without knowing they're doing it. Separately, specific language creates a feeling of closeness — naming a real place puts someone there, while a category keeps them at arm's length (Trope & Liberman, 2010).

**Showing beats telling.** Writing "I have dark humor" tells people nothing — anyone can claim any trait. Writing "Being nice about Timothee Chalamet" demonstrates it. Signaling theory (Donath, 2007) explains the difference: a demonstrated quality is a costly signal — hard to fake, therefore credible. A stated quality is a cheap signal — easy to fake, therefore ignored.

**Humor works, but only if you're actually funny.** Humor in profiles increases perceived attractiveness and reads as a signal of intelligence (McGee & Shevlin, 2009). Producing humor matters more than claiming to appreciate it (Bressler & Balshine, 2006). Failed humor is worse than no humor.

**The market is unequal.** Bruch & Newman (2018), published in *Science Advances*, analyzed 200,000 users and found that desirability follows a power law. Most people pursue partners roughly 25% more desirable than themselves. The top profiles receive wildly disproportionate attention. This is why the skill focuses on differentiation and filtering rather than broad appeal — you're not trying to be liked by everyone.

29 cited studies, platform data from Tinder, Bumble and OkCupid, plus foundational work on signaling theory and self-disclosure. Claims are tagged by evidence tier. Full citations in [`references/research-findings.md`](references/research-findings.md).

---

## Install

The root `SKILL.md` and `references/` are the source. `skills/dating-profile-optimizer/` holds a self-contained copy for plugin hosts.

The GitHub repository still has its original name, `hinge-profile-optimizer`, so the addresses below contain it.

**Claude (web, desktop, project):** use this repository as project context, or add `SKILL.md` and the nine files under `references/` to the project. Then ask: *"Hilf mir, mein Bumble-Profil zu verbessern."* (or Tinder)

**Claude Code:**

```bash
git clone https://github.com/poojizzel/hinge-profile-optimizer
claude --plugin-dir ./hinge-profile-optimizer
```

**Codex and other Agent Skills hosts:**

```bash
npx skills add poojizzel/hinge-profile-optimizer --full-depth
```

**Grok Bot:** paste "Install the skill from https://github.com/poojizzel/hinge-profile-optimizer. Read the repo's AGENTS.md for instructions."

The plugin contains instructions and research references only. It has no server, login, telemetry or data store.

Check the bundle with:

```bash
bash scripts/check-plugin-bundle.sh
```

---

## Philosophy

**You're not making someone more appealing. You're making them visible.**

The interesting stuff is already there. A 92-year-old great uncle who's a pub quiz champion. An irrational hatred of a specific celebrity. A hate-watch ritual every Saturday morning. The exhibition catalogue they're prouder of than anything else they've made.

These details get lost in "love to laugh" and "partner in crime."

This process pulls them out.

---

## The Point

There's someone for everyone. They just can't find each other when every profile says the same thing.

This skill helps people show who they actually are to the people who'd appreciate that person.

---

## License

MIT
