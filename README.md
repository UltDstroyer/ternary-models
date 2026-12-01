# Ternary models

Two projects on training and evaluating models with ternary weights.

| Project | Focus |
| --- | --- |
| [ternary-training](./ternary-training) | Controlled comparisons of training methods. The first experiment compares full precision, ternary weights from the start, and delayed ternarization. |
| [ternary-recurrence](./ternary-recurrence) | A byte-level language model that reuses a ternary transformer core, with experiments on memory and adaptive halting. |

## Clone both projects

```sh
git clone --recurse-submodules https://github.com/UltDstroyer/ternary-models.git
cd ternary-models
```

If you already cloned the hub, run `git submodule update --init --recursive`. Each directory pins a commit in its own repository. See the component READMEs for experiment status and run commands.
