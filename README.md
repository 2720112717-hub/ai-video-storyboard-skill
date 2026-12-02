# V7.0 Dual-Model AI Video Storyboard Skill

A production-oriented storyboard workflow that turns a narrative script (TXT) and subtitle file (SRT) into sentence-level visual plans and AI video prompts.

## What it does

- Maps each complete sentence in the source script to a storyboard shot.
- Aligns shots to the original SRT timeline without inventing timestamps.
- Plans reusable character and scene assets for visual consistency.
- Produces detailed first-frame image prompts for ChatGPT.
- Produces concise action and camera-motion prompts for MiniMax H3.
- Checks continuity, timing, and production quality before delivery.

## Model responsibilities

| Component | Responsibility |
|---|---|
| ChatGPT | Story analysis, sentence segmentation, subtitle alignment, character and scene planning, first-frame image prompts |
| MiniMax H3 | Executes one clear main action and one simple camera movement from the supplied first frame |
| SRT | Source of truth for shot timing; final editing should follow the subtitle timeline |

## Repository structure

- `SKILL.md`: Main skill instructions, trigger conditions, production rules, workflow, and delivery requirements.
- `references/workflow.md`: Detailed production workflow and rationale.
- `references/prompt_templates.md`: First-frame and MiniMax H3 prompt templates.
- `references/quality_checklist.md`: Pre-delivery quality checklist.
- `templates/`: Reserved for reusable project-specific templates.

## How to use

1. Provide the TXT script and its matching SRT subtitle file.
2. Ask the assistant to create a storyboard using the V7.0 workflow.
3. The assistant checks both files, segments the script into complete sentences, and aligns each sentence with the SRT timeline.
4. The assistant plans character and scene assets and creates two Markdown deliverables:
   - `01_首帧图片提示词_ChatGPT生图版.md`
   - `02_视频提示词_MiniMaxH3版.md`
5. Generate first-frame images, then use MiniMax H3 to animate each frame. Edit the resulting clips against the original SRT timeline.

## Important timing rule

An SRT cue containing multiple sentences does not provide exact sentence-level boundaries. If sentence-level timing is required, proportional allocation by character count may be used only when the user accepts it, and the estimated timestamps must be clearly labeled as estimates. They must never be presented as original SRT timestamps.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
