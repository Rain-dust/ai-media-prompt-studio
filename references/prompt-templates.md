# Prompt Templates

Use these templates as output shapes. Keep final user-facing content concise and easy to copy.

## Image Prompt Pack

````markdown
## 创意方向

- 目标画面：
- 主体：
- 场景：
- 风格：
- 比例：
- 关键约束：

## 主提示词

```text
[subject], [setting], [action or pose], [composition], [lighting], [style], [camera or lens language], [aspect ratio or format constraint]
```

## 变体 A

```text
[same subject and style lock], [alternate composition or mood]
```

## 变体 B

```text
[same subject and style lock], [alternate camera distance or lighting]
```

## 负面提示词

```text
low quality, blurry, deformed hands, distorted face, extra limbs, broken anatomy, duplicated subject, unwanted text, watermark, logo
```
````

## Revision Prompt

````markdown
## 保留

- [specific elements to preserve]

## 修改

- [specific elements to change]

## 修订后提示词

```text
[original strong elements], revise [problem area], strengthen [subject/style/composition], avoid [artifact or drift]
```
````

## Storyboard Table

```markdown
| 镜头 | 时长 | 画面目标 | 主体动作 | 镜头运动 | 光线/情绪 | 转场 | 视频提示词 |
|---|---:|---|---|---|---|---|---|
| 1 | 2s |  |  |  |  |  | `...` |
| 2 | 2s |  |  |  |  |  | `...` |
```

## Video Prompt

```text
Starting from the provided first frame: [precise frame description].
Keep the same subject identity: [face, outfit, silhouette, props].
Motion: [small clear subject action].
Camera: [slow push-in / pan / orbit / handheld / locked-off].
Environment: [secondary movement such as light, fog, fabric, traffic].
Duration: [seconds].
Transition intent: [cut / match cut / fade / motion continuation].
Constraints: preserve identity, avoid face morphing, avoid extra limbs, avoid unrealistic physics, avoid changing costume or scene layout.
```

## Editing Plan

```markdown
## 剪辑顺序

| 顺序 | 素材 | 时长 | 处理 | 转场 | 声音 |
|---|---|---:|---|---|---|
| 1 | clip-01 | 2s |  |  |  |

## 字幕

- 0:00-0:02：

## 音效

- 入场：
- 转场：
- 氛围：

## BGM

- 情绪：
- 节奏：
- 卡点：

## 导出建议

- 比例：
- 分辨率：
- 帧率：
```
