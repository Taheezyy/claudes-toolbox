# Claude's Toolbox

One skill that sorts a big pile of Claude skills into 10 groups, so you can call a group by name and let Claude pick the right skill for the job.

```
/toolbox make a reel for my product
/toolbox studio
Instagram Desk: plan my week
Build Crew, fix this bug
/toolbox            ← lists every group
```

If a skill in a group isn't installed, Claude says so and uses the closest one you have.

## Install

- **Claude (claude.ai / desktop):** download `skills/toolbox` as a zip and add it as a skill in your Claude settings.
- **Claude Code:** copy the folder into your skills directory:
  ```bash
  # after cloning this repo
  cp -r skills/toolbox ~/.claude/skills/
  ```

The toolbox only routes. Install the skills it points to separately (sources below).

## Cheat sheet

| I want to… | Use |
|---|---|
| Make a promo or product reel | `/motion-reel` |
| Make a short slick 3D animation | `/motion-design` |
| Build a video from ready-made blocks | `/hyperframes` |
| Add sound effects to a video | `/real-sfx` |
| Make a full soundtrack | `/real-sound` |
| Find free music or images with credits | `/openverse` |
| Write a reel script and hook | `/ig-reel` |
| Write a caption / carousel / stories | `/ig-caption` · `/ig-carousel` · `/ig-story` |
| Plan my Instagram week | `/ig-plan` |
| See what's trending in my niche | `/ig-viral` |
| See what worked on my account | `/ig-audit` |
| Fix my Instagram profile | `/ig-profile` |
| Reply to comments, comment, DM | `/ig-reply` · `/ig-comment` · `/ig-dm` |
| Design an app or website | `/ui-ux-pro-max` |
| Brand voice and identity | `/brand` |
| Banner or ad graphic | `/banner-design` |
| Diagram or flowchart | `/diagram-design` |
| Chart | `/dataviz` |
| Document / spreadsheet / slides / PDF | `/docs` · `/xlsx` · `/pptx` · `/pdf` |
| Make text sound human | `/humanizer` |
| Short answers, fewer tokens | `/caveman` (say "normal mode" to stop) |
| What happened in the last 30 days | `/last30days` |
| Deep research report | `/deep-research` |
| Plan something new (code) | `/brainstorming` |
| Fix a bug | `/systematic-debugging` |
| Review code | `/squad:review` |
| Not sure | `/toolbox` + what you want (or `/toolbox` alone for this table) |

## The 10 groups

1. 🎬 **Studio**: video and motion
2. 🚀 **Launch Crew**: products and marketing
3. 📱 **Instagram Desk**: content, growth, engagement
4. 🎧 **Soundroom**: sound and music
5. 🎨 **Design Lab**: UI, visuals, diagrams, 3D
6. 📄 **Office Desk**: documents, sheets, slides
7. ✍️ **Wordsmith**: writing and tone
8. 🔎 **Research Desk**
9. 🛠️ **Build Crew**: coding workflow
10. 🖥️ **Control Room**: Claude, browsers, your computer

The full member list with one-line notes is in [`skills/toolbox/SKILL.md`](skills/toolbox/SKILL.md).

## Where the skills come from

The toolbox doesn't include these skills. Each one belongs to its authors under its own licence.

- HyperFrames skills: [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- Instagram skills: [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill)
- UI/UX Pro Max, design, brand, banner, slides: [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- Caveman: [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)
- Humanizer: [blader/humanizer](https://github.com/blader/humanizer)
- Diagram design: [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
- last30days: [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- PPT Master: [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)
- Superpowers, Squad and the rest: from their own plugins and Anthropic's skill library.

## Licence

MIT, for the toolbox itself.

## Knowledge graph

`graph/graph.html` is an interactive map of every group, skill, task and source repo in this toolbox (open it in a browser, works offline). `graph/graph.json` holds the data and `graph/GRAPH_REPORT.md` explains it.
