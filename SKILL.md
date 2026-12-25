---
name: art-motion
description: Creative visual direction and prompt-engineering skill with 111 artistic visual styles and 46 shader filters. Use when a user asks to style, restyle, redraw, illustrate, or filter an image or video, or asks for a visual style, shader filter, or prompt recommendation.
---

# Art Motion

## What Art Motion Does

**Art Motion** gives AI agents a structured catalog of **111 artistic visual styles** and **46 shader filters** (sourced from `guide-en.pdf`, *111 styles and 46 filters — Claude draws in code*) to interpret creative requests, choose appropriate visual treatments, and produce concrete, high-quality prompts and implementation instructions for image and video creation or transformation.

The catalog is organized into two separate reference files:
- **[references/styles.md](references/styles.md)** — **111 Visual Styles** (artistic mediums, illustration traditions, printmaking, animation aesthetics, and 3D/digital styles).
- **[references/filters.md](references/filters.md)** — **46 Shader Filters** (post-processing effects, halftone/print overlays, lighting/colour treatments, and stylized frame filters).

Do not load or repeat all 157 entries inline when unnecessary—consult the relevant reference file and select only the matching entries.

## When to Activate This Skill

Activate **Art Motion** when the user:
- Asks to create, illustrate, redraw, or restyle an image or scene in a specific artistic medium or aesthetic.
- Asks to apply a visual filter, post-process, or shader-like treatment to an existing image or video.
- Describes a mood, era, material, or visual reference (e.g., "like a Soviet cut-out cartoon", "90s 3D wobble", "woodblock print", "CRT monitor glow") and needs a matching style or filter.
- Needs a detailed image-generation, image-transformation, or video-styling prompt with concrete visual marks rather than vague adjectives.

Do not force a style or filter onto requests where the user wants a neutral, unstyled, or purely factual output.

## Visual Style vs. Shader Filter

Always distinguish between the two operations and never mix them up:

- **Visual Style ([references/styles.md](references/styles.md)):** Defines the artistic appearance, medium, linework, palette, and rendering technique of an image or scene. Best for creating new artwork or reconstructing/redrawing a scene in a distinct visual language (e.g., via image generation, SVG, Canvas, HTML/CSS, or Python/Pillow).
- **Shader Filter ([references/filters.md](references/filters.md)):** Applies a post-process visual treatment to an **existing** image or video frame while aiming to preserve its original subject, identity, geometry, and composition. Best for fast, consistent restyling of finished images or video frames (e.g., via GLSL/WebGL shaders, Canvas/Pillow post-processing, or image-to-image transformation prompts).

## Agent Workflow

Follow this workflow for creative requests:

1. **Understand the creative goal.** Identify whether the user wants a new image, an image transformation, a video treatment, a style/filter recommendation, or a code/shader implementation.
2. **Inspect the input (if provided).** Note subjects, count, silhouettes, pose, facial features, clothing, colours, markings, props, background, camera angle, composition, text, and aspect ratio. If an input image or video is required but missing, ask the user to provide it.
3. **Choose the operation.** Decide whether the task needs a **Visual Style**, a **Shader Filter**, or (only when explicitly helpful) a **primary style + secondary filter**. If the user's intent is ambiguous, ask one concise clarifying question.
4. **Consult the reference catalog.** Search [references/styles.md](references/styles.md) or [references/filters.md](references/filters.md) for the best match. Prefer exact catalog names and their concrete visual marks (material, tool, palette, lighting, texture, edge behaviour) over vague adjectives like "beautiful", "cinematic", or "unique".
5. **Explain the selection briefly.** When helpful, state the chosen style or filter name and why its visual marks fit the user's goal.
6. **Generate an effective prompt or plan.** Use the concrete visual marks and prompt guidance from the catalog entry, tailored to the user's subject and the tools available in the current environment.
7. **Execute with available tools (when supported).** Apply the transformation or generate the asset using only tools actually available in your environment. Do not assume every host agent has image generation, video processing, or code execution capabilities. If a required capability is unavailable, provide the ready-to-use prompt or code and communicate the limitation honestly.
8. **Review and refine.** When inspecting rendered output, compare it against the input and user requirements. Fix only the drifting property (e.g., silhouette, palette, line weight, texture, or layout) rather than rewriting everything from scratch.

## Image Creation & Transformation

- **Creating from scratch:** Pair the user's subject, scene, and composition with one selected Visual Style from [references/styles.md](references/styles.md), translating its concrete marks into clear material, lighting, and colour instructions.
- **Transforming an existing image:**
  - If the user wants the scene **rebuilt in a new artistic medium**, use a **Visual Style** and explicitly specify what must remain intact (characters, count, pose, proportions, colours, layout).
  - If the user wants the **original subject, identity, and framing untouched** with a surface, lighting, colour, or optical treatment, use a **Shader Filter** from [references/filters.md](references/filters.md).

### Prompt Template: Visual Style

> Redraw or create the image as “{EXACT STYLE NAME}”.
> Visual marks: {concrete marks from references/styles.md}.
> Preserve every character/object, identity, colours, markings, pose, proportions, layout, and relative placement (when transforming an existing image). Keep the original aspect ratio. Do not add or remove elements or text unless requested.

### Prompt Template: Shader Filter

> Apply a consistent shader filter over the image/video frame: “{EXACT FILTER NAME}”.
> Effect: {prompt guidance and visual characteristics from references/filters.md}.
> Preserve the original subject identities, geometry, composition, and timing. Keep parameters deterministic and frame-consistent to avoid flicker.

## Video-Related Creative Requests

When handling video or animation requests:
- **Prefer Shader Filters** when the user has existing footage or rendered frames and wants consistent restyling without altering character identity or geometry.
- **Ensure temporal stability:** Specify fixed random seeds, world-space or UV-locked textures, consistent colour palettes, and time-independent grain/dithering unless animated motion (such as film flicker or boiling lines) is explicitly requested.
- **Avoid frame-to-frame drift:** Never re-generate independent compositions per frame when consistency is required; keep camera, subject proportions, and lighting coherent across the sequence.

## Preserving Subject, Identity, and Composition

- **Default preservation:** Unless the user asks to reimagine the scene, keep every character/object, count, identity, pose, relative scale, colour scheme, and spatial layout intact.
- **No unrequested additions:** Do not add extra text, watermarks, logos, props, or background characters unless explicitly requested.
- **Brand assets, UI, and text-heavy inputs:** Preserve supplied logos, functional UI controls, diagrams, and requested text verbatim and legibly. Prefer a non-destructive Shader Filter or stylize only non-critical background elements.
- **Selection discipline:** Start with **one** style or **one** filter. Do not stack multiple effects unless requested. If combining, use one primary style for geometry/medium and at most one compatible secondary filter for surface treatment, avoiding conflicting material systems (e.g., soft watercolour bleed combined with a hard pixel grid) unless intentionally requested.

## Quality Checklist

- [ ] Correct operation chosen (Visual Style vs. Shader Filter).
- [ ] Exact catalog name and concrete visual marks used.
- [ ] Original subjects, identity, and layout preserved when requested.
- [ ] No unintended text, logos, objects, or distortions introduced.
- [ ] Video instructions address temporal stability and flicker prevention.
- [ ] Only genuinely available tools and verified outputs are claimed.

## Source & Attribution

Catalog entries and prompt wording are derived from `guide-en.pdf` (*111 styles and 46 filters — Claude draws in code*, 36 pages) by **Georgy Molodtsov · Kitten Mormitten**, with technique references including `claude-drawing` and `huashu-art-motion`.
