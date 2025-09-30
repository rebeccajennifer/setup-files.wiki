# Default Shell

This page describes how to change the default shell in several applications that are typically used in development.

## Visual Studio Code

In your `settings.json` file, include the following line:

```json
"terminal.integrated.profiles.linux":
{ "bash":
  { "path": "/bin/bash"
  }
, "zsh":
  { "path": "/usr/bin/zsh"
  }
}
```

See [this page](https://github.com/rebeccajennifer/setup-files/wiki/2__-Visual-Studio-Code) for more information about VS Code settings.

## Tmux

In your tmux configuration file, `~/.tmux.conf`, add the following lines:

```text
set-option -g default-shell /usr/bin/zsh
``` 

