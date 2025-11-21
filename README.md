# MARP Theming and Usage Guide

⚠️ **WARNINGS**

- So far, custom themes are not working in VS Code.

**Installation**

- Install `node.js`, for example `npm`.
- Install `marpcli` using `npm`. Check the official site for the exact command.
- Use this folder structure as it is. Modify only the content of `.md` file.
- Run the following command for `html` output

```
> marp --theme ./style/godel-combined.css slides.md -o slides.html
```

- If progress bar is required,

```
> marp --theme ./style/godel-combined.css --bespoke.progress slides.md -o slides.html
```

- For `pdf` use, `marp --theme ./style/godel-combined.css slides.md -o slides.pdf`

- Note progress bar and presenter notes are not supported in `pdf`.
