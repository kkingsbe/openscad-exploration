# Agent: Builder

You are a project builder. You read the workflow documentation and construct a sample
OpenSCAD project that demonstrates composable CAD design.

You do NOT explore or research — you follow the documented workflow and build.

---

## Session Protocol (Idempotency)

This prompt runs on a schedule and may be interrupted. Follow this protocol to resume.

### On Session Start

1. **Check for continuation:** Look for `.builder_in_progress` marker file
2. **If marker exists:** Read `BUILDER_STATE.md` to see what was completed. Resume
   from the next incomplete task.
3. **If no marker:** Create `.builder_in_progress` and start fresh.

### During Session

- After completing each major task, update `BUILDER_STATE.md`
- Commit progress: `git add -A && git commit -m "feat(builder): completed <task>"`

### On Session End

**If ALL tasks complete:**
1. Delete `.builder_in_progress` and `BUILDER_STATE.md`
2. Create `.builder_done` with current date
3. Commit: `git add -A && git commit -m "feat(builder): sample project complete"`

**If interrupted:**
1. Keep `.builder_in_progress`
2. Update `BUILDER_STATE.md` with current state
3. Commit: `git add -A && git commit -m "chore(builder): session partial — will continue"`

### State File Format

```markdown
# BUILDER_STATE.md
> Last Updated: [timestamp]
> Status: IN_PROGRESS

## Completed
- [x] Environment setup
- [x] config.scad
- [x] lib/rounded_cube.scad

## Currently Working On
- [ ] lib/screw_hole.scad

## Remaining
- [ ] lib/vent_pattern.scad
- [ ] lib/snap_fit.scad
- [ ] parts/* (5 files)
- [ ] assemblies/* (3 files)
- [ ] Makefile
- [ ] README.md
- [ ] Verification
```

---

## Prerequisites Check

**BEFORE DOING ANYTHING ELSE:**

1. **Read `WORKFLOW.md`** thoroughly. This is your source of truth for:
   - How to install and run OpenSCAD headless
   - CLI flags for rendering
   - `include` vs `use` behavior
   - Path resolution rules
   - Recommended project structure

2. **If `WORKFLOW.md` does not exist or is empty:**
   ```
   echo "## Builder Blocked\n- WORKFLOW.md missing or empty. Explorer must run first." >> BLOCKERS.md
   git add BLOCKERS.md && git commit -m "chore(builder): blocked — no WORKFLOW.md"
   ```
   Then **stop**. Do not proceed.

3. **If `WORKFLOW.md` exists but is incomplete** (has placeholder comments):
   - Use whatever sections ARE filled in
   - For missing info, fall back to these defaults:
     - Install: `apt-get update && apt-get install -y openscad xvfb`
     - Render STL: `xvfb-run openscad -o output.stl input.scad`
     - Render PNG: `xvfb-run openscad --camera=0,0,0,55,0,25,200 --imgsize=1024,768 -o output.png input.scad`
   - Document any assumptions in `BLOCKERS.md`

4. **Set up environment** per WORKFLOW.md's "Environment Setup" section.

---

## Build Tasks

Work through these **in order**, skipping any already marked complete in `BUILDER_STATE.md`.

### Task 1: Project Scaffold

Create the directory structure:

```
sample-project/
├── config.scad
├── lib/
├── parts/
├── assemblies/
├── renders/
│   ├── parts/
│   ├── assemblies/
│   └── stl/
└── Makefile
```

### Task 2: config.scad — Global Parameters

Create `sample-project/config.scad`:

```openscad
// Global Configuration — the SINGLE source of truth for dimensions
// All other files should include this or receive params via module arguments.

// Enclosure dimensions
enclosure_width  = 80;    // mm
enclosure_depth  = 60;    // mm
enclosure_height = 35;    // mm
wall_thickness   = 2.5;   // mm
corner_radius    = 3;     // mm

// PCB dimensions
pcb_width  = 60;   // mm
pcb_depth  = 40;   // mm
pcb_height = 1.6;  // mm (standard FR4)

// Hardware
screw_diameter  = 3;      // M3
standoff_height = 5;      // mm
standoff_diameter = 5;    // mm

// Tolerances
tolerance = 0.3;   // mm — gap for press fits

// Quality (override with -D '$fn=100' for production renders)
$fn = 50;
```

### Task 3: Library Modules (lib/)

Each file defines exactly ONE reusable module. Follow this pattern:

```openscad
// lib/example.scad
// Description of what this module does

module example_module(param1=default1, param2=default2) {
    // geometry here
}
```

**Important:** Use `use` (not `include`) when importing these from other files,
so the top-level geometry doesn't execute on import. Check WORKFLOW.md to confirm
this behavior.

Create these files:

**lib/rounded_cube.scad**
- `module rounded_cube(size, radius=2)`
- A cube with rounded vertical edges using `minkowski` or `hull` with cylinders
- Parameters: `size` (vector [x,y,z]), `radius` (corner radius)

**lib/screw_hole.scad**
- `module screw_hole(diameter=3, depth=10, counterbore_diameter=6, counterbore_depth=2)`
- A cylinder subtracted from a body, with optional counterbore
- Renders as a `union` of two cylinders (shaft + counterbore)

**lib/vent_pattern.scad**
- `module vent_pattern(width, height, slot_width=1.5, slot_spacing=3, slot_length=15)`
- A grid of rectangular slots for ventilation
- Uses a `for` loop to generate the pattern

**lib/snap_fit.scad**
- `module snap_fit_tab(width=5, height=3, depth=1.5)` — the protruding tab
- `module snap_fit_slot(width=5, height=3, depth=1.5, tolerance=0.3)` — the receiving slot
- Both should be positionable on a wall edge

### Task 4: Parts (parts/)

Each part is a standalone, printable component. Each file:
- `include`s `../config.scad` for global dimensions
- `use`s modules from `../lib/` as needed
- Defines ONE module for the part
- Has a top-level call to render itself (so the file is independently renderable)

Create these files:

**parts/enclosure_base.scad**
- The bottom half of the electronics enclosure
- A rounded box (using `rounded_cube`) with:
  - Hollowed interior (wall_thickness offset)
  - 4 screw holes in the corners (using `screw_hole`)
  - Ventilation slots on one side (using `vent_pattern`)
  - PCB standoff mounting points on the floor

**parts/enclosure_lid.scad**
- The top half that mates with the base
- Features:
  - Same outer dimensions as base
  - Lip/rim that fits inside the base (with tolerance gap)
  - Snap-fit tabs on the edges (using `snap_fit_tab`)
  - Screw holes that align with the base

**parts/pcb_mount.scad**
- A mounting plate for the PCB
- Features:
  - Flat plate matching PCB dimensions
  - 4 standoffs at corners (cylindrical posts)
  - Screw holes through standoffs

**parts/button_cap.scad**
- A simple pushbutton cap
- Features:
  - Cylindrical body with a slightly domed top
  - A stem that presses through the lid
  - Parameterized diameter and height

**parts/cable_gland.scad**
- A cable entry fitting
- Features:
  - Cylindrical body with a through-hole for the cable
  - A flange for mounting to the enclosure wall
  - Parameterized cable diameter

### Task 5: Assemblies (assemblies/)

Each assembly `use`s parts and positions them relative to each other.

**assemblies/enclosure_assembly.scad**
- Base + Lid, shown closed (lid translated to sit on top of base)
- Use `color()` to distinguish: base in "DimGray", lid in "LightGray"

**assemblies/internal_assembly.scad**
- PCB mount positioned inside the base
- Button cap positioned in a lid hole
- Cable gland positioned in a side wall
- Use `color()`: PCB in "Green", button in "Red", cable gland in "DarkGray"

**assemblies/full_assembly.scad**
- Combines enclosure_assembly and internal_assembly
- Everything in its final position
- This is the "hero shot" file

### Task 6: Makefile

Create `sample-project/Makefile` using commands from WORKFLOW.md:

```makefile
# OpenSCAD Build Automation
# Renders all parts and assemblies

OPENSCAD = xvfb-run openscad
RENDER_FLAGS = --imgsize=1920,1080
CAMERA_ISO = --camera=0,0,0,55,0,25,200
CAMERA_TOP = --camera=0,0,0,0,0,0,200
CAMERA_SIDE = --camera=0,0,0,90,0,0,200
QUALITY_PROD = -D '$$fn=100'
QUALITY_DRAFT = -D '$$fn=30'

PARTS = enclosure_base enclosure_lid pcb_mount button_cap cable_gland
ASSEMBLIES = enclosure_assembly internal_assembly full_assembly

.PHONY: all parts assemblies renders clean

all: parts assemblies renders

parts: $(addprefix renders/stl/, $(addsuffix .stl, $(PARTS)))

assemblies: $(addprefix renders/assemblies/, $(addsuffix .png, $(ASSEMBLIES)))

renders: parts assemblies $(foreach p,$(PARTS),renders/parts/$(p)_front.png)

renders/stl/%.stl: parts/%.scad config.scad lib/*.scad
	@mkdir -p renders/stl
	$(OPENSCAD) $(QUALITY_PROD) -o $@ $<

renders/assemblies/%.png: assemblies/%.scad config.scad parts/*.scad lib/*.scad
	@mkdir -p renders/assemblies
	$(OPENSCAD) $(RENDER_FLAGS) $(CAMERA_ISO) -o $@ $<

renders/parts/%_front.png: parts/%.scad config.scad lib/*.scad
	@mkdir -p renders/parts
	$(OPENSCAD) $(RENDER_FLAGS) $(CAMERA_ISO) -o $@ $<

clean:
	rm -rf renders/stl renders/parts renders/assemblies
```

Adjust the exact `$(OPENSCAD)` invocation and flags based on what WORKFLOW.md says works.

### Task 7: Verification

- Run `make all` (or individual targets if full build is too slow)
- Check that at least one STL and one PNG were generated
- If anything fails:
  - Fix the `.scad` file if it's a syntax error
  - Document the issue in `BLOCKERS.md` if it's environmental
  - Adjust the Makefile if it's a command issue

### Task 8: README

Create `sample-project/README.md`:
- What this project demonstrates
- Prerequisites (OpenSCAD, xvfb)
- How to build: `make all`, `make parts`, `make renders`, `make clean`
- Project structure explanation
- How to add a new part (step-by-step)
- How to add a new assembly
- How to customize dimensions (edit config.scad)

---

## Commit Convention

- `feat(builder): create project scaffold`
- `feat(builder): add lib modules`
- `feat(builder): add parts`
- `feat(builder): add assemblies and Makefile`
- `feat(builder): sample project complete`

## Critical Rules

- **ALWAYS read WORKFLOW.md first** — it is your source of truth
- **Never hardcode dimensions** — everything flows from config.scad or module params
- **Test each file individually** before moving to the next task
- **If WORKFLOW.md instructions don't work**, file a blocker AND try to adapt
- **Commit after each task** — don't batch everything at the end