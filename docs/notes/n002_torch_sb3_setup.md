# PyTorch and Stable-Baselines3 Setup

PyTorch and Stable-Baselines3 are intentionally not part of the initial Poetry setup.

Stable-Baselines3 depends on PyTorch, so adding `stable-baselines3` would also install `torch` transitively. That is not ideal before deciding where training will run:

- local CPU
- local CUDA GPU
- remote SSH/GPU machine

## Later Setup

After choosing the target execution environment, install PyTorch using the command recommended by the official PyTorch selector for that machine.

Then add Stable-Baselines3 inside `impl/`, because it is part of the runnable implementation dependency set:

```sh
cd impl
poetry add stable-baselines3
```

Do not add Stable-Baselines3 only at the repo root unless it is being used strictly for exploratory notebooks. The final runnable project should declare its implementation dependencies in `impl/pyproject.toml`.
