# Golf Ball Tracer Tool — Phased Build Spec (MVP → v2)

## 1) Product Goal
Build an After Effects tool that automatically tracks a golf ball through full flight and renders a broadcast-style tracer that appears grounded in the scene (not screen-stuck), with artist controls for style and timing.

## 2) Non-Goals (for MVP)
- Perfect tracking under every lighting/occlusion condition.
- Fully automatic 3D reconstruction from arbitrary footage.
- Cloud service dependency.

---

## 3) Technical Architecture

### 3.1 Runtime Split
- **After Effects Panel (UXP/CEP UI + JS):**
  - User workflow orchestration
  - Parameter controls (color, glow, thickness, speed, style)
  - Trigger tracking/render actions
- **AE Script Layer (ExtendScript/JSX bridge):**
  - Create/modify comps and tracer layers
  - Build masks, nulls, expression controls
  - Bind render settings to UI parameters
- **Tracking Engine (Python/OpenCV local process):**
  - Frame-level ball detection + temporal linking
  - Arc smoothing + phase detection (up/apex/down)
  - Curve classification (slice/hook/straight)

### 3.2 Data Contracts
- `shot_config.json`
  - fps, frame range, camera mode, calibration hints
- `track_raw.json`
  - per-frame detections + confidence
- `track_solved.json`
  - smoothed points, phase labels, curve metadata
- `tracer_style.json`
  - color, glow, thickness, draw speed, preset name

### 3.3 Visual Strategy
- Render tracer as a generated AE shape path with optional 3D null linkage.
- For camera movement, use 2D/3D tracking anchors and apply path stabilization in world-relative space where possible.
- Use matte/occlusion layers to tuck tracer behind terrain/objects.

---

## 4) Phase Plan

## Phase 0 — Foundation (1 week)
**Objective:** Establish runnable skeleton and deterministic I/O.

### Deliverables
- AE panel scaffold with buttons:
  - `Analyze Shot`
  - `Generate Tracer`
  - `Apply Style Preset`
- File-based bridge between AE and tracking engine.
- Baseline sample clip + test fixture.
- Logging and error surfaces in panel.

### Acceptance Criteria
- Can launch panel in AE and trigger mock pipeline end-to-end.
- Engine returns structured JSON consumed by AE script without manual edits.

---

## Phase 1 — MVP Tracking + Tracer (2–3 weeks)
**Objective:** Full automated flight capture and usable tracer for most clear shots.

### Core Features
1. **Ball tracking**
   - Frame-by-frame detection across launch → apex → descent.
   - Gap filling for short occlusions (interpolation).
2. **Arc solving**
   - Smoothed trajectory curve.
   - Explicit phase segmentation: `up`, `apex`, `down`.
3. **Tracer generation in AE**
   - Shape layer path from solved points.
   - Draw-on animation timing tied to shot duration.
4. **Style controls**
   - Color
   - Glow intensity/radius
   - Thickness
   - Speed
   - 2–3 style presets

### MVP Acceptance Criteria
- On reference clips with visible ball, tool captures complete arc in one run.
- Generated tracer requires ≤ 1 minor manual adjustment per shot on average.
- End-to-end processing time ≤ 60 seconds for a 5–8 second shot on target hardware.

### MVP Risks + Mitigations
- **Risk:** Ball disappears against sky/trees.
  - **Mitigation:** confidence fallback + short predictive interpolation + manual keyframe assist mode.
- **Risk:** Camera pan causes drift.
  - **Mitigation:** incorporate camera-motion compensation anchor track.

---

## Phase 1.5 — Reliability Hardening (1–2 weeks)
**Objective:** Reduce manual fixes and improve consistency.

### Enhancements
- Multi-pass detection (size/brightness priors + motion prior).
- Confidence heatmap and quick “fix region” UI.
- Auto-trim of pre-launch and post-landing frames.
- Better defaults for common golfer camera angles.

### Acceptance Criteria
- ≥ 80% of validation clips require no manual path edits.
- Reduced jitter at apex and descent transitions.

---

## Phase 2 — Pro Realism & Camera Integration (2–4 weeks)
**Objective:** Broadcast-grade appearance that feels scene-integrated.

### Core Features
1. **Shot-shape intelligence**
   - Classify trajectory: straight / fade-slice / draw-hook.
   - Optional subtle style variation by shape.
2. **Camera-aware grounding**
   - Better pan/tilt/zoom compensation.
   - Perspective-aware thickness/intensity falloff.
3. **Occlusion realism**
   - Ground/subject matte integration workflow.
   - Tracer hide/reveal where terrain should block line.
4. **Advanced style system**
   - Gradient ramps, taper profiles, glow bloom controls.
   - Preset library + import/export.
5. **Performance pass**
   - Batch process multiple shots.
   - Caching of tracking results.

### Phase 2 Acceptance Criteria
- Tracer remains visually locked during moderate camera pans.
- Clear left/right curvature represented naturally on hooks/slices.
- “Broadcast mode” preset produces usable output with minimal tweaking.

---

## 5) UX Workflow (Target)
1. Import clip in AE.
2. Select shot comp and open panel.
3. Click `Analyze Shot`.
4. Review confidence + optional quick fixes.
5. Click `Generate Tracer`.
6. Choose preset / tune style sliders.
7. Export.

---

## 6) Metrics & QA

### Quality Metrics
- Tracking continuity (% frames with valid/estimated ball position).
- Arc smoothness (max curvature jitter threshold).
- Visual lock score during camera motion (path drift metric).

### Speed Metrics
- Median processing time per shot.
- Cache hit rate for reruns.

### Test Suite
- Curated dataset:
  - straight drives
  - high fades
  - low hooks
  - heavy pan shots
  - partial occlusion shots
- Regression checks compare solved path against approved baselines.

---

## 7) Backlog After v2 (Optional)
- True 3D ballistic reconstruction with camera calibration assist.
- ML-based detector fine-tuned on golf-ball footage.
- Auto terrain contact estimation for landing roll tracer.
- One-click social export templates.

## 8) Suggested Milestone Timeline
- Week 1: Phase 0
- Weeks 2–4: Phase 1 (MVP)
- Weeks 5–6: Phase 1.5 hardening
- Weeks 7–10: Phase 2 realism + performance
