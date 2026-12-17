---
name: headless-3d-controls
description: Build and verify physical button geometry and reusable 3D UI assets from artwork or sourced meshes. Use for plunger and socket studies, symmetry cuts, same-camera press comparisons, and headless mesh or render tool selection.
---

# Headless 3D Controls

Use one parametric assembly to generate each control and its press states. Save the model source, dimensions, camera, lighting, and export settings with the preview.

## Model the control

1. Start with approved artwork viewed straight down. Extract the outline and intentional holes from an alpha mask or vector. Simplify tiny irregularities at the scale of the control. Use a measured or redrawn outline when the reference has perspective or baked shadows. The outline sets the footprint. Specify thickness, wall height, bevel radius, socket clearance, and travel in model units.
2. Build the cap with a straight skirt and a continuous rounded shoulder. For a quarter-round, model a circular profile tangent to the top and the skirt. Offset the skirt outline for the fixed socket opening. Keep the socket floor below the skirt at full press. Check the clearance around the cap throughout the stroke.
3. Map flat artwork onto the face through UVs or assign multicolor material regions before lighting. Use a fixed camera, panel, and lights for the rest and pressed states. Translate the cap along the plunge axis. Set the pressed stop relative to the panel surface. If the design calls for an indicator, position a small emissive area inside the well away from the label.

If edge geometry clamps a bevel, model the curve with offset rings. For radius `r`, let angle `a` sweep from zero at the skirt to π/2 at the face. Inset each ring by `r * (1 - cos(a))` and raise it by `r * sin(a)`. Keep winding and the starting seam consistent. Check that every ring stays simple and preserves the outline's components and holes before connecting the rings. Use the same outline for both ends of the straight skirt.

## Slice a sourced model

- Record the original model URL, author, license, and asset digest. Select a license that permits geometry edits. Use the source's supported download API and retain attribution with the derived file. [Sketchfab Download API guidelines](https://sketchfab.com/developers/download-api/guidelines), [Poly Haven license](https://polyhaven.com/license).
- For a geometry-only batch, run `symmetry-cut cut ./models --output-dir ./halves`. The Rust CLI reads binary STL directly and uses Sculta for GLB and ASCII STL. Run `symmetry-cut doctor` to check the importer. [Source, install, and numerical tests](https://github.com/bayfitt/fruit-icon-language/tree/main/tools/symmetry-cut).
- Use the report's selected normal, plane point, RMS error, up axis, and tie decision. The fit samples triangles by surface area in a fixed sequence and scores reflections against the source surface. It uses both world and principal axes, since open scans still have a surface covariance. The tool returns one half automatically, prefers a vertical cut when measured ties permit it, and reports rotational families at the chosen tolerance.
- Keep the cut in its input orientation. For a facing direction in an inspection view, orient a separate copy using a landmark and a proper rotation. The generic GLB export contains positions and normals. When the target needs source surface artwork, clip the original faces against the reported plane and interpolate UVs and normals at the intersections.
- Verify that retained vertices lie on the chosen side, rerun on identical inputs and compare bytes, and record the open section. For symmetric closed fixtures, check the retained volume against half the input. Check watertightness when the requested output is a closed solid.

## Make an adjustable bas-relief

- Start from a baked front-facing GLB with the face in XY and depth along +Z. Run `symmetry-cut relief face.glb --preset C --output-dir ./relief-c`. Choose A for 2 mm, B for 3.5 mm with even scaling, C for 3.5 mm with more room for low contours, or D for 5 mm.
- Override the width, peak depth, and curve with `--width-mm`, `--depth-mm`, and `--curve-strength`. Zero curve strength is linear. Keep lighting, framing, width, and the source mesh fixed when comparing depths in Sculta.
- Use the textured half when the relief needs the source artwork. Compare the output bounds and material assignments against `relief.json` and the input. Check that indices, UVs, and embedded image bytes survive, and that repeated relief exports match for identical inputs and options. [Command and tests](https://github.com/bayfitt/fruit-icon-language/tree/main/tools/symmetry-cut#make-a-button-relief).

## Select and verify the tools

- Pin the executable or source revision. Sculta, formerly Forma, provides polygon extrusion, bevels, transforms, multiple-part export, and CPU previews. With v0.4.7, run `sculta eval --strict --scene --out control.glb control.sculta` and `sculta render --scene --camera frame.json --out preview.png control.sculta`. Reuse the camera file across states. Check the CLI and format support for the version you pin. [CLI reference](https://github.com/wrong-nebula/sculta/blob/v0.4.7/docs/reference/cli.md), [geometry and format reference](https://github.com/wrong-nebula/sculta/blob/v0.4.7/docs/reference/language-and-formats.md).
- Check that image textures, UVs, material factors, and part names survive export and render in the intended consumer. Sculta v0.4.7 can preserve some embedded GLB textures. Its built-in preview uses material and vertex colors. Try a small textured GLB with Jolteon or Blender when the final pixels depend on artwork, lighting, or surface finish. [Jolteon](https://github.com/wrong-nebula/jolteon), [Blender glTF support](https://docs.blender.org/manual/en/latest/addons/import_export/scene_gltf2.html).
- For Jolteon GPU renders, smoke-test a small frame with the explicit backend and check that the result names the hardware device. Use the same authored camera, seed, and lighting rig for each press state. If Vulkan reports an invalid pass layout, run the upstream shader-input fingerprint test and check whether the embedded kernels match the pinned source. [Jolteon rendering skill](https://github.com/wrong-nebula/jolteon/blob/main/SKILL.md), [Vulkan shader mismatch](https://github.com/wrong-nebula/jolteon/pull/38).
- Validate dimensions and clearances at rest, full press, and any intermediate height where the cap shape changes. Check the meshes for self-intersections and manifold edges. Compare a section view and a matched pair of renders. Inspect the artwork and label at the app's actual size. Retest a second outline with the same socket and travel logic before claiming that the pipeline generalizes.
- Measure geometry generation, export, and finished rendering separately on the same input. Record output size and peak process memory. Compare equal outputs when reporting speed. A published startup benchmark establishes performance for its own scripts, versions, and machine.
