### Hi, I'm Oliver 👋

I build machine-learning projects end to end: data, training on my own Mac Studio, evaluation on
held-out data, and demos that run in the browser. My work centers on thermal drone AI (counter-drone
tracking, search and rescue) and on keeping AI agents safe from prompt injection.

**Portfolio with a model card for every project: [ovbrav.github.io](https://ovbrav.github.io)**

#### Flagship projects

| Project | What it does | Headline result (held-out) |
|---|---|---|
| [thermal-drone-tracker](https://github.com/ovbrav/thermal-drone-tracker) | Tracks tiny drones in thermal video and says when they're out of view. Includes a [C++ edge build](https://github.com/ovbrav/thermal-drone-tracker/tree/main/cpp), a [camera detector](https://github.com/ovbrav/drone-detector) with a [live demo](https://huggingface.co/spaces/ovbrav/drone-detector), and a [tracking console](https://github.com/ovbrav/drone-tracker) | 71.02 mSA on Anti-UAV410, above every published result found that uses the standard protocol (next best 69.18, inside our 95% interval of 68.4 to 73.4; one training run); 43.07 on CST trained only on Anti-UAV410 (comparable trackers: about 31) |
| Prompt-injection guard for local AI agents (paper in preparation; results and code after submission) | Layered defense (tool allowlist, local output screener, taint check on risky actions) so web pages and emails can't hijack a tool-using agent. Cost table from [local-llm-bench](https://github.com/ovbrav/local-llm-bench) | Tested on AgentDojo with local models only: tuned on one suite, frozen, tested on held-out suites, and attacked with attacks written against it. Results after submission |
| [aerial-awareness](https://github.com/ovbrav/aerial-awareness) | Finds people in thermal drone video for search and rescue; alarms tied to places, never to people | 0.84 person AP50 with whole capture days held out; 0.31 on real rescue footage it never trained on (0.45 with tiling) |

#### Writing

- [Drone surveillance law in the US: a brief for builders of aerial AI](https://github.com/ovbrav/drone-surveillance-law-brief)

#### How I work

- Every headline number is on data never used for training or tuning, and each project lists its failures.
- Defenses get attacked on purpose: the injection guard is tested with attacks written to get past it.
- Training, benchmarks and LLMs run locally on an M5 Max Mac Studio (PyTorch, RF-DETR, ONNX Runtime, C++, LM Studio).
