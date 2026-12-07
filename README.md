<div align="center">

# RoboLive

### Real-Time Robot Manipulation with Vision Language Models through Latent Grounding

**Enabling high-frequency robot manipulation with pure open-source VLMs.**

[Bingxuan Li](https://bingxuanli.com), [Yizhuo Wu](https://wyzhgxy.github.io), [Siqi Song](https://song-siqi.github.io), [Rui Yang](https://yangrui2015.github.io), [Tong Zhang](https://tongzhang-ml.org), [Huan Zhang](https://huan-zhang.com)

University of Illinois Urbana-Champaign

[Project page](https://robolive-latent2target.github.io/) | [Paper](https://robolive-latent2target.github.io/assets/paper/robolive.pdf)

</div>

> [!IMPORTANT]
> **The code will be released in this repository before December 15, 2026.** Watch or star the repository to get notified.

![RoboLive](assets/teaser.png)

## Overview

RoboLive controls a robot in real time with a frozen, open-source VLM (Qwen3.8-Flash-Next). The VLM composes short plans of motion blocks only at events. Latent2Target, a 0.22M-parameter probe, reads the target of the current block from the attention of one prefill of the same VLM four to five times per second, with no decoded tokens. A 20 Hz controller moves the arm toward the latest target and never waits for the model.

- No code generation, no learned policy, no VLA as a tool, no SAM 3.
- On LIBERO-PRO with the simulator never paused, RoboLive solves 69.0% of episodes within 20 s and 84.1% within 500 s, with a median time to success of 11.7 s.
- On moving objects (conveyor and carousel), it solves 32.3% of moving episodes, where every agentic baseline solves none.
- The probe is trained only in simulation and transfers zero-shot to a real xArm6.

![Method](assets/method.png)

## Citation

```bibtex
@article{li2026robolive,
  title   = {RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding},
  author  = {Li, Bingxuan and Wu, Yizhuo and Song, Siqi and Yang, Rui and Zhang, Tong and Zhang, Huan},
  journal = {arXiv preprint},
  year    = {2026}
}
```
