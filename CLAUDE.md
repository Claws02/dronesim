# Drone setup guide (dronesim): context for Claude

A single-file guide (`index.html`, all content in the `GUIDE` object) plus `assembly-studio.html` and `assembly3d.js` for 3D assembly animations. Plain HTML/JS, bundled three.js only.

## Run / verify

```
./qa.sh                 # checks the guide and every 3D model, writes QA_REPORT.md
```

## Rules

- Content edits follow `AI_EDITING_GUIDE.md`; animations follow `ASSEMBLY_ANIMATION_GUIDE.md`. Run QA after any change.
- The guides stay in the root: the folder is shared as-is and the pages link to them.

## Session protocol (CLAW repo standard v1)

- **Start:** read `docs/STATUS.md` before anything else. It's the hand-off: state, what's in flight, next up.
- **Finish:** in the same branch/PR as the work, add a dated entry at the top of `docs/LOG.md`
  (did / verified / left) and refresh `docs/STATUS.md` (In flight, Next up, Waiting on Caleb).
  `.claude/hooks/docs-check.sh` stops the session once if code changed and these didn't.
- Long-range plans stay in their own docs (`docs/ROADMAP.md` etc.); STATUS links to them, it doesn't copy them.
- Dated one-off reports (audits, reviews) go in `docs/archive/` once they're acted on.
