# Config

Toggle HG Engine feature flags from the UI with Preview/Save.

## What you can do

- Enable/disable features like Fairy Type implementation and Level Cap
- See current values reflected from your project’s config

## Workflow

1) Open Config
2) Toggle desired features
3) Preview to review the `#define` diffs → Save to apply (backups created automatically)

## File touched

- `include/config.h` (feature toggles and related settings)

## Tips

- If toggles don’t appear, ensure `include/config.h` exists and follows expected `#define` syntax
