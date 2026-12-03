# Prompt patterns

以下为自有创作模板，按实际角色、场景、模型能力填入。不要把占位字段直接提交，也不要机械套用时长。工具参数始终从当前 CLI 查询。

## 来源与角色锁定

先写一份项目内角色卡，再将关键约束用于每个相关画面：

```text
Source / selected reference:
Style to preserve:
Body, clothes and proportions:
Eyes / mouth / nose / other features:
Props, hand contact and foreground occlusion:
Source pose and feasible next action:
User-confirmed corrections:
```

### 小土豆嘴部局部修正示例

```text
只修正明确出错的嘴部，保留参考图的平面色块、细轮廓线、脸型、比例、场景和配色。
这个角色没有鼻子。脸中央的粉色圆形是张开的嘴，不是凸起鼻头。
把张嘴画成有轮廓的暗色口腔和小片舌头；不添加鼻孔、粉色鼻球或第二张嘴。
原本已正确的线条微笑保持原样。镜像遵循同一五官设定。
```

不要把“无鼻子”传播给来源中本来有鼻子的其他角色。也不要仅在 Prompt 中写“没有鼻子”，却继续用已经变成鼻头的错误首帧。

## 连续动作模板

```text
Animate directly from the selected reference. Preserve its original illustration
style, facial anatomy, proportions, clothes and scene. Do not redesign the character.

Demonstration interval: [start/end]
Action: [one clear target action, preparation, contact, follow-through]
Invitation interval: [start/end; may overlap a natural gesture]
Silent imitation interval: [start/end]
During imitation, continue or vary the SAME meaningful action. Describe the actual
limb/head/prop movements; do not substitute frozen frames or a whole-picture zoom.
Ending: [a physically continuous relaxed pose with natural small movement]

Occlusion/contact constraints: [specific limits for this scene]
Source pose: [what is already true; do not reverse it]
Environment detail: [one or two subtle, compatible movements]
Camera: [stable framing or an intentional gentle move that preserves visibility]
No generated speech or captions. Audio and subtitles are composed separately.
```

嘴部、手指、镜像、布料等限制要与当前场景相关；提示词不必列出所有可能错误。动作幅度要符合角色结构，不为增加运动量添加剧情。

### 原绘本晨起示例

- 被子一直遮住下半身；脚腿不出现、不踢动，不制造床单隆起。
- 抬肩、弯肘、举臂、轻轻打哈欠，再放松；嘴是口腔，不是鼻头。
- 跟读时再做一遍上半身伸展或轻摆手，不重新睡着，不倒放动作。
- 窗帘/花叶可轻动，家具与床保持空间一致。

### 不可逆动作的第二遍

- 起床后：从床边迈小步、伸展、挥手，不倒着钻回被子。
- 穿戴后：整理帽沿或肩带，镜像同步，不把帽子穿过头。
- 上学途中：继续自然迈步和挥手，不瞬移回起点。

## 美式声音候选模板

仅用于支持声音描述的模式；普通 TTS 的文本输入只放台词，不能假设它理解导演说明。

```text
One adult woman, a natural native General American English-speaking preschool
teacher. Warm, lively and clear; conversational rather than cartoonish or singsong.
Use natural word stress, vowels, connected speech and audible final consonants.
Unhurried, with brief natural sentence pauses. English only. No additional speakers,
music or sound effects. Match the accepted audio reference when provided.
Speak only the exact words below, not these instructions.
Exact spoken words: [target sentence]. [brief invitation, if needed]
```

先检验一段有代表性的真实台词，记录实际声音与时长。生成后仍称“候选”，直到试听认可。用户认可的声音优先作后续参考，而不是只复用同一个人名/文本描述。

## 每镜结构化记录

```json
{
  "scene_id": "scene-01",
  "source_pages": {"pdf": 3, "printed": 1},
  "reference_node_ids": [],
  "target_english": "I wake up.",
  "supporting_chinese": "我醒来了。",
  "action": "Upper-body stretch while the quilt covers the legs",
  "anatomy_constraints": ["This confirmed character has no nose"],
  "duration_seconds": 12,
  "demonstration": [0, 6],
  "silent_imitation": [6, 12],
  "audio_resource": null,
  "actual_audio_duration": null,
  "native_video_resolution": null,
  "generation_status": "planned",
  "review_status": "not reviewed"
}
```

数字只是示例；先测配音，再确认区间能容纳完整示范和孩子的发声时间。
