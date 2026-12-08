# Weigh In: implementation case study (Theodor Bulacovschi)

My individual portfolio case study for the CIS 4120/5120 final project, Weigh In. It covers my sketches and
lo-fi wireframe and, mostly, how I led the implementation.

- `index.html`: the case study
- `prompts.html`: every prompt I gave Claude Code, verbatim (generated; don't edit by hand)
- App: https://weigh-in-liart.vercel.app · App code: https://github.com/theodorbuth/weigh-in

## AI attribution

This site's code (HTML, CSS, the scripts in `tools/`) and the first draft of its text were written by
**Claude Code (Claude Opus 5.5)** from my prompts, and I edited the text. Those prompts are on `prompts.html` under
“Making this portfolio”. Images come from our team's Figma file, my own screenshots and my hand-drawn sketches.

## Regenerating the prompt log

```bash
python3 -I tools/build_prompts.py
```

This reads the local Claude Code session logs, exports only my own messages (verbatim, with attached images and my
multiple-choice answers) into `prompt-export/`, and rebuilds `prompts.html`. `tools/export_prompts.py` is the app
repo's exporter, plus one fix: messages typed while Claude was still working are now included.
