# Cabbageclaw

Cabbageclaw is a custom Codex desktop pet: a compact pixel-art cabbage mech with glowing teal eyes, leafy armor, and articulated claw legs.

## Install

Copy this repository into your Codex pets directory:

```sh
mkdir -p ~/.codex/pets/cabbageclaw
cp pet.json spritesheet.webp ~/.codex/pets/cabbageclaw/
```

Then restart Codex and select `Cabbageclaw` from the pet/avatar settings.

## Files

- `pet.json`: Codex custom pet manifest.
- `spritesheet.webp`: Final transparent 8x9 Codex pet atlas.
- `qa/contact-sheet.png`: Visual QA contact sheet.
- `qa/previews/`: Per-state animation previews.
- `qa/validation.json`: Atlas validation output.

## Animation States

Cabbageclaw includes the Codex pet states:

- `idle`
- `running-right`
- `running-left`
- `waving`
- `jumping`
- `failed`
- `waiting`
- `running`
- `review`

## Validation

The current package passed atlas validation and visual QA. The final atlas is `1536x1872`, RGBA WebP, with no transparent RGB residue pixels.
