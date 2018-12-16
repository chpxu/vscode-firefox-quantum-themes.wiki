Welcome to the Firefox Quantum Themes wiki. Here you will find all the information you need to contribute, and also future roadmaps/visions for this.

## Editing this theme
To edit, enter your `settings.json` file. In VSCode versions after `1.27.0` (you can check by going to `Help > About` and look at Version), press `Settings` from the bottom-left gear, and navigate to the `Open in settings editor` button, which is either in its own button near the top or in the dropdown ...

After that, type in:
```json
"workbench.colorCustomizations": {
    "[THEME_NAME]": {
        "PROPERTY": "HEXADECIMAL"
    }
}
```
To customise specific syntax highlighting, type this instead:
```json
"editor.tokenColorCustomizations": {
    "[THEME_NAME]": {
        "SYNTAX_PROPERTY": "HEXADECIMAL"
    }
}

```

## Contributing to the theme

Firefox Quantum Themes are open source, meaning you are free to open issues and pull requests. Currently, the theme is in beta and does not have an official release yet. As such, to use in development:
- Clone repo and download
- Extract contents
- Copy folder to `~/.vscode/extensions` and paste there
- Restart VSCode
- Use in themes

For more detailed information in using and contributing, see [Contributing]()

Current Beta: Beta-1.0.0-8
Current Version: 1.0.1