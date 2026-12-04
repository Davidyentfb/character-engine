# Character Engine — Operator Document

Repeatable system for generating the game's cast. Read STYLE_BIBLE.md
before every run; its rules govern all output. Quality bar: Unreal
Engine 5 cinematic.

## Roster

`roster.json` holds every character: id, title, status
(`pending` | `done`), description, and visual notes. Add new
characters there; never invent roster entries outside it.

## Wardrobe (attire system)

`wardrobe.json` holds every garment: id, name, category
(headwear | outerwear | tops | bottoms | footwear | accessories |
full-looks), description, phrase (the reusable attire text), file,
source (`engine` | `user`), status, and `worn_by` character ids.

Garment prompt template (ghost-mannequin product render):
```
Ghost-mannequin product render of <description>, presented as a
floating garment on an invisible form as if worn, no person visible.
<name> — original apparel design for an open-world video game.

STYLE: Photorealistic 3D apparel render at Unreal Engine 5 cinematic
quality. Physically detailed fabrics and materials, precise stitching
and texture. Cinematic studio lighting with soft rim light,
ray-traced look. Garment centered, fully visible, strong readable
silhouette. Neutral dark-gradient studio backdrop. AAA game asset
presentation. Fully original design; not based on any existing brand
or character.
```
Save to `output/<id>.webp`, inspect, mark `done` in wardrobe.json.

User's own files: he drops clothing designs into `source/attire/`.
On his "catalog my attire" command: add a wardrobe entry per file
(source: "user", describe the garment from the image), add the card
to the gallery Wardrobe section, add the phrase to the forge picker's
WARDROBE array, and deploy. Nothing publishes without his approval.

## Run procedure

1. Read `roster.json`. Pick the next `pending` character (or the one
   the user names).
2. Build the prompt from the template below: the character's
   description + visual notes, then the style block verbatim.
3. Call `media.generate_image` — ONE call per character. Save to
   `output/<id>-<slug>.webp` via `output_dir` +
   `name` (`workspace/game-dev/character-engine/output`).
4. Inspect the result before presenting it. If it breaks the style
   bible (wrong render quality, copied character, cluttered
   background), regenerate once with a tightened prompt.
5. Set the character's status to `done` in `roster.json` and record
   the output path.

## Prompt template

```
Original character concept for an open-world video game: <TITLE>.
<description> <visual notes>

STYLE: Photorealistic 3D character render at Unreal Engine 5
cinematic quality. High-fidelity digital sculpt, lifelike skin with
subsurface scattering, physically detailed fabrics and materials.
Cinematic studio lighting with soft rim light, ray-traced look.
Full-body dynamic three-quarter pose, feet grounded, strong readable
silhouette. Neutral dark-gradient studio backdrop. AAA game
character reveal / key-art presentation. Original character; not
based on any existing game, anime, or film character.
```

## Limits

- At most 4 image calls per response (pipeline limit). If the roster
  needs more, generate 4 and state how many remain.
- The user names or renames characters; working titles in the roster
  are placeholders until he does.
