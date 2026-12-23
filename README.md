<h1 align="center">Hi, I'm Sreelekshmi 👋</h1>

<p align="center">
  Robot learning at FAU Erlangen-Nürnberg · getting learned policies off the GPU and onto real arms
  <br>
  <a href="mailto:Sreeleksmiganga@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/sreelekshmi-vijayan-ganga-102902228">LinkedIn</a> ·
  Erlangen, Germany
</p>

---

I study at FAU Erlangen-Nürnberg, where I train vision-language-action models for garment grasping
and move them from simulation to real Kinova and UR5 arms.

In my own projects I work on the parts around the model: how its actions reach a robot in real time,
and how a robot works out which steps a task needs.

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sree2334/ur5e-policy-deploy"><img src="https://raw.githubusercontent.com/sree2334/ur5e-policy-deploy/main/docs/img/strategies.png" alt="Four chunk execution strategies compared" width="100%"></a>
<h3><a href="https://github.com/sree2334/ur5e-policy-deploy">ur5e-policy-deploy</a></h3>
C++17 runtime and ros2_control controller for executing VLA action chunks (ACT, SmolVLA) on a
UR5e at 1 kHz. In a closed-loop MuJoCo benchmark, naive chunk execution drops from 90% to 0% task
success once inference takes 150 ms; latency-aware execution holds 95 to 100%. The benchmark also
exposed a limiter bug, now fixed and tested.
<br><br>
<sub>C++17 · ROS 2 · ros2_control · MuJoCo · CI</sub>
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

---

<p align="center"><sub>Open to internship, working-student and thesis roles in Germany. Happy to talk robots.</sub></p>
