# Bhumipat Ngamphueak

Final-year Robotics and Automation Engineering student at FIBO, KMUTT (Thailand), and former research intern at VISTEC's BRAIN Lab. I work on **robot learning**: how legged robots learn skills in simulation and keep them when the physics changes.

I implement methods from papers, test them outside their training conditions, and report what fails as well as what works. Each project page states the problem, the scope, my part, the results and the references.

**Interested in:** vision-language-action models, JEPA-style world models and robot learning.

## Selected work

### [LocoFormer-style in-context policy on Unitree Go2](https://github.com/BhumipatNgamphueak/OpenTopic)
My implementation, following the LocoFormer paper: a transformer policy that keeps its memory across trials. Trained with PPO in Isaac Sim and tested zero-shot in MuJoCo, where the best version kept 46% survival against 33% for an MLP baseline under randomization twice as wide as in training (100 episodes each, one trained policy per method). Survival did not clearly improve from trial to trial, so the evidence for in-context adaptation is weak.

### [Teacher-student locomotion on Unitree Go2](https://github.com/BhumipatNgamphueak/cts_rma_project)
A comparison of a PPO baseline, RMA and CTS in Isaac Lab, then in MuJoCo. CTS survived most often in Isaac Lab with pushes (86.7% against 73.3% for the baseline), but the order reversed in MuJoCo (73.3% against 90.0%). With 30 episodes per condition, neither gap is conclusive.

### OneStepLoco: one-step action prediction for multi-gait locomotion
Ongoing research, in simulation. One flow-matching imitation-learning policy (Transformer, PyTorch) for multiple gaits that needs 1 network call per action prediction, against 10 for the team's DiffuseLoco-style baseline (3.5 ms against 34.9 ms on an RTX 2080 Ti). The code is not public.

### System identification for Sim2Real on a real Unitree B1
Internship project in a team of three at VISTEC, following the [PACE paper](https://arxiv.org/abs/2509.06342). The team's pipeline goes from Isaac Lab to MuJoCo to the real robot. My part was the PACE step: finding motor parameters that make the simulated joints move like the real ones.

- **Method:** with the robot hanging and its legs free, the joints follow chirp and sine commands. CMA-ES then fits armature, viscous and Coulomb friction, encoder bias and one shared delay, averaged over 30 random seeds. I checked the method between two simulators before using real data.
- **Result:** fitted on two controller gain settings and tested on a third, the simulated joint positions matched the real ones with R² of 0.97 (hip), 0.98 (thigh) and 0.99 (calf), and errors of 6 to 13 mrad.
- **Limit:** the calf parameters were consistent across seeds, but the hip parameters varied widely, so a good trajectory match does not prove that each parameter is right.

The code belongs to the lab and is not public.

### [Language to motion with an LLM and flow matching](https://github.com/BhumipatNgamphueak/Flow_Matching_PhysicalAI)
Team project in ROS 2: a typed command becomes a goal, then a trajectory, in a 2D simulator. I integrated my teammates' LLM planner and flow-matching generator, and created the center-of-mass trajectory for a hexapod. 48 of 75 test runs passed; position goals passed 15 of 15, while goals with a deadline passed 5 of 15.

## Methods I built on

[LocoFormer](https://proceedings.mlr.press/v305/liu25a.html) · [Transformer-XL](https://arxiv.org/abs/1901.02860) · [RMA](https://arxiv.org/abs/2107.04034) · [CTS](https://arxiv.org/abs/2405.10830) · [DiffuseLoco](https://arxiv.org/abs/2404.19264) · [Flow Matching](https://arxiv.org/abs/2210.02747) · [PACE](https://arxiv.org/abs/2509.06342) · [PPO](https://arxiv.org/abs/1707.06347)

## Tools

Python, PyTorch, C++, ROS 2, Isaac Sim, Isaac Lab, MuJoCo

## Contact

bhumipat.ngamphueak@gmail.com
