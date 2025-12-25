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