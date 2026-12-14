# Campus Crisis — First Response

A standalone desktop Python/Pygame game prototype. Command one rescue agent,
protect a stranded student from a patrolling zombie, and escort the student to
the green Safe Zone within three minutes.

## Run on this computer (PowerShell)

```powershell
cd "C:\Users\Srushti Maurya\OneDrive\WebDevlopment Projects\AI PROJECT"
.\.venv\Scripts\python.exe main.py
```

Or double-click `run.bat`. No environment activation is required.

## Setup on another computer

Install Python 3.10 or newer, then run in this project folder:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

## Play

| Input | Action |
| --- | --- |
| WASD | Move the blue Commander |
| Shift + WASD | Run (increases zombie detection distance) |
| Space | Strike a nearby zombie; three hits defeat it |
| Click gold Rescuer / Tab | Select / toggle teammate selection |
| E | Pick up a nearby item; otherwise send the selected Rescuer to the student |
| F | Selected Rescuer follows Commander |
| H | Selected Rescuer holds position |
| P | Pause / resume |
| F3 | Toggle AI paths and state labels |
| Alt (hold) | Show every character's name (normally only yours, students calling for help and zombie targets) |
| R | Restart |
| F11 | Switch between fullscreen (the default) and a resizable window |
| Esc | Pause; on the pause or result screen, back to the main menu; on the main menu, quit |

The Rescuer starts selected. Press E to dispatch, then head east along the
central road to protect them. The purple student waits just east of Science.
Stay close and use Space against the zombie. The student follows the Rescuer
once contacted. The Commander, Rescuer, and student must survive; the Medic
and the two Defenders support the mission autonomously.

## Multi-agent behavior

The Commander assigns the rescue task. The Medic and Defenders make their own
choices with the shared scoring rule `priority + role suitability - distance -
risk`, displayed in **AI TASK ALLOCATION** on the right side of the game.

- The **Scout** explores a route through the fog-covered campus, reveals nearby
  map tiles, and broadcasts the first survivor and zombie sightings. A rescue
  order can be queued at any time, but the Rescuer waits until the Scout has
  found the student.
- The **Medic** selects the most urgent nearby patient, uses up to three
  medkits, and returns to supporting the escort when nobody needs treatment.
- Two **Defenders** each select the teammate facing the largest zombie threat,
  move to intercept, attack at close range, and deliberately draw the
  zombie's attention away from the rescue party. They split up: each takes a
  zombie the other is not already fighting, and only double up when every
  sighted zombie is covered. With nothing in sight, Defender 1 guards the Safe
  Zone and Defender 2 covers the Rescuer in the field while any zombie is still
  at large; once every zombie is down, both stand guard. If you play the
  Defender role you control Defender 1 and Defender 2 stays an AI partner.

## Verify

```powershell
.\.venv\Scripts\python.exe -m unittest discover -v
.\.venv\Scripts\python.exe main.py --smoke-test
.\.venv\Scripts\python.exe main.py --screenshot preview.png
```

The smoke test uses SDL's headless driver to run 120 update/render frames.
Unit tests cover navigation, collisions, rescue completion, combat, zombie
search, orders, and mission failure. They do not replace human playtesting.

## Implementation and current scope

- `world.py`: deterministic simulation, A*, collision and line-of-sight checks,
  zombie states and rescue/follow/hold behavior. No rendering dependency.
- `main.py`: desktop window, input, rendering, animation, HUD and overlays.
- `sprites.py`: the painted semi-realistic characters, drawn in code (standing
  and two walking frames per role, mirrored to face either way).
- `fog.py`: the drifting cloud fog over unscouted campus.
- `test_game.py`: automated simulation, fog and sprite tests.

The characters are drawn entirely in code by `sprites.py`, so they need no
image files. The game uses the CC0-licensed **Topdown (Shooter) Pack** by
Kenney for its ground artwork. The original downloaded ZIP is in
`assets/source/`, its extracted files are in `assets/kenney-top-down-shooter/`,
and the license is preserved as `assets/LICENSE-KENNEY-TOP-DOWN-SHOOTER.txt`.
See `CREDITS.md`. Pygame Community Edition supplies the `pygame` module.

This first slice has one mission, one teammate, one student and one zombie.
Buildings are solid obstacles; interiors, audio, inventory, specialized team
roles, task auctions, advanced crowd avoidance and external sprite sheets are
future work. Agents use distance and line of sight, not directional vision
cones. Characters may overlap; this is not yet cooperative pathfinding.
