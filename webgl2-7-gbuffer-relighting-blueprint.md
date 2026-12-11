# 2.5D Screen-Space Relighting & Atmosphere Engine (7-Map G-Buffer + WebGL2)

> **Reverse-Engineered Reference Blueprint**
> - **Source:** [`@imtsh.search`](https://www.instagram.com/reel/DgxBN0jBahn/?avpt=NTc4MTIwNjQ2YQ==) (`@googlegemini`)
> - **Caption:** *"This is not 3D. One 2D image -> 7 aligned G-buffer maps from Nano Banana 3 -> live WebGL2."*
> - **Observed Demo Preset:** `forest-motion` | **Engine UI:** `Atmosphere Rig` (`IMTSH.SEARCH`)

---

## Executive Summary

The system creates interactive 3D-like dynamic relighting, cast shadows, depth parallax, rain, volumetric fog, foliage sway, and rack-focus depth of field from **a single 2D photograph or illustration** without meshes, geometry reconstruction, or path tracing.

The pipeline splits into two decoupled stages:
1. **Offline Decomposition (Nano Banana / Gemini Image-to-Image):** A single 2D base image is decomposed into **7 pixel-aligned G-buffer maps** (`ALB`, `DEP`, `NRM`, `RGH`, `MTL`, `GLW`, `MOT`) sharing identical pixel coordinates and framing.
2. **Real-Time Rendering (WebGL2 Multi-Pass Pipeline):** All 7 maps are bound simultaneously and shaded in screen space using Cook-Torrance GGX PBR, depth-raymarched shadows, depth-based parallax occlusion, procedural rain/fog/god-rays, HDR bloom, and depth-aware rack DoF.

---

## 1. The 7 Aligned G-Buffer Maps Specification

All 7 textures must share **exact pixel dimensions** ($W \times H$) and identical camera framing. Observed thumbnails in the bottom-right dock appear in this exact left-to-right order:

| # | Code | Name | Format / Space | Value Encoding & Observed Visual Convention |
|---|---|---|---|---|
| 1 | `ALB` | **Albedo** | RGB (sRGB) | Pure diffuse surface color with baked shadows, specular highlights, and ambient occlusion removed ("delit"). |
| 2 | `DEP` | **Depth** | Grayscale (Linear) | Normalized camera-space depth. **White (`1.0`) = near camera** (foreground plants, table, orb); **Black (`0.0`) = far** (back window, exterior forest). |
| 3 | `NRM` | **Normal** | RGB (Linear) | Tangent/view-space surface normals packed as `rgb = n * 0.5 + 0.5`. Observed: floor `+Y` green, back wall `+Z` blue-lavender (`~128,128,255`), side walls red/cyan. |
| 4 | `RGH` | **Roughness** | Grayscale (Linear) | Microfacet roughness. **Black (`0.0`) = mirror/glossy** (glass panes, wet surfaces); **White (`1.0`) = matte** (plaster walls, fabric, raw wood). |
| 5 | `MTL` | **Metalness** | Grayscale (Linear) | Conductor mask. **Black (`0.0`) = dielectric**, **White (`1.0`) = metal** (sparse white mask on window mullions, hardware, lamp frame). |
| 6 | `GLW` | **Glow / Emissive** | RGB (sRGB/Linear) | Emissive light sources isolated on pure `#000000` black (observed: hanging paper lantern orb + small tent floor lantern). Drives additive emission + HDR Bloom. |
| 7 | `MOT` | **Motion Mask** | Grayscale (Linear) | Wind animation weight. **White (`1.0`) = movable foliage/vines/trees**; **Black (`0.0`) = rigid architecture, furniture, tent, floor**. |

### Drag-and-Drop & WebGL2 Texture Upload Rules
- **Filename auto-matching (`Drop 7 maps`):** Match case-insensitively on substrings:
  - `alb` / `albedo` / `color` / `basecolor` $\rightarrow$ `ALB`
  - `dep` / `depth` / `z` $\rightarrow$ `DEP`
  - `nrm` / `norm` / `normal` $\rightarrow$ `NRM`
  - `rgh` / `rough` $\rightarrow$ `RGH`
  - `mtl` / `metal` $\rightarrow$ `MTL`
  - `glw` / `glow` / `emiss` $\rightarrow$ `GLW`
  - `mot` / `motion` / `wind` / `mask` $\rightarrow$ `MOT`
- **WebGL2 Sampling Settings:**
  - `WRAP_S` / `WRAP_T`: `gl.CLAMP_TO_EDGE` (prevents wrap-around smears during parallax/sway).
  - `MIN_FILTER` / `MAG_FILTER`: `gl.LINEAR` (mipmaps disabled or `LINEAR_MIPMAP_LINEAR` on `ALB`/`GLW`; avoid mip bleed on sharp `MOT`/`MTL` edges if needed).
  - **Color space:** Decode `ALB` (and optionally `GLW`) from sRGB to linear in shader (`pow(c, vec3(2.2))`) or upload as `SRGB8_ALPHA8`. Keep `DEP`, `NRM`, `RGH`, `MTL`, `MOT` strictly **linear** (`RGBA8` / `R8`).

---

## 2. Part 1: Nano Banana / Gemini G-Buffer Generation Workflow

To generate a compatible 7-map pack from any single 2D image using Gemini image generation/editing (Nano Banana), lock framing strictly and generate each pass from the original base image.

### Universal Pixel-Lock Prefix (Prepend to All 7 Prompts)
```text
STRICT PIXEL ALIGNMENT: Keep the exact camera angle, focal length, lens distortion, perspective, framing, and object silhouettes identical to the input image. Do not crop, zoom, pan, reframe, add, or remove any object. Output the exact same resolution and composition as a technical render pass.
```

### Reusable Prompt Templates (Per Map)

1. **`ALB` (Albedo / Delit Base Color)**
   ```text
   [PIXEL-LOCK PREFIX]
   Convert the input image into a flat, unlit PBR Albedo (diffuse base color) render pass. Remove all cast shadows, directional lighting gradients, specular reflections, lens flare, fog, and glowing light falloff. Every surface must display uniform, neutral, flat-lit material color while preserving exact textures, wood grain, foliage detail, and pixel-aligned boundaries.
   ```

2. **`DEP` (Depth Map — White Near, Black Far)**
   ```text
   [PIXEL-LOCK PREFIX]
   Convert the input image into a smooth, continuous 16-bit-style grayscale Depth (Z-buffer) pass. Pure white (#FFFFFF) represents the closest foreground surfaces to the camera; mid-grays represent mid-ground walls, furniture, and props; pure black (#000000) represents the farthest background (exterior sky/distant forest). Smooth gradients across receding planes, crisp edges at object silhouettes, no lighting, no textures, no text.
   ```
   *(Note: If the model outputs black=near / white=far, toggle `Depth Mode` in the shader rather than regenerating.)*

3. **`NRM` (View/Camera-Space Normal Map)**
   ```text
   [PIXEL-LOCK PREFIX]
   Convert the input image into a tangent/camera-space RGB Normal Map render pass using standard OpenGL color encoding (neutral flat camera-facing wall = #8080FF lavender-blue, upward-facing floor/tabletops = #80FF80 green, right-facing surfaces = #FF8080 pink-red, left-facing surfaces = #008080 cyan/teal). Encode geometric surface orientation only; ignore surface color, shadows, and lighting. Smooth shading on curved forms (spheres, cushions, foliage), crisp normals on architectural planes.
   ```

4. **`RGH` (Roughness Map)**
   ```text
   [PIXEL-LOCK PREFIX]
   Convert the input image into a grayscale PBR Roughness map. Pure black (#000000) for glossy/reflective surfaces (window glass, polished metal, wet stone); dark gray for satin wood or ceramics; bright gray to near-white (#E0E0E0–#FFFFFF) for matte plaster walls, concrete, rugs, fabric tents, and dry foliage. Pure grayscale, no shadows or color.
   ```

5. **`MTL` (Metalness Map)**
   ```text
   [PIXEL-LOCK PREFIX]
   Convert the input image into a strict binary/grayscale PBR Metalness mask. Pure black (#000000) for all non-metallic dielectrics (wood, plaster, glass, plants, fabric, stone, paper). Pure white (#FFFFFF) strictly for bare metallic elements (steel window frames, metal poles, lamp fixtures, metal hardware, bicycle frame). Keep background 100% pure black.
   ```

6. **`GLW` (Glow / Emissive Map)**
   ```text
   [PIXEL-LOCK PREFIX]
   Extract only self-illuminated light emitters from the input image onto a 100% pure black (#000000) background. Preserve the exact color and brightness of active light sources (lamps, lanterns, bulbs, screens, candles, embers). All non-emitting surfaces, walls, reflections, and light bounce on surrounding objects must be completely black (#000000).
   ```

7. **`MOT` (Motion / Wind Mask)**
   ```text
   [PIXEL-LOCK PREFIX]
   Convert the input image into a grayscale Motion Mask for subtle wind sway animation. Pure white (#FFFFFF) for organic vegetation and flexible foliage (potted plants, hanging vines, exterior forest trees, leaves). Pure black (#000000) for all rigid, static objects (walls, columns, floor, windows, tables, chairs, rugs, tent, hanging lamps). Clean silhouette separation.
   ```

### Alignment QC & Cleanup Checklist
Before loading into WebGL2:
- **Resolution & Alignment Check:** Resize all 7 outputs to match `ALB` dimensions (`W x H`). Overlay `DEP` and `NRM` at 50% opacity over `ALB`; if AI shifted framing by a few pixels, nudge or re-prompt with stronger framing lock.
- **Noise Floor Clamping:** AI generators often produce `#050505` gray instead of `#000000` in `MTL`, `GLW`, and `MOT`. Apply a subtle black-point crush (e.g., values `< 0.04` $\rightarrow$ `0.0`) so walls do not falsely sway, glow, or render metallic.
- **Normal Imperfection Mitigation:** AI-generated `NRM` maps often miss fine micro-relief or wobble on flat walls. The engine solves this via **`Relief`** (blending Sobel gradients from `DEP` into `NRM`) and **`Normal`** scale.

---

## 3. Part 2: Live WebGL2 Multi-Pass Rendering Architecture

### Pipeline Overview

```mermaid
flowchart LR
    T["7 Aligned Textures (TEXTURE0..6)<br/>ALB, DEP, NRM, RGH, MTL, GLW, MOT"] --> P1
    U["Uniforms: Light, Atmosphere,<br/>Motion, Camera, Scene"] --> P1

    subgraph P1 ["Pass 1: Main 2.5D Relighting Pass (RGBA16F FBO)"]
        direction TB
        S1["1. Zoom Overscan + MOT Wind Sway + Depth Parallax UV"]
        S2["2. Reconstruct NRM + Depth Sobel Relief + Wetness PBR"]
        S3["3. Depth-Raymarched Shadows + Cook-Torrance GGX + Storm Flash"]
        S4["4. Ambient + GLW Emissive + Depth Fog + God Rays + Rain"]
        S1 --> S2 --> S3 --> S4
    end

    P1 --> P2["Pass 2: HDR Bloom<br/>(Bright-pass + Ping-Pong Blur)"]
    P1 --> P3["Pass 3: Rack DoF + Composite (Screen)<br/>(Vogel Bokeh + Bloom + EV Exposure + ACES + Vignette)"]
    P2 --> P3
```

### Pass-by-Pass Technical Breakdown

#### Pass 0 / Coordinate Warp (Executed at Start of Pass 1)
1. **Zoom Overscan (`uZoom = 1.06`):** Scales UVs inward around `(0.5, 0.5)` so depth parallax and wind sway never expose stretched border pixels.
2. **Depth Parallax / POM (`uParallax = 0.032`, `uAutoDrift`):** Offsets UVs proportional to camera pointer offset (or smooth Lissajous/sinusoidal `Auto-drift`) weighted by `DEP`. A 4–8 step steep parallax loop prevents foreground objects from shearing unnaturally against the background.
3. **Motion Mask Sway (`uSwayAmp = 0.001`, `uSpeed = 1.15`):** Samples `MOT` and displaces UVs with multi-frequency sine waves (`sin(time * speed + uv.y * k)`), keeping `MOT == 0.0` pixels locked static.

#### Pass 1 — Deferred Screen-Space Relighting & Atmosphere (`RGBA16F` FBO)
- **Normal Reconstruction:** Unpacks `NRM` (`n * 2.0 - 1.0`), scales `xy` by `uNormal` (`1.15`), computes central-difference / Sobel normal from `DEP`, blends in via `uRelief` (`0.21`), and normalizes.
- **Wetness (`uWetness = 0.12`):** Lowers surface roughness (`mix(roughness, roughness * 0.22, uWetness)`) and slightly darkens porous diffuse albedo (`mix(1.0, 0.72, uWetness * (1.0 - metalness))`) to simulate wet sheen catching the relighting cursor.
- **3D Proxy Coordinates:** Reconstructs pseudo-3D fragment position `P = vec3(uv * aspect, depth * depthScale)` and pointer/pinned light position `Lpos = vec3(lightUV * aspect, surfaceDepthAtLight + uLightHeight)`.
- **PBR + Spotlight + Behavior (`#ffcb8a`, `Intensity 4.80`, `Height 0.22`, `Reach 0.36`, `Softness 0.28`):**
  - **Cook-Torrance GGX:** `F0 = mix(vec3(0.04), albedo, metalness)`, GGX NDF, Smith-GGX geometry, Schlick Fresnel, energy-conserving diffuse `(1.0 - F) * (1.0 - metalness) * albedo / PI`.
  - **Attenuation:** Smooth distance falloff shaped by `uReach` and edge `uSoftness`, plus optional cone mask (`uSpotlight`, `uCone = 36°`).
  - **Light Behaviors:** Supports `Static`, `Storm flash` (seen in recording: periodic cool-white sky/ambient surge simulating lightning bursts across the open forest roof, followed by exponential decay back to the warm `#ffcb8a` key light), plus optional `Flicker`, `Pulse`.
- **Screen-Space Depth Raymarched Shadows (`uShadows = 0.71`):**
  - Steps along the ray from `P` toward `Lpos` (24–36 steps, jittered with Interleaved Gradient Noise to eliminate banding).
  - If sampled `DEP` along the ray exceeds the ray's interpolated `z + bias`, accumulates occlusion; `uSoftness` softens penumbra via step distance/cone spread.
- **Emissive & Ambient:** Adds `albedo * uAmbient` (`0.12`) and `GLW * uGlow` (`2.00`).
- **Atmosphere Layers:**
  - **Depth Fog (`uDepthFog = 0.08`, `uFogTint = #1d2a3d`):** Exponential distance fog driven by `(1.0 - depth)`.
  - **God Rays (`uGodRays = 0.05`):** Screen-space radial march from `uv` toward `lightUV` (or sky apertures where `depth < threshold`), attenuated by depth occlusion.
  - **Procedural Rain (`uRain = 0.16`):** Multi-octave tilted procedural streaks scrolling downward with depth-attenuated alpha and subtle highlights near the active light.

#### Pass 2 — HDR Bloom (`RGBA16F` Half/Quarter-Res Ping-Pong FBOs)
- Extracts HDR pixels exceeding threshold `1.0` (capturing `GLW` lanterns and specular peaks).
- Runs separable Gaussian or Dual Kawase downsample/upsample blur passes.
- Multiplied by `uBloom` (`0.38`) and added before tonemapping.

#### Pass 3 — Rack DoF, Tonemapping & Final Composite (Default Framebuffer)
- **Rack Depth of Field (`uFocusPlane = 0.18..0.54`, `uRackDoF = 0.08`):** Computes Circle of Confusion `coc = clamp(abs(depth - uFocusPlane) * uRackDoF, 0.0, maxCoC)` and gathers depth-weighted Vogel-disk taps so out-of-focus planes blur cleanly without sharp foreground halos bleeding onto the background.
- **Color Pipeline:** `hdr += bloom * uBloom` $\rightarrow$ `hdr *= exp2(uExposure)` (`-1.50` EV) $\rightarrow$ ACES Filmic tonemap $\rightarrow$ Linear-to-sRGB (`pow(..., 1.0/2.2)`) $\rightarrow$ radial `uVignette` (`0.00`).
- **Debug Inspector (`View`):** If `uView != 0`, bypasses composite to display raw `ALB`, `DEP` (respecting `Depth Mode`), `NRM`, `RGH`, `MTL`, `GLW`, `MOT`, `Lighting`, or `Shadows`.

---

## 4. Core GLSL ES 3.00 Shader Reference (`#version 300 es`)

### A. Zoom, Parallax & Motion Mask Sway
```glsl
vec2 computeSceneUV(vec2 vUv, vec2 pointerDelta, float time) {
    // 1. Zoom overscan hides edge clamping during parallax/sway
    vec2 uv = (vUv - 0.5) / max(uZoom, 1.0) + 0.5;

    // 2. Steep depth parallax (4 steps prevents foreground tearing)
    vec2 paraDir = pointerDelta * uParallax;
    float layerDepth = 1.0;
    vec2 deltaUV = paraDir / 4.0;
    vec2 curUV = uv;
    float sampledDepth = getDepth(curUV); // 1.0 = near, 0.0 = far
    for (int i = 0; i < 4; i++) {
        if (sampledDepth >= layerDepth) break;
        curUV -= deltaUV;
        layerDepth -= 0.25;
        sampledDepth = getDepth(curUV);
    }

    // 3. Wind sway masked strictly by MOT (1.0 = foliage, 0.0 = rigid)
    float mot = texture(uMotMap, curUV).r;
    float t = time * uSpeed;
    vec2 sway = vec2(
        sin(t * 1.7 + curUV.y * 12.0 + curUV.x * 7.0) + 0.5 * cos(t * 3.1 + curUV.x * 19.0),
        cos(t * 1.3 + curUV.x * 10.0) * 0.4
    ) * (uSwayAmp * mot);

    return clamp(curUV + sway, 0.001, 0.999);
}
```

### B. Normal + Depth Sobel Relief Blending
```glsl
vec3 computeNormal(vec2 uv, vec2 texelSize) {
    vec3 n = texture(uNrmMap, uv).xyz * 2.0 - 1.0;
    n.xy *= uNormal; // Normal intensity slider (e.g. 1.15)

    // Depth-derived micro-relief normal via central differences
    float dL = getDepth(uv - vec2(texelSize.x, 0.0));
    float dR = getDepth(uv + vec2(texelSize.x, 0.0));
    float dD = getDepth(uv - vec2(0.0, texelSize.y));
    float dU = getDepth(uv + vec2(0.0, texelSize.y));
    vec3 reliefN = normalize(vec3((dL - dR) * 18.0, (dD - dU) * 18.0, 1.0));

    return normalize(vec3(n.xy + reliefN.xy * uRelief, max(n.z, 0.05)));
}
```

### C. Screen-Space Depth Raymarched Shadows
```glsl
float interleavedGradientNoise(vec2 p) {
    return fract(52.9829189 * fract(dot(p, vec2(0.06711056, 0.00583715))));
}

float raymarchDepthShadow(vec3 fragPos, vec3 lightPos, vec2 aspectScale, vec2 fragCoord) {
    if (uShadows <= 0.001) return 1.0;
    const int STEPS = 28;
    vec3 ray = lightPos - fragPos;
    float jitter = interleavedGradientNoise(fragCoord);
    float occ = 0.0;

    for (int i = 1; i <= STEPS; i++) {
        float t = (float(i) - jitter) / float(STEPS);
        t = t * t * 0.85; // Bias samples closer to surface for contact detail
        vec3 p = fragPos + ray * t;
        vec2 sampleUV = p.xy / aspectScale;
        if (any(lessThan(sampleUV, vec2(0.0))) || any(greaterThan(sampleUV, vec2(1.0)))) break;

        float sceneZ = getDepth(sampleUV) * uDepthScale;
        float diff = sceneZ - p.z;
        // Soft thickness test reduces self-shadowing artifacts on thin foliage
        if (diff > 0.015 && diff < 0.35) {
            float soft = smoothstep(0.015, 0.015 + uSoftness * 0.12, diff);
            occ = max(occ, soft * (1.0 - t * 0.5));
        }
    }
    return 1.0 - occ * uShadows;
}
```

### D. Cook-Torrance GGX + Wetness + Exposure/ACES Composite
```glsl
vec3 evaluateGGX(vec3 N, vec3 V, vec3 L, vec3 albedo, float rough, float metal, vec3 lightCol) {
    // Wetness reduces roughness and slightly darkens porous dielectrics
    float r = clamp(mix(rough, rough * 0.25, uWetness), 0.04, 1.0);
    vec3 baseAlb = albedo * mix(1.0, 0.72, uWetness * (1.0 - metal));

    vec3 H = normalize(V + L);
    float NoL = max(dot(N, L), 0.0);
    float NoV = max(dot(N, V), 1e-4);
    float NoH = max(dot(N, H), 0.0);
    float VoH = max(dot(V, H), 0.0);

    float a = r * r;
    float a2 = a * a;
    float denom = NoH * NoH * (a2 - 1.0) + 1.0;
    float D = a2 / (3.14159265 * denom * denom);

    vec3 F0 = mix(vec3(0.04), baseAlb, metal);
    vec3 F = F0 + (1.0 - F0) * pow(1.0 - VoH, 5.0);

    float k = (r + 1.0) * (r + 1.0) / 8.0;
    float G = (NoV / (NoV * (1.0 - k) + k)) * (NoL / (NoL * (1.0 - k) + k));

    vec3 spec = (D * G * F) / max(4.0 * NoV * NoL, 1e-4);
    vec3 kd = (1.0 - F) * (1.0 - metal);
    return (kd * baseAlb / 3.14159265 + spec) * lightCol * NoL;
}

vec3 acesFilmic(vec3 x) {
    return clamp((x * (2.51 * x + 0.03)) / (x * (2.43 * x + 0.59) + 0.14), 0.0, 1.0);
}
```

---

## 5. Complete Control & Uniform Reference (`Atmosphere Rig`)

All 28 controls observed in the `Atmosphere Rig` sidebar during the `forest-motion` demo, including exact observed values and recommended implementation ranges:

| Section | UI Label | Observed Value | Recommended Range / Options | GLSL Uniform |
|---|---|---|---|---|
| **Header** | `View` | `Final image` | `Final image`, `Albedo`, `Depth`, `Normal`, `Roughness`, `Metalness`, `Glow`, `Motion` | `uView` (int) |
| **Light** | `Behavior` | `Storm flash` | `Static`, `Storm flash`, `Flicker`, `Pulse`, `Orbit` | `uLightBehavior` (int) |
| **Light** | `Color` | `#ffcb8a` | RGB hex color picker | `uLightColor` (vec3) |
| **Light** | `Intensity` | `4.80` | `0.00` – `15.00` | `uLightIntensity` |
| **Light** | `Height` | `0.22` | `0.02` – `1.50` | `uLightHeight` |
| **Light** | `Reach` | `0.36` | `0.05` – `2.00` | `uLightReach` |
| **Light** | `Softness` | `0.28` | `0.00` – `1.00` | `uLightSoftness` |
| **Light** | `Spotlight` | `Off` | `Off` / `On` | `uSpotlight` (bool) |
| **Light** | `Cone` | `36°` | `5°` – `90°` (radians in GLSL) | `uSpotlightCone` |
| **Atmosphere** | `Wetness` | `0.12` | `0.00` – `1.00` | `uWetness` |
| **Atmosphere** | `Rain` | `0.16` | `0.00` – `1.00` | `uRain` |
| **Atmosphere** | `Depth fog` | `0.08` | `0.00` – `1.00` | `uDepthFog` |
| **Atmosphere** | `Fog tint` | `#1d2a3d` | RGB hex color picker | `uFogTint` (vec3) |
| **Atmosphere** | `God rays` | `0.05` | `0.00` – `1.00` | `uGodRays` |
| **Motion Mask** | `Sway amp` | `0.001` | `0.000` – `0.020` | `uSwayAmp` |
| **Motion Mask** | `Speed` | `1.15` | `0.00` – `4.00` | `uSpeed` |
| **Camera & Lens** | `Parallax` | `0.032` | `0.000` – `0.100` | `uParallax` |
| **Camera & Lens** | `Focus plane` | `0.18`–`0.54` | `0.00` – `1.00` (scrubbed live in demo) | `uFocusPlane` |
| **Camera & Lens** | `Rack DoF` | `0.08` | `0.00` – `1.00` | `uRackDoF` |
| **Camera & Lens** | `Zoom` | `1.06` | `1.00` – `1.50` | `uZoom` |
| **Camera & Lens** | `Auto-drift` | `Off` | `Off` / `On` | `uAutoDrift` (bool) |
| **Camera & Lens** | `Exposure` | `-1.50` | `-4.00` – `+4.00` (EV stops) | `uExposure` |
| **Camera & Lens** | `Bloom` | `0.38` | `0.00` – `2.00` | `uBloom` |
| **Camera & Lens** | `Vignette` | `0.00` | `0.00` – `1.00` | `uVignette` |
| **Scene & Maps** | `Ambient` | `0.12` | `0.00` – `1.00` | `uAmbient` |
| **Scene & Maps** | `Shadows` | `0.71` | `0.00` – `1.00` | `uShadows` |
| **Scene & Maps** | `Normal` | `1.15` | `0.00` – `2.00` | `uNormal` |
| **Scene & Maps** | `Relief` | `0.21` | `0.00` – `1.00` | `uRelief` |
| **Scene & Maps** | `Glow` | `2.00` | `0.00` – `5.00` | `uGlow` |
| **Scene & Maps** | `Depth Mode` | `Gray` | `Gray` / `Inverted` | `uDepthMode` (int) |

---

## 6. UI / UX & Interaction Specification

Observed dark-mode studio layout over a fullscreen aspect-fitted WebGL2 canvas:

- **Top-Left Chrome:**
  - Pill bar: `[ • forest-motion | Load maps ]` (preset switcher + file picker trigger) and adjacent `[ Simple rig ]` toggle button (collapses advanced sliders to core lighting/atmosphere controls).
  - Sub-label: `• IMTSH.SEARCH`.
- **Bottom-Left Hints:**
  - Muted status text: `Move to relight · Click to pin · Drop 7 maps`.
- **Bottom-Right G-Buffer Dock:**
  - 7 compact rounded thumbnails (`ALB`, `DEP`, `NRM`, `RGH`, `MTL`, `GLW`, `MOT`) in a translucent dark pill. Clicking a thumbnail switches `View` to inspect that map; clicking again returns to `Final image`.
- **Right Floating Panel (`Atmosphere Rig`):**
  - Translucent dark glass panel (`backdrop-filter: blur`), reset icon (`↺`) and collapse toggle (`—`) in header, collapsible sections (`Light`, `Atmosphere`, `Motion Mask`, `Camera & Lens`, `Scene & Maps`), custom horizontal drag-value sliders with monospace right-aligned numbers, segmented `Off | On` pills, and hex + color swatch inputs.
- **Viewport Interactions:**
  - **Pointer Move:** Drives real-time `lightUV` (marked by a subtle thin `+` crosshair) and parallax angle when unpinned.
  - **Click:** Pins/unpins the light source (`Click to pin`), letting the user adjust sliders without moving the light.
  - **Drag & Drop (`Drop 7 maps`):** Global dropzone accepts 7 image files simultaneously, auto-maps by filename suffix, uploads to `TEXTURE0..6`, and resets camera/render target sizing.

---

## 7. Key Engineering Pitfalls & Tradeoffs

1. **WebGL2 Float FBO Compatibility:** `RGBA16F` render targets require `gl.getExtension('EXT_color_buffer_float')` (and `OES_texture_float_linear` for smooth bloom/DoF filtering). Always probe at startup and fall back gracefully to `RGBA8` with compressed HDR scaling if unsupported on older mobile GPUs.
2. **Normal Map Handedness:** AI-generated normal maps frequently invert the green (`Y`) or red (`X`) channel depending on training data. Always verify floor normals point upward (`+Y` green) and wall normals face camera (`+Z` blue), or provide an internal normal flip flag.
3. **Edge Halos from Parallax & Sway:** Without `uZoom >= 1.04`, displacing UVs near screen edges samples `CLAMP_TO_EDGE` border streaks. Keep default `Zoom` around `1.06`.
4. **Shadow Raymarch Banding vs. Cost:** 28–36 steps per pixel can look striped without noise. Interleaved Gradient Noise jitter trades banding for high-frequency dither that blends away under DoF/bloom at zero extra step cost.
5. **DoF Foreground Bleeding:** Standard Gaussian blur leaks sharp dark background pixels into blurred foreground objects (or vice versa). Weight each bokeh sample by `smoothstep` on `abs(sampleDepth - centerDepth)` when `sampleDepth < centerDepth`.

---

## 8. Copy-Paste Starter Prompts (Reuse Anytime)

### A. Build the WebGL2 App from This Spec
```text
Read webgl2-7-gbuffer-relighting-blueprint.md and build a zero-dependency WebGL2 + HTML/CSS/JS application implementing the full Atmosphere Rig pipeline:
- Multi-pass WebGL2 (Pass 1 RGBA16F relighting + depth raymarched shadows + GGX + wetness + storm flash + fog + god rays + rain; Pass 2 ping-pong HDR bloom; Pass 3 depth-weighted Vogel-disk Rack DoF + EV exposure + ACES filmic + vignette).
- Full UI matching Section 5 & 6 (floating Atmosphere Rig with all 28 controls, 7-map bottom-right dock, Load maps + Drop 7 maps auto-matcher, Move to relight + Click to pin, procedural fallback demo textures if no maps are loaded yet).
- Keep the code modular and cleanly documented.
```

### B. Generate a New 7-Map Scene Pack from Any Image
```text
Follow Section 2 of webgl2-7-gbuffer-relighting-blueprint.md. Using my attached 2D image as the locked base frame, generate all 7 pixel-aligned G-buffer maps (ALB, DEP, NRM, RGH, MTL, GLW, MOT) with identical resolution and zero camera shift, then verify black-point clamping on MTL, GLW, and MOT.
```
