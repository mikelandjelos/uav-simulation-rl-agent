# Poetry Setup

This repo uses a two-level Poetry setup:

- root Poetry project: broad repo environment for research, notebooks, docs, and exploration
- `impl/` Poetry project: actual runnable implementation with a smaller dependency set

## Directory Roles

```text
.
├── pyproject.toml
├── poetry.lock
├── docs/
├── research/
└── impl/
    ├── pyproject.toml
    ├── poetry.lock
    └── src/
```

The root environment may depend on `impl/` as an editable path dependency, so notebooks and research scripts can import implementation code.

## Root Environment

Use from repo root:

```sh
poetry install
poetry shell
poetry run python ...
```

Install optional groups:

```sh
poetry install --with research,dev
```

Add research dependencies:

```sh
poetry add --group research jupyter ipykernel matplotlib pandas seaborn
```

Add root dev dependencies:

```sh
poetry add --group dev ruff pytest
```

Add `impl/` as editable dependency:

```sh
poetry add --editable ./impl
```

Equivalent `pyproject.toml` entry:

```toml
[tool.poetry.dependencies]
uav-rl = { path = "impl", develop = true }
```

## Implementation Environment

Use from `impl/`:

```sh
cd impl
poetry install
poetry shell
poetry run python -m uav_rl...
```

Add implementation dependencies:

```sh
poetry add gymnasium pyflyt pybullet numpy
```

Add implementation dev dependencies:

```sh
poetry add --group dev pytest ruff mypy
```

## Where Dependencies Go

```text
Needed by final runnable project?   -> add inside impl/
Needed only for notebooks/research? -> add at root, usually --group research
Needed for tests/formatting?        -> add in the project where the tool runs, usually --group dev
```

## Lock Files

Each Poetry project has its own lock file:

```text
poetry.lock
impl/poetry.lock
```

Update root dependencies:

```sh
poetry lock
poetry update
```

Update implementation dependencies:

```sh
cd impl
poetry lock
poetry update
```

## Running Implementation Code

From root, if `impl/` is installed as editable path dependency:

```sh
poetry run python -m uav_rl.train
```

From implementation environment:

```sh
cd impl
poetry run python -m uav_rl.train
```

## Jupyter Kernels

Root research kernel:

```sh
poetry add --group research ipykernel
poetry run python -m ipykernel install --user --name dl-drone-research --display-name "DL Drone Research"
```

Optional implementation kernel:

```sh
cd impl
poetry add --group dev ipykernel
poetry run python -m ipykernel install --user --name dl-drone-impl --display-name "DL Drone Impl"
```

## Useful Commands

```sh
poetry env info
poetry show
poetry show --tree
```

Remove dependencies:

```sh
poetry remove --group research seaborn
cd impl
poetry remove pybullet
```

## Recommended Workflow

Use the root environment for notebooks and research. Use the `impl/` environment to verify that the deliverable runs with only implementation dependencies. This prevents research-only packages from accidentally becoming required by the real project.

PyTorch and Stable-Baselines3 are deferred until the target CPU/GPU setup is known. See `docs/notes/n002_torch_sb3_setup.md`.

## Current Repo State

The setup currently implemented in this repo is:

- Root `pyproject.toml` uses `package-mode = false`, because the repo root is a workspace/research environment and not an installable package.
- Root environment depends on `impl/` as an editable path dependency:

```toml
uav-rl = { path = "impl", develop = true }
```

- Implementation package metadata lives in `impl/pyproject.toml`.
- Implementation distribution name is `uav-rl`.
- Implementation import package is `uav_rl`.
- Implementation package scaffold is `impl/src/uav_rl/__init__.py`.
- Root lock file is `poetry.lock`.
- Implementation lock file is `impl/poetry.lock`.

The setup was verified with:

```sh
poetry check
poetry install --with research,dev
poetry run python -c "import uav_rl; print(uav_rl.__name__, uav_rl.__version__)"
```

and from `impl/`:

```sh
poetry check
poetry install --with dev
poetry run python -c "import uav_rl; print(uav_rl.__name__, uav_rl.__version__)"
```

At the time of setup, both environments successfully imported `uav_rl 0.1.0`, and neither `torch` nor `stable-baselines3` was installed.
