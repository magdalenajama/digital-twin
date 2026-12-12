# Digital Twin — Cybernetic Teammate

A customizable, prompt-based AI thought partner for writing in your own voice, challenging assumptions, and turning ideas into action.

## Why this exists

AI should amplify your thinking, not replace it. This framework combines voice personalization, critical thinking and practical execution. It is a starting point for human–AI collaboration, not a literal digital replica or a trained model.

## Quick start

1. Copy `templates/user-profile.md` into a private workspace and fill in the sections you are comfortable sharing.
2. Select 3–5 representative writing samples you own or have permission to use. Remove confidential and identifying details.
3. Paste `SKILL.md` (or its instruction body) into your AI assistant's custom instructions, project instructions or chat. For Claude Code, place it at `.claude/skills/digital-twin/SKILL.md` in a local project.
4. Provide your private profile and samples as context. Ask the assistant to infer a voice guide, distinguish observations from assumptions, and ask you to confirm it.
5. Try the prompts in `examples/usage.md`. Review outputs and update your private voice guide as needed.

No API key, installation or code is required for manual use. Platform support and context retention vary; this repository does not implement persistent memory or automatic learning.

## What's included

- `SKILL.md` — reusable agent instructions
- `templates/user-profile.md` — private personalization worksheet
- `examples/usage.md` — example prompts and a manual evaluation checklist
- `.gitignore` — basic safeguards for local private files

## Privacy and limitations

Keep personal profiles and writing samples out of public repositories. Review your AI provider's data handling settings. Never upload secrets, confidential work or third-party personal data without authorization. Ignore rules do not protect files already tracked by Git. The assistant can misunderstand your voice, invent facts or give poor advice; review all outputs before publishing or acting.

## Contributing

Suggestions, improvements and synthetic examples are welcome. Do not submit private profiles or confidential writing samples.

## Inspiration & Acknowledgments

Inspired by Liza Adams and her work on Digital Twins, this project grew out of my own experimentation with AI as a thought partner, writing collaborator, and cybernetic teammate.

I'm sharing this framework so others can build, personalize, and evolve their own.

## License

No open-source license has been selected yet. Review the licensing options before redistributing or adapting this repository.
