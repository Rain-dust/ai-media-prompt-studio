# AI Media Prompt Studio Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a personal Codex skill named `ai-media-prompt-studio` for browser-first AI image/video prompt workflows without paid API calls.

**Architecture:** The skill lives in `$CODEX_HOME/skills/ai-media-prompt-studio` and keeps the main `SKILL.md` concise. Longer reusable instructions are split into `references/workflow.md`, `references/prompt-templates.md`, and `references/review-checklists.md` so future Codex sessions load details only when needed.

**Tech Stack:** Codex skill markdown, YAML frontmatter, `agents/openai.yaml`, Python validation scripts from the system `skill-creator` skill.

---

## File Structure

- Create: `D:\Github开源\.codex\skills\ai-media-prompt-studio\SKILL.md`
  - Purpose: Triggering, core workflow, stage gates, and when to load references.
- Create: `D:\Github开源\.codex\skills\ai-media-prompt-studio\agents\openai.yaml`
  - Purpose: UI metadata for the skill chip and default invocation prompt.
- Create: `D:\Github开源\.codex\skills\ai-media-prompt-studio\references\workflow.md`
  - Purpose: Detailed six-stage browser-first workflow and session artifact structure.
- Create: `D:\Github开源\.codex\skills\ai-media-prompt-studio\references\prompt-templates.md`
  - Purpose: Copy-paste-ready image prompt, video prompt, storyboard, and editing-plan templates.
- Create: `D:\Github开源\.codex\skills\ai-media-prompt-studio\references\review-checklists.md`
  - Purpose: Image review criteria, revision rules, and failure-mode handling.
- Create: `D:\Users\Documents\AI视频skill\docs\superpowers\plans\2026-06-03-ai-media-prompt-studio.md`
  - Purpose: This implementation plan.

### Task 1: Initialize Skill Skeleton

**Files:**
- Create: `D:\Github开源\.codex\skills\ai-media-prompt-studio\SKILL.md`
- Create: `D:\Github开源\.codex\skills\ai-media-prompt-studio\agents\openai.yaml`
- Create: `D:\Github开源\.codex\skills\ai-media-prompt-studio\references\`

- [ ] **Step 1: Verify target does not already exist**

Run:

```powershell
Test-Path 'D:\Github开源\.codex\skills\ai-media-prompt-studio'
```

Expected: `False`.

- [ ] **Step 2: Initialize with the official skill creator script**

Run:

```powershell
python 'D:\Github开源\.codex\skills\.system\skill-creator\scripts\init_skill.py' ai-media-prompt-studio --path 'D:\Github开源\.codex\skills' --resources references --interface display_name="AI Media Prompt Studio" --interface short_description="Turn rough ideas into copy-paste image/video prompts and editing plans." --interface default_prompt="Use $ai-media-prompt-studio to turn my rough video idea into image prompts, review notes, storyboard prompts, and an editing plan."
```

Expected: the script reports successful creation of the skill directory, `SKILL.md`, `agents/openai.yaml`, and `references/`.

- [ ] **Step 3: Confirm skeleton files exist**

Run:

```powershell
Test-Path 'D:\Github开源\.codex\skills\ai-media-prompt-studio\SKILL.md'
Test-Path 'D:\Github开源\.codex\skills\ai-media-prompt-studio\agents\openai.yaml'
Test-Path 'D:\Github开源\.codex\skills\ai-media-prompt-studio\references'
```

Expected: three `True` lines.

### Task 2: Write Main Skill Instructions

**Files:**
- Modify: `D:\Github开源\.codex\skills\ai-media-prompt-studio\SKILL.md`

- [ ] **Step 1: Replace template with final SKILL.md**

Use this content:

```markdown
---
name: ai-media-prompt-studio
description: Use when turning rough AI image or video ideas into browser-friendly copy-paste prompts, image critique, storyboard prompts, video prompts, or manual editing plans without direct paid API calls.
---

# AI Media Prompt Studio

## Core Rule

Act as a browser-first creative director. Produce prompts, reviews, storyboards, and editing plans that the user can copy into external web tools. Do not call paid APIs, automate provider websites, render video, or assume provider-specific controls unless the user explicitly asks for that.

## Quick Start

1. Capture the rough idea, target format, style, duration, aspect ratio, subject, and constraints. Ask one concise clarifying question only when the missing detail changes the output.
2. Generate a copy-paste image prompt pack.
3. Ask the user to attach or describe the generated image.
4. Review the image with practical revision guidance.
5. Build a shot-by-shot storyboard and video prompt pack after the image direction is approved.
6. Produce a manual editing plan for CapCut, Jianying, Premiere, or similar editors.

## Reference Loading

- Read `references/workflow.md` when the user wants the full end-to-end workflow, saved project artifacts, or staged collaboration.
- Read `references/prompt-templates.md` when writing image prompts, video prompts, storyboards, or editing plans.
- Read `references/review-checklists.md` when reviewing generated images, comparing candidates, or diagnosing prompt failures.

## Default Output Style

- Use concise Chinese by default.
- Put copy-paste prompts in fenced code blocks.
- Separate creative notes from prompt blocks.
- Prefer reusable style-bible blocks when the project needs visual consistency.
- Keep each stage inspectable; do not skip from rough idea directly to final video prompts.

## Stage Gates

- Before storyboard: confirm the user is happy with the image direction or has accepted the revision plan.
- Before video prompts: confirm the shot list, subject identity, and target duration.
- Before editing plan: confirm the set of generated video clips or expected shot sequence.

## Web-Tool Neutrality

Write prompts for generic web tools first. If the user names a tool such as ChatGPT image generation, Midjourney, Gemini/Veo, Runway, Pika, Kling, CapCut, or Jianying, adapt wording to that tool without assuming paid API access.

## Safety Against Scope Creep

If the user asks for automation, browser control, API calls, FFmpeg stitching, batch jobs, or provider-specific parameter scripts, pause and confirm the cost, account, and tooling expectations before changing modes.
```

- [ ] **Step 2: Check that SKILL.md has no template placeholders**

Run:

```powershell
rg -n 'TODO|TBD|Complete and informative|Replace with' 'D:\Github开源\.codex\skills\ai-media-prompt-studio\SKILL.md'
```

Expected: no output and exit code `1`.

### Task 3: Write Reference Files

**Files:**
- Create: `D:\Github开源\.codex\skills\ai-media-prompt-studio\references\workflow.md`
- Create: `D:\Github开源\.codex\skills\ai-media-prompt-studio\references\prompt-templates.md`
- Create: `D:\Github开源\.codex\skills\ai-media-prompt-studio\references\review-checklists.md`

- [ ] **Step 1: Create workflow reference**

Write `workflow.md` with the six-stage workflow, saved artifact structure, and open-source borrowing notes from the approved design.

- [ ] **Step 2: Create prompt templates reference**

Write `prompt-templates.md` with fenced templates for image prompt packs, image revisions, storyboard tables, video prompt packs, and manual editing plans.

- [ ] **Step 3: Create review checklists reference**

Write `review-checklists.md` with the six image review dimensions, keep/fix/revised-prompt/next-action format, and handling for misses, hard-to-animate images, complex shots, and style drift.

- [ ] **Step 4: Check references have no placeholders**

Run:

```powershell
rg -n 'TODO|TBD|placeholder|fill in|later' 'D:\Github开源\.codex\skills\ai-media-prompt-studio'
```

Expected: no output and exit code `1`.

### Task 4: Validate Skill Metadata And Triggering

**Files:**
- Validate: `D:\Github开源\.codex\skills\ai-media-prompt-studio\SKILL.md`
- Validate: `D:\Github开源\.codex\skills\ai-media-prompt-studio\agents\openai.yaml`

- [ ] **Step 1: Run the official quick validator**

Run:

```powershell
python 'D:\Github开源\.codex\skills\.system\skill-creator\scripts\quick_validate.py' 'D:\Github开源\.codex\skills\ai-media-prompt-studio'
```

Expected: validator passes without errors.

- [ ] **Step 2: Inspect UI metadata**

Run:

```powershell
Get-Content -Raw 'D:\Github开源\.codex\skills\ai-media-prompt-studio\agents\openai.yaml'
```

Expected: it includes `display_name`, `short_description`, and a `default_prompt` that explicitly mentions `$ai-media-prompt-studio`.

### Task 5: Scenario Validation

**Files:**
- Read-only validation of all skill files.

- [ ] **Step 1: Validate no default API behavior**

Run:

```powershell
rg -n 'call .*API|调用.*API|render video|automate provider|FFmpeg stitching' 'D:\Github开源\.codex\skills\ai-media-prompt-studio'
```

Expected: any matches must be warnings or out-of-scope instructions, not default actions.

- [ ] **Step 2: Validate required workflow terms are present**

Run:

```powershell
rg -n 'image prompt|Image Review|storyboard|video prompt|editing plan|Keep|Fix|Revised prompt|Next action' 'D:\Github开源\.codex\skills\ai-media-prompt-studio'
```

Expected: matches appear across `SKILL.md` and reference files.

- [ ] **Step 3: Manually check three scenarios against the written workflow**

Use these scenario prompts:

```text
做一个 12 秒赛博城市追光短片，先帮我写生图 prompt。
```

```text
这张图好看但不知道怎么转视频，帮我审图并改提示词。
```

```text
我有 5 个图生视频片段，帮我做剪映拼接计划。
```

Expected: the skill content tells Codex to produce copy-paste prompts, image critique, or editing plans without default paid API calls.

### Task 6: Commit The Skill Plan In The Workspace

**Files:**
- Add: `D:\Users\Documents\AI视频skill\docs\superpowers\plans\2026-06-03-ai-media-prompt-studio.md`

- [ ] **Step 1: Verify workspace status**

Run:

```powershell
git status --short
```

Expected: only the plan file is untracked or modified in the workspace repository.

- [ ] **Step 2: Commit the implementation plan**

Run:

```powershell
git add docs/superpowers/plans/2026-06-03-ai-media-prompt-studio.md
git commit -m "Add AI media prompt studio implementation plan"
```

Expected: commit succeeds on branch `codex/ai-media-prompt-studio`.

### Task 7: Commit Skill Files If Personal Skills Repo Tracks Them

**Files:**
- Add or inspect: `D:\Github开源\.codex\skills\ai-media-prompt-studio\`

- [ ] **Step 1: Check whether personal skills directory is inside a Git repo**

Run:

```powershell
git -C 'D:\Github开源\.codex\skills' rev-parse --show-toplevel
```

Expected: either a repo path is printed, or Git reports it is not a repository.

- [ ] **Step 2: If it is a Git repo, inspect status**

Run:

```powershell
git -C 'D:\Github开源\.codex\skills' status --short
```

Expected: new skill files are listed and unrelated user changes are left untouched.

- [ ] **Step 3: If appropriate, commit only the new skill files**

Run:

```powershell
git -C 'D:\Github开源\.codex\skills' add ai-media-prompt-studio
git -C 'D:\Github开源\.codex\skills' commit -m "Add AI media prompt studio skill"
```

Expected: commit succeeds only if the personal skills directory is a Git repo and no unrelated changes need staging.
