# Bhumipat Ngamphueak

Final-year Robotics and Automation Engineering student at FIBO, KMUTT (Thailand), and former research intern at VISTEC's BRAIN Lab. I work on **robot learning**: how legged robots learn skills in simulation and keep them when the physics changes.

I implement methods from papers, test them outside their training conditions, and report what fails as well as what works.

**Interested in:** vision-language-action models, JEPA-style world models and robot learning.

[![Unitree Go2 in MuJoCo: my transformer policy on the left, an MLP baseline on the right](assets/go2_mujoco_n10_vs_baseline.gif)](https://github.com/BhumipatNgamphueak/locoformer-go2)

*My LocoFormer implementation (left) and an MLP baseline (right) on a simulated Unitree Go2, with physics randomized twice as widely as in training. One example at 2× speed. The averages are in the table below.*

## Projects with public code

All in simulation. Each page starts with a short summary.

| Project | Main result | Limit |
|---|---|---|
| **[LocoFormer on Unitree Go2](https://github.com/BhumipatNgamphueak/locoformer-go2)**<br>Own implementation of a transformer policy that remembers earlier trials | 46% survival against 33% for an MLP baseline in unfamiliar physics (MuJoCo), with similar velocity error | Not conclusive (p = 0.08). No clear improvement from trial to trial |
| **[Teacher-student locomotion on Unitree Go2](https://github.com/BhumipatNgamphueak/teacher-student-locomotion-go2)**<br>Own implementation of RMA and CTS, against a PPO baseline | CTS survived 86.7% against 73.3% for PPO in Isaac Lab with pushes, with lower velocity error | The order reversed in MuJoCo (73.3% against 90.0%). Neither gap is conclusive |
| **[Language to robot motion](https://github.com/BhumipatNgamphueak/language-to-motion-flow-matching)**<br>LLM and flow matching in ROS 2. Team project, I did the ROS 2 integration and the hexapod's center-of-mass trajectory | Position goals passed 15 of 15 runs | Goals with a deadline passed only 5 of 15 |
| **[Rotary inverted pendulum](https://github.com/BhumipatNgamphueak/rotary-inverted-pendulum-ros2)**<br>Energy swing-up and LQR in ROS 2 | Swings up in 4.3 to 15.5 s (3 trials), then balances | No logged balance error or disturbance test |

## Research

### OneStepLoco: one-step action prediction for multi-gait locomotion
Ongoing research, in simulation. One flow-matching imitation-learning policy (Transformer, PyTorch) for multiple gaits that needs 1 network call per action prediction, against 10 for the team's DiffuseLoco-style baseline (3.5 ms against 34.9 ms on an RTX 2080 Ti). The code is not public.

### System identification for Sim2Real on a real Unitree B1
Internship project in a team of three at VISTEC, following the method in [PACE (Bjelonic, Tischhauser and Hutter, 2025)](https://arxiv.org/abs/2509.06342). The team's pipeline goes from Isaac Lab to MuJoCo to the real robot. My part was the PACE step: finding motor parameters that make the simulated joints move like the real ones.

![A real Unitree B1 hangs from a rig while its legs follow test commands](assets/b1_data_collection.gif)

*Collecting data on the real B1: it hangs from a rig with its legs free while the joints follow a sine command.*

```mermaid
flowchart LR
    R["Real B1, hanging<br/>chirp and sine commands"] --> D["Joint positions<br/>and commands"]
    D --> F["CMA-ES fit<br/>30 seeds"]
    S["Same commands<br/>in simulation"] --> F
    F -->|"updated motor parameters"| S
    F --> V["Test on a gain setting<br/>not used in the fit"]
```

- **Result:** on a controller gain setting not used in the fit, the simulated joints matched the real ones with R² of 0.97 (hip), 0.98 (thigh) and 0.99 (calf), and errors of 6 to 13 mrad.
- **Limit:** the hip parameters varied widely between seeds, so a good match does not prove that each parameter is right.

<details>
<summary><b>More on the method</b></summary>

With the robot hanging and its legs free, the joints follow chirp and sine commands. CMA-ES then fits armature, viscous and Coulomb friction, encoder bias and one shared delay, averaged over 30 random seeds. I checked the method between two simulators before using real data. The fit used two controller gain settings, and the test used a third. The calf parameters were consistent across seeds.

</details>

The code belongs to the lab and is not public.

## Methods I built on

[LocoFormer](https://proceedings.mlr.press/v305/liu25a.html) · [Transformer-XL](https://arxiv.org/abs/1901.02860) · [RMA](https://arxiv.org/abs/2107.04034) · [CTS](https://arxiv.org/abs/2405.10830) · [DiffuseLoco](https://proceedings.mlr.press/v270/huang25a.html) · [Flow Matching](https://arxiv.org/abs/2210.02747) · [PACE](https://arxiv.org/abs/2509.06342) · [PPO](https://arxiv.org/abs/1707.06347)

## Tools

Python, PyTorch, C++, ROS 2, Isaac Sim, Isaac Lab, MuJoCo

## Contact

bhumipat.ngamphueak@gmail.com
