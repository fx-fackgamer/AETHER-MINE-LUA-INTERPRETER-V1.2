AETHER MINE LUA ENGINE V3 — Phase 1 + Phase 2
Files
app/src/main/cpp/native-lib.cpp — Lua C API registrations and @3D command bridge.
app/src/main/assets/index.html — existing app UI plus WebGL2 renderer.
PHASE1-2-3D-TEST.lua — sample scene exercising the new APIs.
Lua API signatures
Scene
scene.create()
scene.clear()
scene.background("#101b2d")
scene.camera(x, y, z, pitch, yaw, roll, fov)
Camera angles use radians; FOV is 15–120 degrees.
Objects
object.cube(id, x, y, z, scaleX, scaleY, scaleZ, color)
object.sphere(id, x, y, z, scaleX, scaleY, scaleZ, color)
object.plane(id, x, y, z, scaleX, scaleY, scaleZ, color)
object.position(id, x, y, z)
object.rotation(id, rx, ry, rz)
object.scale(id, sx, sy, sz)
object.color(id, color)
object.remove(id)
Materials
material.create(materialId, color)
material.set(objectId, materialId) -- assign material to an object
material.set(materialId, "roughness", 0.25)
material.set(materialId, "metalness", 0.5)
material.color(materialId, color)
material.texture(materialId, imageUrl)
Texture images must be readable by the Android WebView. Use a local asset path or a reachable image URL.
Lighting
light.ambient(color, intensity)
light.directional(id, directionX, directionY, directionZ, color, intensity)
light.point(id, x, y, z, color, intensity)
light.remove(id)
The renderer evaluates one primary directional light for shadowing and up to four point lights for illumination.
Shadows and skybox
shadow.enable(true)
shadow.quality("low") -- "low", "medium", "high", or a size from 256 to 2048
skybox.color("#101b2d")
skybox.texture(equirectangularPanoramaUrl)
Shadow mapping uses a depth texture and a 3x3 PCF filter. The directional light is the shadow-casting light. Sky textures are equirectangular panoramas.
Build / integration notes
Replace the matching files in the v3-phase1-2-3d-graphics branch only.
Keep the existing Lua 5.4 headers and native build configuration.
The archive supplied for this task did not include CMakeLists.txt, Gradle files, Lua source/build artifacts, or Android SDK configuration. Therefore this package does not claim an Android NDK build or device-run verification.
The embedded JavaScript passed node --check. Actual WebGL2 shader compilation and device performance still need to be verified in the Android WebView.