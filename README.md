<a href="https://ovbrav.github.io">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/banner-phone-still.webp">
    <source media="(max-width: 600px)" srcset="assets/banner-phone.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/banner-still.webp">
    <img src="assets/banner.webp" width="100%" alt="Oliver. Thermal drone tracking, search-and-rescue detection, prompt-injection defense. Beside the name, a thermal test video plays: a green box follows a tiny drone, the label changes to ABSENT when the drone leaves the picture, and the box returns when it does.">
  </picture>
</a>

<p><sub>Real output from my tracker on an Anti-UAV410 test video it never trained on. When the drone leaves the picture it says ABSENT, then finds it again.</sub></p>

**I'm looking for internships in machine learning, AI security, and defense or drone work.**

I'm a community-college student in the Bay Area working on thermal drone vision and on keeping AI agents from being hijacked. I set the goals and direct the work, and AI coding agents write most of the code. Models train on my own Mac Studio. Every project page says how it was tested and where it fails.

**[Try the drone detector in your browser](https://huggingface.co/spaces/ovbrav/drone-detector)** · **[Portfolio](https://ovbrav.github.io)** · **[Hugging Face](https://huggingface.co/ovbrav)**

## Projects

<a href="https://github.com/ovbrav/thermal-drone-tracker"><img src="assets/tracker.webp" align="left" width="300" vspace="8" alt="Close-up of a thermal video frame with a green box around a drone a few pixels wide."></a>

### [Thermal counter-drone tracker](https://github.com/ovbrav/thermal-drone-tracker)

Follows a drone a few pixels wide in thermal video and says when it's out of view.

**Scored 71.02 out of 100 on the Anti-UAV410 benchmark. The next best published result I found under the standard protocol is 69.18.** The score is mean state accuracy from one training run, and its 95% interval (68.4 to 73.4) includes 69.18.

<sub>PyTorch · RF-DETR · C++ · ONNX Runtime</sub>

[Results and limits](https://ovbrav.github.io/thermal-drone-tracker.html) · [Model](https://huggingface.co/ovbrav/thermal-drone-tracker) · [C++ version](https://github.com/ovbrav/thermal-drone-tracker/tree/main/cpp)

<br clear="left"><br>

<a href="https://github.com/ovbrav/aerial-awareness"><img src="assets/search-and-rescue.webp" align="left" width="300" vspace="8" alt="Thermal drone image with green boxes and confidence scores on the people it found."></a>

### [Thermal search and rescue](https://github.com/ovbrav/aerial-awareness)

Finds people in thermal drone video. Alarms are tied to places on the ground, never to people.

**Scored 0.84 out of 1 with whole days of footage held out of training.** The score is AP50 for people. On footage from rescue organizations' missions and exercises it drops to 0.31, or 0.45 when it zooms in on tiles.

<sub>PyTorch · RF-DETR · BoT-SORT tracking</sub>

[Results and limits](https://ovbrav.github.io/aerial-awareness.html) · [Model](https://huggingface.co/ovbrav/aerial-awareness)

<br clear="left"><br>

<a href="https://ovbrav.github.io/agent-injection-guard.html"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/guard-dark.png"><img src="assets/guard-light.png" align="left" width="300" vspace="8" alt="Diagram: an AI agent's tool use passes through a tool allowlist, an output screener and a taint check."></picture></a>

### [Prompt-injection guard for AI agents](https://ovbrav.github.io/agent-injection-guard.html)

Three layers that keep hidden instructions in emails and web pages from hijacking an AI agent. It runs on local models only.

**Paper in preparation.** Tested on the AgentDojo benchmark and against attacks written to beat it. Results and code come after submission.

<sub>Python · LM Studio · open-weight local models</sub>

[How it works](https://ovbrav.github.io/agent-injection-guard.html)

<br clear="left"><br>

## More projects

- **[Drone detector](https://github.com/ovbrav/drone-detector)** for ordinary cameras: a YOLO model that runs in the browser
- **[Tracking console](https://github.com/ovbrav/drone-tracker)** that follows several drones at once
- **[Local LLM benchmark](https://github.com/ovbrav/local-llm-bench)** for coding, reasoning and prompt tasks on a Mac
- **[Drone surveillance law in the US](https://github.com/ovbrav/drone-surveillance-law-brief)**, a brief for people building aerial AI

<p><sub>Banner and tracker footage: Anti-UAV410. Search-and-rescue image: HIT-UAV (Suo et al. 2023), CC BY 4.0. Boxes are my models' output.</sub></p>
