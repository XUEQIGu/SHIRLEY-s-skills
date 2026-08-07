---
name: shirleygu-video-competitor-analysis
description: Use this skill when analyzing competitor short videos from TikTok, Instagram, or YouTube Shorts; when the user wants structured scoring, script breakdowns, remake recommendations, sharp qualitative judgment, or automatic logging into a reusable video-analysis table; or when the user shares one or more public short-video links and expects the agent to watch, summarize, score, tag, and organize them without repeated prompting.
---

# Video Competitor Analysis

## Overview

Use this skill to review public short-form competitor videos and convert them into a consistent analysis record. The default output is a single-row summary per video plus a structured `脚本分析` block that can be pasted into a table or workbook.

This skill is optimized for:
- TikTok product videos
- TikTok try-on / result-driven videos
- Instagram Reels competitor scans
- YouTube Shorts creative analysis
- Repeatable competitor review workflows where many links are analyzed over time

## Default Behavior

Unless the user says otherwise:
- Open the shared video in read-only mode
- Do not log in
- Do not click sign-in prompts
- Watch or inspect enough of the video to identify its structure, selling angle, and strongest conversion hook
- Produce a structured analysis
- If a local analysis workbook already exists for the task, append the new video automatically instead of asking again

## Workflow

### 1. Confirm access

Try to open the public link without logging in.

If the page first loads as a blank skeleton or placeholder:
- retry once with the clean canonical URL when possible
- wait for the page to settle
- check again for the `video` element, visible text, title, and metadata

If the video still cannot be accessed clearly:
- mark the record as not fully analyzed
- explain whether the issue appears to be page loading, sign-in gating, region gating, or missing media
- do not invent scores that require unseen content

### 2. Identify the video type

Choose the single best-fit type:
- `产品展示型`: mostly close-ups, product texture, packaging, detail shots
- `上头效果型`: worn/used result is the main hook, especially wigs, beauty, fashion, styling
- `教程型`: teaches steps, method, installation, or transformation sequence
- `口播种草型`: creator-led speaking or testimonial is the main selling vehicle

If a video blends modes, choose the dominant conversion style rather than listing multiple types.

### 3. Score the video

Use a 0-10 scale with halves allowed.

Scoring guidance:

- `前3秒吸引力`
  Judge whether the opening stops the scroll.
  Look for immediate visual hook, surprising claim, strong face/result, or motion that makes the first seconds sticky.

- `产品展示力`
  Judge whether the viewer can quickly understand the product's appearance, texture, fit, usage, or result.
  Reward clarity, detail, and relevance to buyer concerns.

- `转化力`
  Judge whether the video gives the viewer reasons to want the product now.
  Reward clear benefits, proof, result, trust, and strong CTA or purchase framing.

- `仿拍价值`
  Judge whether this concept is worth recreating.
  Reward repeatability, clarity, strong structure, and low-to-moderate production difficulty.

- `综合评分`
  Default to a weighted judgment, not a strict average.
  If no stronger reason exists, use the rough center of the four dimensions and adjust for overall effectiveness.
  A truly unusable or failed piece of content may receive `0`.

### 4. Tag the content and extract the key takeaways

Always assign a `内容标签`:
- `正常种草`: clean product or style recommendation content
- `强结果导向`: result-first content where visible outcome is the main conversion hook
- `教程型`: educational or method-led content
- `擦边流量型`: attention is driven more by provocative framing, body display, or ambiguous thirst-trap energy than by clear product value
- `不建议入库`: weak, low-value, or off-strategy content that should not go into the main reference library

Always produce:
- `最大优点`: one sharp sentence
- `最大缺点`: one sharp sentence
- `是否值得仿拍`: `值得` / `可参考` / `不建议`
- `锐评`: one blunt but accurate sentence that says what is really driving the content's performance or weakness

When the conversion engine is clear, also extract:
- `核心转化话术`: the strongest selling phrase, benefit line, or belief-shifting statement

### 5. Produce the script analysis block

Write `脚本分析` using this structure:

```text
【脚本段落】
1. ...
2. ...
3. ...

【核心卖点】
...

【核心转化话术】
...

【优化建议】
...
```

Keep it practical and remake-oriented.

## Table Schema

Use this default main-table schema unless the user already has another format:

`视频名 | 视频链接 | 平台 | 视频类型 | 内容标签 | 前3秒吸引力 | 产品展示力 | 转化力 | 仿拍价值 | 综合评分 | 核心转化话术 | 最大优点 | 最大缺点 | 是否值得仿拍 | 锐评 | 脚本分析 | 备注`

Field expectations:
- `视频名`: short readable working title
- `平台`: `TikTok`, `Instagram`, or `YouTube`
- `视频类型`: one of the four fixed categories
- `内容标签`: use the fixed tag set above
- scoring fields: numeric from `0` to `10`, halves allowed
- `锐评`: one line, human, direct, and strategically useful
- `脚本分析`: multiline structured block
- `备注`: optional operational notes

## Output Style

When responding in chat, keep the analysis concise and decision-friendly.

Prefer this order:
1. short summary of what the video is doing
2. row-style scoring summary
3. script analysis block
4. any table or workbook update confirmation

When the user wants a structured record, you MUST output the record fields in the exact table-header order shown in `Table Schema`.
Do not reorder fields.
Do not omit fields unless the video truly cannot support them.
If a field cannot be supported by visible evidence, keep the field and state that it could not be confirmed.

## Automatic Logging

If a workbook or table template already exists in the current task:
- append the new record automatically
- preserve the existing header order
- avoid asking whether to update the file unless there is a conflict

If no file exists yet:
- answer inline first
- create the file only when the user asks for a reusable sheet or when the current task is clearly building a repeatable tracker

## Failure Handling

If the video cannot be fully analyzed:
- say exactly what was visible and what was not
- do not pretend to have watched hidden sections
- give only the fields supported by observed evidence

If the page is visible but the video duration is long:
- inspect enough of the video to understand the opening hook, structure, and conversion angle
- do not waste time summarizing every second unless the user explicitly asks for that depth

## References

For the exact score meanings, row-writing pattern, and preferred `脚本分析` style, read:
- `references/scoring-rubric.md`
- `references/output-template.md`
