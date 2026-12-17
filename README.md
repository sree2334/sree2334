<h1 align="center">Sreelekshmi Vijayan Ganga</h1>
<p align="center">Robot learning and real-time deployment · Erlangen, Germany<br>
<a href="mailto:Sreeleksmiganga@gmail.com">Sreeleksmiganga@gmail.com</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2">
  <img src="https://img.shields.io/badge/MuJoCo-0B7285?style=flat-square" alt="MuJoCo">
  <img src="https://img.shields.io/badge/Isaac%20Sim-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="Isaac Sim">
</p>

Hi, I'm Sree. Before robotics I worked on launch vehicles at ISRO. Now I'm in Erlangen at
FAU Erlangen-Nürnberg, working on robot learning.

Most of my time goes into the part after training: getting a learned policy to run on a robot
arm in real time, without the arm stuttering when the next prediction arrives late. On the
training side I use imitation learning, VLA fine-tuning and reinforcement learning, with
LeRobot, PyTorch and Isaac Lab.

I'm looking for robotics and robot-learning roles in Germany. If that's what you're hiring
for, email me.

## Projects

### [ur5e-policy-deploy](https://github.com/sree2334/ur5e-policy-deploy)

A C++17 ros2_control controller that executes action chunks from policies like ACT and
SmolVLA on a UR5e at 1 kHz.

<a href="https://github.com/sree2334/ur5e-policy-deploy"><img src="https://raw.githubusercontent.com/sree2334/ur5e-policy-deploy/main/docs/img/strategies.png" alt="Joint command over time for four chunk execution strategies" width="100%"></a>

- Inference runs in its own thread and hands chunks to the 1 kHz control loop without locks.
- I compared four ways of moving from one chunk to the next. ACT-style temporal ensembling
  cut tracking error from 148 to 17 mrad compared with switching on arrival.
- A control tick costs 0.67 µs at p99. CI runs the tests under ASan and TSan.
- Next: a MuJoCo benchmark with trained policies.

<sub>C++17 · ros2_control · MuJoCo · LeRobot</sub>

### [rag-robot-task-planner](https://github.com/sree2334/rag-robot-task-planner)

An LLM task planner for the same arm. It plans only from the few skills a retriever pulls
from the robot's skill library.

<a href="https://github.com/sree2334/rag-robot-task-planner"><img src="https://raw.githubusercontent.com/sree2334/rag-robot-task-planner/main/docs/img/demo.gif" alt="UR5e in MuJoCo executing a plan built from retrieved skills" width="100%"></a>

- BM25, dense and hybrid retrieval over a 32- and a 120-skill library.
- Instructions leave out skills they depend on ("put the block in the drawer" never says
  "open the drawer"). Adding skills for unmet preconditions raised complete retrieval at
  k=5 from 26% to 66% on held-out tasks.
- Plans are JSON, checked against a symbolic world model, repaired from the exact error and
  played back on a UR5e in MuJoCo.

<sub>Python · RAG · LLMs · MuJoCo</sub>

## Experience

**ISRO** (Indian Space Research Organisation): launch-vehicle control and navigation, and
structural FEA, for PSLV and SSLV.
