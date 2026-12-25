# Shader Filters Catalog (46 Filters)

This catalog contains all **46 shader filters** from `guide-en.pdf` (*111 styles and 46 filters — Claude draws in code*, Georgy Molodtsov · Kitten Mormitten).

> **Shader Filter vs. Visual Style:** A **Shader Filter** applies a post-process visual treatment to an existing image or video frame while preserving the original subject, identity, composition, and timing. For video workflows, prefer deterministic, frame-consistent shader implementations to avoid flicker. To reconstruct a scene from scratch in an artistic medium, use [styles.md](styles.md).

---

## 1. Flat Drop Shadow

- **Filter ID:** `flat`
- **Visual Effect:** Even colour with a hard offset shadow under the subject.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: flatten the shading and add a hard, offset drop shadow of the main subject that darkens the background by about 20%.

## 2. Torn Paper Layers

- **Filter ID:** `paper`
- **Visual Effect:** Torn edges, a shadow under every cut layer.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: split the image into paper layers, give each a wobbly torn edge (fixed, not animated) and a cast shadow around every cut outline.

## 3. Pixel Palette

- **Filter ID:** `pixel`
- **Visual Effect:** Chunky pixels, 8 colours, dithering, dark outline.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: snap the image to 8-pixel cells, map each to the nearest of 8 palette colours with Bayer dithering, and add a one-pixel dark outline at colour edges.

## 4. ASCII Glyphs

- **Filter ID:** `ascii`
- **Visual Effect:** Brightness turned into glyphs of varying density.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: replace the image with a grid of 10×15 pixel cells: choose a glyph from a sparse-to-dense atlas by cell brightness and tint it with the cell colour on a dark ground.

## 5. Stained Glass

- **Filter ID:** `stained`
- **Visual Effect:** Saturated glass pieces, black leading, light from behind.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: split the image into Voronoi cells, fill each with one saturated colour, draw black lead lines between them, and add light shining through the glass.

## 6. Watercolour Wash

- **Filter ID:** `water`
- **Visual Effect:** Soft edges, pigment pooling, paper showing through.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: blur the colours with a noise warp, darken pigment pooling along edges, mix in white so paper shows through, and overlay watercolour paper grain.

## 7. Plasticine Relief

- **Filter ID:** `clay`
- **Visual Effect:** Bulging forms, soft sheen, hand-modelled dents.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: build a height map from the blurred subject mask plus luminance, derive normals from it and light with a soft sheen so everything reads as bulgy plasticine.

## 8. Painterly Glow

- **Filter ID:** `story`
- **Visual Effect:** Soft glow on highlights, vignette, warm paper.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: add a soft glow around highlights, a light blur, a warm colour shift, a corner vignette and paper grain.

## 9. Neon Edges

- **Filter ID:** `neon`
- **Visual Effect:** Glowing edges in the subject's colours on near-black.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: detect edges at two scales, draw them as bright lines in the original local hue with a wide halo on a near-black ground, keeping a faint trace of the original colours.

## 10. Risograph Layers

- **Filter ID:** `riso`
- **Visual Effect:** Three or four halftone inks, offset, paper grain.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: separate the image into 3–4 ink channels, print each as a halftone dot screen at its own angle with a small offset, on grainy cream paper.

## 11. Cross Stitch

- **Filter ID:** `xstitch`
- **Visual Effect:** Cross-stitch cells made of threads with an outline thread.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: reduce the image to a grid, draw each cell as an X of two shaded diagonal threads on fabric, and add a thin backstitch outline along colour borders.

## 12. Pop Halftone

- **Filter ID:** `pop`
- **Visual Effect:** Big halftone in midtones, shifted black layer.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: posterise to bright flat colours, add a big halftone dot screen in the midtones, and a separate black line layer offset from the colour.

## 13. Synthwave Sky

- **Filter ID:** `synth`
- **Visual Effect:** Striped sun, neon grid, magenta rim light.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: draw a sun cut by horizontal slits in the sky, a neon perspective grid on the ground, and keep the subjects' own colours with a magenta rim light.

## 14. Thermal Palette

- **Filter ID:** `thermal`
- **Visual Effect:** Brightness as temperature in a violet-to-yellow palette.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: build a heat field from luminance and blur, boosting the main subjects, then colour it with a ramp from dark violet through red and orange to pale yellow.

## 15. Blueprint Sheet

- **Filter ID:** `blueprint`
- **Visual Effect:** White lines, blue grid, hatching in shadows.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: fill with blueprint blue, add a fine and a coarse grid, turn outlines into white lines and hatch the dark areas with diagonal lines.

## 16. Bauhaus Shapes

- **Filter ID:** `bauhaus`
- **Visual Effect:** A circle, square and triangle composition replacing the backdrop.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: replace the backdrop with a composition of a circle, square, triangle and bars in primary colours, and simplify the main subjects to flat fills with black outlines.

## 17. Isometric Block

- **Filter ID:** `iso`
- **Visual Effect:** The image on a cube face, with side faces and a shadow.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: put the image on the front face of an isometric block, draw the top and right faces darker with content stretched along the axes, and add a floor slab and backdrop shadow.

## 18. Woodblock Print

- **Filter ID:** `ukiyoe`
- **Visual Effect:** Sky gradient, wood grain, black key-block lines.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: detect outlines and draw them as black key-block lines, reduce fills to flat colours with visible wood grain, and make a soft bokashi gradient in the sky.

## 19. Linocut Block

- **Filter ID:** `lino`
- **Visual Effect:** Black-and-white carving with chipped gouges.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: threshold the image to two tones, turn dark areas into gouged grooves following the form, and add chipped edges and an uneven impression.

## 20. Tessera Mosaic

- **Filter ID:** `mosaic`
- **Visual Effect:** Small stones, grout lines, a limited palette.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: split the image into irregular Voronoi stones, fill each with one colour from a 6-level posterised palette with slight brightness jitter, and draw dark grout between them.

## 21. Coloured Pencil Wash

- **Filter ID:** `pencil`
- **Visual Effect:** Pencil hatching with a light colour wash.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: lay dense directional hatching over a pale colour wash and add paper grain so the white shows between strokes.

## 22. Chalkboard

- **Filter ID:** `chalk`
- **Visual Effect:** White chalk on dark green slate, eraser smears.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: fill the ground with dark green slate, draw outlines as rough chalk, and add eraser smears and chalk dust around the lines.

## 23. Ink Wash

- **Filter ID:** `ink`
- **Visual Effect:** Grey ink strokes, empty space and a red seal.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: convert the image to ink-wash greys with dry-brush strokes on rice paper, leave empty space, add light colour accents on the main subject only and a red seal.

## 24. One-Bit Dither

- **Filter ID:** `onebit`
- **Visual Effect:** Only black and white, patterned dithering.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: reduce to two colours, black and white, by comparing each 3×3 pixel cell's brightness with a Bayer matrix, and trace sharp borders in black.

## 25. Green CRT

- **Filter ID:** `crt`
- **Visual Effect:** Green phosphor, scanlines, a bulging screen.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: warp the image as a bulging tube screen, snap to 4-pixel cells, paint in green phosphor by brightness, and add horizontal scanlines and a shadow-mask grille.

## 26. Cave Wall

- **Filter ID:** `cave`
- **Visual Effect:** Ochre, engraving and sprayed handprints on rock.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: build a rough rock surface with noise, faint engraved lines for the surroundings, ochre figures for the main subjects and sprayed hand stencils.

## 27. Tomb Plaster

- **Filter ID:** `egypt`
- **Visual Effect:** Ochre, turquoise, a red grid, flaking surface.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: limit the palette to ochre, turquoise, red and black, draw a red guideline grid and dark outlines, and overlay peeling, flaking plaster.

## 28. Black-Figure Vase

- **Filter ID:** `greek`
- **Visual Effect:** Black glaze on terracotta, incised lines                                           8.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: fill the ground with terracotta, turn the main subjects into black silhouettes with incised light detail lines, add white and red accents and a glaze sheen.

## 29. Wax Crayon

- **Filter ID:** `crayon`
- **Visual Effect:** bright colours, uneven hatching, rough paper.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: reduce colours to 8 bright crayons, fill each region with uneven hatching in a random direction, add line wobble and a rough paper texture.

## 30. Four-Colour Comic

- **Filter ID:** `comic`
- **Visual Effect:** Dot screens, misregistered colour plate, black ink.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: posterise to 4 inks, add a Ben-Day dot screen in the shadows, a thick black outline, and shift the colour plate a few pixels off register on yellowed paper.

## 31. Art Deco Gold

- **Filter ID:** `deco`
- **Visual Effect:** Gold, black and teal, a fan of rays.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: remap the image by brightness to gold, black, teal and cream, add a fan of rays radiating from the bottom centre and thin gold outlines.

## 32. Toy Brick Grid

- **Filter ID:** `bricks`
- **Visual Effect:** 20-pixel blocks with studs, 8 bright colours.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: split the image into 20-pixel square blocks, colour each with the nearest of 8 bright plastic colours, add a bevel at the edges and a round stud with a highlight.

## 33. Soft 3D Depth

- **Filter ID:** `soft3d`
- **Visual Effect:** Blurred background, sharp foreground, soft shadows.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: blur the background and keep the main subjects sharp like a shallow depth of field, add soft contact shadows and a light pastel glow.

## 34. Delft Tile

- **Filter ID:** `delft`
- **Visual Effect:** Cobalt on white glaze, corners, grout and crackle.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: map the image to cobalt tones on milky white, add corner ornaments, grout lines between tiles and a crackle pattern in the glaze.

## 35. Cyanotype Print

- **Filter ID:** `cyano`
- **Visual Effect:** Dark stays white, light turns blue, brush streaks.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: invert brightness like a sun print: dark areas stay paper-white, open paper turns Prussian blue, and add brushed emulsion streaks at the edges.

## 36. Constructivist Poster

- **Filter ID:** `constr`
- **Visual Effect:** Red, black, cream, a diagonal and halftone.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: use only red, black and cream, add a diagonal wedge and heavy bars, make the backdrop a halftone photo plate and render the main subjects in just two inks.

## 37. VHS Tape

- **Filter ID:** `vhs`
- **Visual Effect:** Smeared chroma, a rolling noise band, scanlines.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: keep luminance sharp while smearing and shifting the chroma sideways, add a rolling tracking band, tape noise, scanlines and a tungsten tint.

## 38. X-Ray Density

- **Filter ID:** `xray`
- **Visual Effect:** Density as glow, a bright inner core.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: turn brightness into density, add a glowing blue and green inner core along the central axis of shapes on black, with faint false-colour accents.

## 39. Paper Silhouette

- **Filter ID:** `silh`
- **Visual Effect:** Black paper, gold dusting, an oval frame.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: make the backdrop pale paper with faint grey layers, the main subjects black paper silhouettes with gold dusting along the edge, light cut-outs for details and an oval gold frame.

## 40. Minimal Contours

- **Filter ID:** `minimal`
- **Visual Effect:** Only strong lines, light backdrop, one accent colour.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: keep only the strongest contours, make the backdrop lighter than the main subjects, and add one accent colour on the main subjects only.

## 41. Impasto Dabs

- **Filter ID:** `oil`
- **Visual Effect:** Elongated dabs along a flow field, paint ridges.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: cover the image with a jittered grid of elongated strokes, orient each by a smooth flow field and fill it with one colour, and add raised paint ridges lit from the upper left.

## 42. Pointillist Dots

- **Filter ID:** `dots`
- **Visual Effect:** Separate pure dots with complementary accents.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: split colour into dense small dots: a pure main hue in some and its complementary accent in the neighbours so the colours mix at a distance.

## 43. Newsprint Collage

- **Filter ID:** `news`
- **Visual Effect:** Torn newsprint scraps, halftone, yellowed and white edges.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: fill the ground with fake newsprint columns, cut the image into torn Voronoi scraps of halftone photo, yellow each differently, and cut the main subjects as colour magazine pages with a white border.

## 44. Neon Night

- **Filter ID:** `cyber`
- **Visual Effect:** Wet night, neon tubes, reflections.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: darken the image, add magenta neon tubes along backdrop edges and cyan along the main subjects, turn light sources into glowing signs and reflect them on a wet surface.

## 45. Early 3D Wobble

- **Filter ID:** `ps1`
- **Visual Effect:** Affine texture wobble, facets, fog, colour banding.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: add affine texture wobble inside each polygon, flat facets, per-vertex fog and dithered colour banding like 1990s 3D games.

## 46. Shadow Puppet Screen

- **Filter ID:** `puppet`
- **Visual Effect:** Lamp light on cloth, dark silhouettes, dyed leather glowing.
- **Technical Note:** own GLSL shader (post-process over existing image/video frame; keep parameters deterministic for temporal stability).
- **Prompt Guidance:**
  > Write a shader filter over my image: build a cloth screen with a warm hotspot and weave, turn the backdrop into dark carved silhouettes, and the main subjects into translucent dyed leather with lace-like cut-outs.

