# ai-ad-disclosure

**Used AI in an ad? Check if you have to say so.** A plain-language checklist, ready-to-use disclosure lines, and an agent skill that reviews your ad before it goes live.

English · [Português](README.pt-BR.md)

> **Not legal advice.** This is a practical summary written by an advertiser, for advertisers. Laws change and the details matter. Check the official text, or a lawyer, before relying on it.

---

## Why now

Since **December 21, 2026**, Pennsylvania requires advertisers to disclose AI-generated or AI-modified content when it could mislead people about what they are buying. New York has required a disclosure for AI-generated people in ads since **June 9, 2026**, and California's rule on synthetic performers starts **January 1, 2027**.

If you run ads in the US with AI images, AI video, AI voices or AI avatars, at least one of these can reach you.

## What's inside

| File | Purpose |
|---|---|
| [`CHECKLIST.md`](CHECKLIST.md) | Ten questions to answer before an AI-assisted ad goes live. ([PT-BR](CHECKLIST.pt-BR.md)) |
| [`disclosure-lines.md`](disclosure-lines.md) | Sample disclosure wording, by format. |
| [`laws/`](laws/) | One page per law: what triggers it, what it asks, penalties, sources. |
| [`skills/ai-ad-disclosure/`](skills/ai-ad-disclosure/) | A skill for Claude Code, Codex and other agents that reviews an ad against the checklist. |

## At a glance

| | Pennsylvania | New York | California |
|---|---|---|---|
| In force | Dec 21, 2026 | Jun 9, 2026 | Jan 1, 2027 |
| What triggers it | AI-made or significantly AI-modified image, video or audio that creates a false impression about the product, when the advertiser acts knowingly, recklessly or willfully (text-only ads are exempt) | An AI-generated human ("synthetic performer") in a visual ad, when you know it is there | An ad that prominently features an AI-generated performer, including voices |
| What you must do | Say the ad contains content "modified or generated using artificial intelligence", the first time it appears, in the same medium | Disclose it conspicuously | Disclose it clearly and conspicuously |
| Max penalty | Civil fine up to $3,000 (the text does not say "per violation") | $1,000, then $5,000 | No amount in the law; enforced under California's false-advertising and unfair-competition laws |

Details and sources are in [`laws/`](laws/).

## Quickstart

**Before you publish an ad:** go through [`CHECKLIST.md`](CHECKLIST.md). It takes two minutes.

**With an AI agent:** copy `skills/ai-ad-disclosure/` into your agent's skills folder (for Claude Code, `.claude/skills/`), then ask: *"Review this ad for AI disclosure."* Paste the copy, describe the visuals and say where it will run.

## Contributing

Know a law or a platform rule that belongs here? Open a pull request with the official source. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

[MIT](LICENSE).

---

Part of **ProStart Labs**, made by **Annie Ramos** · [@annieramos.ai](https://www.instagram.com/annieramos.ai) · [annieramos.ai](https://annieramos.ai)

I run AI-made ads for the US market every day. How I set up that operation is what I teach at [annieramos.ai](https://annieramos.ai).

If this saved you a headache, a ⭐ helps other advertisers find it.
