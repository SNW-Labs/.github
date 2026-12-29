# AGENTS.md

## What this is
The SNW Labs GitHub organisation profile. GitHub shows `profile/README.md` from this public repo (`SNW-Labs/.github`) on https://github.com/SNW-Labs.

## Content rules (from the owner)
- Studio is based in Sydney, Australia.
- Don't link snwcl.com. Links: https://snw.com.au and the GitHub org only.
- Don't call the apps "small"; the studio also does web development.
- App list comes from the projects in `C:\claude` on the owner's PC. Only SNWCL Weather is released (as of 2026-12-05); the rest are "Coming soon".
- "Word Finder" is a placeholder name for the `finder-word-meta` game; confirm the real name with the owner.

## Comment footer
`brand/footer.html` is the GitHub sign-off for comments, READMEs and release notes (owner pastes it from a saved reply). It loads the logos in `brand/` by raw URL, so do not move or rename them.

## Owner preferences
- Keep replies short and plain; be economical with tokens and tool calls.
- Git: branch -> commit -> PR -> request review from snw-dev (skip if it fails) -> comment "Seen" -> squash merge. No AI attribution anywhere.

## Status
Published 2026-12-05.

## Tools on the owner's laptop
Set up 2026-12-13 and available to any AI assistant working here. MCPs are configured in Claude Code, claude-strata and opencode.
- Blender MCP (`blender`): Blender must be open with the MCP addon on. Headless `blender -b --python script.py` works too.
- GIMP MCP (`gimp`): GIMP must be open; the plugin starts automatically.
- Video: ffmpeg is on PATH. Remotion workspace in `C:\claude\video\remotion` (Remotion skills plus the `remotion` docs MCP). Kdenlive and melt are in `%LOCALAPPDATA%\Programs\Kdenlive\bin`; there is no MCP for it, so write `.kdenlive` (MLT XML) project files and render them with melt.
- Image generation: ComfyUI on the Strata PC (`C:\claude\artwork\gen.py`). Do video work on the laptop, not the Strata PC.
- Gradle/Cargo build output lives in `C:\buildsDir` through junctions; after adding a module, run `C:\claude\home\link-builds.ps1`.
