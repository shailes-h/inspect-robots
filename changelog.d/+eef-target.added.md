**Core:** `ActionSemantics.agent_eef_target` gives a language-model policy a
`move_eef` tool that names an absolute end-effector position, quaternion and
gripper target and plays it as bounded `eef_delta_pose` steps.
`ActionSemantics.max_chunk_steps` caps one motion or `sleep`, so the policy
sees a new observation at least that often. `eef_delta_pose` spaces may now use
`axis_angle` or `euler_xyz` increments, and their per-step limit also bounds
the total translation length.
