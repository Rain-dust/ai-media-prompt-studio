# Workflow

Use this reference for full staged collaboration, saved artifacts, or project-style work.

## Borrowed Patterns

- StoryGen-Atelier: staged storyboard, generated frames, image-to-video clips, and final stitching. Borrow the stage discipline, not the paid provider calls.
- OpenMontage: video production as planning, assets, editing, and composition. Borrow the staged production mindset, not a full studio app.
- ComfyUI: node-like workflow with clear inputs and outputs. Borrow inspectable stages, not graph execution.

## Six Stages

1. Brief
   Capture rough idea, audience, format, duration, aspect ratio, subject, style, mood, constraints, and final use. Ask only one key question at a time.

2. Image Prompt Pack
   Produce one primary prompt, two or three variants, negative guidance, composition notes, style notes, and a reusable style-bible block when consistency matters.

3. Image Review
   Ask the user to attach the generated image or describe it. Review using `review-checklists.md`.

4. Revision Pass
   Keep what works, identify what to fix, and write revised prompt blocks. If the result misses the idea, return to stage 2. If it works as an image but is weak for video, revise motion and framing guidance only.

5. Storyboard And Video Prompts
   Create a shot table with shot number, duration, visual goal, subject action, camera movement, lighting, mood, transition, and copy-paste video prompt.

6. Editing Plan
   Create a manual editing plan with shot order, durations, transitions, captions, sound effects, BGM mood, rhythm notes, and export suggestions.

## Saved Artifact Shape

When the user asks to save files, create:

```text
projects/<project-name>/
  01-brief.md
  02-image-prompts.md
  03-image-review.md
  04-storyboard.md
  05-video-prompts.md
  06-editing-plan.md
```

When the user is working conversationally, keep the same sections inline and avoid writing files unless asked.

## Approval Gates

- Do not move from image prompts to storyboard until the user accepts the image direction or revision plan.
- Do not move from storyboard to video prompts until shot count, subject identity, and target duration are clear.
- Do not write a final editing plan until the available or expected clip sequence is known.

## Tool Neutrality

Assume the user will copy prompts into web tools manually. If the user names a specific tool, adapt terminology to that tool but do not imply API access or paid automation.
