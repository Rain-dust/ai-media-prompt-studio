# AI Media Prompt Studio Skill Design

## Goal

Create a Codex skill for a browser-first AI image and video workflow. The skill should help the user turn a rough creative prompt into copy-paste-ready prompts and production notes for external web tools, without directly calling paid APIs.

The first version is a lightweight prompt and planning assistant, not a full automation system. It should work with any image generation website, image-to-video website, and manual editing tool such as CapCut, Jianying, Premiere, or similar tools.

## Open-Source References

- StoryGen-Atelier: useful reference for storyboard text, generated frames, image-to-video transition clips, and FFmpeg stitching. The first version borrows the staged storyboard-to-video idea but does not call Gemini, Vertex AI Veo, or FFmpeg automatically.
- OpenMontage: useful reference for treating video production as a staged agent workflow with planning, assets, editing, and final composition. The first version keeps only the lightweight planning structure.
- ComfyUI: useful reference for node-like workflows where each stage has a clear input, output, and review point. The first version applies this as a document workflow rather than building ComfyUI graphs.

Source links:

- https://github.com/0xsline/StoryGen-Atelier
- https://github.com/calesthio/OpenMontage
- https://github.com/comfyanonymous/ComfyUI

## Scope

In scope:

- Convert rough user ideas into structured creative briefs.
- Produce image generation prompts that can be copied into any web image tool.
- Review generated images when the user attaches an image or describes the result.
- Suggest prompt revisions based on visible image quality and video-readiness.
- Produce a detailed storyboard with shot-by-shot image and video prompt guidance.
- Produce an editing plan for manual assembly in web or desktop video editors.
- Keep each step inspectable and reversible.

Out of scope for version 1:

- Direct API calls to OpenAI, Gemini, Veo, Runway, Pika, Kling, Midjourney, or any paid provider.
- Browser automation against specific websites.
- Automatic video rendering, FFmpeg stitching, or timeline export.
- Asset registry, batch queues, retry systems, or full project management.
- Provider-specific parameter tuning unless the user names a target tool during a session.

## Proposed Skill

Name: `ai-media-prompt-studio`

Recommended location: personal Codex skills directory so future Codex sessions can discover it automatically.

Planned structure:

```text
ai-media-prompt-studio/
  SKILL.md
  agents/openai.yaml
  references/
    workflow.md
    prompt-templates.md
    review-checklists.md
```

## Workflow

The skill should guide the user through six stages.

1. Brief
   Capture the rough idea, target format, duration, style, subject, mood, aspect ratio, and constraints. Ask only the minimum clarifying questions needed.

2. Image Prompt Pack
   Produce one primary image prompt, two or three variations, negative prompt guidance, composition notes, style notes, and copy-paste blocks.

3. Image Review
   Ask the user to attach the generated image or describe the result. Review against: subject consistency, visual narrative, composition depth, style stability, video motion potential, and artifact risk.

4. Revision Pass
   Preserve what works, identify what should change, and generate revised prompt blocks. If the image is far from the goal, return to stage 2. If it is usable but weak for video, revise only motion and framing guidance.

5. Storyboard And Video Prompts
   Produce a shot table with shot number, duration, visual goal, subject action, camera movement, lighting, mood, transition, and copy-paste video prompt. Prompts should emphasize first-frame continuity, subject identity, motion constraints, and physical plausibility.

6. Editing Plan
   Produce a manual editing plan with shot order, durations, transitions, captions, sound effects, BGM mood, rhythm notes, and export recommendations.

## Expected Session Outputs

When the user wants saved artifacts, create a project folder with this shape:

```text
projects/<project-name>/
  01-brief.md
  02-image-prompts.md
  03-image-review.md
  04-storyboard.md
  05-video-prompts.md
  06-editing-plan.md
```

When the user just wants to work conversationally, provide the same content inline and avoid writing files unless requested.

## Interaction Rules

- Prefer concise Chinese output by default because the user is working in Chinese.
- Never assume a paid API should be called.
- Treat web tools as manual copy-paste targets unless the user explicitly asks for automation.
- Ask at most one key clarifying question at a time.
- Keep prompts in fenced blocks so they are easy to copy.
- Separate creative direction from copy-paste prompts.
- Include negative prompts only when they are useful for the target medium.
- Use human approval gates before moving from image prompt to storyboard, and from storyboard to video prompts.

## Image Review Criteria

Review should be practical and directive, not merely appreciative.

- Subject consistency: identity, costume, props, and silhouette are stable.
- Visual narrative: the image communicates the intended event or emotion.
- Composition depth: foreground, subject, background, and readable focal path are clear.
- Style stability: medium, color, lighting, and rendering style match the goal.
- Video motion potential: the frame has enough space, direction, and physical logic to animate.
- Artifact risk: hands, faces, text, duplicated limbs, broken objects, warped geometry, and unwanted logos are checked.

Each review should end with:

- Keep
- Fix
- Revised prompt
- Next action

## Prompt Format

Each image prompt should include:

- Subject
- Setting
- Action or pose
- Composition
- Lighting
- Style
- Camera or lens language when useful
- Aspect ratio or platform constraint
- Negative guidance when useful

Each video prompt should include:

- Starting frame description
- Subject identity lock
- Motion description
- Camera movement
- Environment movement
- Duration target
- Transition intent
- Constraints to avoid identity drift and unrealistic motion

## Error Handling

- If the image misses the idea, regenerate with a clearer subject, setting, and style lock.
- If the image is beautiful but hard to animate, keep the image and revise the video prompt with smaller motion and stronger camera guidance.
- If the shot is too complex, split it into multiple shorter shots.
- If the style drifts across shots, create a reusable style bible block and prepend it to every prompt.
- If the user is stuck choosing images, rank candidates by story usefulness rather than pure beauty.

## Validation Plan

Validate the skill with three usage scenarios:

1. A cinematic short concept that needs image prompts, review, storyboard, and editing notes.
2. A product-style social video that needs consistent brand/product framing.
3. A character-driven scene that tests identity consistency across shots.

Success criteria:

- The skill does not try to call APIs by default.
- The output is copy-paste-ready for generic web tools.
- The review gives actionable revisions.
- The storyboard and editing plan are detailed enough for manual video generation and assembly.
- The skill asks only necessary clarifying questions.

## Future Extensions

Possible version 2 additions:

- Optional provider profiles for specific websites or APIs.
- Optional FFmpeg or moviepy stitching scripts.
- Optional project manifest and media checklist.
- Optional browser automation if the user later wants web UI assistance.
- Optional prompt presets for short-form platforms, ads, explainers, trailers, and music videos.
