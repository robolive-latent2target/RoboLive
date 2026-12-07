<div align="center">

<h1>🤖 RoboLive</h1>

<h3>Real-Time Robot Manipulation with Vision Language Models through Latent Grounding</h3>

<p><b>Enabling high-frequency robot manipulation with pure open-source VLMs.</b></p>

<p>
<a href="https://bingxuanli.com">Bingxuan Li</a>,
<a href="https://wyzhgxy.github.io">Yizhuo Wu</a>,
<a href="https://song-siqi.github.io">Siqi Song</a>,
<a href="https://yangrui2015.github.io">Rui Yang</a>,
<a href="https://tongzhang-ml.org">Tong Zhang</a>,
<a href="https://huan-zhang.com">Huan Zhang</a>
<br>
University of Illinois Urbana-Champaign
</p>

<p>
<a href="https://robolive-latent2target.github.io/"><img src="https://img.shields.io/badge/Project-Website-2f5d8f?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Project website"></a>
<a href="https://robolive-latent2target.github.io/assets/paper/robolive.pdf"><img src="https://img.shields.io/badge/Paper-PDF-b31b1b?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Paper"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2f8a62?style=for-the-badge" alt="MIT license"></a>
</p>

<p>
<img src="https://img.shields.io/badge/✕-No%20code%20generation-e0452e?style=flat-square" alt="No code generation">
<img src="https://img.shields.io/badge/✕-No%20learned%20policy-e0452e?style=flat-square" alt="No learned policy">
<img src="https://img.shields.io/badge/✕-No%20VLA%20as%20a%20tool-e0452e?style=flat-square" alt="No VLA as a tool">
<img src="https://img.shields.io/badge/✕-No%20SAM%203-e0452e?style=flat-square" alt="No SAM 3">
<br>
<img src="https://img.shields.io/badge/✓-Real%20time%2C%2020%20Hz-2f9e64?style=flat-square" alt="Real time, 20 Hz">
<img src="https://img.shields.io/badge/✓-Frozen%20Qwen%20VLM-2f9e64?style=flat-square" alt="Frozen Qwen VLM">
<img src="https://img.shields.io/badge/✓-Zero--shot%20sim%20to%20real-2f9e64?style=flat-square" alt="Zero-shot sim to real">
<img src="https://img.shields.io/badge/✓-Moving%20objects-2f9e64?style=flat-square" alt="Moving objects">
</p>

</div>

> [!IMPORTANT]
> **The code will be released in this repository before December 15, 2026.** Watch or star the repository to get notified. Videos, interactive results, and the paper are on the [project website](https://robolive-latent2target.github.io/).

<p align="center">
<img src="assets/real_cube.gif" width="49%" alt="Put the blue cube in the bowl, real time">
<img src="assets/real_point.gif" width="49%" alt="Point the T block toward the battery, real time">
<br>
<sub>Zero-shot on a real xArm6, played at 1× (real time). People move the target mid-task and the arm follows. More runs on the <a href="https://robolive-latent2target.github.io/#real">website</a>.</sub>
</p>

<p align="center"><img src="assets/teaser.png" width="100%" alt="RoboLive overview"></p>

## 💡 Overview

Agentic VLM systems stop the robot while the model writes code, calls a tool, or decodes coordinates. RoboLive never stops. It splits control into three loops that run on their own clocks.

| Loop | Rate | What it does |
|---|---|---|
| **Composition** | at events | The frozen VLM composes up to five motion blocks in one line of JSON, such as `[{"grasp": "black bowl"}, {"place": "plate"}]`. |
| **Latent2Target** | 4 to 5 Hz | One prefill of the same VLM, no decoded tokens. A 0.22M-parameter probe turns its attention into the target pixel, and depth lifts it to 3-D. |
| **Execution** | 20 Hz | The controller moves toward the latest target every 50 ms. Between reads, a patch tracker follows the target. |

<p align="center"><img src="assets/method.png" width="100%" alt="RoboLive method"></p>

## 🎯 Latent2Target

After a single prefill, the frozen VLM's attention already concentrates on the object a query refers to. Latent2Target reads it out with a small probe trained on simulator-labelled reads. On 300 held-out frames, the probe reaches a median error of 21 mm with 90% of reads within 4 cm. That is more accurate than decoded boxes, decoded points, and VLM-assisted SAM 3, and 17× faster than decoding boxes.

<p align="center"><img src="assets/probe_training.png" width="100%" alt="Training the Latent2Target probe"></p>

## 📊 Results

**LIBERO-PRO, simulator never paused.** RoboLive solves 69.0% of 300 episodes within 20 s and 84.1% within 500 s, with a median time to success of 11.7 s. No baseline solves a single episode within 50 s.

<p align="center"><img src="assets/results.png" width="100%" alt="Success against wall-clock budget and robot idle time"></p>

**Moving objects.** On conveyor and carousel tasks, RoboLive solves 32.3% of moving episodes. No agentic baseline solves a moving episode, and neither does DynamicVLA.

<p align="center"><img src="assets/dynamic_row.png" width="100%" alt="Moving-object benchmark"></p>

**Real robot, zero-shot.** The probe is trained only in simulation and runs on an xArm6 as is. RoboLive succeeds in 24 of 25 trials and is 2.7 to 8.0 times faster than the fastest stop-and-think baseline.

<p align="center"><img src="assets/real_tasks.png" width="100%" alt="Real-robot tasks"></p>

## 📝 Citation

```bibtex
@article{li2026robolive,
  title   = {RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding},
  author  = {Li, Bingxuan and Wu, Yizhuo and Song, Siqi and Yang, Rui and Zhang, Tong and Zhang, Huan},
  journal = {arXiv preprint},
  year    = {2026}
}
```

## License

Released under the [MIT License](LICENSE).
