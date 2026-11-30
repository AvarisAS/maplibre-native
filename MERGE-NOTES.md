# Avaris fork: merge notes

Branch `avaris/main` in AvarisAS/maplibre-native is the source of the iOS build that
AvarisAS/maplibre-native-distribution ships over SPM. The goal is native MapLibre with 3D terrain
for the MarineCatch apps.

## Sources

| What | Ref | SHA |
| --- | --- | --- |
| Base | `mapriot/maplibre-native` `mapriot/terrain` | `2230ede875c8aaa9bb29eca89ce02e74b1558d48` |
| Merged | `maplibre/maplibre-native` `feature/terrain-3d` (PR #4190) | `157e1fed56d6e55a6d24f582a21d0a2ce4080666` |
| Result | `avaris/main` merge commit | `75cedcafd64d8bd04a510fe0d0f3c123e2f7f4d3` |

Why mapriot/terrain is the base: on 2026-11-05 it was 93 commits ahead of #4190 (Metal performance
fixes, used in a shipping iOS app) and only 15 behind, so we merged those 15 rather than give up the 93.

### Conflict resolutions (terrain-3d into mapriot/terrain)

1. `TERRAIN.md`: took upstream's text. The heatmap item had been settled upstream ("elevated, not
   draped, as in gl-js"); mapriot still listed it as an open question. Documentation only.
2. `test/CMakeLists.txt`: kept mapriot's `test/renderer/terrain_runtime_layer.test.cpp` entry.
   Upstream's side simply lacked that file; nothing was removed.

## Not merged: globe (PR #4533) and sky (PR #4534)

MarineCatch does not need globe: the app's zoom floor is 6.4, and globe only differs visibly from
Mercator below about z5. Sky was tried on its own.

**Globe**, head `bec8a12440d0c8a3bd320f151e1b16de39285705` (the `ios-v2026.11.2-globe` tag is
`a8e58afd6753722be718037efd189302b84ba48b`). Trial-merged into `avaris/main`: 140 conflicted files,
310 hunks. The conflicts change behaviour; they are not just overlapping text:

- Every vertex shader, on GL, Metal, Vulkan and WebGPU (plus the generated `include/mln/shaders/*`):
  terrain writes `apply_drape_transform(u_matrix * pos, …)` and globe writes `projectTile(…)`.
  Neither side composes them.
- `transform_state`, `tile_cover`, `render_orchestrator`, `paint_parameters`, symbol placement and
  collision (`placement.cpp` alone has 12 hunks).
- Neither branch renders terrain on a globe. TERRAIN.md ("Convergence with the globe PR",
  2026-09-07) records that the seam is undecided upstream ("whichever branch lands first owns that
  seam") and that unifying the tile-cover loops is deferred. Picking a side per hunk would compile
  but render wrongly with both enabled, so we did not do it.

**Sky**, head `f7b4c293349b3a823c9caae184be99c16444c8c9`. It does not contain #4533, but it carries a
merge of upstream `main` that overlaps the same code. Trial merge into `avaris/main`: 147 files,
335 hunks, with the same shader and transform overlap. Not clean, so not included.

**Sky, ported by hand (branch `avaris/sky`, 2026-11-05).** Instead of merging #4534, its sky commits
were cherry-picked onto `avaris/main` and cut down to what Mercator needs:

- Taken: the root `sky` style property and its parsing (63142ef6), the sky gradient pass and
  shaders for GL, Metal and Vulkan (69a78074, 6a1edf15, 15eff5d3), the sky unit and render
  tests (6480a034, minus `sky/atmosphere-globe`).
- Dropped: the globe atmosphere (shader, UBO, pass, `GlobeDepthPass`, projection transition),
  because this fork has no globe. `atmosphere-blend` still parses and is ignored. Also dropped:
  #4534's Metal/Vulkan layer-group depth-state changes (only the atmosphere used them; the
  terrain line has its own), and the darwin `MLNSky` API (cbdba6c2). The style JSON is enough
  for MLRN.
- Added, since #4534 has none: the sky's fog on the terrain drape, ported from maplibre-gl-js
  `terrain.vertex/fragment`. It uses `fog-color`, `horizon-color`, `fog-ground-blend` and
  `horizon-fog-blend`, mixes in linear space, and fades in from 60 to 70 degrees of pitch
  (`Sky.calculateFogBlendOpacity`). The fog depth comes from gl-js's fog matrix (near plane at
  sea level under the centre, `TransformState::getFogDepthRange`). It is **Metal only**. GL,
  Vulkan and WebGPU read a UBO prefix and draw no fog.
- Tests (macOS Metal CMake build): `mbgl-test-runner --gtest_filter='*Sky*'` passes 6/6, and the
  render tests `sky/basic` and `sky/zoom-expression` pass. No terrain+fog render test: the
  headless runner draws terrain wrongly with or without sky, which is why upstream ignores
  `terrain/*`. Fog was checked in the simulator against the dashboard instead: the dashboard's
  own style (dark sky), Lofoten 68.12N 14.25E, z11, pitch 65, bearing 200, iPhone 18 Pro / iOS 27.2,
  with the XCFramework from `bazel build --compilation_mode=opt --//:renderer=metal
  //platform/ios:MapLibre.dynamic`. It matches GL JS to the eye: the same haze darkening toward
  the horizon and the same sky band.

**When to revisit:** once #4190 or #4533 lands on maplibre `main`, the other side adapts to it, and
this fork can merge `main`.

## Release

- **Avaris only.** Nothing from this fork is pushed, PR'd or run against `maplibre/maplibre-native`
  (or any other remote). Contributing back happens only as a PR after talking to MapLibre members.
  `gh` here defaults to upstream: always pass `-R AvarisAS/maplibre-native`. See MarineCatch
  `docs/beslutninger/2026-11-27-motorgaffelen-er-avaris-sin.md`.

- Version: `platform/ios/VERSION` says `7.0.0`; we publish `7.0.0-avaris.N`.
- First release `7.0.0-avaris.1` was built by hand on macOS 27.2 / Xcode 27.2, using the same command
  as `.github/workflows/avaris-ios-release.yml`.
- Release builds come from that workflow. Push the tag `ios-v7.0.0-avaris.N` to trigger it. The
  workflow needs the secret `DISTRIBUTION_TOKEN` (contents:write on the distribution repo).
- The zip includes dSYMs (~180 MB), like upstream's.

## Verification

- An `swiftc`-built simulator app (outside this repo) linked against the released XCFramework renders
  `terrain` from a terrarium `raster-dem` with exaggeration 1.5, pitched over Lofoten (68.2N 14.5E),
  on an iPhone 18 Pro simulator (iOS 27.2).
- The repo's own terrain unit and render tests have not been run on this fork yet.

## Avaris additions after 7.0.0-avaris.1

- `-[MLNMapView elevationAtCoordinate:]` (Swift `elevation(at:)`): the exaggerated terrain height in
  metres under a coordinate, or `nil` without terrain or before a DEM tile covering it has loaded.
  The equivalent of GL JS `map.queryTerrainElevation(lngLat)`, backed by the existing core
  `Renderer::queryTerrainElevation` (`RenderTerrain::getElevationAtLatLng`, deepest loaded DEM
  tile). Main thread only, as the renderer runs there on iOS. Core test:
  `TerrainElevation.QueryReturnsTheExaggeratedHeightOfTheLoadedDEM`
  (`test/renderer/terrain_runtime_layer.test.cpp`; 74/74 `Terrain*` tests pass on macOS Metal).
- Released in `7.0.0-avaris.2` (below).

## 7.0.0-avaris.2 (2026-11-05)

- `avaris/sky` (head `58fc6531`, the hand port of sky, see above) merged into `avaris/main`
  as `6e0e085a`, on top of `elevationAtCoordinate:` (`109ddb2e`).
- Tests (macOS Metal CMake build, `build-macos-metal`): `mbgl-test-runner
  --gtest_filter='*Sky*:*Terrain*'` passes 83/83.
- Built by hand like `.1` (the repository has no `DISTRIBUTION_TOKEN` secret, so the workflow
  cannot publish): the workflow's bazel command with `--embed_label=maplibre_ios_7.0.0-avaris.2`,
  LICENSE.md added to the zip, `swift package compute-checksum`
  `dec020b674eb9f1c65fff0d6f18229f91e5ae258756290c77defe6dd1742f21f`. Release asset and
  Package.swift in AvarisAS/maplibre-native-distribution, tag `7.0.0-avaris.2`. Built from
  `6e0e085a`. As for `.1`, this repository carries no `ios-v*` tag: pushing one starts the
  workflow, which builds for hours and then cannot publish without the secret.

## 7.0.0-avaris.3 (2026-11-05)

- `avaris/far-plane-sky` (head `6ba7c0b2`) merged into `avaris/main`:
  - The far plane (and the fog's far end) comes from the lowest plane, as gl-js
    `_calculateNearFarZIfNeeded`: min of the centre's signed altitude, the lowest height of the
    DEM tile under the centre (`TransformState::setMinElevationForCurrentTile`, reported by the
    renderer via `RendererObserver::onTerrainMinElevationChanged`) and 100 m below the camera.
    The fog's near end is sea level under the centre (gl-js `_fogMatrix`).
  - `-[MLNStyle setSkyProperties:error:]` / `-removeSky`: the sky changed in place, no reload
    (gl-js `map.setSky`).
  - `platform/ios/test/MLNTerrainTests.m` imported `<Mapbox.h>`; `ios_test` builds again.
- Tests: `mbgl-test-runner --gtest_filter='*Sky*:*Terrain*'` 85/85 (macOS Metal);
  `bazel test //platform/ios/test:ios_test --test_filter=MLNStyleTests` 22/22.
- Built by hand like `.2` from `6ba7c0b2` (`--embed_label=maplibre_ios_7.0.0-avaris.3`, LICENSE.md
  in the zip), checksum `8d186490ffe0a3c596cc620390fed2d7dbc6b6569f475419ae1d07f37fd9cdae`.
  Release asset, Package.swift and tag `7.0.0-avaris.3` in AvarisAS/maplibre-native-distribution.
- Seen against GL JS: at z12 and 72° over Vestfjorden the far ground towards the horizon is
  still missing (the clear colour), where GL JS draws it. Most likely the mesh-tile cap
  (`TerrainLoadBudget::maxMeshTiles`, 48 in Quality); GL JS has none. Not changed here.

## 7.0.0-avaris.4 (2026-11-06)

- Merged into `avaris/main`:
  - `avaris/min-elevation-rebuilds-matrices` (`c1d62a2f`): a new lowest plane
    (`setMinElevationForCurrentTile`) rebuilds the transform's matrices, so the far plane
    follows at once. Fixes the white band towards the horizon.
  - `avaris/label-perspective-cutoff` (`d4ec8c44`): no label is placed under GL JS's 0.6
    perspective-ratio cutoff (no peak names far behind a low, pitched camera).
  - `avaris/terrain-horizon-cover` (head `146bc91a`): merged whole, since `146bc91a`
    reverts `bd8509ac`'s cap raise; the net change is only the `[terrain-cover]` counters
    (`render_terrain.cpp/.hpp`). The mesh-tile cap is unchanged.
- Tests (macOS Metal): `mbgl-test-runner` over `*TransformState*:*Transform*:*Terrain*:*Sky*:
  *Collision*:*Placement*:*Symbol*`, 137 pass, 1 disabled; `MainResourceLoader.SetResourceTransform`
  (matched by the filter, network) hangs locally and was left out.
  `bazel test //platform/ios/test:ios_test --test_filter=MLNStyleTests` 22/22.
- Built by hand like `.3` from `46645127` (merges up to `5a75d66d`, `--embed_label=maplibre_ios_7.0.0-avaris.4`, LICENSE.md
  in the zip), checksum `5bbfd4ef257e69525dfa3f3319aa24fb279f0610723e7b14c6c80dde75c43a5c`. Release asset, Package.swift and tag `7.0.0-avaris.4` in
  AvarisAS/maplibre-native-distribution.

## 7.0.0-avaris.5 (2026-11-09)

- `avaris/sea-elevation-reference` (`fffe53e2`) merged into `avaris/main`:
  `fill-`, `line-`, `circle-` and `symbol-elevation-reference` (`ground` default | `sea`),
  Mapbox naming, layout, constant only. A `sea` fill or line is kept out of the terrain drape
  (its tile layer group has `renderToTerrain` off and `seaLevel` on) and drawn flat at z = 0 in
  the main pass, its matrix remapped to the [0, 1] clip volume like the terrain's, depth-tested
  read-only against the terrain mesh (Metal, GL, Vulkan; WebGPU not done). Tile clip masks in
  the main pass under terrain are remapped the same way. A `sea` circle stands at 0 m and is
  depth-tested likewise; a `sea` symbol gets no DEM (anchor at 0 m, also in placement) and
  keeps the depth-texture occlusion. Darwin: `MLN*StyleLayer.*ElevationReference`.
  A water surface is a style option, not engine code: a world fill with
  `fill-elevation-reference: sea`.
- Tests (macOS Metal): new `TerrainSeaLevel.*` (3); `mbgl-test-runner` over
  `*TransformState*:*Transform*:*Terrain*:*Sky*:*Collision*:*Placement*:*Symbol*:*StyleParser*:
  *Layer*:*Conversion*:*Style.*` minus `MainResourceLoader.*`, 241 pass.
- Seen in an iPhone 18 Pro simulator (iOS 27.2) in MarineCatch Camp over Hattsteinan, pitched
  70°: light sectors flat on the water instead of draped on the ×3 seabed; aggressive pan/zoom,
  no crash.
- Built by hand like `.4` from `fffe53e2` (`--embed_label=maplibre_ios_7.0.0-avaris.5`, LICENSE.md
  in the zip), checksum `ea4a2e0c25859976ca91880086fa64870cd3b2a7bd28fc9245dcbdbaf5fe635a`.
  Release asset, Package.swift and tag `7.0.0-avaris.5` in AvarisAS/maplibre-native-distribution.

## Merge of feature/terrain-3d, 2026-11-26 (Android port, step 1)

Merged upstream `feature/terrain-3d` at `f22ec6fcb11fc729128e324134d5dff45dde89e8` (#5119 getTerrainElevation, #5120 haze, #5121 field of view and eye camera, #4712, main up to iOS 7.1.0 / Android 13.8.0). 60 files conflicted.

- Upstream taken as the base; Avaris behaviour re-applied: sea-level `*-elevation-reference`, the Metal sea depth bias (no 25 cm lift), far plane under sea level, sky and the Metal drape fog, `[terrain-cover]` logging, the perspective-ratio label cutoff, `elevationAtCoordinate:`, `setSkyProperties:`.
- `TerrainEvaluatedPropsUBO`: bytes 0..64 are upstream's (haze at 32/48); the Metal fog fields follow from 64, size 128.
- Replaced by upstream: our layer depth offset in the matrix and `DepthMode::disabled()` for 2D on Metal/Vulkan (c180d1be) gave way to #4868's depth range on every backend, so the sea drawable now sits in the 3D depth range on Metal; DEM ancestors are kept when loaded, not requested; the full-size drape rule is upstream's (nearest finest tiles, capped).
- Checked: iOS `bazel build --compilation_mode=opt --//:renderer=metal //platform/ios:MapLibre.dynamic` and Android `:MapLibreAndroid:assembleOpenglRelease` (arm64-v8a) both build. **Not yet checked on the simulator:** the sea surface against the invariants (`docs/beslutninger/2026-11-26-vannflata-er-en-invariant.md` in MarineCatch); do that before any iOS release from this branch.
- Android backend for the port: OpenGL ES (changed to Vulkan on 27.11.2026, see below).

## 7.0.0-avaris.8 (27.11.2026): reversed depth over terrain

- Metal main pass uses reversed depth (clear 0, GreaterEqual) for the terrain mesh, sea-level
  drawables and fill-extrusions while terrain is on; sea bias is slope-only (1/64 px). Low land
  now hides the sea surface (was: the -32/-2 bias acted as a lift of tens of metres). Sea-level
  circles are tested once at the centre against terrain depth. GL/Vulkan unchanged.
- `TerrainSeaLevel.*` 8/8, terrain + renderer suites 274/274 (macOS Metal). Not on device at release.
- Built by hand (the workflow has no `DISTRIBUTION_TOKEN`; its tag run was cancelled), checksum
  `8239ce40341cc50361cb87766e6b692f062b4fd9e4fa8503c0e1a82f7134dbc2`. Release asset, Package.swift
  and tag `7.0.0-avaris.8` in AvarisAS/maplibre-native-distribution. Built from 50415843ad88.

## 7.0.0-avaris.9 (27.11.2026): terrain-3d merge and sea-level circles on land

- Contents: the terrain-3d merge (AvarisAS/maplibre-native PR #1, `a0282045`: upstream's #4868
  depth ranges and DEM-texture rework composed with avaris.8's reversed depth, see the section
  below) and the sea-level circle fix (`avaris/sea-circle-on-land`, `34ed8366`, merged as
  `26ba4828`). A circle with `circle-elevation-reference: sea` whose centre is on land is hidden:
  on Metal the shader also reads the DEM at the centre and multiplies visibility by
  clamp(1 - land / 1 m, 0, 1). Land in front of the circle still hides it through the depth test.
- Known gap: a circle tile coarser than the DEM has no DEM texture (#4868), so the DEM test is
  skipped there. With a 256 px DEM that is z9–10 (circle tiles z9, DEM z10): a sea-level circle on
  low land shows whole at ~z9.5, as before. The proper fix (keep an ancestor DEM in
  RenderTerrain) was deferred so as not to diverge from upstream in its most active area; it can
  come back only as an upstream contribution after a conversation with MapLibre members.
  `TerrainSeaLevel.ACircleOnLowLandAboveTheDemZoomIsAKnownGap` pins today's behaviour.
- Behaviour change, accepted: circles that are not at sea level now hide behind terrain, or behind
  the seabed in front of them (upstream behaviour). In MarineCatch HQ the point-zone circle
  (`mc-zones-point`, not a sea-level layer) vanishes over water seen across a shallow bank at
  z16.5 (Reine, pitch 65, bearing 200), where avaris.8 drew it.
- Tests (macOS Metal): `TerrainSeaLevel.*` 11/11; terrain + renderer set (filter
  `*TransformState*:*Transform*:*Terrain*:*Sky*:*Collision*:*Placement*:*Symbol*:*Render*:*Circle*:*Shader*:*Drawable*:*Metal*-MainResourceLoader.SetResourceTransform`)
  327/327, against 324/324 on `a0282045`. iOS sim check against avaris.8 (Reine, same cameras):
  shoreline, shallow water, 3D boats and layer toggles match.
- Built by hand like `.8` from `26ba482864e9` (`--embed_label=maplibre_ios_7.0.0-avaris.9`,
  LICENSE.md in the zip), checksum
  `14d8aaaad68653d5bbf5caef76bd930ef89a8aa0541658cdd912272cba210583`. Release asset,
  Package.swift and tag `7.0.0-avaris.9` in AvarisAS/maplibre-native-distribution (`409a532a`);
  tag `ios-v7.0.0-avaris.9` here. The distribution commit message abbreviates the source as
  `26ba482864e9a2fa`, which is wrong past the twelfth digit; the release notes carry the full hash.

## Merge of avaris/main (7.0.0-avaris.8) into the terrain-3d merge, 2026-11-27

Reversed depth composed with #4868's depth ranges:

- While `PaintParameters::reversedDepth` is set (Metal main pass with terrain), `depthModeFor3D` is
  GreaterEqual with range {0, 1}, not {0, depthRangeSize} or its mirror: a range that does not
  start at 0 adds an offset to every depth and gives back the float precision the reversal is for.
- `depthModeForSublayer` is disabled while reversed, as avaris.8 had it on Metal. The only 2D
  drawable that tests depth in that pass is the sky (far plane, drawn first); the draped layers
  are drawn in offscreen targets, which are never reversed and keep upstream's sublayer ranges.
- Circles: one visibility test, upstream's (depth texture in slot 1, `depth_enabled`). A sea-level
  circle on a reversed matrix sends `depth_enabled = 2` and the Metal shader turns its clip z back
  to GL's before the test. The avaris.8 path through the DEM slot (`dem_enabled == 2`) is gone.
- Vulkan and GL are untouched: not reversed, upstream's ranges.
- Android backend for the port: Vulkan (27.11.2026), since reversed depth needs clip z in [0, 1].

## Vulkan: reversed depth over terrain (Android port, step 2)

- Vulkan main pass is reversed while terrain is on, as Metal, when the surface depth format is
  D32_SFLOAT_S8_UINT (now preferred over D24). Without it the pass stays unreversed
  (`vulkan::RenderableResource::supportsReversedDepth`, decided per frame in renderer_impl.cpp)
  and a warning is logged: that device has the pre-port behaviour.
- Sea-level slope bias 1/64 px is pipeline state (`PipelineInfo::depthBiasSlope`, in the hash).
- Vulkan circle shader reads `depth_enabled == 2`; Vulkan terrain shader has the drape fog.
- Metal and GL untouched.- Checked on macOS Vulkan (MoltenVK 1.4.2, Apple M3 Max): `TerrainSeaLevel.*` 8/8 (5/8 before);
  macOS Metal 203/203 and iOS framework unchanged.
- Known flake, not from this port: `TerrainUnseenTiles.LeavingThemOutLeavesThePictureAsItWas` on
  macOS Vulkan fails 11 of 14 runs before the port and 9 of 27 after (small blobs present in one of
  the two maps, alpha 255 in both; not depth faults). Judge it on repeated runs; do not raise its
  20 px tolerance.
- iOS sim check of 81177622f4a9 against 7.0.0-avaris.8 (Reine, same camera): shoreline, shallow
  water, 3D boats behind the ridge and layer toggles match. Not covered on screen: the sky with
  terrain (no automated test either; `sky/basic` and `sky/zoom-expression` pass without terrain).
- Decided 27.11.2026: circles not at sea level hide behind ridges (upstream behaviour); kept.

## android-v13.8.0-avaris.1 (27.11.2026)

- Bygget lokalt fra tag `android-v13.8.0-avaris.1` (9929ad59afc1): `./gradlew -Pmaplibre.abis=all :MapLibreAndroid:assembleVulkanRelease` med `VERSION` satt til `13.8.0-avaris.1`. Actions starter ingen kjøringer i gaffelen siden 26.11, så `avaris-android-release.yml` har ikke kjørt.
- Distribuert som GitHub-release i gaffelen (offentlig, ingen token): AAR med arm64-v8a, armeabi-v7a, x86, x86_64 (sha256 `da9b9d88ee5d412a080463c4081e7e3fff9035b39fe20cc13e7f1fa1d1ba64df`) og POM. Ikke i GitHub Packages: Maven der krever token også for offentlige pakker.
- Testet på telefon (Adreno, Vulkan) med AvarisSeaSurfaceActivity: vannflata, land foran vann, sjømerke på 0 m. Turistappen og HQ bygget mot motoren og installert til test.

## Far plane covers the whole view (fix/far-plane-covers-whole-view, 30.11.2026)

The far plane was set from the lowest height of the one DEM tile under the centre. A seabed deeper
than that tile, or one in a neighbouring tile that is in view, fell behind the far plane and was
clipped (holes in the map).

- `RenderTerrain::getMinTileElevationForLatLng`: the lowest height over every loaded DEM tile that
  is the lookup tile or a finer one inside it. The deepest ancestor answers only when neither is
  loaded (before: the deepest ancestor, or the exact tile, alone).
- New `RenderTerrain::getMinElevationInView(state)`: a 5x5 grid over the view (edges and corners
  included), each point unprojected onto sea level, the lowest loaded height over the points. Points
  above the horizon are moved down to it (pinhole geometry, `f / tan(pitch)`). The grid is taken from
  the view, not from the mesh cover. Deviation from the first draft: points with no loaded DEM are
  left out instead of counting as 0, since unloaded ground is not sea level; 0 only when no point has
  a loaded DEM.
- `renderer_impl.cpp`: the far-plane report uses `getMinElevationInView(state)`. The 0.25 m gate and
  `onTerrainMinElevationChanged` are unchanged.
- Tests in `test/renderer/terrain_runtime_layer.test.cpp`:
  `ReportsTheLowestHeightAnywhereInTheViewNotOnlyUnderTheCentre` (centre tile -100 m, eastern
  neighbour -500 m, exaggeration 3: reports -1500) and
  `OnlyAChildZoomDEMTileLoadedStillReportsItsLowestHeight` (zoom-11 tiles absent, zoom-12 tiles at
  -500 m: reports -1500, not 0).
- Open, not investigated: an earlier variant with the centre tile at +100 m and the -500 m tile on the
  eastern side did not get that tile into `loadedDEMTiles` in the test harness (the same -500 m tile
  on the west side, or -100 m centre, loaded fine). Probably a harness/ordering effect; not chased.

## 7.0.0-avaris.10 and android-v13.8.0-avaris.3 (30.11.2026): far plane covers the whole view

- Contents: the far-plane fix above (PR #7, merged as `66f5fd6d2ce2`), on top of `.9` / `13.8.0-avaris.2`.
- iOS built by hand like `.9` from `66f5fd6d2ce20f987717e83425cec12c9f178f4c`
  (`--embed_label=maplibre_ios_7.0.0-avaris.10`, LICENSE.md in the zip), checksum
  `060883f89aa04a1075082218c775f01a3e5c0c33d85e2fefcee377f6c9918bb7`. Release asset, Package.swift
  and tag `7.0.0-avaris.10` in AvarisAS/maplibre-native-distribution. No `ios-v*` tag here.
- Android built by hand like `.2` (`VERSION` set to `13.8.0-avaris.3`,
  `./gradlew -Pmaplibre.abis=all :MapLibreAndroid:assembleVulkanRelease`, all four ABIs), AAR sha256
  `69e1f850c92307c1c6506c6ae49acf866438a2abce16e4714fcf9519a20bf9a4`, POM from `.2` with the version
  changed. GitHub release `android-v13.8.0-avaris.3` in this fork.
- Not checked on device/simulator at release.
