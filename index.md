# Unstung

A short debrief for the moment after work gets to you. Seven questions, one at a time, in two to five minutes. It's an Agent Skill, so it runs in Claude and in other AI tools that support the format.

Unstung means "with the sting taken out." The idea comes from an old Buddhist teaching about two arrows. The first arrow is what happens to you. The second is the story and fear you add afterward. This debrief helps you notice the second one.

> **Not medical or mental health advice.** This is not therapy and not a substitute for a professional. If you're in crisis, see [Crisis resources](#crisis-resources).

## What it does

It asks seven questions:

1. What happened
2. Where you felt it, and how strongly
3. What got hit: status, respect, how you were seen, credit, belonging, your say, fairness, or certainty
4. The story you told yourself
5. The fear underneath
6. What you did
7. Your next move

Then it reflects back in a few sentences. If you say yes, it saves a one-line entry to a private log on your own device, so you can spot patterns over time.

## What it doesn't do

- Diagnose or treat anything.
- Handle harassment, discrimination, abuse or legal issues. It points you to HR, an employee assistance program or a lawyer.
- Send anything anywhere, or help you fire off a message in the heat of the moment.

## Crisis resources

- In the US: call or text **988**.
- Anywhere else: [findahelpline.com](https://findahelpline.com).
- In immediate danger: call your local emergency number.

## Install

Page with one-click options: https://shankardas1.github.io/unstung/

- **Any AI chat (ChatGPT, Gemini, Claude):** copy the contents of [`unstung/SKILL.md`](https://shankardas1.github.io/unstung/unstung/SKILL.md) and paste it as your first message. Nothing to install.
- **Claude apps:** download [`unstung.zip`](https://shankardas1.github.io/unstung/unstung.zip) and add it as a skill in Claude's settings.
- **Coding agents (Claude Code, Codex, Cursor and others):** `npx skills add shankardas1/unstung`
- **Claude Code by hand:** copy the `unstung` folder into `~/.claude/skills/`.

Then say `/unstung`, or "I need to debrief something from work."

## Privacy

This skill is text only. No scripts, no analytics, no network calls. It sends nothing to the author. Your conversation goes to your AI provider under that provider's terms. Your log, if you keep one, stays where you save it.

Before using it for work moments, check your employer's policy on AI tools. Use roles like "my manager" instead of names, and leave out confidential details.

## Read it before you install it

The whole skill is one file: [`unstung/SKILL.md`](https://shankardas1.github.io/unstung/unstung/SKILL.md). It takes a few minutes to read. That's true of any skill you install from a stranger, this one included.

## Background

The "what got hit" options draw on ideas from published research, including self-determination theory, organizational justice, research on ostracism and workplace incivility, studies of social-evaluative threat, and David Rock's SCARF model. The story patterns draw on ideas from cognitive therapy. All wording here is original. This project is not affiliated with or endorsed by any of these researchers or organizations.

## Who it's for

Adults, 18 and over.

## Clinicians

Counselors or therapists interested in adapting this for their practice can reach me at shankar@shankardas.com. Please don't send patient or client information.

## Contributing

Issues are welcome. Pull requests are reviewed line by line, and changes that weaken the safety rules will be declined. To report a safety problem, see [SECURITY.md](https://github.com/shankardas1/unstung/blob/main/SECURITY.md).

## Status

Maintained as time allows.

## License and disclaimer

MIT. See [LICENSE](https://github.com/shankardas1/unstung/blob/main/LICENSE). Provided as-is, with no warranty of any kind. This is not advice. Use at your own risk.
