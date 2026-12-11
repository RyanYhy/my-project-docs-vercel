---
title: An Attempt at a Vibe Knowledge Video
linkTitle: A Vibe Knowledge Video
description: "An attempt to turn Quoit Design into a vibe-style explainer video, tracking real costs, rendering time, prompt specificity, and traffic after publishing."
date: 2026-11-01
lastmod: 2026-12-11
draft: false
tags: [Study Notes, Video, Quoit Design]
---

Code-generated “vibe” knowledge videos have been everywhere lately, with people online claiming you can make one with Opus 5.5 for just 5 to 6 yuan. After finishing [Quoit Design](../quoit-design-closest-pair/) on October 30, I tried turning that problem into one myself to test two things: how good the output actually looks, and whether it gets any traffic once posted.

I planned a 14-stage script and stopped after stage 2 (1 minute 12 seconds total). **The real numbers looked nothing like the rumor**: calling Opus 5.5 directly cost 10 yuan before the first 10 seconds were even done; switching setups still took 30 to 40 minutes per 10 seconds and burned over 40% of a weekly Cursor allowance on two stages; and once posted on Bilibili, it got fewer than 100 views.

![Filming a Quoit Design vibe video in front of a neon voxel stall](cover.png)

## Starting With a Brief, Then Hitting Models and Cost {#cost}

Before generating anything, I wrote down four standing requirements to hand to the model every time:

1. **Format**: build in Remotion, 1920×1080, 30 fps, 16:9 landscape; no voiceover, Chinese subtitles carrying the explanation, backed by the track We Never.
2. **Beat sync**: measure the song's BPM first, list the timestamp of every downbeat, and land every visual change on a downbeat.
3. **Sound effects**: pair each key action with a code-synthesized sound effect using an instrument timbre that fits the visual focus.
4. **10-second test cut**: render only the opening 10 seconds first; after I approve it, proceed segment by segment and redo whichever segment falls short.

Tool-wise, I already had a Cursor Premium subscription. I had not subscribed to Claude directly because its bans and restrictions on users in China are strict and I did not want to risk losing the account. Hearing that Cursor's Grok bot could route to Opus 5.5, I started there.

That hit a wall immediately. An earlier project introduction I made for a classmate with Grok bot looked decent, but when I switched to this algorithm explainer, the quality collapsed—there was no way it came from Opus 5.5, and it looked worse than running Cursor's auto mode locally.

To see what real Opus 5.5 could do, I called it inside Claude Code through a relay with a detailed shot-by-shot script. Before that first 10-second cut was even finished, the bill had already hit 10 yuan. Finishing the whole video at that rate would blow far past the 5 to 6 yuan rumor, so I stopped using it for the full piece.

## Switching to the Cursor API: Cheaper per Call, Still Slow and Token-Heavy {#time-and-quota}

Dropping pay-per-token calls, I stayed in Claude Code and switched to the API provided by Cursor in auto mode. Auto mode does not label which model runs underneath, though for a fairly complex task like this it generally routes to its strongest in-house model, Grok 4.7 high.

That kept direct cash spend down, but the hidden costs surfaced right away. Even with a clear script, producing roughly 10 seconds of animation—from reading the brief to writing code and rendering—took **at least 30 to 40 minutes, sometimes longer**.

Token usage was just as steep. Out of 14 planned stages, finishing just stage 1 and stage 2 (1 minute 12 seconds) consumed more than 40% of a week's Cursor allowance. Video generation eats quota fast.

## Fixing the Visuals Meant Turning Impressions Into Shot Parameters {#prompt}

The first cut went through four or five revisions. The clearest takeaway from that loop was simple: **vague feedback does not move the model toward what you want.**

The first opening felt empty and plain, and sending those words back did not fix it. Once I gave Gemini 4 Argon that impression together with the rendered frame, it broke “too plain” into five concrete Three.js adjustments: **PBR materials (replacing flat colors), emissive bloom, local lighting with depth fog, tilt-shift depth of field, and a focal grid for the upcoming algorithm animation**.

Generating from that spec made the opening dramatically clearer. Here is the exact Chinese prompt I fed back, just to show how specific the instructions needed to be:

```text
将当前扁平的 3D 场景升级为具有真实物理光影和景深质感的 3D 体素微缩景观（Lego Brick / MagicaVoxel 渲染风格），具体修改要求如下：

- PBR 物理材质替换：移除纯色无光材质（BasicMaterial）。地面改为带微弱镜面反射的深色粗糙石板（Roughness 0.4, Metalness 0.2），以反射上方霓虹灯光；套圈摊顶棚采用有布料纹理的红白条纹材质；玩偶与橘色 Claude 机器人采用光滑的亚克力/塑料玩具材质（Clearcoat 效果）。

- 全局光照与自发光（Bloom）：添加 Three.js EffectComposer 的 UnrealBloomPass 辉光后处理。让“CYBER QUOIT·赛博套圈”灯牌、摩天轮彩灯、串灯和烟花具有真实的霓虹灯管发光（Emissive）与光晕扩散效果。

- 立体光影与体积感：在摊位内部上方增加一排暖黄色点光源（PointLight）照亮货架玩偶并投射真实阴影（castShadow = true）；场景底部加入深紫色的指数雾效（FogExp2），拉开前景摊位与后方摩天轮、旋转木马及城市剪影的空间纵深感。

- 镜头与景深（DoF）：使用透视相机（FOV 35-45），添加轻微的移轴景深效果（BokehPass），让前景的套圈网格区域和摊位保持绝对清晰，背景的摩天轮、旋转木马和远景大楼产生自然的光学虚化。

- 地面套圈区强化：将摊位前方的矩形地毯改为带有发光网格刻度线的 3D 赛博电子地垫，为后续“地面生成玩具点集”的算法动画留出高亮视觉中心。
```

## After Publishing: Traffic Poured Cold Water on the Rest {#result}

Visually, the final version of those first two stages looked acceptable to me. I uploaded it to Bilibili on November 3 and later posted it on Douyin as well.

By December 9, the split between the two platforms was stark:

- **Bilibili**: practically no organic reach, fewer than 100 views.
- **Douyin**: 2700+ views, 50+ likes, and 5 favorites—likely helped by tagging Hangzhou Dianzi University as the location, which seemed to trigger extra local feed distribution.

Going back to the two questions I started with: the visuals can pass, but only at the price of heavy token burn, half an hour or more per 10 seconds, and material-level prompting; and publishing it did not bring traffic just because it was AI-made animation. Making a go of AI knowledge videos is nowhere near as easy as people online claim—in the end, you still need a stroke of luck for the algorithm to hand you traffic.

{{< bilibili id="BV1qc4P6GEt6" cid="43271260874" aid="117547500307998" >}}
