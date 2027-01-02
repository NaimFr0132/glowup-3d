# Prompt ilustrasi lingkungan, karakter, dan rig

## Prompt ilustrasi before/after karakter

Metode: tool `image_gen` bawaan, satu gambar dua panel. Berkas: `character-before-after.png`.

```text
Use case: stylized-concept.
Asset type: one wide before/after character illustration for the Glow-up 3D skill README.
Primary request: show the SAME original adult stylized 3D explorer character before and after a material and lighting polish. Two equal panels, left BEFORE, right AFTER.
Subject: friendly adult human explorer, short dark brown hair, warm medium skin tone, simple olive green short-sleeved utility shirt with two chest pockets, tan trousers, brown ankle boots, plain belt. No hat, backpack, tools, weapons or logos.
Pose: identical relaxed symmetrical A-pose, arms about 35 degrees away from torso, hands open with natural fingers, feet shoulder width apart. Full body head to toe, front three-quarter view. Same face, hairstyle, body proportions, garment shapes, mesh silhouette, exact pose, camera and crop on both sides.
BEFORE: clean simple low-detail 3D character with uniform flat colors, smooth featureless cloth, plastic-looking skin, simple diffuse lighting.
AFTER: same recognizable character and existing clothes only, refined skin roughness and subtle subsurface scattering, restrained cloth weave and normal-map detail, natural leather roughness and mild boot edge wear, soft studio key light with restrained rim separation, realistic soft contact shadows. No equipment or costume additions, no change of body shape, facial identity or geometry. This depicts cumulative separate appearance passes.
Composition: wide about 2:1 diptych on neutral cool gray studio background, thin vertical divider, large simple white labels "BEFORE" and "AFTER" above the respective figures. Both figures equally large and fully visible. No other writing.
Style: polished attractive stylized 3D game character, consistent anatomy, clean easy-to-read documentation illustration. Professional render with measured lighting, no extreme contrast or bloom.
Constraints: original unbranded design, no famous character resemblance, no watermarks, no engine UI, no skeleton overlay in this image. AI-generated concept illustration, not a claim of a working model or engine screenshot.
```

## Prompt ilustrasi rig

Metode: tool `image_gen` bawaan, satu gambar tiga panel. Gambar karakter sebelumnya dipakai sebagai referensi desain. Berkas: `character-rig-example.png`.

```text
Use case: scientific-educational.
Asset type: one three-panel 3D humanoid rig concept sheet for README documentation.
Input image 1: reference image for the original adult explorer character identity, clothing and proportions. Reuse that exact explorer design, not the diptych layout.
Primary request: illustrate a basic humanoid character rig workflow clearly and anatomically. Three equal panels across a wide landscape sheet with dark slate gray neutral backgrounds. Large clear top labels, verbatim: "ARMATURE", "IK CONTROLS", "POSE TEST". No other text.
Character in all three panels: the same friendly adult stylized explorer, short brown hair, olive short-sleeved shirt, tan trousers, brown ankle boots, no extra gear. Whole body visible.
Panel 1 ARMATURE: front view symmetrical relaxed A-pose. Body translucent and desaturated, a SIMPLE readable x-ray bone skeleton overlaid inside the body. Single pelvis centered inside hips; short spine chain from pelvis to chest to neck to head. On each side chest branches to clavicle, upper arm, forearm, hand. From pelvis each side branches down through thigh, shin, foot. Each connected bone aligned INSIDE the corresponding anatomical segment. Exactly two arms and two legs, elbows and knees in correct positions, no random floating bones.
Panel 2 IK CONTROLS: same front A-pose with opaque character and clean wireframe rig controls, no xray clutter: one large cyan ground ring for root/master control, a small yellow loop around pelvis, small cyan loops around each wrist and each foot; small orange pole-vector diamond controls slightly forward/outside each elbow and each knee. Simple controllers are only schematic wireframe overlays, not physical props. No complex arrows.
Panel 3 POSE TEST: same character in a modest natural half-squat with both knees bent, hips lowered, spine balanced, both feet flat on ground, arms reaching slightly forward. Show cyan foot control loops on the floor and a yellow pelvis loop. Natural continuous elbows and knees, no intersection or detached limbs.
Style: polished stylized 3D instructional render, carefully aligned clean rig overlays, strong readability, coherent adult anatomy, soft studio lighting.
Constraints: this is a schematic AI-generated rig explanation, not a Blender screenshot or a functional rig file. Preserve character design. No software UI, logos, code, tiny annotations or watermarks.
```

## Prompt ilustrasi lingkungan


Gambar: `glowup-3d-before-after.png`
Metode: tool `image_gen` bawaan, satu gambar dua panel.
Status: ilustrasi generatif untuk dokumentasi; bukan render engine atau pengukuran performa. Perbedaan detail antarpanel dapat terjadi.

## Prompt final

```text
Use case: stylized-concept.
Asset type: one wide before/after comparison image for the Indonesian README of an AI skill named Glow-up 3D.
Primary request: create a polished two-panel 3D environment comparison, with the EXACT SAME fictional coastal cottage and camera in both panels, left BEFORE, right AFTER.
Scene: a compact stone cottage with a terracotta gabled roof and one centered blue wooden door, one rectangular window on each side of the door, a short wooden jetty extending toward the viewer over a small sheltered turquoise bay, limestone rocks on the right and a cluster of three small coastal trees on the left. No people, no boats. An original unbranded environment.
Composition: very wide landscape image about 2:1, two equal panels separated by a thin vertical line. Identical elevated three-quarter camera, focal length, crop, horizon and object positions in both panels. Each panel shows the entire cottage, jetty, rock group and trees. Small clean white uppercase labels at top left of each panel: "BEFORE" and "AFTER". No other text.
BEFORE: recognizable basic 3D blockout, simple flat color materials, uniform blue water plane, smooth stones, uniform tree foliage, plain diffuse daylight.
AFTER: preserve the same architecture, silhouette, scale and placement. Add physically plausible stone normal detail and roughness variation, wood grain on jetty planks, subtle individual roof tile color variation, natural foliage surface detail, shallow water refraction and restrained rippled reflections, ambient occlusion in existing joints, soft late-afternoon sunlight, cool soft shadows, very restrained distance haze and balanced filmic exposure. Keep the main objects clearly visible. This is a cumulative illustrative result of several separate passes.
Style: high quality stylized 3D diorama render with realistic material response, restrained warm/cool color contrast, clear readable details. The right side should look carefully lit and richly surfaced without becoming a different scene.
Constraints: no additional buildings, windows, props, trees, objects or new landforms on the right. No camera change. No watermarks, logos, UI, excessive bloom or illegible tiny writing. This is an illustrative AI-generated comparison, not a claim of an actual Blender or Unity benchmark.
```
