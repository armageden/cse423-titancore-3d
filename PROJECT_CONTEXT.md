# CSE423 Group 06 — Project Context & Master Reference

> **Purpose:** This file preserves all project constraints, exact template OpenGL functions, coordinate system rules, group member information, other groups' topics, feasibility analysis, feature specifications, and keybindings so zero context is lost across sessions.

---

## 1. Group 06 Details (From Official Section Sheet)

| Group NO | Student ID | Member Name | GSuite Email |
| :---: | :---: | :--- | :--- |
| **6** | `23201407` | **M. Farhan Tanvir** | `m.farhan.tanvir@g.bracu.ac.bd` |
| **6** | `23201418` | **Anindya Debnath Ani** | `anindya.debnath.ani@g.bracu.ac.bd` |
| **6** | `24201275` | **Sania Rudra Mumu** | `sania.rudra.mumu@g.bracu.ac.bd` |

### Other Groups in Section (Avoid Topic Overlap)
- **Example Group:** Maze Runner
- **Group 2:** Hand Combat
- **Group 3:** Shakrain Sky Duel
- **Group 4:** FISHFISH
- **Group 5:** Gorib r Fifa
- **Group 7:** Aqua Hunter
- **Group 8:** Shadow Rescue

---

## 2. Exact Lab 03 Template Analysis (`/home/farhan/Downloads/3D_OpenGL_Intro.py`)

Verified directly from `/home/farhan/Downloads/3D_OpenGL_Intro.py`:

### Coordinate System & Window Setup
- **Window Size:** `1000 x 800`, `fovY = 120`, aspect `1.25`, `zNear = 0.1`, `zFar = 1500`.
- **Axes (Z-Up!):**
  - **Floor Plane:** **XY plane (`z = 0`)**, `GRID_LENGTH = 600` (`x` and `y` span `-600` to `+600`).
  - **Vertical / Altitude Axis:** **`+Z`** (`gluLookAt(..., up=(0, 0, 1))`).
  - **Yaw Rotation Axis:** Around **`Z` (`0, 0, 1`)**.
  - **Gravity / Jump / Mortar Arc:** Integrates along **`z`** (`z += vz`, `vz -= gravity`).

### Exhaustive Allowlist of OpenGL / GLU / GLUT Functions in `3D_OpenGL_Intro.py`
**Rule:** Do **NOT** call any OpenGL/GLU/GLUT function outside this exact list (50% penalty rule):
- **Setup & Buffers:** `glutInit()`, `glutInitDisplayMode(GLUT_DOUBLE | GLUT_RGB | GLUT_DEPTH)`, `glutInitWindowSize(1000, 800)`, `glutInitWindowPosition(0, 0)`, `glutCreateWindow(...)`, `glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)`, `glutSwapBuffers()`, `glutPostRedisplay()`, `glutMainLoop()`
- **Callbacks:** `glutDisplayFunc`, `glutKeyboardFunc`, `glutSpecialFunc`, `glutMouseFunc`, `glutIdleFunc`
- **Input Constants:** `GLUT_KEY_LEFT`, `GLUT_KEY_RIGHT`, `GLUT_KEY_UP`, `GLUT_KEY_DOWN`, `GLUT_LEFT_BUTTON`, `GLUT_RIGHT_BUTTON`, `GLUT_DOWN`
- **Camera & Projection:** `glViewport`, `glMatrixMode(GL_PROJECTION | GL_MODELVIEW)`, `glLoadIdentity()`, `gluPerspective(fovY, aspect, near, far)`, `gluLookAt(eyeX, eyeY, eyeZ, cx, cy, cz, ux, uy, uz)`, `gluOrtho2D(0, 1000, 0, 800)`
- **Matrix & Color:** `glPushMatrix()`, `glPopMatrix()`, `glTranslatef(tx, ty, tz)`, `glRotatef(angle, x, y, z)`, `glScalef(sx, sy, sz)`, `glColor3f(r, g, b)`
- **Allowed 3D Primitives ONLY:**
  - `glutSolidCube(size)` (cuboids via `glScalef`)
  - `gluCylinder(gluNewQuadric(), baseRadius, topRadius, height, slices, stacks)` (`topRadius=0` creates cones; `height` is along `+Z`)
  - `gluSphere(gluNewQuadric(), radius, slices, stacks)`
  - `glBegin(GL_QUADS)` / `glVertex3f(x, y, z)` / `glEnd()`
  - `glBegin(GL_POINTS)` / `glPointSize(size)` / `glVertex3f(x, y, z)` / `glEnd()`
- **HUD Text:** `glRasterPos2f(x, y)` + `glutBitmapCharacter(GLUT_BITMAP_HELVETICA_18, ord(ch))` (via `draw_text`)

**Strictly Prohibited (Not in Template):**
- `glutTimerFunc`, `GL_LINES`, `GL_TRIANGLES`, `glutSolidSphere`, `glutSolidCone`, `glLight*`, `glEnable(...)`, `glClearColor`, textures, shaders, VBOs.
- *Implementation note:* Use `GL_QUADS`, `GL_POINTS`, `glutSolidCube`, `gluCylinder`, and `gluSphere` for **everything** (including shockwave rings, energy shields, sparks, debris, and target halos).

---

## 3. Brutally Honest Feasibility Analysis (Why TitanCore 3D Wins)

1. **No lighting = flat silhouettes:** Without `glLight*`, overlapping shapes of similar color blur together. Grounded arenas with high-contrast checkerboard tiles + distinct geometric silhouettes read cleanly.
2. **Free-flight 3D (e.g., Helicopter Rescue) suffers severe depth-perception failure** without shadows/lighting, and Group 8 already chose *Shadow Rescue*.
3. **Curved tracks / elastic multi-body sports physics** eat debugging time without `glutTimerFunc` fixed timesteps.
4. **TitanCore 3D: Articulated Mech Combat & Defense Arena** directly extends Lab 03's Z-up XY-grid architecture (`3D_OpenGL_Intro.py`), has zero overlap with Groups 2–8, gives crystal-clear spatial readability, and splits cleanly into 3 independent modules (9 substantial animation/action features).

---

## 4. Selected Project: **TitanCore 3D — Articulated Mech Combat & Defense Arena**

### Member-Wise Distribution (9 Substantial Features)

#### Member 1 — M. Farhan Tanvir (`23201407`)
*Focus: Player Mech Articulation, Locomotion & Camera Systems*
1. **Articulated Bipedal Mech, Procedural Walking Gait & Independent Waist Twist** (`W`, `S`, `A`, `D`, `Q`, `E`)
   - Hierarchical 3D mech on XY ground plane (`z = 0`) using `glutSolidCube`, `gluCylinder`, and `gluSphere`.
   - `W`/`S` moves forward/backward with sinusoidal alternating hip/knee `glRotatef` stride and vertical Z-axis walk bob; `A`/`D` rotates lower chassis yaw around Z (`0, 0, 1`); `Q`/`E` independently twists upper torso + arm cannons around Z relative to the legs.
2. **Jetpack Boost Jump & Airborne Ground-Slam Shockwave** (`Space`, `V`)
   - `Space` fires dual rear `gluCylinder` thrusters, launching the mech along `+Z` (`z += vz`, `vz -= gravity`) with tucked legs and a downward trail of shrinking `gluSphere` thruster flames.
   - `V` while airborne executes a rapid downward slam onto `z = 0`, spawning an expanding flat ring of `GL_QUADS` / scaled `glutSolidCube` shockwave segments on the XY grid that knocks back nearby enemies.
3. **Multi-Mode Tactical Camera & Free-Orbit Rig** (`C`, `Arrow Keys`, `X`)
   - `C` cycles 3 `gluLookAt(..., 0, 0, 1)` perspectives: 3rd-Person Chase Cam, 1st-Person Cockpit Visor Cam, and Overhead Tactical Orbit Cam.
   - `Arrow Keys` adjust polar orbit azimuth around Z and camera elevation Z; `X` resets camera alignment.

#### Member 2 — Anindya Debnath Ani (`23201418`)
*Focus: Weapon Ballistics, Explosions & Defensive Shielding*
4. **Dual Arm-Cannon Fire with Hydraulic Recoil & Muzzle Flash** (`Left Mouse Click` or `J`)
   - Fires alternating elongated `glutSolidCube` / `gluSphere` bolts from left and right arm barrels along the upper torso's XY aim vector.
   - Triggers physical barrel kickback + recovery `glTranslatef` along the barrel axis and a shrinking `gluSphere` muzzle flash.
5. **Parabolic Plasma Mortar Lob & Expanding AoE Blast** (`Right Mouse Click` or `F`)
   - Launches a heavy `gluSphere` plasma mortar along a 3D parabolic arc (`z += vz; vz -= gravity`) over cover pillars.
   - Impact spawns an expanding/fading multi-sphere explosion + scattering `glutSolidCube` debris, dealing AoE damage within radius.
6. **Deployable Rotating Orbital Energy Shield** (`K`)
   - Toggles 4 angled barrier plates (`glutSolidCube` / `GL_QUADS`) orbiting continuously around the mech's Z-axis while shield energy remains.
   - Deflects incoming enemy bolts with flying `glutSolidCube` / `GL_POINTS` spark bursts instead of reducing hull health.

#### Member 3 — Sania Rudra Mumu (`24201275`)
*Focus: Arena Environment, Enemy AI Waves & Destruction/Game States*
7. **Procedural Arena Grid, Watchtowers & Destructible Cover Pillars** *(Continuous / Collision-driven + `R`)*
   - Nested-loop `GL_QUADS` checkerboard arena floor (`-600` to `+600` in X/Y at `z = 0`), four perimeter walls, corner watchtowers, and stacked `glutSolidCube` cover pillars.
   - Weapon impacts break/shrink pillar segments until they collapse into low floor rubble cuboids.
8. **Multi-Type Animated Enemy Waves & Goliath Boss Titan** *(Wave AI Loop)*
   - Spawns 3 animated 3D enemy archetypes:
     - *Hover-Drones:* Dual `gluSphere` bodies with spinning top rotor `glutSolidCube` blades (`glRotatef` around Z) that strafe and fire bolts.
     - *Rolling Spiked Mines:* `gluSphere` cores studded with protruding `glutSolidCube` spikes that physically roll across the XY plane toward the mech.
     - *Goliath Boss Mech:* Oversized multi-part boss on milestone waves with sweeping shoulder turrets and a pulsing `gluSphere` core.
9. **Overdrive Auto-Lock Mode, Critical Smoke Trail & Collapse/Restart** (`T`, `R`)
   - `T` toggles Overdrive Auto-Lock: upper torso auto-rotates around Z to track the nearest enemy, renders a spinning `GL_QUADS` / `glutSolidCube` targeting ring above the locked target, and rapid-fires alternating cannons.
   - Below 40% hull, dark `gluSphere` smoke puffs rise along `+Z` from the mech's back; at 0 hull, a multi-joint 3D Mech Collapse animation topples the mech onto `z = 0`. `R` resets all state.

---

## 5. Files in Project Workspace
- `/home/farhan/Downloads/cse423project/assignment3` — Lab 03 assignment guidelines text
- `/home/farhan/Downloads/3D_OpenGL_Intro.py` — Exact Lab 03 PyOpenGL template file
- `/home/farhan/Downloads/cse423project/PROJECT_CONTEXT.md` — This master context document
- `/home/farhan/Downloads/cse423project/Group06_Project_Specification.docx` — Google-Docs-ready formatted specification document for Group 06
