# Bhumipat Ngamphueak

Final-year Robotics and Automation Engineering student at FIBO, KMUTT (Thailand), and former research intern at VISTEC's BRAIN Lab. I work on **robot learning**: how legged robots learn skills in simulation and keep them when the physics changes.

**Interested in:** vision-language-action models, JEPA-style world models and robot learning.

## Selected work

### [LocoFormer-style in-context policy on Unitree Go2](https://github.com/BhumipatNgamphueak/OpenTopic)
My implementation, following the LocoFormer paper: a transformer policy that keeps its memory across trials. Trained with PPO in Isaac Sim and tested zero-shot in MuJoCo, where the best version kept 46% survival against 33% for an MLP baseline under randomization twice as wide as in training.

### [Teacher-student locomotion on Unitree Go2](https://github.com/BhumipatNgamphueak/cts_rma_project)
A comparison of a PPO baseline, RMA and CTS in Isaac Lab, then in MuJoCo. CTS was the most robust in Isaac Lab with pushes (86.7% survival against 73.3% for the baseline), while the plain baseline transferred best to MuJoCo.

### OneStepLoco: one-step action prediction for multi-gait locomotion
Ongoing research, in simulation. One flow-matching imitation-learning policy (Transformer, PyTorch) for multiple gaits that needs 1 network call per action prediction, against 10 for the team's DiffuseLoco-style baseline (3.5 ms against 34.9 ms on an RTX 2080 Ti). The code is not public.

### System identification for Sim2Real on a real Unitree B1
Internship project in a team of three at VISTEC, following the [PACE paper](https://arxiv.org/abs/2509.06342). The team's pipeline goes from Isaac Lab to MuJoCo to the real robot. My part was the PACE step: finding motor parameters that make the simulated joints move like the real ones.

- **Method:** with the robot hanging and its legs free, the joints follow chirp and sine commands. CMA-ES then fits armature, viscous and Coulomb friction, encoder bias and one shared delay, averaged over 30 random seeds. I checked the method between two simulators before using real data.
- **Result:** fitted on two controller gain settings and tested on a third, the simulated joint positions matched the real ones with R² of 0.97 (hip), 0.98 (thigh) and 0.99 (calf), and errors of 6 to 13 mrad.
- **Limit:** the calf parameters were consistent across seeds, but the hip parameters varied widely, so a good trajectory match does not prove that each parameter is right.

The code belongs to the lab and is not public.

### [Language to motion with an LLM and flow matching](https://github.com/BhumipatNgamphueak/Flow_Matching_PhysicalAI)
Team project in ROS 2. I integrated my teammates' LLM planner and flow-matching trajectory generator, and created the center-of-mass trajectory for a hexapod.

## Tools

Python, PyTorch, C++, ROS 2, Isaac Sim, Isaac Lab, MuJoCo

## Contact

bhumipat.ngamphueak@gmail.com
