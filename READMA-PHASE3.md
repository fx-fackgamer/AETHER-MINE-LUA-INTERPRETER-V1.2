AETHER MINE LUA ENGINE V3 — Phase 1 + Phase 2 + Phase 3
This package extends the supplied Phase 1 + Phase 2 project with the Phase 3 GLB/glTF model loader and character animation bridge.
Files to replace (only in branch v3-phase3-3d-model-animation)
app/src/main/cpp/native-lib.cpp
app/src/main/assets/index.html
Keep the same project paths. Do not replace files in other branches.
Phase 3 Lua API
Model loading and transforms
model.load(id, url, x, y, z, uniformScale)
model.remove(id)
model.position(id, x, y, z)
model.rotation(id, rx, ry, rz) -- radians
model.scale(id, sx, sy, sz)

character.load(id, url, x, y, z, uniformScale)
character.state(id, "idle") -- "walk" or "run" also supported
character.load is a character-oriented alias of model.load. character.state selects an animation clip whose name matches idle/walk/run, case-insensitively or by substring. Animation requests are queued while the model is still loading.
Animation playback
animation.play(modelId, "Idle", true) -- third argument: loop (default true)
animation.stop(modelId)
animation.speed(modelId, 1.0) -- accepted range 0..8
The renderer samples animation channels every frame. LINEAR and STEP translation/rotation/scale channels are supported. Skeletal skinning supports the first four JOINTS_0 / WEIGHTS_0 influences per vertex.
GLB / glTF asset location
For an Android app asset, put the model at:
app/src/main/assets/models/character.glb
Then load it using:
character.load("hero", "models/character.glb", 0, 0, 0, 1)
For .gltf, the referenced .bin and image files must also be placed in the matching relative asset folders. External web URLs require CORS permission from the model host. A GLB with embedded binary data and images is easiest to deploy.
The model should contain triangle mesh primitives and animation clips named Idle, Walk, and Run (names are case-insensitive). The sample test script is PHASE3-3D-MODEL-ANIMATION-TEST.lua.
Current Phase 3 support boundaries
This is an offline-capable native WebGL2 loader foundation, not a full replacement for a commercial glTF runtime. Current supported content:
glTF 2.x JSON .gltf and binary .glb
embedded GLB buffers, data-URI buffers, and external relative buffers
triangle lists, triangle strips, and triangle fans
POSITION, NORMAL, TEXCOORD_0, JOINTS_0, WEIGHTS_0
base color factor and base-color texture
node hierarchy, TRS transforms, skins with inverse bind matrices
named translation / rotation / scale animation clips (LINEAR / STEP)
Not yet supported:
Draco / Meshopt compressed geometry and other required extensions
sparse accessors
morph-target animation / blend shapes
CUBICSPLINE animation interpolation (those channels are skipped with a log)
advanced PBR extensions, normal/metallic-roughness/occlusion/emissive maps, animation events, and multiple UV sets
full glTF material alpha / transmission / clearcoat behavior
Validation
JavaScript inline script checked with node --check.
ZIP integrity checked after packaging.
Android NDK compilation and actual Android WebView/device rendering still need to be run in the target GitHub Actions / Android project.