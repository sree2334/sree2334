<h1 align="center">Sreelekshmi Vijayan Ganga</h1>

<p align="center">
  Student at FAU Erlangen-Nürnberg · robot learning and real-time deployment
  <br>
  <a href="mailto:Sreeleksmiganga@gmail.com">Email</a> ·
  <a href="https://github.com/sree2334?tab=repositories">Repositories</a> ·
  Erlangen, Germany
</p>

---

I'm a student at FAU Erlangen-Nürnberg, focused on robotics. I work on getting robot-learning models
off the GPU and onto robot arms, across the whole stack: policy training in PyTorch and
Isaac Lab, simulation in MuJoCo, and real-time control in C++ and ROS 2. Most of my policy-training work is for my job and isn't
public.

Open to working-student, internship and thesis roles in Germany.

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sree2334/ur5e-policy-deploy"><img src="https://raw.githubusercontent.com/sree2334/ur5e-policy-deploy/main/docs/img/strategies.png" alt="Four chunk execution strategies compared" width="100%"></a>
<h3><a href="https://github.com/sree2334/ur5e-policy-deploy">ur5e-policy-deploy</a></h3>
C++17 runtime for executing VLA action chunks (ACT, SmolVLA) on a UR5e at 1 kHz: wait-free
chunk handoff, four execution strategies, smooth upsampling. On a synthetic chunk stream,
temporal ensembling cut tracking error from 148 to 17 mrad versus switching on arrival.
ros2_control plugin and MuJoCo benchmark in progress.
<br><br>
<sub>C++17 · ROS 2 · ros2_control · MuJoCo</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/sree2334/rag-robot-task-planner"><img src="https://raw.githubusercontent.com/sree2334/rag-robot-task-planner/main/docs/img/demo.gif" alt="UR5e in MuJoCo running a plan built from retrieved skills" width="100%"></a>
<h3><a href="https://github.com/sree2334/rag-robot-task-planner">rag-robot-task-planner</a></h3>
LLM task planner for a UR5e that plans only from skills a retriever pulls from the robot's
skill library. Expanding retrieval with skills whose preconditions would otherwise go unmet
raised complete retrieval at k=5 from 26% to 66% on 112 held-out tasks.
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
