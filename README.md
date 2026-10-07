# acorn-omp-harness

This package adds [oh-my-pi](https://github.com/can1357/oh-my-pi) (`omp`) to acorn as an agent you can
pick. It's a manifest with no code: acorn runs `omp acp` and talks to it over ACP, the same way it
talks to any [contributed harness](https://github.com/jamesmacfie/acorn/blob/main/docs/plugin-authoring/harnesses.md).

## Install

1. Put `omp` on the Node's `PATH`. Version 18.7.0 is the one tested.
2. Give `omp` a default model, through `modelRoles.default` in its profile or by signing in. A fresh
   profile answers "No model selected" until it has one.
3. Post `{ "source": { "path": "<path to this folder>" } }` to `POST /v1/core/plugins/install`, or use
   **Settings > Plugins > Install…** and choose this folder.
4. Restart the Node.

`omp` keeps its own credentials. acorn passes through only the `OMP_*` environment variables, so
`OMP_PROFILE` selects an `omp` profile.

## What works

Sessions, permission requests, structured questions, model choice, resume, delegated runs, and
workflow steps all work. `omp` sends no subagent details over ACP, so its subagents show as ordinary
tool calls. The full capability matrix is in the
[phase 01 record](https://github.com/jamesmacfie/acorn/blob/e67db6f50/docs/future/pi/01-omp-harness.md).
