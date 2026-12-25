# Art Motion

**Art Motion** is a reusable AI Agent Skill providing a structured catalog of **111 artistic visual styles** and **46 shader filters** for image and video creation, restyling, and prompt engineering.

## Introduction

When working with AI image, video, or code-drawing workflows, vague requests like *"make it look artistic"* or *"add a cool filter"* produce generic results. **Art Motion** solves this by giving AI agents concrete visual vocabulary—exact style and filter names, physical materials, lighting cues, palette constraints, and ready-to-adapt prompt templates—sourced from *111 styles and 46 filters — Claude draws in code* (`guide-en.pdf`).

Instead of guessing aesthetics, an AI agent can:
- Consult [references/styles.md](references/styles.md) (**111 Visual Styles**) when creating or reconstructing a scene in a distinct artistic medium.
- Consult [references/filters.md](references/filters.md) (**46 Shader Filters**) when applying a deterministic post-process treatment to an existing image or video while preserving subject identity and composition.

## Art Motion in Action

![Art Motion Demonstration](assets/art-motion-demo.gif)

The animation above demonstrates how **Art Motion** distinguishes between **Visual Styles** and **Shader Filters** on the same base scene:
- **Original Scene:** An illustrated orange fox with a teal scarf beside a glowing lantern in a twilight forest clearing.
- **Visual Styles (`Stop-motion clay`, `Ukiyo-e woodblock`, `Stained glass`):** Reconstruct the scene using distinct artistic materials, linework, and lighting.
- **Shader Filters (`Pixel Palette`, `Blueprint Sheet`, `Thermal Palette`):** Post-process the original frame directly while preserving exact subject geometry and layout.

## Visual Styles Catalog (111 Styles)

Visual styles define the artistic medium, linework, palette, and rendering language of an image or scene. Full entries with origin context and prompt guidance are in [references/styles.md](references/styles.md).

<details>
<summary>Browse all 111 Visual Styles</summary>

| Style Name | Short Description |
|---|---|

| Stop-motion clay | Plasticine with fingerprints, bulging forms, studio light |

| Blueprint | White lines on blue, grid, dimension arrows |

| Perler beads | Round fused beads on a grid, limited colours |

| Chalk on asphalt | Coloured chalk on rough asphalt |

| Paper collage | Layered coloured paper, torn and cut edges, shadows between layers |

| Stained glass | Coloured glass panes, black lead lines, light through |

| Linocut | Gouged grooves, hand-pulled print, flat colour block |

| Green-screen CRT | Green phosphor on black, scanlines, curved screen |

| Golden-age comic | Brush outlines, Ben-Day dots, four inks, newsprint |

| Voxel | A world of cubes, stepped edges, soft volumetric light |

| Gouache cut-outs | Scissor-cut gouache shapes, white ground, seaweed forms |

| Sand on glass | Sand on a light table, soft edges, one tone |

| Gzhel | Cobalt on white porcelain, shaded brushstroke |

| Neon signs | Glowing glass tubes on a dark wall |

| Shadow puppetry | Cut leather puppets on a lit screen, oil lamp |

| Ukiyo-e woodblock | Black outlines, flat colour, sky gradient, wood grain |

| Khokhloma | Gold, red and black, grass-curl ornament |

| Ink wash | Black ink on rice paper, dry brush, empty space |

| Pinscreen | Shadows of thousands of pins, velvety monochrome |

| Origami | Folded paper, facets and creases, flat light and shade |

| Red paper-cut | Red paper-cut, cut-out patterns, one colour |

| Illuminated manuscript | Parchment, vermilion, gold leaf, blackletter, drop cap |

| Knitted wool | V-shaped knit stitches, soft stuffed parts, yarn fuzz |

| VHS home video | Smeared colour, rolling band, scanlines, tape grain |

| Children’s crayon | Wax crayons, rough paper, bright unblended colours |

| Art Deco | Gold, black, teal, sunburst rays, stepped shapes |

| Pop-up book | Pop-up spread, paper flaps, shadows between layers |

| Cave painting | Ochre and charcoal on rock, handprints, firelight |

| Art Nouveau poster | Flowing lines, ornamental border, lithographic flats |

| Roman mosaic | Small stone tesserae, grout lines, rows following contours |

| Watercolour | Transparent washes, soft bleeds, bare paper as highlights |

| Impasto oil | Thick oil strokes along the form, visible paint ridges |

| Jiangnan garden | Water, small bridges, white walls, misty green, ink |

| Oil pastel | Greasy oil pastel, thick strokes, pressure, paper tooth |

| Sunlit greenery | Foliage in dappled light, dark shade, yellow highlights |

| Impressionism | Broken brushstrokes, pools of light and colour, plein air |

| Analytic cubism | Fractured facets, brown and grey, multiple viewpoints |

| Gold-leaf Secession | Gold leaf, mosaic patterns, flat ornament, fine painting |

| Expressionism | Wavy lines, uneasy reds and yellows, sunset sky |

| Lonely realism | Hard slanting light, empty planes, long shadows, stillness |

| Water-lily plein air | Water, reflections, lilies, soft dabs, blue and pink |

| Pointillism | Tiny dots of pure colour, optical mixing, calm |

| Blue melancholy | Only blues and grey-blues, elongated forms |

| Coloured pencil | Soft coloured-pencil hatching, paper grain showing through |

| Lab notebook | Squared lab pad, pencil graphs, marker, sticky notes |

| Continuous line | One unbroken line, one accent colour, white ground |

| Inventor’s notebook | Iron-gall ink, red chalk, mirror notes, cutaways |

| Graphite pencil | Grey graphite, smudged shading, bare outline at edges |

| Ballpoint doodle | Blue and red ballpoint, hatching, ink blots |

| Pen & wash | Fine pen line with loose wash outside the contour |

| Hatched nocturne | A night made of pen hatching and cross-hatching |

| Sketchbook doodle | Quick sketch-pad doodles, notes, wobbly lines |

| Charcoal | Charcoal, smudging, erased marks |

| Marker sketch | Alcohol markers, overlapping streaks |

| Anime | Two-tone cel shading, clean outline, gradient sky, glints |

| Pixel art | Chunky pixels, 8–16 colour palette, ordered dithering |

| Cyberpunk | Night, wet pavement, neon tubes, cyan and magenta |

| Hand-drawn cartoon | Brush outline, flat fill, cel shadow, blue-pencil lines |

| Shape morph | A thin line flowing between shapes, onion-skin trails |

| Retro synthwave | Striped sun, neon grid, magenta and teal |

| Thermal camera | Heat map: violet, red, orange, yellow |

| 1-bit paint program | Black and white only, 8×8 pattern fills |

| X-ray | Glowing outlines on black, density as colour |

| Vector display | Green vector beam, glow, phosphor afterglow |

| 4-shade handheld | Four shades of green, chunky pixels |

| Risograph editorial | Four or five flat inks, misregistration, riso grain |

| Cyanotype | White on Prussian blue, sun print, dark areas stay paper |

| Letterpress poster | Red and black, wood type, misregistration, poster |

| Pop silkscreen | Bright repeated panels, halftone, shifted black layer |

| Banknote engraving | Parallel and cross-hatched burin lines |

| Cross-stitch | Cross stitches on canvas, visible grid, limited threads |

| Sticker collage | Vinyl stickers with white edges, receipts, washi tape |

| Newspaper collage | Kraft paper, torn newsprint, halftone photos, cut-out letters |

| Silhouette | Black paper profile in an oval frame, gold dust |

| Embroidered patches | Satin and fill stitch, overlock border, denim |

| Knitted plush | Knitted hero, felt patches, gouache on a dark board |

| Needle felt | Fuzzy felted wool, soft forms with no hard edges |

| Tapestry | Woven thread grid, limited palette, tapestry texture |

| Batik | Wax resist, crackle veins, dyed cloth |

| Holo sticker | Rainbow holographic foil, white die-cut border |

| Marionettes | Wooden puppets on strings, theatre stage |

| Soft 3D | Inflated candy forms, soft shadows, shallow depth of field |

| Low poly 1999 | Flat facets, warped textures, fog, 1999 |

| Early ray-traced CGI | Mirror spheres, checkerboard floor, smooth 1980s shadows |

| Toy diorama | Miniature model, shallow depth of field, warm light |

| Aurora glass | Blurred colour gradients, frosted glass cards |

| Pastel UI | Pastel backdrop, window cards, badges, soft shadows |

| Obsidian UI | Dark theme, grey cards, thin lines, violet accent |

| Petroglyph | Pecked marks on dark rock, pale pitting |

| Egyptian tomb painting | Plaster, red grid, profile figures, ochre and turquoise |

| Greek black-figure | Black glaze silhouettes, incised lines, terracotta |

| Dunhuang mural | Mineral pigments, flying ribbons, ochre, turquoise, malachite |

| Constructivism | Red and black, diagonals, wedges, photomontage |

| Stencil graffiti | Spray stencil, bridges, drips on concrete |

| Overlay sheets | Black base with single-colour tracing sheets, registration marks |

| Dry-brush blocks | Wide dry-brush blocks, ragged texture, two or three inks |

| Flat spot illustration | Small flat spot illustration, grain, 4–5 colours |

| Polka-dot infinity | Identical dots on every surface, red and white |

| Radiant-figure graffiti | Thick black outline, flat bright colours, motion lines |

| Retro travel poster | Flat planes, lithography, hard shadows, big lettering |

| 80s airbrush | Smooth gradients, chrome, star glints |

| Delft tiles | Cobalt blue on white glaze, corner ornaments |

| Lubok | Black outline, hand colouring over the edges |

| Storybook animation | Round forms, squash and stretch, warm fills |

| Retro gouache | Matte gouache, flat layers, paper grain, retro palette |

| Twilight storybook | Dusk, sky gradient fading to stars, warm lights below |

| Warm pencil storybook | Warm pencil outline, soft tinting, paper grain |

| Grainy picture book | Flat colours with print grain, slight misregistration |

| Dreamy hills | Soft rolling hills, pastel light, haze in the distance |

| Neon glow sketch | Lines of light on dark, glow, faint shimmer |

| Paint on glass | Oil on glass lit from behind, finger strokes |


</details>

## Shader Filters Catalog (46 Filters)

Shader filters apply a visual post-process to an existing image or video frame while preserving the original subject, identity, and composition. Full entries with technical notes and prompt guidance are in [references/filters.md](references/filters.md).

<details>
<summary>Browse all 46 Shader Filters</summary>

| Filter Name | Short Description |
|---|---|

| Flat Drop Shadow | Even colour with a hard offset shadow under the subject |

| Torn Paper Layers | Torn edges, a shadow under every cut layer |

| Pixel Palette | Chunky pixels, 8 colours, dithering, dark outline |

| ASCII Glyphs | Brightness turned into glyphs of varying density |

| Stained Glass | Saturated glass pieces, black leading, light from behind |

| Watercolour Wash | Soft edges, pigment pooling, paper showing through |

| Plasticine Relief | Bulging forms, soft sheen, hand-modelled dents |

| Painterly Glow | Soft glow on highlights, vignette, warm paper |

| Neon Edges | Glowing edges in the subject's colours on near-black |

| Risograph Layers | Three or four halftone inks, offset, paper grain |

| Cross Stitch | Cross-stitch cells made of threads with an outline thread |

| Pop Halftone | Big halftone in midtones, shifted black layer |

| Synthwave Sky | Striped sun, neon grid, magenta rim light |

| Thermal Palette | Brightness as temperature in a violet-to-yellow palette |

| Blueprint Sheet | White lines, blue grid, hatching in shadows |

| Bauhaus Shapes | A circle, square and triangle composition replacing the backdrop |

| Isometric Block | The image on a cube face, with side faces and a shadow |

| Woodblock Print | Sky gradient, wood grain, black key-block lines |

| Linocut Block | Black-and-white carving with chipped gouges |

| Tessera Mosaic | Small stones, grout lines, a limited palette |

| Coloured Pencil Wash | Pencil hatching with a light colour wash |

| Chalkboard | White chalk on dark green slate, eraser smears |

| Ink Wash | Grey ink strokes, empty space and a red seal |

| One-Bit Dither | Only black and white, patterned dithering |

| Green CRT | Green phosphor, scanlines, a bulging screen |

| Cave Wall | Ochre, engraving and sprayed handprints on rock |

| Tomb Plaster | Ochre, turquoise, a red grid, flaking surface |

| Black-Figure Vase | Black glaze on terracotta, incised lines                                           8 |

| Wax Crayon | bright colours, uneven hatching, rough paper |

| Four-Colour Comic | Dot screens, misregistered colour plate, black ink |

| Art Deco Gold | Gold, black and teal, a fan of rays |

| Toy Brick Grid | 20-pixel blocks with studs, 8 bright colours |

| Soft 3D Depth | Blurred background, sharp foreground, soft shadows |

| Delft Tile | Cobalt on white glaze, corners, grout and crackle |

| Cyanotype Print | Dark stays white, light turns blue, brush streaks |

| Constructivist Poster | Red, black, cream, a diagonal and halftone |

| VHS Tape | Smeared chroma, a rolling noise band, scanlines |

| X-Ray Density | Density as glow, a bright inner core |

| Paper Silhouette | Black paper, gold dusting, an oval frame |

| Minimal Contours | Only strong lines, light backdrop, one accent colour |

| Impasto Dabs | Elongated dabs along a flow field, paint ridges |

| Pointillist Dots | Separate pure dots with complementary accents |

| Newsprint Collage | Torn newsprint scraps, halftone, yellowed and white edges |

| Neon Night | Wet night, neon tubes, reflections |

| Early 3D Wobble | Affine texture wobble, facets, fog, colour banding |

| Shadow Puppet Screen | Lamp light on cloth, dark silhouettes, dyed leather glowing |


</details>

## Installation

**Art Motion** follows the standard [Agent Skills](https://agentskills.io) directory format (`SKILL.md` + `references/`).

1. Clone or download this repository:
   ```bash
   git clone https://github.com/ghanextech/art-motion.git
   ```
2. Copy the `art-motion` skill folder (containing `SKILL.md` and `references/`) into your agent's skills directory:
   - **Project-scoped:** `<your-project>/.agent/skills/art-motion/` (or your agent's configured workspace skill path)
   - **Global / user-scoped:** `~/.gemini/antigravity/skills/art-motion/` (or the equivalent global skills directory for your compatible AI agent)
3. Start a new conversation or reload skills so your agent discovers `SKILL.md`.

## Usage Examples

Once installed, ask your AI agent naturally:

- **Apply a specific visual style:**
  > "Use Art Motion to redraw this character portrait in the **Linocut** style, keeping the pose and jacket colour."
- **Ask the agent to recommend a style:**
  > "I want a nostalgic 1980s computer aesthetic for a sci-fi terminal scene. Which Art Motion styles fit best, and what prompt should I use?"
- **Apply a shader filter to an existing image:**
  > "Apply the **Blueprint Sheet** shader filter to my architectural photo without changing the building proportions."
- **Combine a visual style and a shader filter:**
  > "Create a fox in a forest using **Flat spot illustration** as the primary style, and finish it with the **Risograph Layers** shader filter."
- **Create a video transformation prompt:**
  > "Write a frame-consistent **Neon Night** shader filter prompt (and WebGL/GLSL outline) for my 5-second street-walk video clip so it doesn't flicker."

## Repository Structure

```text
art-motion/
├── SKILL.md                    # Main AI agent skill instructions and workflow
├── README.md                   # Documentation, demo, and full catalog tables
├── LICENSE                     # Apache 2.0 license for skill & documentation
├── guide-en.pdf                # Original reference guide (source of truth)
├── references/
│   ├── styles.md               # 111 artistic visual styles with prompt guidance
│   └── filters.md              # 46 shader filters with technical & prompt guidance
└── assets/
    └── art-motion-demo.gif     # Animated visual demonstration
```

## Attribution and License

- **Original Guide & Catalog Source:** *111 styles and 46 filters — Claude draws in code* (`guide-en.pdf`) by **Georgy Molodtsov · Kitten Mormitten** (`underthepillowxr.com`), with technique references including `claude-drawing` and `huashu-art-motion`.
- **Skill Packaging & Original Assets:** The `SKILL.md` workflow, structured `references/` formatting, `README.md` documentation, and original demonstration artwork (`assets/art-motion-demo.gif`) are licensed under the **Apache License 2.0** (see [LICENSE](LICENSE)).
- **Third-Party Rights:** Inclusion of `guide-en.pdf` and catalog terminology in this repository does not relicense third-party source material under Apache 2.0; original attribution and reuse rights remain with their respective authors.
