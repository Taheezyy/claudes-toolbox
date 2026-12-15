# Graph report: Claude's Toolbox

154 nodes · 241 edges · 11 communities. `graph.html` is self-contained and works offline: open it in a browser, click a node to see its links, scroll to zoom, drag to pan.

Built from `skills/toolbox/SKILL.md` (groups, members, cheat-sheet tasks) and `README.md` (source repos). Every edge cites the line it came from; the few `alternative_to` and `pairs_with` links are marked as cross-links (orange).

## Communities
Build Crew 33 · Studio 21 · Instagram Desk 21 · Control Room 19 · Design Lab 14 · Office Desk 12 · Research Desk 10 · Wordsmith 9 · Soundroom 7 · Launch Crew 5 · Router 3 (the toolbox skill, SKILL.md, README.md)

## Hubs
- `skills/toolbox/SKILL.md` links every cheat-sheet task.
- `toolbox` routes to all ten groups.
- `JuliusBrussee/caveman`, `Jakeschincariol/instagram-agent-skill` and `heygen-com/hyperframes` are the biggest source repos.

## Known limits
- Most skills have no task node: the cheat sheet lists 26 tasks.
- Control Room connects only through the router, because no cheat-sheet task points to it.
- Layout positions are precomputed; some labels overlap until you zoom.
