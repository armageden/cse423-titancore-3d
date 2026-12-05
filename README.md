# TitanCore 3D — Articulated Mech Combat & Defense Arena (CSE 423 Group 06)

A 3D PyOpenGL game project built strictly using the **BRACU CSE 423 Lab Assignment 03** OpenGL template (`3D_OpenGL_Intro.py`).

## Group 06 Members

| Student ID | Name | GSuite Email | Module Ownership |
| :---: | :--- | :--- | :--- |
| `23201407` | **M. Farhan Tanvir** | `m.farhan.tanvir@g.bracu.ac.bd` | Player Mech Kinematics, Articulation & Camera Rig |
| `23201418` | **Anindya Debnath Ani** | `anindya.debnath.ani@g.bracu.ac.bd` | Weapon Ballistics, Explosions & Defensive Shielding |
| `24201275` | **Sania Rudra Mumu** | `sania.rudra.mumu@g.bracu.ac.bd` | Arena Geometry, Enemy AI Waves & Damage/Game States |

## Repository Contents

- [`Group06_Project_Specification.docx`](./Group06_Project_Specification.docx) — Formatted project specification document (ready for Google Docs upload)
- [`PROJECT_CONTEXT.md`](./PROJECT_CONTEXT.md) — Full architectural notes, Lab 03 OpenGL template allowlist, coordinate conventions (`Z-up`), and feature specs
- [`3D_OpenGL_Intro.py`](./3D_OpenGL_Intro.py) — Official Lab 03 PyOpenGL 3D template reference
- [`assignment3`](./assignment3) — Lab 03 assignment guidelines and projection references

## Template Compliance Rules

All rendering, animation, and input must strictly use functions present in `3D_OpenGL_Intro.py`:
- **Transforms & Color:** `glPushMatrix`, `glPopMatrix`, `glTranslatef`, `glRotatef`, `glScalef`, `glColor3f`
- **Camera & Projection:** `gluPerspective`, `gluLookAt`, `gluOrtho2D`
- **Primitives:** `glutSolidCube`, `gluCylinder`, `gluSphere`, `GL_QUADS`, `GL_POINTS`
- **Loop & Input:** `glutIdleFunc`, `glutKeyboardFunc`, `glutSpecialFunc`, `glutMouseFunc`, `glutBitmapCharacter`
- **Not allowed:** `glutTimerFunc`, `GL_LINES`, `GL_TRIANGLES`, `glLight*`, `glEnable`, textures, or external 3D models.
