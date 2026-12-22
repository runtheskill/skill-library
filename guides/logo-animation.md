# Animate your logo with Claude Code

**Run The Skill · 03 · LOGO**

Bring a copy of your logo in SVG format, your brand name, font and color values. Start with one effect below. The [Logo Animation skill](https://github.com/iart-ai/motion-design-skills/tree/main/skills/logo-animation) by iart-ai is free under the [MIT license](https://github.com/iart-ai/motion-design-skills/blob/main/LICENSE). Claude usage and optional rendering tools may have separate costs.

We reviewed the skill instructions on December 11, 2026. The Reel shows original local renders based on our own SVG and the documented techniques. We did not install the third-party skill or run it through Claude Code.

## Set up once

Open Claude Code in a fresh project with a copy of your SVG named `logo.svg`. Paste this first.

> Review https://github.com/iart-ai/motion-design-skills and its skills/logo-animation/SKILL.md. Inspect the SVG structure and check for an existing installation, Node.js, npm and any missing tools. Explain proposed changes, downloads, possible charges and what would leave this machine. Wait for approval before installing or uploading. Install only logo-animation for Claude Code in this project. Verify the skill is available. Preserve the original SVG and all existing settings. Put previews and exports in a new output folder.

To install manually after reviewing the package, use the [author’s command](https://github.com/iart-ai/motion-design-skills) in the project folder.

```sh
npx skills add iart-ai/motion-design-skills
```

Choose **logo-animation**, Claude Code and project scope if prompted. Restart Claude Code if needed. Check the available skills and explicitly ask it to use logo-animation. If your SVG contains an embedded photo, supply the vector original first. For separate letter motion, provide editable text or separate letter paths.

## Prompt 1 · Draw the outline

> Use logo-animation and logo.svg. Make a two-second intro on a dark background. Trace the outside contour and inner cutouts over the first second. Fill the mark with my brand color from bottom to top, then hold still. Preserve the original proportions and negative space. Use #C5FF52 on #15151B if I haven't supplied colors. Return a self-contained HTML preview and a static final frame.

## Prompt 2 · Reveal the name

> Use logo-animation. Place the finished logo above “[BRAND NAME]” on a 1920 × 1080 canvas. Use the supplied font or ask for a fallback. Bring each letter up through a mask, starting the next one 75 milliseconds later. Preserve spacing and keep the mark still. Hold the final arrangement for one second. Give me a browser preview. If a local video renderer is available, also export a silent 30 fps MP4.

## Prompt 3 · Loop one detail

> Use logo-animation to make a 2.4-second loading loop. Pick one small feature, such as the triangular cutout in a play-button logo. Pulse only that feature twice around its center. Keep the outer silhouette fixed. Return exactly to the original shape and rest briefly before repeating. If the feature is part of a single path, isolate it with a mask. Export a transparent animated SVG and static fallback. Respect prefers-reduced-motion.

## Check the output

Compare the final logo with the source at full size and at 64 pixels. Check that holes stay open and letters are legible. Play the loop three times to spot a jump. If an MP4 is needed, ask Claude to show its export plan and costs before adding a renderer.

To undo setup, ask Claude to list what it added. Remove only the newly installed project skill and unwanted previews, then restore any changed settings from your backup.
