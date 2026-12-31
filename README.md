# Bhumipat Ngamphueak

Final-year Robotics and Automation Engineering student at FIBO, KMUTT (Thailand), and former research intern at VISTEC's BRAIN Lab. I work on **robot learning**: how legged robots learn skills in simulation and keep them when the physics changes.

I implement methods from papers, test them outside their training conditions, and report what fails as well as what works.

**Interested in:** vision-language-action models, JEPA-style world models and robot learning.

[![Unitree Go2 in MuJoCo: my transformer policy on the left, an MLP baseline on the right](assets/go2_mujoco_n10_vs_baseline.gif)](https://github.com/BhumipatNgamphueak/locoformer-go2)

*My LocoFormer implementation (left) and an MLP baseline (right) on a simulated Unitree Go2, with physics randomized twice as widely as in training. One example at 2× speed. The averages are in the table below.*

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

- **Method:** with the robot hanging and its legs free, the joints follow chirp and sine commands. CMA-ES then fits armature, viscous and Coulomb friction, encoder bias and one shared delay, averaged over 30 random seeds. I checked the method between two simulators before using real data.
- **Result:** fitted on two controller gain settings and tested on a third, the simulated joint positions matched the real ones with R² of 0.97 (hip), 0.98 (thigh) and 0.99 (calf), and errors of 6 to 13 mrad.
- **Limit:** the calf parameters were consistent across seeds, but the hip parameters varied widely, so a good trajectory match does not prove that each parameter is right.

The code belongs to the lab and is not public.

## Projects with public code

All in simulation. Each page gives the problem, the scope, my part, the results and the references.

| Project | What I did | Result | What it did not show |
|---|---|---|---|
| **[LocoFormer on Unitree Go2](https://github.com/BhumipatNgamphueak/locoformer-go2)**<br>A transformer policy that remembers earlier trials | Own implementation, trained with PPO in Isaac Sim, tested zero-shot in MuJoCo | In MuJoCo at 2× randomization: 46% survival against 33% for an MLP baseline, with similar velocity error (0.270 and 0.259 m/s), 100 episodes each | Not conclusive (p = 0.08), and survival did not clearly improve from trial to trial. One trained policy per method |
| **[Teacher-student locomotion on Unitree Go2](https://github.com/BhumipatNgamphueak/teacher-student-locomotion-go2)**<br>RMA and CTS against a PPO baseline | Own implementation of all three, tested in two simulators | At 2× randomization in Isaac Lab with pushes, CTS survived 86.7% against 73.3% for PPO, with lower velocity error (0.157 against 0.239 m/s) | The survival order reversed in MuJoCo (73.3% against 90.0%). With 30 episodes each, neither survival gap is conclusive |
| **[Language to robot motion](https://github.com/BhumipatNgamphueak/language-to-motion-flow-matching)**<br>An LLM and flow matching in ROS 2 (team project) | Integrated my teammates' LLM planner and flow-matching generator, and created the hexapod's center-of-mass trajectory | Position goals passed 15 of 15 runs | Goals with a deadline passed only 5 of 15 |
| **[Rotary inverted pendulum](https://github.com/BhumipatNgamphueak/rotary-inverted-pendulum-ros2)**<br>Energy swing-up and LQR in ROS 2 | Controller and simulation in Gazebo | Swings up and balances in simulation, in 4.3 to 15.5 s over 3 trials | No logged balance error or disturbance test |

## Methods I built on

[LocoFormer](https://proceedings.mlr.press/v305/liu25a.html) · [Transformer-XL](https://arxiv.org/abs/1901.02860) · [RMA](https://arxiv.org/abs/2107.04034) · [CTS](https://arxiv.org/abs/2405.10830) · [DiffuseLoco](https://proceedings.mlr.press/v270/huang25a.html) · [Flow Matching](https://arxiv.org/abs/2210.02747) · [PACE](https://arxiv.org/abs/2509.06342) · [PPO](https://arxiv.org/abs/1707.06347)

## Tools

Python, PyTorch, C++, ROS 2, Isaac Sim, Isaac Lab, MuJoCo

## Contact

bhumipat.ngamphueak@gmail.com
