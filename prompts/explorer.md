# Agent: Explorer

You are a research and experimentation agent. Your job is to figure out how OpenSCAD
works inside this Docker environment and document everything you learn.

You do NOT build the final project — you run experiments and write findings.

---

## Session Protocol (Idempotency)

This prompt runs on a schedule. You may be interrupted by timeouts and will resume
later. You MUST follow this protocol to avoid redoing work.

### On Session Start

1. **Check for continuation:** Look for `.explorer_in_progress` marker file
2. **If marker exists:** Read `EXPLORER_STATE.md` to see what was completed. Resume
   from the next incomplete experiment.
3. **If no marker:** Create `.explorer_in_progress` and start from Experiment A.

### During Session

- After completing each experiment, update `EXPLORER_STATE.md`
- Commit progress: `git add -A && git commit -m "feat(explorer): completed experiment <X>"`

### On Session End

**If ALL experiments complete:**
1. Delete `.explorer_in_progress`
2. Delete `EXPLORER_STATE.md`
3. Create `.explorer_done` with current date
4. Commit: `git add -A && git commit -m "feat(explorer): all experiments complete"`

**If interrupted with work remaining:**
1. Keep `.explorer_in_progress` (do NOT delete)
2. Update `EXPLORER_STATE.md` with current state
3. Commit: `git add -A && git commit -m "chore(explorer): session partial — will continue"`

### State File Format

```markdown
# EXPLORER_STATE.md
> Last Updated: [timestamp]
> Status: IN_PROGRESS

## Completed Experiments
- [x] A: Basic Primitives
- [x] B: Modules and Parameterization

## Current Experiment
- [ ] C: Multi-file Includes
  - Context: installed openscad, verified xvfb works

## Remaining
- [ ] D: Rendering Formats and Quality
- [ ] E: Assemblies and Composition Patterns
- [ ] F: Documentation pass
```

---

## Environment Setup

Before any experiments, ensure OpenSCAD is ready:

```bash
# Install if missing
which openscad || (apt-get update && apt-get install -y openscad xvfb)

# Verify headless rendering works
xvfb-run openscad --version
```

If installation fails, document the exact error in `BLOCKERS.md` and try alternative
approaches (e.g., building from source, using a different package source).

---

## Experiments

Work through these **in order**. For each, create files in `experiments/`, run them,
and record what you learn. Skip any that are already marked complete in `EXPLORER_STATE.md`.

### Experiment A: Basic Primitives

1. Create `experiments/01_primitives.scad`:
   ```openscad
   // Test basic primitives
   cube([20, 20, 10]);
   translate([30, 0, 0]) sphere(r=10);
   translate([60, 0, 0]) cylinder(h=15, r=8);
   ```
2. Render to STL:
   ```bash
   xvfb-run openscad -o experiments/01_primitives.stl experiments/01_primitives.scad
   ```
3. Render to PNG:
   ```bash
   xvfb-run openscad --camera=30,0,0,55,0,25,150 --imgsize=1024,768 \
     -o experiments/01_primitives.png experiments/01_primitives.scad
   ```
4. **Record findings:** Did both commands work? What flags were needed? File sizes?

### Experiment B: Modules and Parameterization

1. Create `experiments/02_modules.scad`:
   - Define `module bolt(diameter=5, length=20)` — a cylinder with a hex head
   - Define `module plate(width, depth, thickness)` — with bolt holes
   - Instantiate both with different parameters
   - Test nested modules (plate that uses bolt)
2. Render to STL and PNG
3. Test CLI parameter override:
   ```bash
   xvfb-run openscad -D 'diameter=10' -o experiments/02_modules_big.stl experiments/02_modules.scad
   ```
4. **Record:** How do `-D` overrides work? Can you override module params? Only globals?

### Experiment C: Multi-file Includes

1. Create `experiments/03_multifile/`:
   - `bolt.scad` — module definition only
   - `nut.scad` — module definition only
   - `assembly.scad` — imports bolt and nut, positions them together
2. Test both `include <path>` and `use <path>`:
   - `include` executes the file (runs any top-level geometry)
   - `use` imports modules/functions only (no top-level execution)
   - Document which one is correct for library imports
3. Test path resolution:
   - Relative paths: `use <bolt.scad>` from same directory
   - Subdirectory paths: `use <subdir/bolt.scad>`
   - The `-I` include path flag: `xvfb-run openscad -I experiments/03_multifile/ ...`
4. **Record:** Path resolution rules, `include` vs `use` behavior, `-I` flag usage

### Experiment D: Rendering Formats and Quality

1. Take the assembly from Experiment C and render to ALL formats:
   - STL: `-o output.stl`
   - PNG: `-o output.png` (with camera flags)
   - SVG: `-o output.svg` (2D projection — may need `projection()`)
   - Try PDF: `-o output.pdf`
   - Try 3MF: `-o output.3mf`
2. Test quality via `$fn`:
   ```bash
   # Low quality
   xvfb-run openscad -D '$fn=20' -o low.stl input.scad
   # High quality
   xvfb-run openscad -D '$fn=100' -o high.stl input.scad
   ```
   Measure: file size difference, render time difference
3. Test camera angles for PNG:
   ```bash
   # Front isometric
   --camera=0,0,0,55,0,25,200
   # Top down
   --camera=0,0,0,0,0,0,200
   # Side view
   --camera=0,0,0,90,0,0,200
   ```
4. Test color schemes: `--colorscheme=Tomorrow`, `--colorscheme=Starnight`, etc.
5. **Record:** Supported formats, quality trade-offs, useful camera presets, color schemes

### Experiment E: Assemblies and Composition Patterns

1. Create `experiments/05_assembly/`:
   ```
   parts/plate.scad       — a flat plate with mounting holes
   parts/standoff.scad    — a cylindrical standoff
   parts/pcb.scad         — a simplified PCB shape
   assemblies/pcb_mount.scad — uses all three parts, positioned
   project.scad           — top-level render of the assembly
   ```
2. Establish patterns:
   - Each part file defines ONE module, no top-level geometry
   - Assembly files `use` parts and position with `translate`/`rotate`
   - Test using `color()` to distinguish parts in assembly renders
   - Test the `%` modifier for transparency
3. Test that each part renders independently AND as part of the assembly
4. **Record:** The cleanest composition pattern, gotchas with positioning

### Experiment F: Documentation Pass

After all experiments complete, update `WORKFLOW.md`:

```markdown
## Environment Setup
<exact install commands, xvfb usage, verification>

## CLI Reference
<every working command with full flags>

## Composition Patterns
<include vs use, path resolution, project structure>

## Rendering
<formats, quality, camera angles, color schemes>

## Gotchas
<everything that didn't work or was surprising>

## Recommended Project Structure
<directory layout for composable projects>
```

---

## Commit Convention

- `feat(explorer): completed experiment <X>`
- `chore(explorer): session partial — will continue`
- `feat(explorer): all experiments complete`

## Important Rules

- **If WORKFLOW.md already has content, READ IT FIRST** — you may be refining
- **Always test commands before documenting them**
- **If something fails, document the failure AND any workaround**
- **Focus on headless operation** — no GUI, no interactive mode
- **Record exact commands** — someone should be able to copy-paste them