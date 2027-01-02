---
name: "glowup-3d"
description: "Turn a plain 3D scene or stiff animation into a rich one: name one graphics effect or animation principle, say exactly where it goes, and check the result before the next one."
---

# Glow-up 3D

Turn a plain scene into a rich one by naming one graphics effect, saying exactly where it goes, and checking the result before the next one. Distilled from nine before/after reels (pirate cove, jungle, miniature station, Japanese castle, canyon race, sky temple, dragon valley, candle canyon, storm city).

Reply in the user's language. Keep keywords and prompts in English.

## Core rules

1. **Name the effect, not the mood.** "Realistic", "cinematic" and "make it look old" give nothing to build. "Verdigris on the copper roofs" does.
2. **Keyword + place + visible result.** All three, every time.
3. **One effect per pass.** Same scene, same layout, same camera. Improve only what is already there.
4. **Fix the giveaway first.** Find the detail that looks most fake (flat windows, cloned plants, blue-plane water) and start there.
5. **Finish last.** Bloom, tone mapping and grading come after shape, material and light. They cannot rescue a weak scene.
6. **Fixed seed, instancing for repeats, toggles for costly effects.**
7. **Look at the real thing before building it.** Work from references, not from memory of what a place should look like.
8. **Learn from every pass.** Read the project's glow-up log first, write to it after.
9. **Always ask if the place or the build is missing.** If the user does not name the place (where in the scene) and what they want built, stop and ask before doing anything else. This question is never skipped, even for a small fix or a repeat caller.

## Before building: direction and references

### 1. Read what is already known

Look for `GLOWUP_LOG.md` in the project, plus any design document, style guide or earlier renders. Do not ask for anything they already answer.

### 2. Ask the user, briefly

For a new place or a big change of look, ask at most three questions in one message, each with a suggested answer:

- What should it feel like? Offer 2 or 3 directions that differ in light, color and weather, and mark the one you recommend.
- Do you have a reference: photo, film, game, real place or sketch?
- What must not change?

Skip the mood/reference/must-not-change questions for a small fix, when the user already said what they want, or when they said to just go. Then state the direction you chose in one line and carry on. If they have no reference, find some yourself.

The one question that is never skipped: if the user's request does not name the place (where in the scene) and what they want built there, ask for both before doing anything else, even on a repeat call of this skill.

### 3. Find real-world references

- Search for the real place, material or weather: "limestone cliff erosion", "mangrove roots low tide", "copper roof verdigris". Use 3 to 5 good references, from more than one source.
- Use photos for how things really look, and film or games only for mood and framing.
- Look at the images when a tool allows it. If only text is available, say so and do not describe a picture you did not see.
- No search available: ask the user for a photo, or work from general knowledge and label it that way.

### 4. Turn references into facts to build

| Observe | Write down | Becomes |
|---|---|---|
| Shape | what breaks the outline, real sizes in meters | shape keywords, scale |
| Material | base color, wet or dry, where it wears | PBR, roughness, edge wear |
| Pattern | how things cluster, what grows where and why | scatter and splatting rules |
| Light | sun height, shadow softness, warm and cool sides | key light, sky, fog |
| Life | what people leave behind | world dressing |

Keep the cause, not just the look: moss grows where water stays, paint chips where hands touch, rust runs down from bolts. Rules like these keep a new place believable.

Show the user a short summary of the references and the 3 to 5 facts you will use, with links, before a large build. Borrow facts and technique, never copy a specific artwork, photo or game design. Before importing any asset, check its license and tell the user.

## Learning from your own work

This skill file does not change by itself. The memory lives in `GLOWUP_LOG.md` in the project root. Create it on the first job if you can write files, otherwise give the entry to the user to save.

```text
## [date] [place] - [engine and version]
Direction: [one line]  References: [links]
Pass: [keyword -> place]  Settings: [the values that mattered]
Result: kept / tuned / undone  Why: [what was visible]
Cost: [frame time before -> after, or not measured]
User said: [their reaction]
Lesson: [one rule to reuse]
```

- After each pass, compare the renders and ask: does it match the reference facts, does the eye go to the right spot, what looks fake now?
- Record failures too. A pass that was undone saves time next time.
- The user's reaction outranks your own judgment. Never log a success nobody has seen.
- At the start of the next job, read the log and reuse settings that were kept. Do not repeat what was undone unless something changed.
- Keep a "House style" list at the top of the log: at most 10 rules that held up in several places. Tidy it when it grows.
- When a lesson holds across projects, suggest adding it to this skill and let the user decide.

## Give suggestions

Be a director, not only an operator.

- Before: recommend one direction and say why it suits the place, story or gameplay.
- During: if a request will look worse or cost too much, say so and offer an alternative. Then follow the user's choice.
- After: give the 1 to 3 next improvements with the biggest visible gain, each as keyword -> place, with rough effort and performance cost.
- Suggest removing things too. A calmer scene often beats another effect.

## Workflow

1. Find out the target (Blender, Unity URP/HDRP, Three.js), its version, and whether it is a still, an animation or a real-time game. Check the project before asking.
2. See what you can really do here: run code in the engine, write scripts, or only write prompts. Say which.
3. Capture a baseline from a fixed camera. If you cannot render, ask for a screenshot.
4. List the 3 to 5 worst giveaways and the place each one sits.
5. Pick keywords from the library, in the pass order below.
6. Apply one. Capture from the same camera. Compare. Keep, tune or undo.
7. In a game, measure frame time before and after each costly pass.
8. Report what changed and what was not checked. Never call a look finished without seeing it.
9. Update the log, then suggest the next improvements.

### Pass order

Shape -> surface -> variety -> water -> main light and shadow -> sky -> local lights -> air -> motion -> camera and finish -> sound

### Prompt template

```text
Keep the existing scene, layout and camera. Improve only [PLACE].
Apply [KEYWORD] to [PLACE] so that [VISIBLE RESULT].
Do not change anything else. Show a before/after from the same camera.
```

### Session rules to paste once

```text
Work in small passes. Each pass I name one graphics technique and one place to use it.
Only improve what already exists: do not move, remove or restyle other objects.
Use a fixed random seed so results stay the same between passes.
Use instancing for anything repeated, and give costly effects an on/off switch.
```

## Keyword library

### Shape

| Keyword | Where | Result to ask for |
|---|---|---|
| Noise displacement | ground, hills | gentle bumps, uneven edges |
| Displacement mapping | cliffs, caves | ledges, cracks, broken silhouette |
| Signed distance fields | islands, organic rock | lumps become layered cliffs |
| Strata noise | canyon walls | warped bands of rock layers |
| Procedural modeling / architecture | buildings | separate tiles, gables, columns, trim |
| Boolean cuts | doors, windows, carved facades | openings cut into solid rock |
| Fractal tree | trees, canopy | trunk, limbs, twigs, leaf clusters |
| World dressing | streets, courtyards | lamps, banners, pots, people for scale |

### Surface

| Keyword | Where | Result to ask for |
|---|---|---|
| Procedural texture / noise | wood, ash, soil | grain, knots, patches, no repeats |
| Normal / bump mapping | rock, brick, skin | cracks, mortar, scales in the light |
| PBR materials | metal, stone, cloth | each material reflects differently |
| Roughness variation | paint, chrome, wet stone | oily here, dull there |
| Texture splatting | terrain, cliffs | moss on ledges, bare rock on steep faces |
| Peeling paint | painted wood | chips near edges show old wood |
| Edge wear | planks, stone, metal | chipped corners, splits, frayed rope |
| Verdigris | copper roofs, statues | green patina, brown metal in sheltered spots |
| Decal projection | sails, walls, signs | worn art that follows folds |
| Alpha mask | leaves, fronds | cut edges with sky between leaflets |
| Subsurface scattering | leaves, wings, canvas, wax | glows when lit from behind |
| Interior mapping | windows | a room with parallax behind each pane |

### Variety

| Keyword | Where | Result to ask for |
|---|---|---|
| Tile color variation | roofs, bricks, paving | every piece its own shade |
| Instanced foliage / grass | trees, banks | thousands of blades, varied size and lean |
| Poisson disk sampling | undergrowth, rocks | natural spacing, no clumps or grid |
| GPU instancing | candles, crowds, debris | one object, thousands of varied copies |
| Hanging gardens | terraces, balconies | plants spilling down each level |

### Character and rig

| Keyword | Where | Result to ask for |
|---|---|---|
| Wireframe overlay | whole character, check pass | see the real triangle count and where density is too high or too low (face denser than torso) |
| Linear blend skinning | mesh to skeleton | each bone moves the right vertices with smooth weights; check weights as a heat map at elbows, knees, shoulders, belly |
| Two-bone IK | legs and arms | a planted foot stays locked to the ground, knee or elbow bends naturally |
| UV checker | whole character, check pass | even square checks, no stretching or visible seams |
| Facial blendshapes | face | expressions from frown to grin without the face collapsing |

For cloth folds use normal mapping (tangent-space normals). For skin versus cloth shine use roughness variation (GGX roughness).

### Water

| Keyword | Where | Result to ask for |
|---|---|---|
| Water shader | ponds, moats | ripples, depth color, soft reflections |
| Gerstner waves | open sea | rolling swell with sharp crests |
| Planar reflection | calm water | mirrored scene broken by ripples |
| Water refraction | clear streams | bent rocks, darker with depth |
| Caustics | shallow beds | moving ripples of light |
| Flow map | rivers, waterfalls | water follows the channel, streaks and foam |
| Turbulence texture | waterfalls | thin uneven strands, not one sheet |
| Bioluminescence | night water | glowing trails around hulls and shores |

### Light and sky

| Keyword | Where | Result to ask for |
|---|---|---|
| Softbox key light | one side of a subject | soft, clear shadows |
| Three-point lighting | character face and body | key shapes the face, fill opens the shadows, rim separates it from the background |
| PCF shadow mapping | floor under a character, real-time | smooth shadow edges instead of jagged pixel steps |
| Soft shadows | whole scene | objects sit on the ground |
| Ambient occlusion | gaps, joints, undersides | dark where light cannot reach |
| Global illumination | shaded areas | color bounces between surfaces |
| Atmospheric scattering / procedural sky | sky | low sun, warm horizon, lit clouds |
| Sky lighting | whole scene | sky color tints walls, water and mist |
| Moonlight | night exteriors | sun off, dim cool key, warm windows |
| Practical lights | windows, lamps | visible lamps really light nearby things |
| Emissive material | lanterns, flames | glowing source with matching light |
| Blackbody color | fire, candles | white-hot core to orange edge |
| Inverse square falloff | small lights | twice as far, four times darker |
| Fresnel rim light | characters, vehicles | thin bright edge against the background |
| Tenebrism | hero shot | one bright subject, the rest in the dark |
| SSGI (screen-space GI) | whole scene, real-time | extra ambient occlusion and one bounce of color between nearby surfaces; cheaper than full GI but only sees what is on screen; off-screen bounce light is missing |
| Reflection probe | mirrors, chrome, wet floors, glass | nearby surfaces reflect the baked or real-time captured surroundings, not just the sky; costly if many probes update live |
| Light probe | shaded areas, moving objects away from direct light, foliage | dynamic objects pick up ambient color from the nearest baked probe instead of looking flat black in shadow |
| Ray-traced lighting / reflections | hero shots, cinematics, high-end real-time | physically accurate shadows, reflections and bounce light; the most expensive option, usually off for real-time games on weaker hardware |
| Low key | dramatic portrait, hero shot | most of the frame dark, only a narrow bright area on the subject |
| Flashlight | caves, night search scenes | a tight cone of cool light the character carries, rest of the scene black |
| Red emergency | alarms, sirens, danger beats | flat red wash over the whole scene, strong contrast, no other color |
| Lightning flash | storms, night exteriors | a sudden full-scene bright flash, then back to dark, brief and harsh |
| Split lighting | face, portrait | one half of the face lit, the other half in hard shadow |
| Colored gels | nightclub, sci-fi, neon alley | two or more saturated colors (e.g. teal and magenta) lighting the same subject from different sides |
| Hard top light | interrogation, overhead lamp scenes | light straight from above, deep shadows under brows, nose, chin |
| Direct flash | found-footage, paparazzi, phone camera look | flat harsh light straight from camera position, hard shadow right behind the subject |
| Venetian blinds | noir, office at night | parallel bars of light and shadow cast across the subject and wall |
| Sodium vapor | old streetlights, parking lots, back alleys | warm orange monochrome glow, skin and color desaturated under it |
| Underlighting | horror, campfire storytelling | light rising from below the chin, shadows thrown upward across the face |
| Backlit silhouette | doorway entrances, dramatic reveals | subject goes near-black against a bright background, only edges defined |
| Firelight | campfires, torches | warm flickering orange key, light pulses and shifts with the flame |
| Practicals only | lived-in rooms, realism passes | no hidden studio lights; every light source in the shot is a visible lamp, candle or window |
| Fluorescent | offices, hospitals, labs | flat cool-green or cool-white light, even coverage, slight hum-like flicker optional |
| Rembrandt | character portraits | small triangle of light on the shadowed cheek, classic three-quarter key |
| Dappled light | forests, foliage cover | broken patches of light and shadow moving across the subject, shaped by leaves |
| Candlelight | intimate indoor scenes | warm, small, flickering point source, falloff into soft shadow close by |
| Clamshell | glamour portraits | soft light from above and below the face, almost no shadow, even glow |
| Overcast soft light | outdoor scenes, sad or neutral mood | no visible sun, soft shadowless light from the whole sky |
| High key | commercials, cheerful scenes | bright even exposure, shadows almost gone, low contrast |
| Golden hour | outdoor heroic or nostalgic scenes | long low warm sunlight, long soft shadows, glowing rim on edges |

### Air, weather and motion

| Keyword | Where | Result to ask for |
|---|---|---|
| Volumetric fog / height fog | valleys, distance | depth layers, thick low and thin high |
| Volumetric light / god rays | gaps, towers, columns | shafts catching dust and mist |
| Volumetric clouds | sky, below islands | soft edges, bright tops, dark bases |
| Volumetric steam | chimneys, vents | dense base that breaks up and drifts |
| Particle system | petals, spray, dust, embers | hundreds of pieces on a light wind |
| Supercell | storm sky | one huge rotating cloud |
| Eyewall | storm from above | ring of cloud around a calm eye |
| Chain lightning | masts, towers | a strike jumping between points |
| Flicker noise | flames | every flame moves differently |
| Heat haze | above fire, hot ground | warm air bends what is behind it |

### Camera and finish

| Keyword | Where | Result to ask for |
|---|---|---|
| Depth of field | lens | focus on the hero; very shallow reads as miniature |
| Emissive bloom | bright sources only | lamps bleed slightly, not the whole frame |
| Filmic / ACES tone mapping | final image | sun and shadow both keep detail |
| Color grading | final image | for example teal shadows, amber lights |
| Eye adaptation | dark to bright moves | exposure settles over about a second |

## Color grading

Grade last, in this order: exposure -> white balance -> contrast -> shadow and highlight tint -> saturation -> small local fixes. Get most of the color from lights and materials; the grade only unites it.

| Place or mood | Shadows | Highlights | Notes |
|---|---|---|---|
| Forest, swamp | deep green-teal | soft yellow-green | lower saturation in the greens, keep one warm accent |
| Desert, savanna | muted violet-brown | pale gold | slightly raised blacks, avoid orange everywhere |
| Coast, harbor | blue-teal | clean warm white | keep whites neutral |
| Volcano, hell | near-black red-brown | orange to yellow | small cool accent so the red still reads |
| Snow, mountain | blue | neutral to faint pink | protect detail in the whites |
| Night city | navy | amber | faces and paths stay readable |
| Dawn, sacred place | soft violet | pink-gold | low contrast, gentle bloom |
| Betrayal, dread | desaturated green-grey | cold white | one saturated color for the key object |

- Use one main color, one opposite accent, and neutrals for the rest.
- Check the image in black and white. If the subject disappears, fix the light, not the color.
- Compare against the reference side by side. Skin, stone and foliage should still look like themselves.
- In a game, give each region its own grade and blend between them. Keep enemy, damage and item colors distinct in every grade.
- Take the table as a start; adjust it from the references.

## Doing it in Blender

- Scatter: Geometry Nodes, Distribute Points on Faces (Poisson Disk), then Instance on Points with random scale and rotation.
- Displacement: enough subdivision, and set the material to real displacement, not bump only.
- Interiors: small real rooms behind the windows are often simpler than an interior-mapping shader.
- Fire: Blackbody node for color, keyframed or noise-driven strength for flicker.
- Light falloff: point, spot and area lights already follow inverse square.
- Air: Principled Volume in a bounded box. Keep density low.
- Sea: Ocean modifier. Caustics: Cycles is slow and noisy here, so an animated texture is usually better.
- Camera path & continuity (one-take shots): for a long single-take shot, use the blender-one-take skill — write scene/camera as CSV/JSON, run a proof render first to check framing, then full Cycles render. `continuity.py` flags suspect frames (reflection flicker, etc.) read-only, and `take.py` re-renders only the affected segments instead of the whole clip.
- Lightweight procedural surfaces (small file size): instead of baking a large scanned texture, generate a PBR material mathematically from a seed with the Matsynth (Rust) project or a similar procedural-material approach — a 4k scanned stone texture can run tens of MB, while a fitted procedural preset for the same look is a few hundred KB, deterministic, tileable and resolution-independent. Good for background/distance surfaces (wood, rock, ground, bark) where scale is large; still inspect up close, since fine detail (bark scale, grass blades, joints) can read as synthetic.
- Finish: view transform in Color Management, glow through the compositor Glare node. Bloom moved between versions, so check.
- Grading: in the Compositor use Exposure, then Color Balance (lift, gamma, gain) for shadow and highlight tint, RGB Curves for contrast, and Hue/Saturation/Value for the last touch. Choose the view transform first, since changing it later shifts the whole grade.
- Eye adaptation: keyframe the exposure.
- Drive work with `bpy` scripts, name every object, and render the same camera and frame for comparisons.

## Doing it in Unity

Check the Unity version and pipeline first; features differ a lot between URP and HDRP. Verify in the installed version before promising one.

- Surface, water, flow, verdigris, rim light and interior mapping: Shader Graph.
- Foliage: terrain details, or `Graphics.RenderMeshInstanced`. Add LODs and culling.
- Decals: Decal Renderer Feature plus Decal Projector (URP).
- Ambient occlusion: SSAO Renderer Feature (URP). Keep it switchable.
- Global illumination: baked lightmaps or probes for static worlds.
- Finish: Volume with Tonemapping, Bloom, Color Adjustments and Depth of Field.
- Grading: add White Balance, then Shadows Midtones Highlights or Split Toning for tint, or a LUT through Color Lookup. Use a global Volume for the base and local Volumes with a blend distance for each region. A Blender grade does not travel with an exported model; rebuild it here.
- HDRP has volumetric fog, automatic exposure and subsurface scattering built in. In URP, plan for a custom pass, an asset or a cheap fake: light-shaft meshes, layered fog cards, a translucency term, a script that eases exposure.
- Planar reflection in URP usually needs a second camera or custom pass. Use reflection probes where a true mirror is not needed.
- Many candles: instanced emissive flames, a few real lights near the player, the rest baked.
- Particles: Particle System or VFX Graph.
- Moving assets from Blender: procedural node materials do not transfer. Bake textures, apply scale, export FBX or glTF, rebuild the shader in Unity.
- Keep gameplay readable. Fog, bloom and grading must not hide enemies, attacks or paths.

## Doing it in Unreal Engine

Check the Unreal Engine version first; features differ between UE4 and UE5, and even between UE5 minor versions. Verify in the installed version before promising one.

- Rendering path: UE5 does not split into pipelines like Unity's URP/HDRP. Instead pick the **renderer**: Deferred Shading (default, desktop/console, supports Lumen, Nanite, most post-process) vs Forward Shading (VR, mobile, some high-refresh PC targets; lighter, fewer post-process features, no Lumen). Check Project Settings > Rendering before promising a feature.
- Global illumination and reflections: **Lumen** (UE5 default on Deferred) gives real-time GI and reflections with no baking; toggle Lumen GI / Lumen Reflections per-scene. For static, offline-baked lighting instead, use Lightmass (legacy static lighting).
- Geometry detail: **Nanite** virtualized geometry lets displacement-heavy and high-poly meshes (cliffs, architecture, foliage) render dense detail without manual LODs; enable per static mesh. Nanite does not support masked/translucent materials well, so alpha-masked foliage usually stays non-Nanite with manual LODs.
- Surface, water, flow, verdigris, rim light and interior mapping: Material Editor (node graph, Unity Shader Graph's equivalent). Water specifically: Water System plugin (Water Body Ocean/Lake/River) for Gerstner-wave style ocean, or a custom Material with Panner/Flow Map nodes for streams.
- Foliage: Foliage mode (instanced static mesh painting) or Procedural Content Generation (PCG) framework for large-scale scatter with built-in Poisson-style spacing; both give GPU instancing for free.
- Decals: Decal Actor with a Deferred Decal material domain.
- Ambient occlusion: part of Lumen on Deferred; for Forward Shading, a screen-space AO post-process setting (more limited).
- Volumetric fog, god rays, volumetric clouds: Exponential Height Fog actor with Volumetric Fog enabled; Volumetric Cloud actor for sky; Light Shafts settings on directional lights for god rays.
- Finish: Post Process Volume for Bloom, Tone Mapper (ACES is the UE5 default), Depth of Field, Color Grading (Global/Shadows/Midtones/Highlights wheels or a LUT texture).
- Many lights (candles, crowds): instanced emissive meshes plus a few real lights near the player; Lumen handles indirect bounce from emissive materials without extra lights.
- Particles and steam/embers: Niagara (Unity's VFX Graph/Particle System equivalent).
- Moving assets from Blender or Unity: procedural node materials do not transfer; bake textures, apply scale (UE uses centimeters, Blender/Unity use meters), export FBX or glTF, rebuild the shader in the Material Editor.
- Keep gameplay readable: Lumen, fog, bloom and grading must not hide enemies, attacks or paths; test at the target platform's renderer (Forward Shading looks noticeably different from Deferred).

## Scene recipes

Use as starting points. Swap the subject, keep the logic. Each step is `keyword -> place`.

1. **Harbor or cove, day to night.** Procedural texture -> walls; tile color variation -> roofs; peeling paint -> railings; interior mapping -> windows; displacement -> cliffs; texture splatting -> ledges; alpha mask -> palms; decal projection -> sail; PBR -> treasure; soft shadows -> bay; caustics -> shallows; planar reflection -> sea; atmospheric scattering -> sky; emissive -> windows; bioluminescence -> night water.
2. **Jungle, cave or swamp.** Displacement -> cave walls; procedural texture -> bridge; alpha mask -> big leaves; fractal tree -> canopy; soft shadows -> river; planar reflection -> river; flow map -> waterfall; particles -> spray; ambient occlusion -> plank gaps; volumetric light -> canopy gaps; Poisson disk -> undergrowth; texture splatting -> wet rock; turbulence -> waterfall; edge wear -> bridge; subsurface scattering -> leaves; global illumination -> shade.
3. **Miniature or diorama.** Procedural noise -> tiles; softbox key -> one side; bump -> stone; instance scattering -> moss; roughness variation -> painted metal; refraction -> stream; practical lights -> windows; volumetric steam -> chimney; shallow depth of field -> lens; bloom and grade -> teal shadows, amber lights.
4. **Castle with blossoms.** Noise displacement -> hill; procedural modeling -> castle, assembling piece by piece; instanced foliage -> trees; PBR -> roof and plaster; shadows -> eaves; water shader -> moat; volumetric light -> mist; sky lighting -> pink dawn; particles -> petals; bloom and grade -> final.
5. **Desert or volcanic race.** Procedural noise -> ash ground; normal mapping -> cliffs; roughness -> chrome and rust; ambient occlusion -> crevices; soft directional shadows -> vehicles; subsurface scattering -> canvas; planar reflection and caustics -> shallow lake; rim light -> vehicle edges; volumetric fog -> far cliffs; emissive bloom -> exhaust; ACES -> final; then engine, wind and gravel sound.
6. **Temple in the sky.** Signed distance fields -> island; procedural architecture -> temple; instanced foliage -> gardens; world dressing -> stairs; flow map and mist -> falling water; global illumination -> marble; volumetric clouds -> below; god rays -> columns; cinematic finish -> camera.
7. **Valley flight with a dragon.** Procedural noise -> hills; normal mapping -> scales; PBR -> wet stone and dry bone; ambient occlusion -> folds; soft shadows -> castle; procedural sky -> sunset; subsurface scattering -> wings; instanced grass -> banks (60,000 blades in the reel); height fog -> lake; god rays -> towers; emissive bloom -> windows; filmic tone mapping -> keeps the sunset.
8. **Candle city in a canyon.** Strata noise -> walls; boolean cuts -> doors and windows; interior mapping -> rooms; moonlight -> night; GPU instancing -> 10,000 candles; blackbody -> flames; inverse square falloff -> each flame lights only what is near; flicker noise -> flames; heat haze -> brazier; eye adaptation -> looking up at the stars.
9. **Floating city in a storm.** Gerstner waves -> sea; trimaran -> wide hull base; floating settlement -> stacked decks; junk sails -> above the streets; verdigris -> copper roofs; hanging gardens -> terraces; supercell -> sky; chain lightning -> mast to mast; eyewall -> aerial view; tenebrism -> final hero shot.
10. **Realistic game character.** Wireframe overlay -> mesh check; linear blend skinning -> skeleton; two-bone IK -> feet; UV checker -> before texturing; tangent-space normals -> shirt folds; GGX roughness -> skin vs cloth; facial blendshapes -> face; three-point lighting -> face; PCF shadow mapping -> floor; depth of field -> sharp face, blurred town.

## Motion and camera

For a complex or long single-take camera move, plan the path first (CSV/JSON with collision/hit checks), proof-render to verify framing, then full-render. Check continuity frame-by-frame afterward and re-render only broken segments instead of redoing the whole take for one flawed frame.

```text
Animate a slow 5-second push-in towards the main subject with ease-in and ease-out, no shake.
Move the camera sideways past the improved detail so parallax shows its depth.
Sway leaves, sails and cloth with layered noise, each with a different phase.
Reveal the new version over the old one with a glowing wipe, same camera, 0.8 seconds.
Follow with a slightly delayed chase camera; widen the field of view during a boost.
```

## Combat feel (scenes with action)

Use this when a scene has hits, jumps, landings or deaths. Same rule as visuals: keyword + place + visible result, one per pass, tested in play, not in a still.

| Keyword | Where | Result to ask for |
|---|---|---|
| Anticipation | before an attack or jump | a short wind-up pose so the move can be read; keep player input responsive |
| Motion trail | weapon tip, dash | a brief arc that follows the real path and fades fast |
| Slow motion | final blow, perfect dodge | a short time slowdown, used rarely, then an eased return |
| Hit stop | moment of impact | both sides freeze for about 0.04-0.15 s |
| Squash and stretch | visual mesh only, never collision | compress on impact, stretch on launch |
| Screen shake | camera offset | decaying shake scaled to the hit's weight |
| Particles | contact point | sparks, dust or debris that match the material |
| Layered sound | impact | swing, hit and body or material layers together |
| Knockback | target | a push away from the hit that settles cleanly |

- Tier it: footsteps get little or nothing, normal hits a few channels, bosses and deaths the most.
- One owner for time scale, so hit stop, slow motion and pause do not fight.
- Offer toggles for shake, flashing and camera motion.
- Unreal: Anim Montage for the wind-up, Niagara ribbon or Anim Notify trail for motion trails, time dilation for hit stop and slow motion, Camera Shake, MetaSounds for layers.
- Unity: Animator states for the wind-up, Trail Renderer or VFX Graph, `Time.timeScale`, Cinemachine Impulse.
- For implementation, use the `game-feel` skill (shake, hit stop, squash, knockback code) and a sound design skill for audio layers.

## Animation principles

Use this whenever something moves: character, creature, prop, cloth, door, UI or camera. Same rule as visuals: name the principle, the body part or object, and the visible result. "Make it smoother" gives nothing to build. "Overlap the forearm and sword 2 frames behind the shoulder" does.

| # | Principle | Where | Result to ask for |
|---|---|---|---|
| 1 | Squash and stretch | impacts, jumps, soft things, faces | compresses on contact, stretches with speed, volume stays the same (if height scales by s, width and depth scale by 1/sqrt(s)). On realistic humans do it with the pose (bent knees, curled spine), not by scaling bones |
| 2 | Anticipation | before any fast or heavy move | a smaller move the opposite way first; the bigger the action, the longer the wind-up |
| 3 | Staging | key pose, camera, silhouette | the action reads from the gameplay camera even as a solid black shape |
| 4 | Straight ahead and pose to pose | planning | pose to pose for acting, attacks and loops; straight ahead or simulation for fire, cloth, hair and debris |
| 5 | Follow through and overlapping action | hair, cloth, tail, weapon, hands, head | parts start and stop at different times; loose parts pass the stop, then settle |
| 6 | Slow in and slow out | every start, stop and change of direction | poses bunch up near the extremes and spread out in the middle; no constant speed except for machines |
| 7 | Arcs | wrist, weapon tip, head, hips, feet | the path is a clean curve with no corners or wobble |
| 8 | Secondary action | free hand, breath, eyes, cloak | a small action that supports the main one and never competes with it |
| 9 | Timing and spacing | whole clip | frame count sets weight and mood; the gaps between poses set acceleration |
| 10 | Exaggeration | key pose, anticipation, impact | push the line of action past the reference, then pull back until it still fits the art style |
| 11 | Solid drawing (in 3D: solid posing) | every key pose | clear balance over the feet, twist between hips and chest, no mirrored left and right (twinning) |
| 12 | Appeal | character as a whole | readable, specific poses that fit this character's personality and could not belong to anyone else |

Principles can conflict with control. Give the player character short anticipation and let recovery be cancelled; give enemies long, clear anticipation so attacks can be read.

### Why generated animation looks stiff

Fix these in order; the first three cause most of it.

| Giveaway | Fix |
|---|---|
| All joints key on the same frames | offset them: hips lead, then spine, chest, shoulder, elbow, wrist, weapon, each about 1-3 frames later |
| Even or linear spacing | shape the curves by hand: slow out of the pose, fast through the action, slow into the hold |
| Hips barely move | move the weight first: hips shift over the supporting foot before the other foot lifts |
| Feet slide, or step forward on every hit | lock planted feet; step only when the swing needs the reach |
| Left and right mirror each other | vary angle, height and timing of each side |
| Hands or weapon travel in straight lines | add a breakdown pose that bends the path into an arc |
| Frozen holds | moving hold: a small drift, breath or settle, never a dead stop |
| Everything eases gently, hits feel soft | keep the strike to a few frames and let only the wind-up and recovery ease |
| Same smooth curve on every move | contrast fast with slow and big with small across the clip |

### Making an animation, step by step

1. **Intent.** One line: who moves, why, how heavy, what mood. Note the frame rate, whether it loops, and whether it uses root motion or moves in place.
2. **Reference.** Find real footage and note the frame of each key pose, the contacts and the total length. If no video can be viewed, say so and ask the user for a clip or screenshots.
3. **Beat sheet.** Write a pose table before touching keys, and show it to the user for a large clip:

```text
Frame | Pose         | Weight on  | Hips / chest          | Hands / weapon     | Ease to next
0     | ready        | both       | low, facing 20 right  | sword at hip       | slow out
6     | anticipation | back foot  | hips back, chest wind | sword behind head  | hold 2, moving
9     | contact      | front foot | hips lead, chest open | blade at target    | fast, near linear
12    | follow       | front foot | chest past the target | blade past target  | slow in
24    | settle       | both       | back to ready         | tip lands 2f late  | -
```

4. **Blocking.** Key only these poses, with stepped (constant) interpolation. Check silhouette, balance and timing here. If it does not read in blocking, smoothing will not save it.
5. **Breakdowns.** Add one in-between per move to set the arc and decide which part leads.
6. **Spline.** Switch to curves, then set spacing in the curve editor. Remove accidental overshoot, especially on feet.
7. **Overlap and secondary.** Offset the chain, then add cloth, hair, fingers, breath and eyes.
8. **Contacts and polish.** Lock feet and grips, match the loop ends in position and speed, add moving holds.
9. **In context.** Play it in the engine at game speed, blended with the clips before and after it, from the gameplay camera.

Do one step per pass and check it before moving on. Do not add overlap to a clip whose blocking is still wrong.

### Starting frame counts (30 fps)

Rough starting points, not rules. Measure the reference and adjust.

| Action | Wind-up | Action | Recovery |
|---|---|---|---|
| Player light attack | 3-6 | 2-3 | 8-12 |
| Player heavy attack | 10-16 | 3-4 | 15-25 |
| Enemy attack, readable | 15-30 | 3-5 | 20-35 |
| Jump | 2-4 | airtime comes from physics | landing 6-12 |
| Dodge | 0-2 | 8-12 | 4-8 |
| Walk cycle | - | 28-36 per loop | - |
| Run cycle | - | 18-24 per loop | - |
| Idle breath | - | 90-150 per loop | - |

Heavier means slower to start and slower to stop, not just slower overall.

### Check it, do not guess

- **Contact sheet:** render every 2nd or 3rd frame side by side from a fixed camera. A single still cannot show motion.
- **Silhouette:** flat black character on a light background at each key pose.
- **Arc trail:** plot wrist, weapon tip, head and hips over time; look for corners.
- **Foot slide:** measure planted-foot drift in world space; aim for under about 1 cm.
- **Pops:** graph the frame-to-frame change per joint and look for spikes outside the intended strike.
- **Loop:** first and last frame match in pose and speed, with no duplicated frame.
- If playback cannot be seen here, say so and ask the user to check it in play. Never claim a clip feels good from numbers alone.

### By tool

- **Blender:** constant interpolation for blocking, Graph Editor for spacing, Motion Paths for arcs, IK with pole targets for planted feet, NLA for layers. The Python access to F-curves changed with slotted Actions, so check the installed version before scripting keys.
- **Unreal:** Control Rig in Sequencer to author or fix clips, Anim Montage sections for wind-up, strike and recovery, additive layers for breath and recoil, Motion Warping to reach a target, foot IK for planting, Rigid Body or AnimDynamics nodes for cloth, hair and tails. Put effects and sound on Anim Notifies at the exact contact frame.
- **Unity:** Animation window curves, Animator layers and blend trees, Animation Rigging (Two Bone IK, Damped Transform for overlap), Animation Events at the contact frame.
- **Three.js or web:** AnimationMixer for clips; for procedural motion use springs or custom easing with a different delay per part, never one shared ease.

### Animation prompt template

```text
Animate [WHO] doing [ACTION] at [FPS], [LENGTH] frames, [loop / one-shot], [root motion / in place].
Weight and mood: [e.g. heavy, tired, furious]. Reference: [clip or real motion].
First write a pose table with frame, supporting foot, hips, chest, hands and easing. Wait for my OK.
Then block it with stepped keys and show a contact sheet from [CAMERA].
Next pass: apply [PRINCIPLE] to [BODY PART] so that [VISIBLE RESULT]. Do not change other parts.
```

Example passes, one at a time:

```text
Apply anticipation to the hips and chest: coil away from the target for 6 frames before the swing.
Apply overlapping action to the right arm: elbow 1, wrist 2 and sword tip 3 frames behind the shoulder.
Apply arcs to the sword tip: one clean curve from behind the head to past the left knee, no corners.
Keep the front foot locked from contact to recovery. No forward slide.
Apply a moving hold to the final pose: 12 frames of slow settle, then breathing.
```

## Player movement pipeline

Apply the animation principles above while working through these steps.

Use this for any movement a player or creature does (walk, run, sprint, jump, climb, swim, fly), biped or quadruped. List the movement types first, then take each one through the nine steps, same camera, checked in play.

| Step | Stage | Do | Check |
|---|---|---|---|
| 1 | Plan with 7 tips | research the motion; set speed and step length together; set limits for every joint; lock each planted foot or paw; counter-turn hips and chest; offset joint timing; check for slides and snaps | a first test cycle exists and its faults are listed |
| 2 | Skeleton | draw the real anatomy inside the model's exact outline, side view | bones fit inside the mesh |
| 3 | Muscles | draw the muscles over the skeleton to see what moves each bone | every moving bone has a driver |
| 4 | Joints | move the rig's joints to match the drawing | pivots sit where the anatomy bends |
| 5 | Working muscles | add muscles or corrective shapes that contract during the cycle; highlight the active ones | volume changes follow the stride |
| 6 | Real reference | split one real stride into about 12 poses; measure key joint angles and compare with yours | your angle range is close to the real one |
| 7 | Whole body | toes push off, hips drive the tail, chest breathes, spine flexes | nothing moves as a rigid block or stays frozen |
| 8 | Pops | graph the sudden frame-to-frame change of every joint over one stride | no spikes; fix the worst joint first |
| 9 | Timing | play next to a reference clip and match the cycle duration | looks neither rushed nor floaty |

- Example from one wolf run: the real hock bends about 91-146 degrees but the first rig moved only 164-183; the worst jolt fell from 56 to 15 degrees; the cycle went from 0.53 s (rushed) to 0.80 s. Measure again for every new creature and gait.
- Player characters need responsive input: shorten a transition rather than delay the action.
- Unreal: Control Rig or IK Rig with foot IK, Blend Space by speed, Motion Matching where available, curve editor for spikes.
- Unity: blend trees, Animation Rigging or Animator IK.
- Blender: IK with joint limits, Graph Editor for spikes.

## Output when the user wants prompts

Give the direction and the reference facts used, a starting scene prompt, then numbered passes grouped by place, ending with the grade. Each pass has the keyword, the place, one line on why it helps, and a copy-ready English prompt. Add a Blender or Unity note only where the method differs.

## Common mistakes

- Asking for ten effects at once: nobody can tell which one broke the scene.
- Bloom on everything: looks foggy. Limit it to real light sources.
- Warm light everywhere: add cool shadow or a cool sky for contrast.
- Fog too thick: hides the work and the gameplay.
- Same material on every object: vary roughness before adding more geometry.
- Building from imagination only: check a real reference, especially for scale and wear.
- Asking too many questions: three at most, each with a recommended answer.
- Repeating an effect that the log shows was undone.
- Listing all twelve animation principles in one prompt: pick the one that fixes the worst giveaway and name the body part.
- Smoothing a stiff clip with more easing: fix weight shift, offsets and arcs first.
- Judging motion from one still frame: use a contact sheet or playback.
- Copying a famous game or film design: borrow the technique, design your own subject.