<div align="center">

<h1>RoboLive</h1>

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
<a href="https://robolive-latent2target.github.io/"><img src="assets/badges/btn_website.svg" alt="Project website"></a>
<a href="https://robolive-latent2target.github.io/assets/paper/robolive.pdf"><img src="assets/badges/btn_paper.svg" alt="Paper"></a>
<a href="LICENSE"><img src="assets/badges/btn_license.svg" alt="MIT license"></a>
</p>

<p>
<img src="assets/badges/no_code.svg" alt="No code generation">
<img src="assets/badges/no_policy.svg" alt="No learned policy">
<img src="assets/badges/no_vla.svg" alt="No VLA as a tool">
<img src="assets/badges/no_sam3.svg" alt="No SAM 3">
<br>
<img src="assets/badges/yes_realtime.svg" alt="Real time, 20 Hz">
<img src="assets/badges/yes_qwen.svg" alt="Frozen Qwen VLM">
<img src="assets/badges/yes_zeroshot.svg" alt="Zero-shot sim to real">
<img src="assets/badges/yes_moving.svg" alt="Moving objects">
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
