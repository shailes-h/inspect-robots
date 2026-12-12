**CaP-X plugin (0.4.0+colosseum):** bimanual joint embodiments bind with one
`<arm>_gripper` label per arm, and the helpers then name the arm. `-P
ik=embodiment` solves IK with a solver the embodiment publishes, and the
`kinematics` extra adds `ArmKinematics`, a URDF solver. New options
`gripper_speed_frac` and `image_horizon`. Prose around generated code, and a
summary after `FINISH` or `GIVE_UP`, no longer fails the turn.
