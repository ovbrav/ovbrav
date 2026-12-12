### Hi, I'm Oliver 👋

I build machine-learning projects end to end: data, training on my own Mac Studio, evaluation on
held-out data, and demos that run in the browser. Mostly computer vision, audio and local LLMs, with a
focus on counter-drone sensing.

**Portfolio with a model card for every project: [ovbrav.github.io](https://ovbrav.github.io)**

#### Counter-drone stack

| Project | What it does | Headline result (held-out) |
|---|---|---|
| [drone-detector](https://github.com/ovbrav/drone-detector) · [demo](https://huggingface.co/spaces/ovbrav/drone-detector) | YOLO drone detector that runs in your browser | False alarms on bird/plane/kite photos cut from 69% to 4.5%, 92.8% recall |
| [drone-tracker](https://github.com/ovbrav/drone-tracker) | Tracks each drone with its own ID, flight paths and zone alerts | ID switches cut from 72 to 19 by tuning ByteTrack for small drones |
| [drone-audio](https://github.com/ovbrav/drone-audio) | 120k-parameter CNN that hears drones | 90% of drones found at equal noise level, vs 24% for a baseline |
| [drone-ops-assistant](https://github.com/ovbrav/drone-ops-assistant) | Fully local RAG assistant for FAA drone rules, with citations | Same local model goes from 26% to 95% correct with retrieval |
| [drone-synth](https://github.com/ovbrav/drone-synth) | Blender pipeline for labeled synthetic drone images | Halved false alarms when real data was scarce; no gain with plenty of real data |

#### AI tools

| Project | What it does | Headline result |
|---|---|---|
| [prompttinker](https://github.com/ovbrav/prompttinker) · [web demo](https://ovbrav.github.io/prompttinker/) | Turns rough ideas into strong prompts, offline, zero dependencies | Prompt score 2.3 → 8.0 on held-out ideas |
| [local-llm-bench](https://github.com/ovbrav/local-llm-bench) | Benchmarks local LLMs on coding, reasoning and prompt writing | Gemma 4 E4B matched Qwen 27B at 3x the speed |

#### How I work

- Every headline number is on data never used for training or tuning, and each project lists its failures.
- I run control experiments: one turned "synthetic data works!" into an honest finding and a better detector.
- Training, benchmarks and LLMs run locally on an M5 Max Mac Studio (PyTorch, Ultralytics, ONNX, Core ML, LM Studio, Blender).
