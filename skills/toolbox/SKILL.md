---
name: toolbox
description: Skill groups (Studio, Launch Crew, Instagram Desk, Soundroom, Design Lab, Office Desk, Wordsmith, Research Desk, Build Crew, Control Room) - use when the user names a group, types /toolbox, or asks which skill fits a task.
---

# Claude's Toolbox: skill groups

The user calls skills by group, e.g. "/toolbox studio", "use Studio", "Instagram Desk: plan my week", "run the Build Crew on this", or "/toolbox make a reel for my product".

## How to use this
1. Find the group the user named (or, if they asked "which skill?", the group that fits the task).
2. Inside the group, pick the member skill that fits the task, using the one-line guide below. Several can apply to one job (e.g. Studio + Soundroom for a reel).
3. Load each chosen skill with the Skill tool and follow it. Skill names may carry a prefix (anthropic-skills:, superpowers:, squad:, motion-reel:); use the exact name from the available-skills list.
4. If a member skill isn't installed in this session, say so in one line and use the closest installed one in the same group.
5. "/toolbox" or "/toolbox list" with nothing else: show the groups and their members, briefly.

Whichever skill runs, nothing is posted, sent or published as the user without their approval of the exact text.

## 1. Studio: video and motion
- motion-reel: product/promo/lyric reels rendered from code.
- motion-design: short 8-20 s premium SaaS/product animations, 4K.
- video-shotcraft: cinematic product videos from real page captures (Remotion).
- lemo-opuscar: short films in a named art style (oil paint, ukiyo-e, satellite briefing...).
- video-making: general guide before making any new video.
- brag: launch video of a website/project via HyperFrames.
- pixelfx: pixel-art effects and sprite sheets.
- hyperframes (+ hyperframes-cli, hyperframes-registry, media-use, slideshow, style-sampling, reverse-any-video, remotion-to-hyperframes, figma): HTML-to-video toolkit; registry = ~450 ready blocks; media-use = get music/SFX/images/voice; reverse-any-video = rebuild a video as a project; figma = bring Figma frames in.

## 2. Launch Crew: products and marketing
- brand: brand voice, identity, messaging.
- banner-design: banners for social, ads, web heroes, print.
- Pair with Studio for launch reels and Instagram Desk for posts.

## 3. Instagram Desk: content, growth, engagement
- ig-reel: hooks (26 formulas, scored), script, on-screen text.
- ig-caption, ig-carousel, ig-story: the post itself.
- ig-plan: the week's posting plan. ig-viral: what's working in the niche now. ig-audit: what worked on the account. ig-profile: profile score /100 + rewrite. ig-repurpose: one long piece into a week of posts.
- ig-reply, ig-comment, ig-dm: engagement drafts.
- ig-human: strip AI tells from Instagram copy.
These write drafts only; the user posts.

## 4. Soundroom: sound and music
- real-sfx: real recorded SFX placed on a video's moments.
- real-sound: full soundtrack from licensed recordings, music edit, mix, master.
- openverse: find CC/free audio and images with licence + credit line.

## 5. Design Lab: UI, visuals, diagrams, 3D
- ui-ux-pro-max: UI/UX decisions for web, mobile, desktop.
- design / frontend-design: overall look, tokens, logos; distinctive UI direction.
- design-system: tokens and component specs. ui-styling: shadcn/Tailwind UI code.
- diagram-design: architecture, flowcharts, timelines, ER and more.
- dataviz: any chart or dashboard.
- dream-loop: build an app/game to match a rendered target. blender-skills: Blender work. vgpu: WebGPU.

## 6. Office Desk: documents, sheets, slides
- docs: a doc to keep or share. docx: Word files. xlsx: spreadsheets. pptx: PowerPoint files. slides: HTML presentations.
- pdf: make/edit PDFs. pdf-reading / file-reading: read uploads.
- google-workspace: change Google Docs/Sheets/Slides.
- ppt-master: full PPTX pipeline (Claude Code).

## 7. Wordsmith: writing and tone
- humanizer: make text sound like the writer, not AI (ig-human for Instagram copy).
- caveman / ultracave / megacave: short, low-token answers until "normal mode".

## 8. Research Desk
- deep-research: multi-source report.
- last30days: what happened on a topic in the last 30 days.
- graphify: knowledge graph of a codebase or folder of material.

## 9. Build Crew: coding workflow
- Start: superpowers:brainstorming, then writing-plans; squad:define for a spec.
- Build: executing-plans or subagent-driven-development; squad:build; lean-build.
- Fix: systematic-debugging, investigate-first, surgical-patch, squad:fix.
- Change safely: safe-refactor, squad:refactor, migration, squad:breaking-change.
- Check: test-driven-development, verification-before-completion, verify-and-stop, squad:final-validation.
- Review: requesting/receiving-code-review, squad:review, caveman-review. Commit: caveman-commit. Explore a repo: caveman-explore.
- Finish: finishing-a-development-branch, using-git-worktrees. General: karpathy-guidelines.

## 10. Control Room: Claude, browsers, your computer
- computer-use: apps on the user's computer. built-in-browser: the browser pane.
- artifact-emulator: check how an artifact looks.
- skill-creator / writing-skills: make or improve skills. plugin-authoring, cowork-plugin: mods and plugins.
- explain-usage: where tokens went. import-memory, structured-memory: memory.
- morning: morning brief. iphone-/android-widget-builder: phone widgets.
- setup-claude, product-self-knowledge, using-superpowers, diagnosing-superpowers.
