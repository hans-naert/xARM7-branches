# Branch comparison

This overview describes the five local checkouts at their current commits on
2 December 2026. The feature-branch changes below are compared with their
common ancestor with `main`, not necessarily with the latest `main` files.
The branches have diverged: none of the four feature branches includes the
latest `main` commit (`93990b5`, "Feedback added to the repo").

| Branch | Checked-out commit | Main focus |
| --- | --- | --- |
| [main](main/) | `93990b5` | Base ROS 2 / MoveIt development environment and example scripts. |
| [brighten](brighten/) | `cb5fd7e` | Draughts-board setup, simulated moves and physical robot/gripper control. |
| [keano](keano/) | `2e06f65` | A combined draughts-board scene and movement script, including gripper work. |
| [Senne](Senne/) | `c5e7581` | Draughts-board scripts plus additional keyboard and robot-control experiments. |
| [Xbox-controller-integratie](Xbox-controller-integratie/) | `6728fa0` | Builds on `keano` and adds an Xbox controller script and another board script. |

## main

The baseline provides a Docker environment for ROS 2 Humble, MoveIt planner
and Servo, with simulation and physical robot launch options. Its
[README](main/README.md) documents setup and existing examples such as
`keypad_ctrl.py`, `simple_move.py` and `spawn_cube.py`.

The second-latest commit on this checkout, `354bd5d` ("Keano"), added:

- [opbouw.py](main/src/opbouw.py) to set up a draughts board and pieces in the
  MoveIt planning scene.
- [dammen1.py](main/src/dammen1.py) and
  [dammen_continue.py](main/src/dammen_continue.py) to move pieces.
- [volledig_bord_1.py](main/src/volledig_bord_1.py), combining scene setup
  and moves, and the board STL model.
- A Docker Compose display change from `:1` to `:0`.

This commit is also in `keano`'s history, but it is not the latest Keano
work: the local `keano` checkout has three later commits. The latest,
`2e06f65`, adds the populated `volledig_bord_2.py` with further board and
gripper work. Those later commits are not in the checked-out `main`.

## brighten

- Adds [dambord_move.py](brighten/src/dambord_move.py), with draughts-board
  moves, gripper logic and code for both ROS simulation and a physical xArm.
- Adds board setup, MoveIt board-node and pick-simulation scripts, plus board
  and cylinder STL assets.
- Updates the Docker setup and adds
  [pick-and-place tutorial documentation](brighten/doc/A01_pick_place_tutorials.md).
- Removes `src/spawn_cube.py` relative to the common ancestor.

## keano

- Adds [volledig_bord_2.py](keano/src/volledig_bord_2.py), combining board
  scene setup, motion planning and gripper-related functionality.
- Also changes `entrypoint.sh` and adds an `entrypoint.sh.bak` file.

## Senne

- Adds draughts-board movement and setup scripts and board STL assets, as
  well as a separate [board configuration](Senne/src/dambord_config.py).
- Adds keyboard and robot-control experiments, including
  [ros_key.py](Senne/src/ros_key.py), [ros_move.py](Senne/src/ros_move.py)
  and [keyboard.py](Senne/src/keyboard.py), and modifies `keypad_ctrl.py`.
- Shares some earlier board and tutorial work with `brighten`, but the two
  branches have different versions of several scripts.
- Removes `src/spawn_cube.py` relative to the common ancestor.

## Xbox-controller-integratie

- Contains the `keano` commit `2e06f65` and continues with further changes to
  [volledig_bord_2.py](Xbox-controller-integratie/src/volledig_bord_2.py).
- Adds [volledig_bord_3.py](Xbox-controller-integratie/src/volledig_bord_3.py)
  and [xbox_ctrl.py](Xbox-controller-integratie/src/xbox_ctrl.py), a ROS
  controller script. Its commit message states that the controller is not yet
  fully integrated.

## Important notes

- These descriptions reflect the checked-out commits, not necessarily the
  latest remote branches or uncommitted changes.
- The code and commit history were inspected; robot hardware and simulations
  were not tested as part of this comparison.
- Each folder is a separate Git submodule. The parent repository records a
  specific commit for each one; it does not automatically follow new branch
  commits.
