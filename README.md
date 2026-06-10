# Blender Roadmap: 3D Anime Character Modeling

## 1. Blender Fundamentals (1–2 weeks)

Navigation, modeling hotkeys, modifiers, basic materials. Grant Abbitt's beginner series or Blender Guru's donut. Boring but skipping it makes everything later 3x slower. As a C++ guy you'll blast through it — the editor is just another tool with hotkeys.

## 2. Topology and General Character Modeling (2–4 weeks)

Learn edge flow, quads, loops around eyes/mouth, why topology matters for deformation. Model a simple stylized character (anything, doesn't have to be anime). Dikko's stylized character series on YouTube is excellent for this.

## 3. The Anime Face (this is the boss fight)

Anime faces don't work like realistic faces — they're built from specific planes that only look right from certain angles, and default shading ruins them. Key topics:

- **Daniel Kreuter's anime character modeling series** — older but still the canonical reference for the workflow.
- **Custom normal editing** — transferring normals from a smooth proxy sphere to the face so shadows fall in clean anime-style shapes instead of ugly polygon-wise gradients. This single technique separates "uncanny 3D" from "looks like a drawing".
- **Eyes** are usually flat/concave planes with hand-painted textures, not spheres.

## 4. Toon Shading / NPR

EEVEE + Shader to RGB node for cel shading. Inverted hull (Solidify modifier with flipped normals) or the Line Art modifier for outlines. Look at **Goo Engine** — a custom Blender build by Dillon Goo Studios made specifically for anime rendering. Even if you stay on vanilla Blender, their videos teach the shading theory.

## 5. Hair

Anime hair is sculpted mesh chunks or curve-based strands, not particle hair. Lots of tutorials model it as extruded curves with a taper — fast to iterate.

## 6. Rigging and Shape Keys

Rigify for the body, shape keys for facial expressions. Anime faces rely heavily on shape keys because the geometry "cheats" per expression.

## Practical Accelerators

- Download finished anime models from **Sketchfab** or **BOOTH** (tons of VRChat-style models) and dissect their topology, normals, and shaders — reverse engineering is the fastest teacher here.
- **VRoid Studio** can generate an anime base you import into Blender to study or kitbash, even if you eventually model from scratch.

## Timeline

Realistic timeline to a first character you're not embarrassed by: **2–4 months of evenings**. The face/normals stage is where most people quit, so budget extra patience there.
