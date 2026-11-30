# Ex Anima

*Born from code. Shaped by imitation.*

Ex Anima is an embeddable C++ framework for learning behavior from demonstrations. It trains models offline and supports inference in applications that define their own observations and actions. The 2D combat sandbox records demonstrations and evaluates learned policies under fixed seeds.

## Repositories

| Repository | Purpose |
| --- | --- |
| [core](https://github.com/ex-anima/core) | Neural networks, offline training, inference, and behavioral cloning |
| [combat-sandbox](https://github.com/ex-anima/combat-sandbox) | 2D top-down environment for recording demonstrations and comparing behavior |
| [neural-visualizer](https://github.com/ex-anima/neural-visualizer) | Inspection of model structure and internal state |
| [experiment-suite](https://github.com/ex-anima/experiment-suite) | Repeatable experiment runs, benchmarking, and result analysis |
| [docs](https://github.com/ex-anima/docs) | Specifications, design decisions, and roadmap |

## Current release

[v0.1.2 for Windows x64](https://github.com/ex-anima/docs/releases/tag/v0.1.2) includes offline training, standalone inference, two example combat models, and a browser-based Neural Visualizer. The release reproduced both combat styles across all 48 held-out seeds in the standard arena. Run `start-visualizer.cmd` from the extracted ZIP to inspect the models and their training loss.

[Development status and validation](https://github.com/ex-anima/docs/blob/main/DEVELOPMENT_STATUS.md) · [Project plan](https://github.com/ex-anima/docs/blob/main/PROJECT_PLAN.md)
