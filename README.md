<h1 align="center">Sreelekshmi Vijayan Ganga</h1>

<p align="center">
  Robotics student at FAU Erlangen-Nürnberg · robot learning and real-time deployment
  <br>
  <a href="mailto:Sreeleksmiganga@gmail.com">Email</a> ·
  <a href="https://github.com/sree2334?tab=repositories">Repositories</a> ·
  Erlangen, Germany
</p>

---

I'm a robotics student at FAU Erlangen-Nürnberg, working on robot learning for manipulation.

What I work on:
- Running VLA and imitation-learning policies on a robot arm in real time, in C++ and ROS 2
- Planning robot tasks with language models and retrieval
- Training policies with imitation learning and RL in LeRobot, PyTorch and Isaac Lab

Open to working-student, internship and thesis roles in Germany.

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sree2334/ur5e-policy-deploy"><img src="https://raw.githubusercontent.com/sree2334/ur5e-policy-deploy/main/docs/img/strategies.png" alt="Four chunk execution strategies compared" width="100%"></a>
<h3><a href="https://github.com/sree2334/ur5e-policy-deploy">ur5e-policy-deploy</a></h3>
C++17 ros2_control controller that runs action chunks from ACT and SmolVLA on a UR5e at 1 kHz.
Temporal ensembling cut tracking error from 148 to 17 mrad compared with switching chunks on
arrival. 0.67 µs per control tick at p99.
<br><br>
<sub>C++17 · ROS 2 · ros2_control · MuJoCo</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/sree2334/rag-robot-task-planner"><img src="https://raw.githubusercontent.com/sree2334/rag-robot-task-planner/main/docs/img/demo.gif" alt="UR5e in MuJoCo running a plan built from retrieved skills" width="100%"></a>
<h3><a href="https://github.com/sree2334/rag-robot-task-planner">rag-robot-task-planner</a></h3>
LLM task planner for a UR5e that plans from skills a retriever pulls out of a 120-skill
library. Adding skills for unmet preconditions raised complete retrieval at k=5 from 26% to
66% on held-out tasks.
<br><br>
<sub>Python · RAG · LLMs · MuJoCo</sub>
</td>
</tr>
</table>

## Tools

**Languages:** C++17, Python<br>
**Robotics:** ROS 2, ros2_control, MuJoCo, Isaac Sim, Isaac Lab<br>
**Learning:** PyTorch, LeRobot, imitation learning, VLA fine-tuning, reinforcement learning

## Experience

**ISRO**, Indian Space Research Organisation: launch-vehicle control and navigation, and
structural FEA, for PSLV and SSLV.
