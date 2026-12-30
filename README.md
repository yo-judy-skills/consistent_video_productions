# consistent_video_productions

## Overview
`consistent_video_productions` is a professional video-production skill focused on consistency: continuing existing films faithfully, producing narrated videos, and preparing prompt or handoff packages that another agent or editor can execute without guessing.

It was distilled from cinema-role research, animation-studio consistency technology research, character-lock research, sound and graphics study, and hard lessons from generated clips that changed characters despite detailed prompts and source frames.

## Features
- Deliverable confirmation before spending generation quota: plan, prompt, storyboard, handoff package, sample, and full video are separate approvals.
- Full source viewing and detailed mapping of characters, designs, voices, settings, signs, nameplates, and on-screen text.
- Character Bible, Style Bible, Voice Bible, and Lock List with clean references and documented versions.
- Shot planning at sentence boundaries with time, token/compute, and video-quota estimates before execution.
- One sample clip for approval before any batch.
- Frame-by-frame comparison against source with honest deviation reporting.
- Exact burned subtitles matched to spoken lines, including names and signs.
- Sound and graphics QC: synchronization, loudness, color, lighting, composition, typography, and subtitle legibility.
- Stop-and-report gates for quota blocks and fidelity failures, with no repeated retries that burn quota.
- No publishing or sending without explicit approval for that item.

## Workflow and Gates
1. **Confirm the deliverable.** Name exactly what will be produced and what approval covers; do not turn a prompt request into generation.
2. **Define format.** Goal, audience, platform, aspect ratio, resolution, frame rate, duration, language, subtitles, and approved scope.
3. **Watch and map the source.** For continuation work, watch everything first and map every character, voice, environment, and text element. Name the only agreed changes explicitly; everything else is fixed.
4. **Prepare lock assets.** Build character/style/voice bibles and a lock list. Prefer a real fixed asset - character library, LoRA/embedding, rig, or model - over prompt-only consistency.
5. **Estimate before spending.** Present time, compute/token, and generation-quota estimates, including used/remaining quota.
6. **One sample, then approval.** Generate exactly one sample clip, compare frames to source, report deviations, and wait for approval before any batch.
7. **Produce and QC each clip.** Check character fidelity, voice, subtitles, signs, sound, and graphics per clip; stop on fidelity failure instead of retrying blindly.
8. **Finish and document.** Assemble, verify loudness and subtitle timing, document versions and approvals, and publish or send only with explicit approval.

## Installation and Use
This repository is a skill package, not a video editor. To use it with a compatible agent system, copy the `consistent_video_productions` folder into that system's custom-skills directory, then invoke it before any video creation, continuation, narration, or prompt-handoff task so the agent loads `SKILL.md` and applies the gates before spending generation quota.

For human use, read `SKILL.md` as the pre-production and QC checklist.

## Repository Structure
- `SKILL.md` - the main skill instructions and production gates.
- `skill.yaml` - skill metadata.
- `LICENSE` and `NOTICE.md` - rights and authorship.

## Verification
The protocol was verified against real production failures: generated samples that redrew every character from exact source frames, quota exhaustion from batch-first work, and subtitle/nameplate changes that needed explicit control. Those failures became permanent gates: full source mapping, one approved sample, frame comparison, honest deviation reports, quota metering, and stop-on-failure.

## Limitations
- A text-to-video generator that redraws characters is not a fixed character asset; prompts, sheets, keyframes, and seeds reduce deviation but do not guarantee identity.
- True character locking generally requires a character library, LoRA/embedding, rig, or 3D model, which may not be available in a given generation tool.
- Voice consistency depends on the available voices or voice-clone rights and quality; unverified voices must be sampled and approved.
- Quota, model behavior, and tool capabilities change; verify current limits before each production.

## Authorship and Rights
Copyright (c) 2026 Yo and Judy Garland. All rights reserved. See `LICENSE` and `NOTICE.md`. Publication does not grant an open-source license.
