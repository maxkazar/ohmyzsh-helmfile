# Helmfile plugin

This plugin adds completion and aliases for [Helmfile](https://helmfile.readthedocs.io).

Clone this repository into $ZSH_CUSTOM/plugins (by default ~/.oh-my-zsh/custom/plugins)

```bash
git clone https://github.com/maxkazar/ohmyzsh-helmfile ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/helmfile
```

Add `helmfile` to the plugins array in your zshrc file:

```zsh
plugins=(... helmfile)
```

## Aliases

| Alias |  Full command  |
| ----- | -------------- |
| hf    | helmfile       |
| hfa   | helm apply     |