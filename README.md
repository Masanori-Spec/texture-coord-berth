# TextureCoordBerth 1.0

[配布ZIPをダウンロード](./TextureCoordBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Bake static glTF 2.0 texture transforms into vertex UV sets, without rewriting the original vertex buffers or modifying other users of a shared accessor. Intended for artists and asset-pipeline developers handing an already-authored GLB to a consumer that cannot interpret `KHR_texture_transform` correctly.

One material often touches several primitives, and several texture inputs can require distinct UV mappings. Merely adding a UV accessor to one primitive or changing a shared accessor in place can break the other users. A slot also needs the same TEXCOORD index on every primitive using that material. This utility plans that allocation globally for each material, reusing compatible existing sets and adding only as many UV attributes as necessary under its preservation constraints.

## Quick start

Requirements: Python 3.10+ standard library. No internet, account, external package, or paid service required to transform. Use a copy of your model. The converter is a CLI, not a Blender add-on.

```sh
# Preview plan (no writes)
python texture_coord.py examples/partial_fallback.glb --uv-cap 2

# Save an independent result and machine-readable receipt
python texture_coord.py examples/partial_fallback.glb --uv-cap 2 --output model-baked.glb --receipt plan.json

# Demonstrate why a rotation may need a third UV set
python texture_coord.py examples/negative_rotate_override.glb --uv-cap 2
python texture_coord.py examples/negative_rotate_override.glb --uv-cap 3 --output rotated-baked.glb
```

Exit 0 = accepted; exit 2 = HOLD with explanation in stderr. Omitting --output performs dry-run; optional --receipt saves that plan. Files are created exclusively, never overwritten; all paths must differ. Input is never modified. If a filesystem write fails, a partially written *new* file could remain; do not use it. The output SHA-256 is in the receipt.

The default UV cap is 8 (range 1–16), applied to transformed materials only. Use your target's actually supported limit: a two-channel engine may also restrict which texture slots can select UV2. A plan that satisfies a count cap is not a certification of engine-specific material compatibility. If a cap cannot fit the unchanged existing UVs and all required destinations, HOLD is intentional. A smaller cap can require an artist to restructure material or UV layout separately.

## How the plan works

1. For every transformed textureInfo, evaluate the extension using its texCoord override when present, otherwise the base index (default 0). The transform is scale, rotation, then translation, in glTF's upper-left UV coordinate space.
2. Compute the resulting streams uniformly for every primitive using that material. Convert to float32, testing maximum absolute component rounding error against --tolerance (default 0.000001 in UV units).
3. Group texture inputs with identical complete float32 streams on all those primitives. Keep one destination per group. For each index, a group can use it only if every existing stream at that index agrees or that primitive can append it.
4. Enumerate feasible injective assignments in increasing order of highest destination index, then lexical order. Distinct groups cannot use the same shared index. Existing attributes stay frozen. If an intermediate index is missing, fill it with a reference to that primitive's existing UV0 accessor; no duplicate buffer is needed for the filler. The number of added attributes is the sum across the material's primitives of max(0, highest destination + 1 - existing_count). This quantity cannot decrease when the highest index increases, so the first feasible highest index is optimal for new attribute count under these constraints. We do not attempt a global minimum file size or reorder/remove old channels.
5. Reuse matching old float32 accessors already encountered, or append an aligned, dense VEC2 FLOAT buffer view/accessor. Identical new streams share one accessor when possible. Remove the extension from transformed slots, write explicit core texCoord, and remove the extension name from declarations; preserve other core material values, existing bufferView/accessor entries, original logical BIN as an exact byte prefix and pre-existing primitive attributes. GLB JSON is reserialized; whitespace, chunk lengths and JSON ordering representation are not a byte-preservation promise.
6. Report each material, source/destination, per-group allocation, added/filler attributes, maximum rounding error, source/output hashes and appended BIN bytes. A second bake is a byte-for-byte no-op for already baked output.

### Numeric scope

Affine maps commute with barycentric interpolation in exact arithmetic. The implementation evaluates with Python binary64 arithmetic and emits float32, including float32-normalized source UVs where the accessor uses normalized unsigned byte or short. The tolerance bounds the final conversion from the computed binary64 vertex results; it is not a global error proof for arbitrary high-condition-number transforms, trigonometric libraries, renderer math, texture filtering, mip selection, or texel boundaries. At a texel boundary, arbitrarily small coordinate differences can change a sampled color. Inputs with large coordinates may HOLD due to rounding tolerance. No wrapping or clamping is inserted; the original texture sampler is retained.

Existing UV comparison is at decoded float32 precision; signed zero is treated as equivalent. Identical sampled stream groups need not have identical transform parameters. The tool intentionally removes *static* transforms, including the option of animating them later through an extension-aware editor; keep the authoring source.

## Supported subset / intentional HOLD

- Embedded GLB 2.0 (JSON + BIN), one embedded buffer; file/output size cap 256 MiB. Input must already be structurally valid glTF. This is a bounded converter, not a comprehensive glTF validator.
- Core baseColorTexture, metallicRoughnessTexture, occlusionTexture and emissiveTexture. Core normalTexture may be present unchanged, but transfer of a normal-texture transform is held because tangent basis semantics require additional analysis.
- Only `KHR_texture_transform` and optionally `KHR_materials_unlit` extensions. Other declarations/locations, transform extras, animation-pointer/material variant extensions and compression/quantization extensions are intentionally held. Core node animations are not modified. Opaque JSON extras remain; proprietary metadata semantics are not interpreted.
- Plain embedded PNG/JPEG (no external URI). Dense VEC2 UV accessors, float32 or normalized unsigned byte/short; aligned interleaving supported. Sparse UV, missing/malformed effective UV, non-contiguous TEXCOORD indices, invalid bounds, cap violations, unused transformed material, nonfinite/overflow and excess numeric rounding are held.
- No support for separate .gltf files, compressed buffers, transformed normal maps, animated UV extension properties, material extensions beyond unlit, or consumer-specific UV layout rewrites. Old unused UVs stay present. Images, textures, arbitrary existing scene data and the old logical buffer payload stay unchanged; they are not re-encoded.
- An older reader without KHR_texture_transform will use core texCoord after baking, but its actual material model, UV limits, wrap modes/filters and color handling may differ. Validate in the target engine. No GPU, mobile or broad engine conformance claim.

## Original examples

All procedural GLBs and their images are synthetic and created by tests/fixtures.py. No downloaded artwork.

| Example | Main purpose |
|---|---|
| partial_fallback.glb | One primitive has compatible UV1, another must add it; common material slot |
| negative_rotate_override.glb | Uses UV1 override, negative scale and rotation; append UV2 |
| shared_accessor.glb | Different materials share original UV accessor; neither may edit it |
| reuse_fallback.glb | All primitives already carry the correct fallback UV1; no new binary bytes |
| normalized_uv.glb | Normalized ushort source, same transform on multiple texture inputs |

Each `examples/*-baked.glb` and `*-receipt.json` is an independently produced example result.

## Verification

```sh
python -B tests/test_texture_coord.py
# Optional actual consumer test; Blender 4.3.2, Pillow 13 in tested environment
python -B tests/test_native.py
# Optional save three evidence PNGs for the rotation example
python -B tests/test_native.py --evidence-dir local-render-evidence
```

The independent test uses a separate binary parser and complex-number affine evaluation; exhaustive permutations determine minimum compatible UV allocation using actual added-attribute cost. 358 synthetic GLBs: 244 accepted, 114 deliberately held at low cap, 17,678 candidates evaluated, 10,632 UV components checked along with barycentric interpolation, preserved buffers/accessors/attributes, repeated-run identity and 18 negative/CLI checks. Extra targeted cases cover filler slots, an unchanged normal and emissive texture, coincident transformed streams and normalized byte UVs.

Blender 4.3.2: five inputs, five baked outputs and five independent specification-matrix controls (15 actual CPU Cycles renders, each 160 × 80). Each scene was imported, saved as a native .blend, reopened and rendered. Renderer quality: 8 samples, fixed seed, procedural 16 × 16 RGBA image and unlit materials. Geometry, texture links, UV nodes and removal of Mapping nodes were checked. For the five pairs, 64,000 full-frame RGBA pixels including 34,437 covered panel pixels were compared.

**Observed compatibility difference:** the ordinary Blender 4.3.2 importer agreed exactly for the three rotation-free examples. For the two rotation cases its ordinary Mapping node result differed in 8,604 pixels; maximum 8-bit channel difference was 180. Locally installed import conversion uses positive Blender rotation and a plus-sign horizontal correction when the glTF UV convention needs conjugation by the vertical flip; this observation is version-specific. To distinguish the converter result from that import behavior, the third native comparison used an independently constructed 3×3 matrix F*T*R*S*F, with F the affine vertical UV flip, to configure the ordinary Blender Mapping node on the original imported material. This is a deliberately corrected control, not an untouched-import result. The baked actual native renders agreed with the specification-matrix controls in every one of 64,000 RGBA pixels. Alpha coverage also matched. This does not establish every Blender release has the same behavior. No claim of native pixel equivalence across other engines is made.

The three PNGs in verification/render_examples document the rotation example (ordinary original, baked and independent specification reference). The screenshots are evidence, not program output. Detailed numeric and imported-node results are in verification/*.json.

## Official references and existing alternatives

- [Khronos KHR_texture_transform](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_texture_transform/README.md): defines the affine map and recommends compatible pre/post-transform UVs as a fallback strategy.
- [Khronos glTF 2.0 specification](https://github.com/KhronosGroup/glTF/blob/main/specification/2.0/Specification.adoc): accessors, TEXCOORD and coordinate conventions.
- [Blender 4.3 glTF manual](https://docs.blender.org/manual/en/4.3/addons/import_export/scene_gltf2.html): UV selection and Mapping-node transforms, including reader compatibility limits.
- [Blender texture importer source](https://github.com/blender/blender/blob/main/scripts/addons_core/io_scene_gltf2/blender/imp/texture.py): material node construction (current upstream may differ from locally tested 4.3.2).
- [glTF Transform discussion #1095](https://github.com/donmccurdy/glTF-Transform/discussions/1095): existing direct UV bake example using its programmable API, and shared-data caveats. [Functions documentation](https://gltf-transform.dev/functions) includes broad asset operations. The same conversion idea is established; this project deliberately focuses on a constrained no-dependency CLI, multi-primitive common-slot allocation, cap/rounding HOLD behavior and old binary preservation, not on an invention or a claim that comparable implementations do not exist.
- [Godot StandardMaterial3D](https://docs.godotengine.org/en/4.6/tutorials/3d/standard_material_3d.html): primary and secondary UV use. This is context for setting UV caps, not a verified Godot import receipt.

License: MIT for this original code and synthetic fixtures. Third-party applications and specifications remain under their respective licenses. Not affiliated with Khronos or Blender.
