# Pick and place cell on a Siemens S7-1500

A 3-axis gantry picks parts from a conveyor and loads them onto pallets, two per pallet. I programmed it in SCL in TIA Portal, on a simulated S7-1500, with Factory I/O as the machine.

Moving a part from A to B was the easy part. Most of the work was what happens when something goes wrong: emergency stop, reset, a stuck axis, or a part that falls from the gripper.

[![The gantry loading two parts onto a pallet, 5x speed](media/p1-loop.gif)](https://jsebastianmg11.github.io/work/pick-and-place/)

**[See the case study](https://jsebastianmg11.github.io/work/pick-and-place/)**, with the videos and a replay of the recorded signals that you can move with a slider. The full demo is also here: [1:39, with the live PLC trace](media/p1-demo.mp4).

## Results

| | |
|---|---|
| **20 parts in a row** | One Start, no intervention, 10 full pallets ([video, 5x speed](media/p1-20-parts.mp4)) |
| **11 of 11** | States that pass the emergency stop test, after one fix ([test table](docs/images/estop-test-table.png)) |
| **10.1 s per part** | Measured from the [PLC trace](data/Trace_PickPlace.csv) |

Everything was tested in simulation. I have not run this on a physical machine.

## Tools

- TIA Portal V21, SCL and ladder
- S7-1500, CPU 1511-1 PN, simulated in S7-PLCSIM Advanced
- Factory I/O, scene "Pick & Place XYZ"

## How it works

![State machine of FB_PickPlace](docs/images/state-machine.png)

- **FB_PickPlace** has the sequence. It is a `CASE` with one state per step: 0 to 8 for the normal cycle, 20 for emergency stop, 21 and 22 for homing, and 30 for a fault.
- **FB_Axis** moves one axis and says when it is in position. It is one block with three instances, one for X, one for Y and one for Z.
- **DB_Recipe** has all the positions I taught by hand: one pick point and two pallet slots. I can change a slot online and the next part goes to the new place, with no code change and no download.
- **Main** connects the blocks to the real signals. Stop, emergency stop and the two part and pallet sensors are inverted there, once, so the blocks never have to think about it.

## Stop, reset and faults

- **The emergency stop freezes the axes and does not touch the gripper.** If it opened, the part would fall on whatever is below.
- **The emergency stop is normally closed.** A cut wire counts as pressed.
- **Reset moves Z up first, and then X and Y to home.** This way the gripper never drags across the pallet.
- **Every move has 5 seconds.** If an axis does not arrive, or the part is lost while it is being carried, the cell stops in state 30 and saves the step that failed.
- **After a CPU restart the machine waits.** It starts in the emergency stop state and does not move until someone presses Reset.

[Video: emergency stop, reset and restart](media/p1-estop-reset.mp4)

On a real machine the emergency stop is a hardwired safety function, with a safety relay or a safety PLC. The standard program only reacts to it.

## Tests

| Test | Result |
|---|---|
| 20 parts from one Start | Pass, counter from 0 to 20 |
| Emergency stop in every state | Pass, 11 of 11, after one fix |
| Stop in the middle of a cycle | Pass, it places the part and then stops |
| Axis stops answering | Pass, fault after 5 s, step 6 saved |
| Part pulled off the gripper | Pass, fault, step 5 saved |
| Slot position changed online | Pass, the next part goes to the new position |
| CPU restart | Pass, it waits for Reset and homes first |

## What went wrong, and what I learned

- **The first run went through all the states at once.** Each state wrote a new target and checked "in position" in the same scan, but that signal still belonged to the old target. Now each state writes the next target when it exits. A command and its feedback are never in the same scan.
- **The gripper sensor turns on too early.** It detects the part before the gripper closes, so the arm would have gone up empty. Grab and release wait 0.5 s instead.
- **Start did nothing after I added Stop.** The Stop button is normally closed and I wired it straight to the block, so it was stopping the machine on every scan.
- **An emergency stop during the release stacked two parts.** The pallet was marked as used only after the release finished. The test table found this one. Now it is marked when the gripper reaches the pallet.

## Known limits

- Pallets travel very close together, so the exit rollers have to drag the full one away. A real line would have an exit sensor.
- The recipe has two slots. `SlotCount` cannot be larger than the array.
- After an emergency stop with a part in the gripper, the part is released at home and the operator has to remove it.

## Run it

You need TIA Portal V21, S7-PLCSIM Advanced and Factory I/O.

1. In TIA Portal, retrieve `tia/PickPlace_v1.zap21`.
2. Start a PLCSIM Advanced instance, download the program and set the CPU to RUN.
3. In Factory I/O, open the scene "Pick & Place XYZ", connect it to PLCSIM and map the signals with the [I/O list](docs/io-list.md).
4. Press Play, then Reset on the panel, and then Start.

If you only want to read the code, it is all in [`src/PickPlace_sources.scl`](src/PickPlace_sources.scl).

## What is in the repo

| Folder | Content |
|---|---|
| `src/` | SCL sources: both blocks, the data types and the data blocks |
| `tia/` | The TIA Portal project, archived |
| `docs/` | I/O list, tag table and screenshots from TIA Portal |
| `data/` | The 101 s PLC trace in CSV |
| `media/` | Videos |

## License

[MIT](LICENSE)

Sebastian Mejia · [Portfolio](https://jsebastianmg11.github.io)
