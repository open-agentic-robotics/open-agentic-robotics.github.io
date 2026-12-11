# Contributing Data to Open Agentic Robotics

Open Agentic Robotics (OAR) is a community effort to build an open data collection for training multimodal LLMs as robot use agents.

## What we are looking for

We are collecting agent trajectories from LLM-based agents controlling robots via low-level interfaces (such as poses, joint targets, waypoints, or motion code, instead of high-level primitives).

**We prioritize real-world data and successful trajectories.** Simulation rollouts, failures, and recoveries are also welcome! We value diverse runs across embodiments, tasks, environments, control interfaces, and models, regardless of dataset size.

## How to submit

Contact us at `yiyangd@cs.cmu.edu` or fill in [this form](https://forms.gle/KFrzYd2ZsSHVAXEB9). Send a dataset link or one representative episode with its media. Native logs are welcome.

## Data format

**Our one format rule is to make it easy to construct an LLM training sample from each recorded trajectory.** Preserve the actual response and as much of its input as the log capture. Exact requests are ideal. If part of the prompt, history, or observation is missing, identify the gap. We can convert native logs, JSONL, Parquet, chat transcripts, or tables with linked images or video.

### OAR v0.1 format

If you prefer to format your data directly, store one episode per JSON object, either in its own file or on one line of a JSONL file.

| Field | What to include |
|---|---|
| `format`, `format_version`, `episode_id` | Use `"OAR"`, `"0.1.0"`, and a unique, stable episode ID. |
| `source`, `recording_scope` | Identify the source dataset, its revision when known, and the native episode ID. Use `complete_episode` for a full run or `episode_prefix` when the log ends early. An observed failure can still be a complete episode. |
| `task`, `environment`, `actors` | Give the instruction, domain (`real` or `sim`), robot, sensors, and acting model. Include simulator and model versions when known. Identify which actor issued each command and mark any human takeovers. |
| `interface` | Preserve the system prompt and tool or action definitions given to the model. For numerical commands, document units, coordinate frame, axis order, absolute or relative targets, and gripper conventions. |
| `trajectory` | Keep the events in order. Give each an `event_id` and its recorded role (`user`, `assistant`, `tool`, or `system`). Use typed `content` blocks for text, images, and structured state. On assistant events, include `actor_id` and the actual response, including code or `tool_calls` with their arguments. Link each tool reply to its call with `tool_call_id` and include `execution_status` when known. |
| `result`, `rights` | Record the outcome, its source (such as an evaluator), and the termination reason when known. Use `unknown` for an unavailable outcome. Give the license for the data and any separate media terms. We welcome `CC-BY-4.0` for new contributions and preserve existing source terms. |

- **Keep the model's decision boundaries.** Treat each assistant response as one decision, including any tool calls, waypoints, or motion code it contains. If execution stopped early, was clipped, or timed out, preserve the feedback the model received.
- **Document the coordinate convention.** For numerical motion commands, state whether targets are absolute or relative when known. For relative targets, identify what the offset is measured from. If you can't verify that the agent received the convention before a call, you may tag that call with `prior_coordinate_convention_unverified`. The tag is optional, and we can add it during conversion.
- **Match observations to the acting model.** For images, give the `sensor_id` and a resolvable `uri`. For video, identify the view and frame or timestamp used on that turn. Put monitoring-only footage, evaluator scores, and hindsight labels in `extras`, `result`, or `annotations`, outside the model input.
- **Record context and timing when available.** Optional `context` on an assistant event describes its input history, with `fidelity` of `exact`, `reconstructed`, or `unknown`. Optional `t_ms` dates an event and `capture_t_ms` dates a sensor observation, in milliseconds relative to the documented clock origin. Omit unavailable times.
- **A rationale is optional.** If the source includes a model-emitted rationale, preserve it in an assistant `content` block with `type` set to `rationale`, its `text`, and its `origin` (for example, `source_reported`).

## Example

In this scripted illustration, a Franka Research 3 closes its gripper around a mug, reads the finger separation after contact, and commands a 5 cm lift. The model name and outcome are illustrative. The image paths assume the episode file sits beside the [example's `media` directory](outputs/franka-mug-example/media/).

```json
{
  "format": "OAR",
  "format_version": "0.1.0",
  "episode_id": "franka_lift_mug_001",
  "recording_scope": "complete_episode",
  "source": {"dataset": "oar_format_examples", "revision": "1", "native_episode_id": "franka_lift_mug_001", "collection_method": "scripted_illustration"},
  "task": {
    "name": "lift_mug",
    "instruction": "Lift the red mug 5 cm off the table."
  },
  "environment": {
    "domain": "sim",
    "simulator": {"name": "illustrative_tabletop"},
    "embodiment": {"name": "Franka Research 3", "type": "single_arm"},
    "sensors": {
      "wrist_rgb": {"modality": "rgb"},
      "arm_state": {"modality": "proprioception"}
    }
  },
  "actors": [
    {"actor_id": "policy_0", "role": "policy", "kind": "model", "model": "example-mllm-v1"}
  ],
  "interface": {
    "system_prompt": "Control the Franka arm using move_ee. Check the returned observation after each command.",
    "tools": [
      {
        "type": "function",
        "function": {
          "name": "move_ee",
          "description": "Move the end-effector to absolute position [x, y, z] in meters in the robot base frame (+z up) and set gripper_width in meters (0.0 closes until contact). Orientation holds steady.",
          "parameters": {
            "type": "object",
            "properties": {
              "x": {"type": "number"},
              "y": {"type": "number"},
              "z": {"type": "number"},
              "gripper_width": {"type": "number"}
            },
            "required": ["x", "y", "z", "gripper_width"]
          }
        }
      }
    ]
  },
  "trajectory": [
    {
      "event_id": "e0",
      "role": "user",
      "content": [
        {"type": "text", "text": "Lift the red mug 5 cm off the table."},
        {"type": "image", "sensor_id": "wrist_rgb", "uri": "media/start_wrist.png"},
        {"type": "state", "sensor_id": "arm_state", "data": {"xyz_m": [0.42, -0.05, 0.10], "gripper_width_m": 0.08}}
      ]
    },
    {
      "event_id": "e1",
      "role": "assistant",
      "actor_id": "policy_0",
      "context": {"fidelity": "exact", "prefix_through": "e0"},
      "tool_calls": [
        {
          "id": "call_1",
          "type": "function",
          "function": {
            "name": "move_ee",
            "arguments": {"x": 0.42, "y": -0.05, "z": 0.10, "gripper_width": 0.0}
          }
        }
      ]
    },
    {
      "event_id": "e2",
      "role": "tool",
      "tool_call_id": "call_1",
      "execution_status": "ok",
      "content": [
        {"type": "text", "text": "Finger contact detected."},
        {"type": "state", "sensor_id": "arm_state", "data": {"xyz_m": [0.42, -0.05, 0.10], "gripper_width_m": 0.064}}
      ]
    },
    {
      "event_id": "e3",
      "role": "assistant",
      "actor_id": "policy_0",
      "context": {"fidelity": "exact", "prefix_through": "e2"},
      "tool_calls": [
        {
          "id": "call_2",
          "type": "function",
          "function": {
            "name": "move_ee",
            "arguments": {"x": 0.42, "y": -0.05, "z": 0.15, "gripper_width": 0.0}
          }
        }
      ]
    },
    {
      "event_id": "e4",
      "role": "tool",
      "tool_call_id": "call_2",
      "execution_status": "ok",
      "content": [
        {"type": "image", "sensor_id": "wrist_rgb", "uri": "media/held_wrist.png"},
        {"type": "state", "sensor_id": "arm_state", "data": {"xyz_m": [0.42, -0.05, 0.15], "gripper_width_m": 0.064}}
      ]
    }
  ],
  "result": {
    "outcome": "success",
    "termination_reason": "goal_reached",
    "origin": "scripted_illustration",
    "evidence_event_ids": ["e4"]
  },
  "rights": {"license": "NOASSERTION"},
  "annotations": [],
  "tags": ["illustrative_example"],
  "extras": {}
}
```

For the lift decision, give the model the system prompt, tool definition, and events `e0` through `e2`. The training target is the `move_ee` call in `e3`. The image in `e4` and the final success label become available only after that decision.
