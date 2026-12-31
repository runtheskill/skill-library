# Five AI skills for a Reel from idea to publishing

Use one idea as the input, then pass a research brief to a script, script to a voiceover, voice and visual direction to a video, and the approved video to a connected publisher.

**Reviewed:** 2026-12-30. The official READMEs and skill definitions describe the individual capabilities; we have not installed or tested all five together. This Reel was created using our existing local pipeline.

| Stage | Original source and installation |
| --- | --- |
| Research | [Last30Days](https://github.com/mvanhorn/last30days-skill) — follow the README's instructions for your agent and available research providers. |
| Script | [Ootto Reel Builder](https://github.com/Ootto-AI/claude-content-skills/blob/main/skills/reel-builder/SKILL.md) — follow the [package install guide](https://github.com/Ootto-AI/claude-content-skills); inspect the skill before installing. |
| Voice | [ElevenLabs Text-to-Speech](https://github.com/elevenlabs/skills/blob/main/text-to-speech/SKILL.md) — official install: `npx skills add elevenlabs/skills --skill text-to-speech`; requires an API key and available credits. |
| Video | [HyperFrames](https://github.com/heygen-com/hyperframes) — official install: `npx skills add heygen-com/hyperframes --skill hyperframes`. Follow the README for the runtime prerequisites and render instructions. |
| Publishing | [Instagram Skill](https://github.com/social-media-skills/instagram-skill) — follow its README and WoopSocial agent setup. Requires a supported connected Instagram account; confirm current plan limits and permissions. |

## Copy this prompt into your agent

> I want to make a Reel about [topic]. Check whether these five skills are already installed and compatible with my agent. Review the linked official installation instructions, account requirements and potential costs. Ask before installing anything or spending credits. Then research the topic with Last30Days, use Reel Builder to draft a script and visual plan, and show me the exact narration for approval. After approval, use ElevenLabs Text-to-Speech to create a voiceover, and HyperFrames to make a 9:16 video with timed captions. Show me the complete video and caption before using Instagram Skill to publish or schedule it. Never publish without separate approval.

## Verify before sharing
Check sources and claims, voice pronunciation, caption timing, phone-size readability, audio and video export. Keep API keys out of prompts and public assets. Review what information each connected service receives. Confirm the account and exact posting time before publishing. If you uninstall a skill, remove only its own installation and revoke any no-longer-needed service tokens.
