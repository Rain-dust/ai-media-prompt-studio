# Review Checklists

Use this reference when reviewing generated images, comparing candidates, or diagnosing prompt failures.

## Six Review Dimensions

1. Subject consistency
   Check identity, outfit, props, silhouette, face stability, and whether the subject matches the brief.

2. Visual narrative
   Check whether the frame communicates the intended event, emotion, relationship, or story beat.

3. Composition depth
   Check foreground, subject, background, focal path, negative space, and whether the image has room to move.

4. Style stability
   Check medium, color palette, lighting, texture, era, realism level, and whether style words conflict.

5. Video motion potential
   Check if the frame can animate cleanly: direction, physical logic, motion room, subject separation, and simple readable action.

6. Artifact risk
   Check hands, faces, teeth, eyes, text, logos, watermarks, duplicated limbs, warped objects, broken perspective, and unwanted symbols.

## Review Output Shape

````markdown
## 审图结论

- 可用性：
- 最适合用途：
- 最大风险：

## Keep

- [what should stay unchanged]

## Fix

- [what should change in the next generation or video prompt]

## Revised prompt

```text
[copy-paste revised prompt]
```

## Next action

- [regenerate image / keep image and write video prompt / split shot / ask user to choose]
````

## Failure Handling

- If the image misses the idea, regenerate with clearer subject, setting, action, and style lock.
- If the image is visually strong but hard to animate, keep it and write smaller motion with clearer camera movement.
- If the shot is too complex, split it into two or three shorter shots.
- If the style drifts across candidates, create a style-bible block and prepend it to all prompts.
- If the user is choosing between images, rank by story usefulness and video-readiness before beauty.
- If identity is unstable, reduce prompt novelty, repeat key identity anchors, and avoid conflicting style references.

## Candidate Ranking

Score candidates from 1 to 5:

- Story fit
- Subject consistency
- Composition clarity
- Style fit
- Motion potential
- Artifact risk, scored inversely where 5 means low risk

Prefer the candidate with the best story fit and motion potential, not simply the prettiest still image.
