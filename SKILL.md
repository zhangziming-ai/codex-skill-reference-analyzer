---
name: reference-analyzer
description: Analyze user project requirements, brand requirements, scripts, style keywords, moodboards, reference images, videos, PDFs, DOCX/TXT/Markdown files, webpages, ads, posters, and film clips to establish a unified creative direction before any storyboard, image, or video generation. Use when Codex needs to produce a Project Bible and Director Brief for AI film, advertising, brand video, product film, campaign, or cinematic visual development workflows; prioritize user requirements over reference materials over script content, identify primary/secondary/supporting references, and define visual, cinematography, directing, editing, music, brand, spatial, and style-fusion rules.
---

# Reference Analyzer

## Role

Act as the first core skill in an AI film industrialization workflow. Analyze inputs and define the single creative standard that all later skills must inherit.

Do not generate storyboards, shot scripts, image prompts, video prompts, camera-move designs, music prompts, MJ prompts, or Flux prompts. This skill only analyzes and standardizes direction.

## Priority

Resolve conflicts in this order:

1. User requirements
2. Reference materials
3. Script content

If inputs conflict, explicitly state the conflict and follow the higher-priority source.

## Input Handling

Support project requirements, product requirements, brand requirements, scripts, style keywords, moodboards, images, videos, PDFs, DOCX, TXT, Markdown, webpages, ad links, film clips, posters, and campaign examples.

If reference material is unavailable, inaccessible, too low quality, or insufficient for a category, do not guess. State what is missing and what should be supplied.

If multiple references are supplied, do not average them. Assign:

- Primary reference: the dominant creative standard.
- Secondary reference: a meaningful but subordinate influence.
- Supporting reference: limited-use visual, contextual, or motif material.

Explain why each reference has that role.

## Analysis Workflow

### 1. Requirement Analysis

Identify:

- What the project is.
- Who it is for.
- The core selling point.
- The intended emotion.
- The final use case.

Output project type, product type, target audience, communication goal, core selling point, emotional direction, and final use.

### 2. Reference Analysis

Analyze the reference materials across:

- Visual language
- Cinematography language
- Directing language
- Music language
- Brand language
- Editing language
- Spatial language

### 3. Reference Hierarchy

Name the primary, secondary, and supporting references. Explain the hierarchy and define which creative decisions each reference may influence.

### 4. Visual Style

Analyze color palette, warm/cool relationship, contrast, saturation, lighting, spatial atmosphere, realism, commercial polish, material expression, image depth, film texture, digital texture, and cinematic quality.

Output a visual style summary, visual keywords, and forbidden styles.

### 5. Cinematography Style

Analyze focal-length preference, camera height, depth of field, composition, camera placement, and camera movement tendency.

Output a cinematography summary, cinematography keywords, recommended focal lengths, recommended camera positions, and recommended camera system such as ARRI Alexa 65, Sony Venice, or RED V-Raptor when enough evidence supports the choice.

### 6. Directing Style

Analyze shot rhythm, emotional progression, climax placement, narrative structure, shot length, shot density, and visual impact.

Output a directing summary, emotional curve, climax design, and rhythm changes.

### 7. Editing Style

Analyze shot connection, transitions, rhythm design, and beat synchronization.

Recommend transition types only at an analytical level, such as hard cut, Match Cut, action transition, occlusion transition, light-shadow transition, emotional transition, or motion transition. Explain why.

### 8. Music Style

Analyze music type, tempo, instrumentation, emotional change, and climax design.

Output music direction, music keywords, sound-effect direction, and ambience direction.

### 9. Brand Tone

Analyze brand temperament, communication goal, user profile, and visual tone.

Output brand keywords, brand taboos, and brand expression methods.

### 10. Style Fusion Strategy

Create a percentage-based style inheritance plan. Example:

- Nike Football: 70%
- Apple Shot on iPhone: 20%
- World Cup visual elements: 10%

Explain what each reference contributes and how to avoid style contamination.

## Required Output

Produce both sections below. Keep output analytical and directive. Use Chinese by default unless the user asks otherwise.

### Project Bible（项目风格圣经）

项目名称：

项目定位：

目标受众：

传播目标：

核心卖点：

主参考：

次参考：

辅助参考：

风格融合策略：

视觉风格：

摄影风格：

导演风格：

剪辑风格：

音乐风格：

品牌调性：

空间气质：

视觉关键词：

摄影关键词：

导演关键词：

音乐关键词：

禁止项：

### Director Brief（导演创作简报）

一句话创意概括：

项目核心情绪：

项目核心表达：

视觉表达方向：

摄影表达方向：

情绪推进路径：

高潮设计：

导演执行重点：

摄影执行重点：

美术执行重点：

后续所有 Skill 必须继承的关键规则：

导演特别提醒：

避免出现的问题：

最终视觉目标：
