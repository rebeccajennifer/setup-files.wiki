# Visual Studio Code

This page describes how to configure some of the applications relevant to your development environment.

## Settings

The `settings.json` file contains settings for VS Code and usually lives in the following locations:

OS      | Path
-|-
Unix    | `/home/<user-name>/.config/Code/User/settings.json`
Windows | `C:\\Users\<user-name>\\AppData\\Roaming\\Code\\User\\settings.json`

These are some settings I like to use:

```json
{ "editor.renderWhitespace"     : "all"
, "editor.rulers"               : [72, 80]
, "files.trimTrailingWhitespace": true

, "vim.vimrc.enable"  : true
, "vim.vimrc.path"    : "$HOME/.vimrc"

, "editor.codeActionsOnSave": { "source.fixAll.markdownlint": true }

, "[markdown]":
  {  "editor.wordWrap": "off"
  }
}
```

### Settings Override

The `settings.json` file located at the user level will take precedence.
To override or add to the settings at the workspace or directory level,
create a new directory called `.vscode` and add another `settings.json`
file here.

## Extensions

Install the following extensions:
- C/C++ by Microsoft
- Python by Microsoft
- Python Debugger by Microsoft
- Code Runner by Jun Han
- Vim by vscodevim
- CMake by twxs
- CMake Tools by Microsoft

## Vim

Point Vim extension to local `.vimrc` file.

## Code Runner Configuration
- Enable `Clear Previous Output`
- Disable `Show Execution Message`

## Python

![image](https://github.com/user-attachments/assets/b3968166-3932-401c-bfa0-6ba7f140ca9b)
![image](https://github.com/user-attachments/assets/ae206e63-f29d-48d7-866c-6cb414ed55d8)
![image](https://github.com/user-attachments/assets/0888741a-fe2e-44ff-8a5c-5102a4b5cf94)

## Cygwin

Make Cygwin your integrated terminal. Add to `settings.json`.

```json
  "terminal.integrated.profiles.windows": { "Cygwin":
      { "path": "C:\\cygwin64\\bin\\bash.exe"
      , "args": ["--login"]
      , "env": {"CHERE_INVOKING": "1"
      }
    }
  }
```