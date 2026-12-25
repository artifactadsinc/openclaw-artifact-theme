# openclaw-artifact-theme

Artifact brand theme for the OpenClaw Control UI. Theme-only plugin: no runtime code, no capabilities.

- Palette from `artifact-web` (`src/theme.ts`, `src/components/tokens/`): indigo `#2c2c4f` ink, coral `#c4336f` focus/selection, cream `#F7F6ED`, hairline `#e2e8f0`, Circular Std stack. artifact-web is light-only; the dark palette is derived from the same tokens.
- Brand icon: `Assets/ICON/Artifact_Logo_Icon BLU.svg` on a cream rounded tile so it reads in both modes (OpenClaw artwork limit: 4 elements, no styles).
- Catalog id: `artifact-theme/artifact`.

## Install on a Jin box (as the gateway user)
Clone to a stable path, then add it to `plugins.load.paths` (keep existing entries):

    git clone https://github.com/artifactadsinc/openclaw-artifact-theme /var/lib/openclaw/src/openclaw-artifact-theme
    openclaw config set plugins.load.paths '[..existing.., "/var/lib/openclaw/src/openclaw-artifact-theme"]'

Hot-reloads; no restart. Each person selects **Artifact** in Settings → Appearance (OpenClaw's `ui.prefs.theme` default only accepts built-in themes today).

## Update
`git pull` in the checkout, then `openclaw plugins reload artifact-theme`.
