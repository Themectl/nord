# Nord

A [themectl](https://github.com/Nico-Mayer/themectl) theme family.

```bash
themectl install https://github.com/themectl/nord
```

## Variants

| variant | appearance |
| --- | --- |
| `nord/dark` | dark |
| `nord/light` | light |

## Integrations

| integration | source |
| --- | --- |
| ghostty, helix, vscode | theme name only |
| zed | [mikasius/zed-nord-theme](https://github.com/mikasius/zed-nord-theme) |
| rio | [rio-terminal-themes](https://github.com/raphamorim/rio-terminal-themes) |
| eza, yazi | bundled |
| windows-terminal | scheme from [iTerm2-Color-Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes), tab and title bar colors bundled |

`nord/light` has no VS Code theme: upstream `arcticicestudio.nord-visual-studio-code`
ships a dark theme only, so themectl leaves VS Code alone for that variant.

`delta.gitconfig` is not a themectl integration. It ships here so a git config
can include `~/.config/themectl/current/delta.gitconfig`.
