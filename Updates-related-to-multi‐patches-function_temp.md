# Multi-Patch Growth Functions

This page documents two added growth-field options for the bilayer growth simulation:

```bash
-growth_type multi_parallel_lines
-growth_type multi_zigzag
```

Both functions allow multiple local growth patches to be defined through an external JSON file. This is useful when the target panel contains several separated or locally oriented textured regions instead of one global growth pattern.

The general command-line structure is:

```bash
./shell \
  -sim bilayer_growth \
  -case custom \
  -geometry rectangle \
  -growth_type <multi_growth_type> \
  -patch_file <patch_file.json> \
  -lx 0.025 \
  -ly 0.025 \
  -res 0.01 \
  -h_total 0.0005 \
  -nsteps 1 \
  -tol 1e-12
```

In the current convention, `lx` and `ly` define the **half lengths** of the panel in meters. Therefore, for a centered `50 mm × 50 mm` panel:

```bash
-lx 0.025
-ly 0.025
```

The panel domain is then approximately:

```text
x = -25 mm to 25 mm
y = -25 mm to 25 mm
```

The patch geometry and pattern parameters in the JSON file are given in millimeters.

---

## 1. Added Dependency

The JSON input is parsed using `nlohmann/json`. The CMake file should include the JSON dependency, for example:

```cmake
FetchContent_Declare(
  nlohmann_json
  GIT_REPOSITORY https://github.com/nlohmann/json.git
  GIT_TAG v3.11.3
)
FetchContent_MakeAvailable(nlohmann_json)

target_link_libraries(shell PUBLIC nlohmann_json::nlohmann_json)
```

---

## 2. Shared Patch Region Definition

Both `multi_parallel_lines` and `multi_zigzag` use an external JSON file with a list of patches. Each patch is defined by four corner points in the global panel coordinate system.

For a full `50 mm × 50 mm` centered panel, a full-panel patch is:

```json
"corners_mm": [
  [-25.0, -25.0],
  [ 25.0, -25.0],
  [ 25.0,  25.0],
  [-25.0,  25.0]
]
```

The recommended corner order is counterclockwise:

```text
P3 ---- P2
|       |
|       |
P0 ---- P1
```

where:

```text
P0 -> P1 defines the patch width direction
P1 -> P2 defines the patch height direction
```

For `multi_parallel_lines`, the patch can be a convex quadrilateral, including rectangles, rotated rectangles, parallelograms, and trapezoids.

For `multi_zigzag`, the first version only supports rectangular patches. If a patch is not rectangular, the code will stop with an error.

---

## 3. `multi_parallel_lines`

### 3.1 Purpose

`multi_parallel_lines` defines multiple patch-clipped parallel-line growth regions. Each patch has its own:

```text
patch shape
line angle
line width
line spacing
line offset
top and bottom exx / eyy growth values
```

This is useful for defining multiple local regions with different line directions or different equivalent eigenstrain values.

---

### 3.2 Command

Example command for a centered `50 mm × 50 mm` panel:

```bash
time ./shell \
  -sim bilayer_growth \
  -case custom \
  -geometry rectangle \
  -growth_type multi_parallel_lines \
  -patch_file patches_multi_parallel_lines_example.json \
  -lx 0.025 \
  -ly 0.025 \
  -res 0.01 \
  -h_total 0.0005 \
  -nsteps 1 \
  -tol 1e-12
```

---

### 3.3 JSON Example

```json
{
  "units": "mm",
  "growth_type": "multi_parallel_lines",
  "combine_mode": "sum",
  "patches": [
    {
      "name": "P1_rect_0deg",
      "enabled": true,

      "corners_mm": [
        [-25.0, -25.0],
        [  0.0, -25.0],
        [  0.0,  25.0],
        [-25.0,  25.0]
      ],

      "growth_angle_deg": 0.0,
      "parline_width_mm": 0.5,
      "parline_spacing_mm": 1.0,
      "parline_offset_mm": 0.0,

      "exx_top": 0.001,
      "exx_bot": -0.001,
      "eyy_top": 0.0,
      "eyy_bot": 0.0
    },

    {
      "name": "P2_trapezoid_45deg",
      "enabled": true,

      "corners_mm": [
        [  5.0, -20.0],
        [ 25.0, -15.0],
        [ 22.0,  20.0],
        [  2.0,  18.0]
      ],

      "growth_angle_deg": 45.0,
      "parline_width_mm": 0.5,
      "parline_spacing_mm": 1.0,
      "parline_offset_mm": 0.0,

      "exx_top": 0.001,
      "exx_bot": -0.001,
      "eyy_top": 0.0,
      "eyy_bot": 0.0
    }
  ]
}
```

---

### 3.4 Parameter Description

| Parameter | Description |
|---|---|
| `units` | Currently expected to be `"mm"` for patch geometry and pattern dimensions. |
| `growth_type` | Should be `"multi_parallel_lines"` for this function. |
| `combine_mode` | Defines how overlapping patches are handled. Supported options include `"sum"`, `"override"`, and `"error_on_overlap"`. |
| `patches` | List of patch definitions. |
| `name` | Patch name used in diagnostic output. |
| `enabled` | If `false`, the patch is skipped. |
| `corners_mm` | Four patch corner coordinates in millimeters. Convex quadrilaterals are supported. |
| `growth_angle_deg` | Direction angle of the parallel lines in global coordinates. |
| `parline_width_mm` | Width of each active line band. |
| `parline_spacing_mm` | Center-to-center spacing between neighboring line bands. |
| `parline_offset_mm` | Offset of the periodic line pattern. |
| `exx_top` | Top-layer growth/eigenstrain component in direction 1. |
| `exx_bot` | Bottom-layer growth/eigenstrain component in direction 1. |
| `eyy_top` | Top-layer growth/eigenstrain component in direction 2. |
| `eyy_bot` | Bottom-layer growth/eigenstrain component in direction 2. |

---

### 3.5 Notes on Overlap

During debugging, the recommended first choice is:

```json
"combine_mode": "error_on_overlap"
```

This will stop the simulation if a face belongs to more than one active patch.

For production runs where overlapping patches are intentional, use:

```json
"combine_mode": "sum"
```

For design-zone behavior where later patches should overwrite earlier patches, use:

```json
"combine_mode": "override"
```

In practice, it is recommended to avoid unintended overlap between patches, especially if different patches use different growth angles.

---

## 4. `multi_zigzag`

### 4.1 Purpose

`multi_zigzag` defines multiple rectangular zigzag growth regions. Compared with the original single zigzag case, this function allows several separated rectangular regions to be textured with zigzag-like growth fields.

The first version intentionally uses a conservative design:

```text
rectangular patches only
zigzag direction follows the rectangle direction
Lv is automatically set from patch height
N_total can be automatically calculated to cover the patch width
```

This avoids ambiguous behavior for skewed or trapezoidal zigzag regions.

---

### 4.2 Command

Example command for a centered `50 mm × 50 mm` panel:

```bash
time ./shell \
  -sim bilayer_growth \
  -case custom \
  -geometry rectangle \
  -growth_type multi_zigzag \
  -patch_file patches_multi_zigzag_example.json \
  -lx 0.025 \
  -ly 0.025 \
  -res 0.01 \
  -h_total 0.0005 \
  -nsteps 1 \
  -tol 1e-12
```

---

### 4.3 JSON Example

```json
{
  "units": "mm",
  "growth_type": "multi_zigzag",
  "combine_mode": "error_on_overlap",
  "patches": [
    {
      "name": "Z1_left_rect",
      "enabled": true,

      "corners_mm": [
        [-25.0, -25.0],
        [  0.0, -25.0],
        [  0.0,  25.0],
        [-25.0,  25.0]
      ],

      "zigzag_coverage_mode": "cover_patch",
      "zigzag_lv_mode": "auto_patch_height",
      "zigzag_N_mode": "auto_cover_width",
      "zigzag_rotation_mode": "auto_patch_angle",

      "zigzag_alpha_deg": 15.0,
      "zigzag_w_mm": 2.0,
      "zigzag_N_min": 4,
      "zigzag_N_max": 200,

      "growth_top": 0.001,
      "growth_bot": -0.001,
      "ortho_coeff": 0.0
    },

    {
      "name": "Z2_right_rect",
      "enabled": true,

      "corners_mm": [
        [  0.0, -25.0],
        [ 25.0, -25.0],
        [ 25.0,  25.0],
        [  0.0,  25.0]
      ],

      "zigzag_coverage_mode": "cover_patch",
      "zigzag_lv_mode": "auto_patch_height",
      "zigzag_N_mode": "auto_cover_width",
      "zigzag_rotation_mode": "auto_patch_angle",

      "zigzag_alpha_deg": 15.0,
      "zigzag_w_mm": 2.0,
      "zigzag_N_min": 4,
      "zigzag_N_max": 200,

      "growth_top": 0.001,
      "growth_bot": -0.001,
      "ortho_coeff": 0.0
    }
  ]
}
```

---

### 4.4 Zigzag Direction Convention

For `multi_zigzag`, the rectangle corner order controls the zigzag direction:

```text
P3 ---- P2
|       |
|       |  Lv direction
P0 ---- P1
```

where:

```text
P0 -> P1 = zigzag horizontal/span direction
P1 -> P2 = Lv direction
```

For a full centered panel with `Lv` along global `y`:

```json
"corners_mm": [
  [-25.0, -25.0],
  [ 25.0, -25.0],
  [ 25.0,  25.0],
  [-25.0,  25.0]
]
```

For a patch rotated by a prescribed angle, define the four rectangle corners in that rotated orientation and keep:

```json
"zigzag_rotation_mode": "auto_patch_angle"
```

This is the recommended approach. The zigzag direction will follow the rectangle orientation.

Manual rotation is not recommended for normal use because the zigzag path may exceed or not fully cover the intended patch box.

---

### 4.5 Parameter Description

| Parameter | Description |
|---|---|
| `units` | Currently expected to be `"mm"`. |
| `growth_type` | Should be `"multi_zigzag"` for this function. |
| `combine_mode` | Recommended as `"error_on_overlap"` for debugging. `"sum"` and `"override"` may also be used if implemented in the local version. |
| `patches` | List of zigzag patch definitions. |
| `name` | Patch name used in diagnostic output. |
| `enabled` | If `false`, the patch is skipped. |
| `corners_mm` | Four rectangle corner coordinates in millimeters. Only rectangular patches are supported in this version. |
| `zigzag_coverage_mode` | Recommended value: `"cover_patch"`. |
| `zigzag_lv_mode` | Recommended value: `"auto_patch_height"`. This sets `Lv_mm` from the rectangle height. |
| `zigzag_N_mode` | Recommended value: `"auto_cover_width"`. This automatically chooses an even `N_total` to cover the rectangle width. |
| `zigzag_rotation_mode` | Recommended value: `"auto_patch_angle"`. The zigzag follows the rectangle orientation. |
| `zigzag_alpha_deg` | Zigzag angle in degrees. Larger values increase the horizontal span per segment. |
| `zigzag_w_mm` | Zigzag strip width. |
| `zigzag_N_min` | Minimum allowed `N_total`. |
| `zigzag_N_max` | Maximum allowed `N_total`. Used to prevent accidental huge patterns. |
| `growth_top` | Top-layer scalar growth/eigenstrain value. |
| `growth_bot` | Bottom-layer scalar growth/eigenstrain value. |
| `ortho_coeff` | Orthotropy coefficient used to split scalar growth into direction 1 and direction 2. |

---

### 4.6 Automatic `N_total` Calculation

For `cover_patch` mode, the code estimates the required number of zigzag segments from the patch width.

The approximate horizontal span is:

```text
span_x ≈ (N_total - 2) * Lv_mm * tan(alpha)
```

To cover a patch with width `patch_width`, the required number is estimated as:

```text
N_total >= (patch_width - zigzag_w_mm) / (Lv_mm * tan(alpha)) + 2
```

The code then chooses the next even integer satisfying this condition.

If the required value is larger than `zigzag_N_max`, the code stops and reports an error. In that case, consider one of the following:

```text
increase zigzag_alpha_deg
increase patch height
reduce patch width
increase zigzag_N_max
```

If `zigzag_alpha_deg` is too small, the horizontal span becomes too small, and the code will also stop with an error.

---

## 5. Summary

Use `multi_parallel_lines` when:

```text
the patch can be a rectangle, rotated rectangle, parallelogram, trapezoid, or other convex quadrilateral
the pattern is a periodic parallel-line field
each patch needs its own line direction or equivalent exx/eyy values
```

Use `multi_zigzag` when:

```text
the patch is rectangular
the zigzag should fully or nearly fully cover the rectangle
the zigzag direction should follow the rectangle direction
automatic Lv and automatic even N_total are desired
```