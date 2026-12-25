# bevy_pbr for ExtractMeMaybe

`bevy_pbr` 0.20.1 as published on crates.io (upstream bevyengine/bevy `a0577b5c`,
`.cargo_vcs_info.json`), with eleven changes for
[ExtractMeMaybe](https://github.com/smashedbanan/ExtractMeMaybe): an app can supply the ambient
light per fragment, the main pass draws correctly at a smaller size under
`MainPassResolutionOverride`, as an upscaler such as FSR needs, an app can stop a point or spot
light at a plane, a point or spot light can cast from other layers than it lights, a point or
spot light can sample a shadow map kept across frames beside its live one, which a hidden bake
light draws through Bevy's own shadow pass, a point light can draw and sample only some faces
of its live shadow map, a direct light's Fresnel reaches 1 at grazing for any F0 above 0, a
material can give the environment map and the ambient light's specular their own reflectance, a
rect light shades nothing past its range, a blend shades with its own normal under a normal
prepass, and a material can carry a polygon offset, slope and constant, apart from its sort.

Each change is marked `emm:` in the source. Seven fixes from upstream `main` are in too, as
upstream wrote them and unmarked: [Backports from upstream main](#backports-from-upstream-main).

## The ambient hook

- `render/ambient_hook.wesl`: `ambient_light_color(world_position, world_normal)`, which
  `pbr_ambient.wesl`'s diffuse and specular halves multiply in place of `lights.ambient_color`.
  Bevy's default
  returns `lights.ambient_color`; an app that inserts `CustomAmbientHook` before `PbrPlugin`
  finishes registers its own shader at `embedded://bevy_pbr/render/ambient_hook.wesl` instead.
- `mesh_view_bindings`: binding 39, `ambient_data: array<vec4<f32>>`, a read-only storage buffer
  from the render-world resource `AmbientDataBuffer` (one zero `vec4` until the app replaces it).

## The light clip plane

`LightClipPlane(Vec4)` on a `PointLight` or `SpotLight`: `pbr_lighting.wesl`'s `point_light`, which
`spot_light` calls, gives no light to a point `p` with `dot(plane.xyz, p) + plane.w < 0`.
`ExtractedPointLight` and `GpuClusteredLight` carry it as `clip_plane` (`ClusteredLight` in
`mesh_view_types.wesl`), `Vec4::W` (nothing clipped) without one. The light grows from 80 to 96
bytes, so `MAX_UNIFORM_BUFFER_CLUSTERABLE_OBJECTS` drops from 204 to 170 to keep WebGL 2's
uniform buffer within 16 KiB.

## The shadow caster layers

`ShadowCasterLayers(RenderLayers)` on a `PointLight` or `SpotLight`: its shadow views queue only
the meshes on these layers, in place of the light's own `RenderLayers`, which still pick the
cameras it lights and the meshes its views cull from (a caster must meet both). `extract_lights`
copies it to the light's render entity, removing it there when the light has none, and
`queue_shadows` reads it there in place of the shadow view's layers. `queue_shadows` tests a mesh
only when it queues it anew (newly visible to the view, or respecialized), so a light should get
its caster layers at spawn: a later change reaches a mesh only when that mesh is next queued.

## The kept shadows

`render/kept_shadows.rs`: `KeptShadowLayout`, a main-world resource, gives four size classes,
each `sizes[class]` texels square with `point_slots[class]` cube maps and `spot_slots[class]` 2D
maps. `KeptShadowPlugin` (added by `PbrPlugin`) extracts it, and the render-world resource
`KeptShadowTextures` holds per class a cube array and a 2D array (`CORE_3D_SHADOW_MAP_FORMAT`,
`RENDER_ATTACHMENT | TEXTURE_BINDING`), allocated outside `TextureCache` and anew only when the
layout changes, so their contents last across frames. A new layout's textures start zero, which is
far: unshadowed. A class with no slots gets a one-slot 1×1 dummy (six layers for a cube array), as
Bevy's own shadow textures do. `KeptShadowLayout::holds` says whether a class and slot are in the
layout.

- `KeptShadow { class, slot, normal_bias }` on a point or spot light: `extract_lights` copies it to
  `ExtractedPointLight::kept_shadow` (`Changed<KeptShadow>` re-extracts the light), and
  `prepare_lights` writes `GpuClusteredLight::kept`, `slot | class << 24 | KEPT_SHADOW_BIT`
  (`1 << 31`), 0 without one or with one outside the layout, and `kept_normal_bias`, which stands
  in for the light's own normal bias on the kept map. The light grows from 96 to 112 bytes, so
  `MAX_UNIFORM_BUFFER_CLUSTERABLE_OBJECTS` drops from 170 to 146.
- `mesh_view_bindings`: bindings 40 to 43, `kept_point_shadows_0` to `_3`
  (`texture_depth_cube_array`), and 44 to 47, `kept_spot_shadows_0` to `_3`
  (`texture_depth_2d_array`), by class, sampled with the comparison samplers Bevy's own shadow
  maps use (binding 3 for points, 6 for spots; the two are made alike).
- `render/shadow_sampling.wesl`: every sampling function takes the texture it samples, so the
  spot filters' texel size comes from the texture sampled, not from the sun's
  (`directional_shadow_textures`); a 128² kept spot filters over its own texels. The functions
  take array textures only, dropping the `NO_ARRAY_TEXTURES_SUPPORT` and
  `NO_CUBE_ARRAY_TEXTURES_SUPPORT` paths (WebGL 2, the iOS simulator), which the ambient hook's
  storage buffer already rules out for WebGL 2. `sample_shadow_map_hardware`, `sample_shadow_map`
  and `sample_shadow_cubemap` keep their signatures, as wrappers over the `_in` variants, for
  volumetric fog.
- `render/shadows.wesl`: `fetch_point_shadow` and `fetch_spot_shadow` are wrappers over `_in`
  variants that take the texture, layer and normal bias; `fetch_kept_point_shadow` and
  `fetch_kept_spot_shadow` call them on the light's class's kept texture at its slot with its
  kept normal bias.
- `render/pbr_functions.wesl`: a point or spot light's shadow is multiplied by its kept shadow
  when the receiver takes shadows and the light's `kept & KEPT_SHADOW_BIT` is set, whether or not
  the light has a live shadow (`SHADOWS_ENABLED`), at the transmitted light's shadow gates as at
  the direct ones. Every light field the kept fetch reads (position, depth bias, near plane, the
  cube projection terms or spot direction and tangent) is filled whether or not the light's
  shadow maps are enabled. Volumetric fog does not sample kept shadows.
- `KeptShadowBake { class, slot, faces }` on a point or spot light with `shadow_maps_enabled` makes
  it a bake light: `extract_lights` copies it to `ExtractedPointLight::kept_bake`
  (`Changed<KeptShadowBake>` re-extracts the light), and `prepare_lights` sorts bake lights right
  after the live shadowed lights of their kind and before the unshadowed ones, leaving them out of
  `point_light_shadow_maps_count` and `spot_light_shadow_maps_count`. So they take no layer in the
  live arrays and no `SHADOW_MAPS_ENABLED`, and the live lights keep their layers, while the point
  and spot view loops still reach them; `max_texture_cubes` does not limit them. The spot layer
  offset keeps every point light, bake lights included, as the shader indexes the whole sorted list.
  A bake light's views keep Bevy's visible entities and phases, but each takes its `ShadowView`
  attachment from its class's kept texture at layer `slot * 6 + face` (a spot's: `slot`), cleared on
  first use, from attachment maps of their own by class and layer, and its viewport at the class's
  size; a face whose bit in `faces` is clear has no `RootNonCameraView`, so Bevy draws it not at
  all. A bake light whose class or slot is outside the layout has no views. The views are rebuilt
  only when the light changes, as Bevy's are. `KeptShadowTextures` is prepared in `CreateViews`
  before `prepare_lights`, so a bake light that arrives with a new layout draws into the new
  textures; one alive across a new layout keeps drawing into the old ones until it changes.
- For tests: `GpuClusteredLights::values` and `GpuClusteredLight::shadow_maps_enabled` read the
  light buffer `prepare_lights` last wrote.

## The live shadow faces

`LiveShadowFaces(u8)` on a shadowed `PointLight`: bit `i` for Bevy's cube face `i`
(`CUBE_MAP_FACES`: looking along +X, −X, +Y, −Y, −Z and +Z). `extract_lights` copies it to
`ExtractedPointLight::live_faces` (`Changed<LiveShadowFaces>` re-extracts the light), all six
faces without one (a spot's are all six too), and `prepare_lights` writes it to
`GpuClusteredLight::live_faces`, 0 for a rect light. A face whose bit is clear gets no
`RootNonCameraView`, as a bake light's faces outside its mask, so Bevy draws it not at all and its
layer keeps whatever was last drawn there. `extract_lights` leaves such a face's visible entities
empty, a live light's by its mask and a bake light's by `faces`, so no mesh is specialised, queued
or batched for it; Bevy's main-world `check_point_light_mesh_visibility` still collects all six.

`render/shadows.wesl`: `fetch_point_shadow_in` takes the faces drawn (`fetch_point_shadow` the
light's `live_faces`, `fetch_kept_point_shadow` all six, so the kept map is sampled whatever the
mask) and returns 1, no shadow, for a fragment whose filter would read a face outside them: its
own face, by the major axis of its biased position with the z flip the lookup uses, and each
neighbouring face within `POINT_FILTER_REACH` (the Gaussian filter's farthest tap) plus half a
texel of its edge, as the hardware's seamless filtering reads across. So a band along an edge to
an undrawn face takes no live shadow: a fixed angle plus half a texel wide, about 1.2 texels at
256² and about 3 at 1024². PCSS's wider blur is not covered, nor is volumetric fog, which samples
every face.

## The grazing Fresnel

`render/pbr_lighting.wesl`'s `fresnel()` takes f90 = 1 where any channel of F0 is above 0, and 0
where none is, as Unity's BRDF1 lights do. It is the Fresnel of every direct light's specular
(`specular()`, `specular_anisotropy()`) and, as 1 − `fresnel()`, the share
`transmission.wesl`'s `specular_transmissive_light` lets through; ExtractMeMaybe's water calls it
too, and a rect light's specular weight takes the same f90 (`rect_light()`: F0 × t2.x + (f90 −
F0) × t2.y, where stock's F0 × t2.x + (1 − F0) × t2.y draws a grazing highlight at F0 0). Stock
takes Filament's f90 = saturate(16.5 × ΣF0), which treats an F0 under 0.02 a channel as
pre-baked specular occlusion and dims its grazing highlight: at F0 0.004 to 0.198 of full.
ExtractMeMaybe's materials carry many such F0s
([ExtractMeMaybe#188](https://github.com/smashedbanan/ExtractMeMaybe/issues/188)). The same
factor's other uses are kept: the environment map's and the ambient light's specular occlusion
(`light_probe/environment_map.wesl`, `render/pbr_ambient.wesl`). An F0 of 0 still draws no
direct highlight. Unity's deferred lights read the specular colour from an 8-bit G-buffer, so one
under half a step (0.5/255 in gamma) draws no highlight there, where here any F0 above 0 takes the
whole grazing rise.

## The rect light's range

`render/pbr_lighting.wesl`'s `rect_light()` returns no light past the light's range, beside its
back-face return, before the LUT reads and both LTC integrals. The range falloff is already 0
there, so nothing drawn changes. A cluster holds a light whose range's sphere meets its box, so
without it every fragment of a cluster at a sphere's edge paid the whole rect for nothing.

## The blend's own normal

`render/mesh.rs`'s `MeshPipeline::specialize` pushes `LOAD_PREPASS_NORMALS` only for a pipeline that
writes depth (opaque, alpha mask, alpha to coverage), as it already does `SCREEN_SPACE_AMBIENT_OCCLUSION`.
A blend (alpha, premultiplied, add, multiply) draws in no prepass, so under a `NormalPrepass`
without MSAA its texel is the normal of whatever surface is behind it, which stock reads in place of
the blend's own, normal map and all
([ExtractMeMaybe#1169](https://github.com/smashedbanan/ExtractMeMaybe/issues/1169)). A material's
`specialize` that removes the define, as `StandardMaterial`'s does for specular transmission, is
untouched.

## The environment reflectance

`StandardMaterial::environment_reflectance: Option<Vec3>`, `None` by default: per channel what
`LinearRgba::from(specular_tint).to_vec3() * reflectance` is for the direct lights, read in place
of it by the environment map, its specular and its energy-compensated diffuse, and by the ambient
light's specular. With it set, `StandardMaterialFlags::ENVIRONMENT_REFLECTANCE` (bit 21,
`STANDARD_MATERIAL_FLAGS_ENVIRONMENT_REFLECTANCE_BIT` in `render/pbr_types.wesl`) is on, and
`StandardMaterialUniform::environment_reflectance` holds it, or the uniform's own `reflectance`
without it; the WESL `StandardMaterial` keeps the same field order.

`render/pbr_fragment.wesl` multiplies it by the specular texture's `specular * 0.5` and by the
specular tint texture, where it does `reflectance`. `apply_pbr_lighting` in
`render/pbr_functions.wesl` copies `lighting_input` with the F0 it gives, so the copy keeps the
clearcoat layer and the anisotropy: the environment map reads that copy (`environment_input`, bent
for anisotropy as before), and the ambient's specular takes the F0 from it
(`environment_F0`). The direct lights keep `reflectance`.

Deferred rendering and screen-space reflections keep the material's own F0: the deferred flags
leave the bit out, and `ssr.wesl` reads `reflectance`. The clearcoat layer and the transmitted
light (the ambient at F0 0, the environment light at F0 1) are as they were. A shader that writes
its own `reflectance` into a `PbrInput` is untouched unless its material sets the field.

## The polygon offset

`StandardMaterial::polygon_offset: Vec2`, `(slope_scale, constant)`, zero by default, as a
material's `Offset` does in Unity: a surface laid on another at the same depth, such as a decal
cut into a wall's own triangles, draws over it without fighting. `specialize` sets the pipeline's
`DepthBiasState::slope_scale` to it, and adds its constant, truncated to an `i32`, to the one
`depth_bias` gives, in every pass the material draws in, shadow and prepass passes included.
Positive draws closer to the camera. It does not move the material in the transparent sort, as
`depth_bias` does in metres.

`StandardMaterialKey` grows from 64 to 128 bits to hold it: the slope scale's `f32` bits at 64,
the constant at 96. `depth_bias` goes into the key through a `u32`, as an `i32`'s sign would fill
the bits above it.

## The main pass at a smaller size

Under `MainPassResolutionOverride` the main pass draws in the top-left corner of window-size
textures, `view.main_pass_viewport`, while `view.viewport` stays the window's. Stock 0.20.1 maps
some screen positions through the window's size, so at a smaller main pass they land outside the
picture. The shader changes below read `main_pass_viewport` instead, or scale by a ratio of the
two sizes: the occlusion test by `main_pass_viewport.zw / viewport.zw`, the cluster lookup by its
inverse. A read that addresses a window-size texture in absolute texels, or adds `viewport.xy` and
divides by the window-size texture, stays on `viewport`, as changing it would scale twice. The two
Rust changes, in `transmission/node.rs` and `ssao/mod.rs`, set the transmissive pass's viewport
and size SSAO's textures and dispatch:

- `transmission/node.rs`: the transmissive pass's `steps > 0` branch sets
  `Viewport::from_viewport_and_override`, as its `steps == 0` branch already did, so transmissive
  meshes draw in the corner too.
- `transmission.wesl`: `specular_transmissive_light` maps its exit point by the main pass's size,
  so the copy is read in the corner. `fetch_transmissive_background_non_rough` clamps its colour
  read to the main pass's viewport, inset half a texel, as a native read clamps to its last texel:
  the copy holds no scene past the corner. `fetch_transmissive_background`, the rough blur, scales
  its tap offsets by the main pass's size over the window's, so the blur spans the same share of
  the picture, and clamps each tap's colour read the same way. Their depth tests stay unclamped,
  since past the corner the depth holds the clear, which a native read past the edge returns too.
- `render/view_transformations.wesl`: `frag_coord_to_uv` and `ndc_to_frag_coord` use the main
  pass's viewport, so `frag_coord_to_ndc` and every shader built on them follow.
- `render/clustered_forward.wesl`: `view_fragment_cluster_index` scales `cluster_factors.xy` from
  clusters per window pixel to clusters per main-pass pixel. The fix is in the shader because
  `prepare_lights` divides by the extracted view's viewport, which is the window's size whether
  or not the override is in place when it runs.
- `ssao/`: `mod.rs` sizes SSAO's textures and its dispatch at the main pass's size;
  `preprocess_depth.wesl`, `ssao.wesl` and `spatial_denoise.wesl` divide by it.
  `preprocess_depth.wesl`'s gather also reads the corner's last texel for a texel past the corner,
  as the clamp sampler does past a native texture's edge; that changes no stored texel, as it
  holds only at an odd size's last texel, whose every store lands past its mip's edge.
- `render/pbr_functions.wesl` and `ssr/raymarch.wesl`: contact shadows' march is sized to the main
  pass (`depth_size`), and `depth_texel_clamped` clamps to the main pass's last texel rather than
  the depth texture's.
- `render/mesh_preprocess.wesl`: the occlusion test scales a mesh's bounds into the main pass's
  corner of the window-size depth pyramid, in both phases. `PreviousViewData` holds no sizes, so
  both use this frame's: after a size change the early phase may cull wrongly for one frame, and
  the late phase retests every mesh it culled. `render/occlusion_culling.wesl` is left as it is,
  as its one caller passes it the scaled bounds. The pyramid itself (`bevy_core_pipeline`'s
  downsample) is built over the whole window-size depth, so a pyramid texel that straddles the
  corner's right or bottom edge holds the clear's far depth: a mesh whose bounds reach one is
  never culled. That costs draws, not correctness.

Every ratio of the two sizes selects exactly 1 on an axis the override leaves equal, as a GPU's
division may round x / x below 1.

Without an override `main_pass_viewport` equals `viewport`, and every change draws what stock
draws for a camera whose viewport covers its target. For a camera with a sub-viewport and no
override, three reads now follow the viewport where stock followed the whole target: contact
shadows' march size, their texel clamp (which screen-space reflections reach too, on wasm), and
the transmission colour reads' clamps, the rough blur's taps among them.

### Affected but not made correct under the override

These call a changed shared function without a fix of their own:

- Screen-space reflections (`ssr.wesl`): `frag_coord_to_ndc` and the cluster lookup. Their march
  is sized to the depth texture on every target (`depth_size`, from `textureDimensions`). On native
  targets it reads depth through samplers and never reaches `depth_texel_clamped`; on wasm it
  does, and so clamps to the main pass's last texel.
- Volumetric fog (`volumetric_fog/volumetric_fog.wesl`): `frag_coord_to_ndc` and the cluster
  lookup.
- Deferred lighting: `deferred/functions.wesl`'s `pbr_input_from_deferred_gbuffer` calls
  `frag_coord_to_ndc`, and `deferred/deferred_lighting.wesl` calls `apply_pbr_lighting`, with its
  cluster lookup and contact shadows.
- Meshlets: `meshlet/visibility_buffer_resolve.wesl`'s `resolve_vertex_output` calls
  `frag_coord_to_ndc`.
- Clustered decals (`decal/clustered.wesl`): the cluster lookup.

### Untouched

These call nothing the fork changed: order-independent transparency, whose draw and resolve (in
`bevy_core_pipeline`) address their window-size buffers through `viewport.z`.

## Backports from upstream main

Commits from bevyengine/bevy `main` after the 0.20 branch, each applied to this crate with
`git format-patch --relative=crates/bevy_pbr` and `git am`, its upstream author kept. Only
bevyengine/bevy#26473 and bevyengine/bevy#25708 needed a change for 0.20.1 (below).

- bevyengine/bevy#25869 (`59a4d89f`): `prepare_clusters_for_gpu_clustering` updates a view's
  `ViewGpuClusteringBuffers` and `ViewClusterBindings` in place, where 0.20.1 built both anew, and
  with them new GPU buffers, for every view every frame. A buffer is now made only when it has to
  grow. `ViewClusterBindings::clear` also resets its index and offset counts. In ExtractMeMaybe the
  system went from 0.1-0.27 ms to 0.05-0.08 ms a frame, and Factory's frames got 1-3% faster;
  [ExtractMeMaybe#947](https://github.com/smashedbanan/ExtractMeMaybe/issues/947) has the
  measurements.
- bevyengine/bevy#26246 (`31910415`): `PreprocessPipelines::pipelines_are_loaded` also waits for
  the bin unpacking and uniform allocation pipelines. While those were still compiling, mesh
  preprocessing read stale work items, and for a frame or two after start-up some meshes drew
  with other meshes' bindless materials.
- bevyengine/bevy#25808 (`0c6db501`): the transmission sampler is one render-world resource,
  `TransmissionSampler`, where 0.20.1 made a new sampler per view every frame.
- bevyengine/bevy#25815 (`ec535d74`, without its `bevy_sprite_render` half): material, prepass,
  shadow and wireframe specialisation queue a mesh whose `RenderMesh` is not ready yet for the next
  frame, where 0.20.1 skipped it, and it stayed undrawn until something else marked it again.
  smashedbanan/bevy_render carries the related bevyengine/bevy#25816.
- bevyengine/bevy#26335 (`35d55bd7`) and bevyengine/bevy#26473 (`ea068131`): no `pow` or `sqrt`
  of a value that rounding can push just past its range any more, which gave NaN pixels at grazing
  view angles that bloom then spreads into white flashes. #26335 caps NdotV, NdotL and VdotH at 1
  (forward, deferred and SSR), where 0.20.1 only floored them, and the Schlick Fresnel saturates
  1 − VdotH; #26473 has the Fresnel take `pow5`, which takes a negative, and keeps the normal map's
  reconstructed z, the cluster raster's light direction, the atmosphere's phase lookup and a rect
  light's LUT lookups off negative roots. #26473's import line in `render/pbr_lighting.wesl` and
  its two `rect_light()` LUT lookups were applied by hand, as their context differs here; its
  `bevy_render::maths::pow5` is in smashedbanan/bevy_render.
- bevyengine/bevy#25708 (`a4caf9f0`, as its 0.20 backport bevyengine/bevy#27126 has it, not merged
  upstream yet): `refresh_mesh_sort_keys` moves a retained `Transparent3d` or `Transmissive3d`
  item's sort centre when its mesh moves. 0.20.1 set it only when the item was queued, so a blended
  mesh that moved in view kept sorting from where it was queued. bevyengine/bevy#26371, an earlier
  fix, is not taken: it specialises every moving mesh again every frame. The other half,
  `DirtySortKeys` and `SortedRenderPhase::get_main_mut`, is in smashedbanan/bevy_render, with the
  `impl_atomic_pod` line from bevyengine/bevy#26020 that the backport's trailing commas in
  `render/mesh.rs` need to build. The backport differs from `main` in those commas and in its
  imports. Its `bevy_sprite_render` half is not taken. One change
  of ours on top, marked `emm:`: `collect_meshes_for_gpu_building` lists the moved meshes from the
  queues extraction already filled, where upstream scans every mesh for them each frame. Only
  without GPU mesh uniform building does upstream's scan still run.
- bevyengine/bevy#26095 (`9f671713`, its `bevy_pbr` half): `prepare_preprocess_bind_groups`
  clears `BinUnpackingBindGroups` and `UniformAllocationBindGroups` before it fills them. 0.20.1
  never removed an entry, so every shadow view of a light that went kept its GPU buffers, and wgpu's
  per-pass trackers grew with them: Streets fell from 63 to 50 FPS over four rounds of one route as
  ExtractMeMaybe's lamps baked their shadows, and holds 63 with this. smashedbanan/bevy_render
  has the other half: `clear_scene_unpacking_buffers` drops the jobs of views no longer prepared.
