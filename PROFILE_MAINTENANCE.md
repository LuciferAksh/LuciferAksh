# Maintaining this profile

The profile uses native Markdown links and tables, with repository-owned SVG images. No external stats server, model API key, JavaScript embed, scheduled job or tracking image is required.

Regenerate the six theme-aware images with Python 3.

```sh
python scripts/build_assets.py
```

SVG motion honors `prefers-reduced-motion`. The images illustrate each project, and the accompanying text explains its behavior. GitHub selects the light or dark asset through the `<picture>` markup.

`contributions.json` records the public upstream pull requests listed in the README. Update their statuses, the merge count, and the visible date after checking GitHub. Count merged pull requests by their GitHub merge timestamps. Link any accepted historical commits separately.

Verify that each linked project repository is public. Update the workbench images and their alternative text when changing the featured projects.

Keep descriptions tied to reproducible behavior. Evaluation fixtures, prototypes and local labs do not establish production performance or general model accuracy.
