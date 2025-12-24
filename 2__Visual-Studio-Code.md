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