<img src="assets/banner.svg" alt="Sree: robot learning, real-time deployment, simulation" width="100%">

I deploy learned robot policies. I fine-tune vision-language-action models, build the
simulation and data pipelines they learn from, and make them run on robot arms in real time.
I'm looking for robotics and robot-learning roles in Germany.

### Building now

<table>
<tr>
<td width="55%">
<a href="https://github.com/sree2334/ur5e-policy-deploy"><img src="https://raw.githubusercontent.com/sree2334/ur5e-policy-deploy/main/docs/img/strategies.png" alt="Four chunk execution strategies compared"></a>
</td>
<td>

**[ur5e-policy-deploy](https://github.com/sree2334/ur5e-policy-deploy)**<br>
A real-time C++ ros2_control controller that runs VLA action chunks on a UR5e at 1 kHz.

- Wait-free handoff between the inference and control threads
- 4 execution strategies, with ACT temporal ensembling cutting tracking error 8.6× vs. naive switching
- 0.67 µs p99 tick cost; CI with ASan and TSan

<sub>C++17 · ros2_control · MuJoCo</sub>
</td>
</tr>
<tr>
<td width="55%">
<a href="https://github.com/sree2334/skill-rag-planner"><img src="https://raw.githubusercontent.com/sree2334/skill-rag-planner/main/docs/img/demo.gif" alt="UR5e executing an LLM plan built from retrieved skills"></a>
</td>
<td>

**[skill-rag-planner](https://github.com/sree2334/skill-rag-planner)**<br>
Retrieval-augmented LLM task planning: language instructions become validated UR5e skill sequences.

- BM25, dense and hybrid (RRF) retrieval over a 32/120-skill library
- Precondition-aware expansion lifts complete-context rate from 26% to 66% at k=5
- JSON-schema planner with a repair loop; plans played back in MuJoCo

<sub>Python · RAG · LLMs · MuJoCo</sub>
</td>
</tr>
</table>

### Background

- **Robot learning:** imitation learning, VLA fine-tuning and RL, using LeRobot and PyTorch
- **Simulation and data:** simulation environments, teleoperation and demonstration pipelines
- **Earlier:** launch-vehicle control and navigation, and structural FEA, at ISRO (PSLV, SSLV)

### Main tools

![C++](https://img.shields.io/badge/C++17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![LLMs / RAG](https://img.shields.io/badge/LLMs_%2F_RAG-5A4FCF?style=flat-square)
![MuJoCo](https://img.shields.io/badge/MuJoCo-0B7285?style=flat-square)
![Isaac Sim](https://img.shields.io/badge/Isaac_Sim-76B900?style=flat-square&logo=nvidia&logoColor=white)
