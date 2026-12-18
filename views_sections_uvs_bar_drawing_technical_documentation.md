# Internal Technical Documentation: Views & Sections (UVS) Bar Drawing

This documentation covers the changes across `click_interactor_4.py`, `freeform_interactor_4.py`, and `bar_placement_3.py` that enable Freeform bar drawing (both straight segments and arcs) inside Allplan Views & Sections (UVS) viewports while keeping generated placements aligned with the 3D model element.

---

## 1. Problem & Solution Summary

When drawing Freeform bars inside a UVS section view, Allplan's `GetInputPoint` returns coordinates in **2D drawing-sheet space** rather than 3D model world space. Passing those sheet-space points directly to `BarBuilder` placed bars on the wrong plane, at the wrong scale, with unverified concrete-cover sides, or outside the element's thickness.

The fix introduces a three-stage pipeline anchored on `uvs_matrix` (convention: **world → UVS sheet**, inverted to **UVS sheet → world** via `Matrix3D.Reverse()`):

1. **UVS hit capture on click:** On every mouse click, `ClickInteractor` queries `FaceSelectService.SelectPolyhedronFaceInUVS`, filters out 2D/annotation elements, picks the highest-quality front-most 3D face hit, and collects the element's 3D bounds/vertices.
2. **Metadata propagation:** `FreeformInteractor` resets UVS metadata at the start of a new bar path, persists the latest hit metadata onto `state.path`, and buffers surface points/normals across multi-click arc inputs.
3. **3D reconstruction, orientation & clamping:** `BarBuilder` projects the sheet-space frame back onto the 3D face plane using the inverted `uvs_matrix`, scales local 2D coordinates, auto-flips cover orientation if the left-side offset points outside the face, resolves the inward placement vector, and clamps bar spread/region spacings to the element thickness.

---

## 2. Module-by-Module Reference

### A. `click_interactor_4.py` — UVS Face Hit Capture

`ClickInteractor` executes UVS lookups **only on clicks** (not on mouse-move hover) inside `process_mouse_msg` to keep hover previews responsive while capturing full 3D face context whenever the user places a point.

| Symbol | Role | Key Parameters & Behavior |
|---|---|---|
| `_NON_MODEL_TYPES` | Type-UUID exclusion set | Filters out 17 non-solid types (`UnifiedSection_TypeUUID`, `UVSLabeling_TypeUUID`, `AssociativeViewDimensions_TypeUUID`, `BarPlacement_TypeUUID`, `BarPlacementVariable_TypeUUID`, `BarShape_TypeUUID`, `MeshPlacement_TypeUUID`, `Text_TypeUUID`, `DimensionLine_TypeUUID`, `Line2D_TypeUUID`, `Circle2D_TypeUUID`, `Arc2D_TypeUUID`, `Polygon2D_TypeUUID`, `Spline2D_TypeUUID`, `Hatching_TypeUUID`, `Pattern_TypeUUID`, `Fill_TypeUUID`). |
| `_get_face_select_service()` | API lookup | Resolves `FaceSelectService` from `AllplanIFW` or `AllplanBaseEle`, verifying `SelectPolyhedronFaceInUVS` exists. |
| `_invert_matrix(matrix)` | Matrix inversion | Copies `AllplanGeo.Matrix3D` and calls `inv.Reverse()`; returns `None` if `matrix` is `None` or singular. |
| `_transform_point3d(point, matrix)` | Safe point transform | Runs `AllplanGeo.Transform(point, matrix)`, falling back to copying `Point3D` and applying `pt *= matrix`. |
| `_extract_minmax_tuple(res)` | Bounds unwrapper | Accepts `MinMax3D` or `(err, MinMax3D)` tuples/lists checking `Min`/`MinPoint` and `Max`/`MaxPoint`; returns `((min_x, min_y, min_z), (max_x, max_y, max_z))`. |
| `_extract_geometry_vertices(geo)` | Vertex extraction | Recursively extracts 3D vertex tuples via `GetVertices()` or `GetPoints()` from `Polyhedron3D`, `BRep3D`, `Polygon3D`, or nested sequences. |
| `_get_element_geometry_data(doc, element)` | Element extent lookup | Calls `GetModelGeometry` and `GetGeometry` first (deriving bounds from vertices or `AllplanGeo.GetMinMax`). Falls back to four `AllplanBaseEle.GetElementMinMax` overloads: `(list)`, `(doc, list)`, `(doc, element)`, `(element)`. |
| `_is_valid_polygon(face_polygon)` | Face polygon guard | Converts to `AllplanGeo.Polygon3D` if needed and requires at least 3 vertices from `polygon_points(poly)`. |
| `read_view_ray(coord_input, view_point)` | View-ray helper | Calls `ViewToWorldRay` (Allplan 2025+), falling back to `ViewToWorld(view_point, 0.0)` and `ViewToWorld(view_point, 1000.0)`. Returns `(origin, unit_dir)` or `None` if direction length is less than `1e-9`. Prints the selected method once via `_ray_method_printed`. |
| `_candidate_uvs_elements(...)` | Candidate discovery | Deduplicates by `str(adapter.GetElementUUID())` (or `id(adapter)`), skipping null and `_NON_MODEL_TYPES` adapters. Returns `(direct, others)` where `direct` comes from `coord_input.SelectElement(mouse_msg, pnt, msg_info, True, True, True)` and `others` comes from `AllplanBaseEle.ElementsSelectService.SelectAllElements(input_document)`. |
| `_evaluate_uvs_hit(...)` | Single-element hit scoring | Calls `face_service.SelectPolyhedronFaceInUVS(element, pt2d, False, view_projection, input_document)` returning `(is_selected, face_polygon, intersection, uvs_matrix)`. Extracts `surface_normal` from `intersection.FaceNv` when vector length exceeds `1e-6`, reads `intersection.IntersectionPoint` (or back-projects `view_point` via `_invert_matrix(uvs_matrix)` if missing), computes sheet-space `depth_z`, and scores `(1 if (surface_normal is not None or has_poly) else 0, depth_z)`. |
| `get_original_surface_point(...)` | Best-hit selector | Evaluates `direct` candidates first and returns the first valid hit immediately. Otherwise evaluates all `others`, sorts descending by `quality`, and returns the top `(surface_point, surface_normal, face_polygon, uvs_matrix, bounds, vertices)` tuple. |
| `process_mouse_msg(...)` | Event loop integration | On move: updates `view_ray` and invokes `on_move(point)`. On click (`not IsMouseMove`): calls `get_original_surface_point`, preserves prior non-`None` `uvs_matrix`, `face_polygon`, `element_bounds`, and non-empty `element_vertices`, **overwrites** `surface_point` and `surface_normal` with the current click result, logs debug output, and calls `on_click(point)`. |

**Matrix direction & attributes initialized on `ClickInteractor`:** `view_ray`, `surface_point`, `surface_normal`, `face_polygon`, `uvs_matrix`, `element_bounds`, and `element_vertices` are created in `__init__` and cleared in `start_input`.

---

### B. `freeform_interactor_4.py` — Path Sync & Multi-Click Arc State

`FreeformInteractor` subclasses `ClickInteractor` and bridges per-click UVS metadata to `self.path` (`FreeformPath`) without losing surface context during multi-click arc placement.

| Method | Responsibility | Exact Parameters & Edge Cases |
|---|---|---|
| `__init__(path, show_preview, on_change, prompt, segment_type)` | State binding | Aliases `self.surface_points = self.path.surface_points` and `self.surface_normals = self.path.surface_normals`, and adds `self.pending_surface_point = None` and `self.pending_surface_normal = None` for arc end-point buffering. |
| `on_move(point)` | Coplanar preview | Calls `update_prompt()`, fetches `normal = self.path.plane_normal()`, and when `normal` and `self.path.start` are set, projects cursor through `_target_in_plane(cursor, self.path.start, normal, self.view_ray)`. Stores `self.path.cursor` and `self.path.cursor_ray`. |
| `on_leave()` | Cleanup | Resets `self.path.cursor = None` and `self.path.cursor_ray = None`. |
| `on_click(point)` — Reset & sync | UVS state lifecycle | When `path.count == 0`, clears `path.uvs_matrix`, `path.uvs_face_polygon`, `path.uvs_element_bounds` to `None` and `path.uvs_element_vertices` to `[]`. Then copies any non-`None` (`uvs_matrix`, `face_polygon`, `element_bounds`) or non-empty (`element_vertices`) field from `self` onto `path`. Converts `self.surface_point` to a tuple (or `None`). |
| `on_click(point)` — Start point | First click (`path.count == 0`) | Calls `path.add(point)`, appends `surface_point` and `self.surface_normal`, and initializes `path.cursor = (point[0] + 10.0, point[1], point[2])` if `cursor` is `None` or closer than `MIN_POINT_DISTANCE`. |
| `on_click(point)` — Mode & plane guard | Line switch & coplanarity | Switching to a line (`not is_arc`) clears `path.pending_mid`, calls `path.clear_arc_direction()`, and resets both `pending_surface_*` buffers. Skips the `path.is_outside_plane(point)` check only when `second_arc_click = is_arc and path.pending_mid is not None`; otherwise shows `LocalizedMessages.get_message(MessageIDs.NOT_COPLANAR)`. |
| `on_click(point)` — Arc clicks | 2-click or 3-click arc commit | Click 1 (`pending_mid is None`) checks `MIN_POINT_DISTANCE`, stores `pending_mid` plus `pending_surface_point` and `pending_surface_normal`, and updates prompt. If first segment is an arc and `path.needs_direction()`, records plane via `path.set_arc_direction(point)` (error: `TEXT_DIRECTION_ON_LINE`). On the final arc click, calls `path.arc_to(end_point, point)` and `path.add_arc2(end_point, arc)`, appending the buffered `pending_surface_*` values (not the direction/through-point click's surface data) before resetting pending fields (error: `TEXT_ARC_ON_LINE`). |

---

### C. `bar_placement_3.py` — 3D Frame Reconstruction, Scaling & Clamping

`Outline` carries three UVS-related fields alongside the existing frame/flip fields: `inward_sign=1.0`, `beam_depth=None`, and `is_surface_mapped=False`.

| Method | Role | Formula / Logic Applied |
|---|---|---|
| `_flatten_local_points(local)` | Geometry flattener | Extracts 2D `(x, y)` coordinates from both plain points and nested arc tuples so bounding-box helpers (`outline_center`, `_outline_points_and_side`) handle arcs uniformly. |
| `_scale_local_points(local, scale)` | Scale correction | Scales 2D local coordinates (including nested arc tuples) by `scale`; returns `local` unchanged when `abs(scale - 1.0)` is at most `1e-4`. |
| `_project_sheet_point_to_face(sheet_pt, inv_uvs, face_point, face_normal)` | Ray-plane intersection | Forms a sheet-normal segment from `(x, y, z)` to `(x, y, z + 100.0)`, transforms both endpoints by `inv_uvs`, and intersects with `(face_point, face_normal)`. Returns `ray_o` if `abs(dot(ray_d, face_normal))` is less than `1e-9`. |
| `_resolve_inward_direction_and_depth(...)` | Placement vector & depth | Computes `z_axis = unit(cross(target_u, target_v))` and resolves `inward_sign` (`+1.0` or `-1.0`) in strict priority order (see Section 3). Projects all `uvs_element_vertices` (or the 8 corners of `uvs_element_bounds`) along `z_axis * inward_sign` and sets `beam_depth = max(projections)`, discarding values at or below `1.0` mm as `None`. |
| `_freeform_target_frame(state, source_frame)` | Primary UVS→3D frame mapping | Returns `(Frame, is_surface_mapped, inward_sign, beam_depth, scale)`. Resolves `face_point` and `face_normal` from `surface_points`/`surface_normals` (falling back to `uvs_face_polygon`). **Primary path (`uvs_matrix` present):** inverts `uvs_matrix`, computes `view_outward_dir` by transforming `(0, 0, 0)` → `(0, 0, 100)`, projects `o_src`, `o_src + source_frame.u * 100.0`, and `o_src + source_frame.v * 100.0` onto the 3D face plane, sets `scale = length(u_3d - o_3d) / 100.0` (fallback `1.0` if at most `1e-6`), and orthonormalizes `target_u` and `target_v`. **Fallback path (`uvs_matrix` absent):** maps using two non-null `surface_points` entries, rotating `target_u` by `-atan2(y, x)` and shifting `origin_0` back to `source_points[0]` with `scale = 1.0`. |
| `_cover_points_outside_face(state, frame, local)` | Automatic cover-side check | Active only when `state.mode == FREEFORM`, `len(local)` is at least 2, and `uvs_face_polygon` exists. Projects `uvs_face_polygon` into `frame` 2D space, computes face centroid `(fx, fy)`, and sums `dot(left_normal, face_centroid - edge_midpoint)` over every straight segment and arc sub-edge (`prev → mid_pt`, `mid_pt → end_pt`), skipping sub-edges shorter than `1e-6`. Returns `True` when `inward_score` is less than `-1e-3`. |
| `_make_outline(...)` | Guarded outline builder | In `FREEFORM` mode with `use_surface_frame=True`, calls `_freeform_target_frame`. **Hard guard:** returns `None` if `state.path.uvs_matrix` is set yet `is_surface_mapped` is `False` (prevents placing unmapped sheet coordinates into the 3D model). Computes `local` in `source_frame`, applies `_scale_local_points`, flips `base_flip_cover` if `_cover_points_outside_face` returns `True`, combines user flip toggles, and applies typed segment-length overrides. |
| `_axes(outline)` / `_placement_direction_sign(outline)` | Transform & direction | Offsets origin along `z_axis = unit(cross(u, v))` by `PLANE_OFFSET * outline.inward_sign`. Placement sign is `-outline.inward_sign` when `outline.flip_direction` is `True`, else `outline.inward_sign`. |
| `_make_bar(state, outline)` | Single linear placement | Applies `cover_z = cover * direction_sign` when `outline.is_surface_mapped` (with `concrete_cover_left=0`, `concrete_cover_right=0`). When `beam_depth` is set, `flip_direction` is `False`, and `count` exceeds 1, clamps `abs(spread)` to `max(0.0, beam_depth - 2.0 * cover)`. Transforms via `_face_transformation(outline)`. |
| `_make_region_placements(...)` | Variable region placement | Flattens `(offset, pieces, spacing)` into `first_offset` and `all_spacings`. When `is_surface_mapped` and `not flip_direction`, enforces `first_offset = max(first_offset, cover)`. If `beam_depth` is set, `max_end = beam_depth - cover` exceeds `cover`, `first_offset + sum(all_spacings)` exceeds `max_end`, and `total_span` exceeds `1e-6`, scales all spacings by `max(0.0, (max_end - first_offset) / total_span)`. Creates `BarPlacementVariable`, transforms it, sets `Color = 6`, `ColorByLayer = False`, `DeliveryMode`, `LayerFactor`, and `ComponentFactor`, and highlights the selected region. |
| `has_arc(state)` | Arc shape flag | Returns `True` when `state.mode != OFFSET` and any piece has `mid is not None` or `pending_mid is not None`; passed to `shape_tools.create_shape(..., has_arc_segments=...)`. |

---

## 3. Decision Priority & Threshold Reference

### `inward_sign` Resolution Priority (Top Wins)
1. **`view_outward_dir`** (UVS Z-axis mapped via `inv_uvs`): `-1.0` if `dot(z_axis, view_outward_dir)` exceeds `1e-6`, else `1.0` — a visible section face points toward the camera, so pointing into the element opposes the camera outward vector.
2. **`outward_face_normal`** (from `surface_normals`): `-1.0` if `dot(z_axis, outward_face_normal)` exceeds `1e-6`, else `1.0`.
3. **Centroid of `uvs_element_vertices`**: `-1.0` if `dot(z_axis, center - origin)` is less than `-1e-6`, else `1.0`.
4. **Center of `uvs_element_bounds`**: Same dot-product sign check.
5. **Default**: `1.0`.

### Key Constants & Thresholds
| Threshold / Value | Location | Purpose |
|---|---|---|
| `1e-6` | `click_interactor_4.py` (`_evaluate_uvs_hit`) | Minimum `FaceNv` normal magnitude to treat face normal as valid. |
| `(has_normal_or_poly, depth_z)` | `click_interactor_4.py` (`_evaluate_uvs_hit`) | Hit ranking tuple: valid normal/polygon beats empty hit, then highest sheet-space Z (closest face) wins. |
| `1e-9` | `click_interactor_4.py` (`read_view_ray`), `bar_placement_3.py` (`_project_sheet_point_to_face`) | Near-zero direction / ray-parallel denominator guard. |
| `100.0` mm | `bar_placement_3.py` (`_project_sheet_point_to_face`, `_freeform_target_frame`) | Baseline probe length for sheet-normal ray and U/V frame scale calculation. |
| `1e-4` | `bar_placement_3.py` (`_scale_local_points`) | Tolerance below which `scale` is treated as `1.0` (skips rescaling). |
| `-1e-3` | `bar_placement_3.py` (`_cover_points_outside_face`) | Score cutoff triggering automatic `base_flip_cover` inversion. |
| `1.0` mm | `bar_placement_3.py` (`_resolve_inward_direction_and_depth`) | Minimum valid `beam_depth`; smaller values become `None` (no clamping). |
| `10.0` mm | `freeform_interactor_4.py` (`on_click`) | Initial preview offset along X when cursor is absent or closer than `MIN_POINT_DISTANCE` on click 1. |

---

## 4. Merge Review Checklist & Notes

Before merging, reviewers should verify or clean up the following items visible in these three files:

* **Confirm `FreeformPath` initialization:** `freeform_interactor_4.py` and `bar_placement_3.py` read/write `path.uvs_matrix`, `path.uvs_face_polygon`, `path.uvs_element_bounds`, and `path.uvs_element_vertices` dynamically on `state.path`; verify these fields are initialized/cleared consistently in `freeform.py` (`clear()` / `__init__`) so stale state cannot leak across restarts.
* **Debug `print` statements in click path:** `ClickInteractor.process_mouse_msg` prints `[ORIGINAL SURFACE POINT]`, `Input point:`, and `Surface point:` on every click, and `read_view_ray` prints the detected method once — consider gating or removing before release.
* **Performance & highlight flag in `_candidate_uvs_elements`:** If the direct click misses, `ElementsSelectService.SelectAllElements(input_document)` iterates every model element in the document and calls `SelectPolyhedronFaceInUVS`, and `SelectElement` passes `True` for its highlight parameter; monitor latency and highlight flicker on large section models.
* **Cover/surface asymmetry on missed clicks:** In `ClickInteractor.process_mouse_msg`, `surface_point` and `surface_normal` are overwritten unconditionally (becoming `None` on a miss), while `uvs_matrix`, `face_polygon`, `element_bounds`, and `element_vertices` retain their previous non-`None` values — confirm this matches expected behavior when clicking slightly outside a beam face.
* **Outward `flip_direction` clamping behavior:** Depth clamping in `_make_bar` and `_make_region_placements` intentionally runs only when `not outline.flip_direction`; when the user flips placement direction outward, `cover_z` still offsets by `cover * direction_sign` in `_make_bar` — double-check whether outward flip should retain that `cover_z` offset.
* **Unused / legacy artifacts in `bar_placement_3.py`:** `EDGE_FLIP_HOOKS` is imported from `.config` without being referenced, and `measure_segments1` remains alongside `measure_segments`; safe to remove in a follow-up cleanup if no external caller uses `measure_segments1`.
* **Color hardcoding in `_make_region_placements`:** `common.Color = 6` and `common.ColorByLayer = False` are set directly before `ElementHighlighter.color_preview` overrides color for the selected region index.