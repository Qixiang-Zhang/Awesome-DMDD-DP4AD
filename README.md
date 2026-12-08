<div align="center">

# Awesome-DMDD-DP4AD

### Data–Mechanism Dual-Driven Decision-Making and Planning for Autonomous Driving: A Survey

**Conceptual framework · Fusion taxonomy · Task-oriented analysis**

[![Contributions welcome](https://img.shields.io/badge/Contributions-welcome-brightgreen)](https://github.com/Qixiang-Zhang/Awesome-DMDD-DP4AD/issues)

</div>

## About

Welcome to **Awesome-DMDD-DP4AD**, a collection of papers and resources on **data–mechanism dual-driven decision-making and planning for autonomous driving**. This repository explores how data-driven learning works with vehicle dynamics, traffic rules, and human driving knowledge.

Our survey connects **conceptual foundations, fusion mechanisms, and driving tasks** through:

- **Conceptual framework:** Clarifying the scope of DMDD-DP and distinguishing modular cooperation from deeper data–mechanism coupling.
- **Fusion taxonomy:** Organizing methods into **parallel, cascaded, and unified fusion**, with **15 subtypes** characterized by information flow and degree of coupling.
- **Task-oriented analysis:** Linking fusion mechanisms to **six driving-task groups**, highlighting their strengths, limitations, and reported performance in **safety, generalization, and efficiency**.

The collection will be continuously updated with new papers, official implementations, and project resources.

This repository accompanies **Data–Mechanism Dual-Driven Decision-Making and Planning for Autonomous Driving: A Survey**, by **[Qixiang Zhang](https://github.com/Qixiang-Zhang)**, Faculty of Engineering and Applied Sciences, Cranfield University, U.K.

The paper link and citation will be added when available.

## Contents

- [Conceptual framework](#introduction)
- [Fusion taxonomy and methods](#methods)
  - [1. Parallel fusion](#parallel-fusion)
    - [a. Switching class](#type-a)
    - [b. Parallel class](#type-b)
  - [2. Cascaded fusion](#cascaded-fusion)
    - [c. Data-to-mechanism](#type-c)
  - [3. Unified fusion](#unified-fusion)
    - [3.1. MD with data augmentation](#md-data-augmentation)
      - [d. Feature extraction](#type-d)
      - [e. Uncertainty modeling](#type-e)
      - [f. Parameter learning](#type-f)
      - [g. Dynamic compensation](#type-g)
      - [h. Personalized adaptation](#type-h)
    - [3.2. DD with mechanism constraints](#dd-mechanism-constraints)
      - [i. Feature extraction and representation](#type-i)
      - [j. Data augmentation](#type-j)
      - [k. Knowledge integration](#type-k)
      - [l. Model structure embedding](#type-l)
      - [m. Mechanism-constrained optimization](#type-m)
      - [n. Evaluation metric constraints](#type-n)
      - [o. Post-processing optimization](#type-o)
- [Task-oriented analysis](#driving-tasks)
  - [Car following / lane keeping](#task-1)
  - [Lane changing / overtaking](#task-2)
  - [Ramp merging](#task-3)
  - [Intersection planning](#task-4)
  - [Racing](#task-5)
  - [Navigation](#task-6)
- [Citation](#citation)

<a id="introduction"></a>

## Conceptual framework

Data–mechanism dual-driven decision-making and planning (DMDD-DP) combines learned representations or policies with explicit mechanistic knowledge. The taxonomy distinguishes **parallel**, **cascaded**, and **unified** fusion by their interaction structures, information flows, and degrees of coupling.

![DMDD-DP framework: parallel, cascaded, and unified fusion](framework.png)

<a id="methods"></a>

## Fusion taxonomy and methods

The following tables list **195 distinct studies** from Table 3, grouped into the survey's 15 subtypes (a–o) and sorted by year within each subtype.

**Link:** **Paper** opens the publication or preprint; **Code** links to an author-released implementation; **Project** opens the authors' companion page, which may contain explanations or demonstrations without released code. **Authors** shows only the first-listed institution of the first author at publication. Links last checked on **2026-12-08**.

**MD mechanism symbols:** ★ behavior/traffic models; ○ control-based methods; □ optimization-based planning; △ geometric/trajectory representation; ◇ safety/constraint-based models.

<a id="parallel-fusion"></a>

### 1. Parallel fusion

DD and MD components produce outputs that are selected or combined.

<a id="type-a"></a>

##### a. Switching class

Select between DD and MD outputs through arbitration.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Breaking through safety performance stagnation in autonomous vehicles with dense learning | 2026 | Nature Communications | Tsinghua University | Dense-learning PPO | Conventional planner + safety trigger □ | [Paper](https://doi.org/10.1038/s41467-026-69761-x) · [Code](https://github.com/michigan-traffic-lab/Dense-Learning-for-AV-Training) |
| HARL-RSS: A Hierarchical Planning Framework for Autonomous Driving Based on Simplex Architecture and Responsibility-Sensitive Safety | 2026 | IET Intelligent Transport Systems | Shandong University of Aeronautics | Hierarchical attention RL | RSS + safety controller ★ | [Paper](https://doi.org/10.1049/itr2.70251) |
| Towards Safe Decision-Making for Autonomous Vehicles at Unsignalized Intersections | 2025 | IEEE Transactions on Vehicular Technology | Chongqing University | SAC | RAMPC ○ | [Paper](https://doi.org/10.1109/tvt.2024.3488749) |
| Mixture of Experts Framework Based on Soft Actor-Critic Algorithm for Highway Decision-Making of Connected and Automated Vehicles | 2025 | Chinese Journal of Mechanical Engineering | Beijing Institute of Technology | SAC-MoE | IDM+MOBIL ★ | [Paper](https://doi.org/10.1186/s10033-024-01158-7) |
| Enhancing Autonomous Driving Decision: A Hybrid Deep Reinforcement Learning-Kinematic-Based Autopilot Framework for Complex Motorway Scenes | 2025 | IEEE Transactions on Intelligent Transportation Systems | University of Portsmouth | DRL | Kinematic-based co-pilot strategy ○ | [Paper](https://doi.org/10.1109/tits.2025.3529838) |
| Hybrid Decision-making Strategy Combining Reinforcement Learning and Decision Rules for Highway Unmanned Driving | 2024 | IEEE International Conference on Unmanned Systems (ICUS) | Hunan University | HRL | IDM+MOBIL ★ | [Paper](https://doi.org/10.1109/icus61736.2024.10839935) |
| FASIONAD : FAst and Slow FusION Thinking Systems for Human-Like Autonomous Driving with Adaptive Feedback | 2024 | arXiv (preprint) | Tsinghua University | VLMs | Polynomial trajectory planning △ | [Paper](https://doi.org/10.48550/arXiv.2411.18013) |
| Bridging the Gap: Regularized Reinforcement Learning for Improved Classical Motion Planning with Safety Modules | 2024 | arXiv (preprint) | Ben-Gurion University of the Negev | AC | Classical navigation planner □ | [Paper](https://doi.org/10.48550/arXiv.2403.18524) |
| Towards Robust Decision-Making for Autonomous Driving on Highway | 2023 | IEEE Transactions on Vehicular Technology | Chongqing University | DDPG | IDM+MOBIL ★ | [Paper](https://doi.org/10.1109/tvt.2023.3268500) · [Project](https://github.com/Kayne0401/Robust-Decision-Making-Framework) |
| Confidence-Aware Reinforcement Learning for Self-Driving Cars | 2022 | IEEE Transactions on Intelligent Transportation Systems | Tsinghua University | Confidence-aware RL | Rule-based driving policies ★ | [Paper](https://doi.org/10.1109/tits.2021.3069497) |
| Trustworthy safety improvement for autonomous driving using reinforcement learning | 2022 | Transportation Research Part C: Emerging Technologies | Tsinghua University | Trust-improved RL | Rule-based driving policies ★ | [Paper](https://doi.org/10.1016/j.trc.2022.103656) |

<a id="type-b"></a>

##### b. Parallel class

Combine independently produced DD and MD outputs.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Safety-Enhanced Autonomous Driving in Long-Tail Scenarios: A Data-Driven Mechanism-Informed Strategy | 2026 | IEEE Transactions on Intelligent Transportation Systems | Southeast University | Ensemble DDPG | Safety model + bargaining game ★ | [Paper](https://doi.org/10.1109/tits.2026.3728268) |
| Path Tracking for Autonomous Vehicles Integrating HOCBF-Based Reinforcement Learning and Model Predictive Control | 2026 | Electronics | Tongji University | DDPG feedforward policy | MPC feedback and HOCBF filter ○ | [Paper](https://doi.org/10.3390/electronics15102031) |
| Parallel self-learning adaptive strategy based on model predictive control for trajectory tracking of autonomous vehicles | 2026 | Engineering Applications of Artificial Intelligence | Zhejiang University | MFAC + ADHDP | MPC baseline ○ | [Paper](https://doi.org/10.1016/j.engappai.2026.114495) |
| Vulnerable Traffic Participant Trajectory Prediction Based on Gate Recurrent Unit-Attention and Ameliorative Social Force Model | 2024 | IEEE Transactions on Transportation Electrification | University of Shanghai for Science and Technology | GRUA | ASFM ★ | [Paper](https://doi.org/10.1109/tte.2024.3350904) |
| Hybrid Trajectory Planning for Connected and Autonomous Vehicle Considering Communication Spoofing Attacks | 2024 | IEEE Transactions on Intelligent Transportation Systems | Zhejiang University | MAP-based safety model | Safety-driven trajectory optimization◇ | [Paper](https://doi.org/10.1109/tits.2024.3373818) |
| Longitudinal Control of Automated Vehicles: A Novel Approach by Integrating Deep Reinforcement Learning With Intelligent Driver Model | 2024 | IEEE Transactions on Vehicular Technology | Southwest Jiaotong University | TD3 | IDM ★ | [Paper](https://doi.org/10.1109/tvt.2024.3376599) |
| Stochastic pedestrian avoidance for autonomous vehicles using hybrid reinforcement learning | 2023 | Frontiers of Information Technology & Electronic Engineering | Tsinghua University | HRL | Finite state machine ★ | [Paper](https://doi.org/10.1631/fitee.2200128) |
| Brain-Inspired Modeling and Decision-Making for Human-Like Autonomous Driving in Mixed Traffic Environment | 2023 | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | BELCM | Two-point preview model ○ | [Paper](https://doi.org/10.1109/tits.2023.3273572) |
| Traffic Vehicles Intention Recognition Method Driven by Data and Mechanism Hybrid | 2022 | Automotive Engineering | Jilin University | Bi-LSTM+MDP | Dynamic safety field ◇ | [Paper](https://doi.org/10.19562/j.chinasae.qcgc.2022.07.006) |
| Leveraging Multiagent Learning for Automated Vehicles Scheduling at Nonsignalized Intersections | 2021 | IEEE Internet of Things Journal | Nanjing University | MA-DRLS | FCTP □ | [Paper](https://doi.org/10.1109/jiot.2021.3054649) |

<a id="cascaded-fusion"></a>

### 2. Cascaded fusion

Information passes through successive learning and mechanistic stages.

<a id="type-c"></a>

##### c. Data-to-mechanism

Pass learned information to a downstream mechanistic planning or control stage.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| A refinement and verification pipeline for learning-based planning: Temporal consistency, dynamics feasibility, and comfort | 2027 | Control Engineering Practice | Hanyang University | Learned trajectory planner | KF + NMPC + risk verification ○ | [Paper](https://doi.org/10.1016/j.conengprac.2026.107320) · [Project](https://github.com/ailab-hanyang/ML-Planning-Refinement-Verification) |
| A hierarchical trajectory planning framework based on diffusion models for autonomous vehicles | 2026 | Advanced Engineering Informatics | Beijing Institute of Technology | Diffusion trajectory generator | Constrained MPC ○ | [Paper](https://doi.org/10.1016/j.aei.2026.104541) |
| Enhancing autonomous driving decision-making using knowledge graph representation and distillation techniques | 2026 | Advanced Engineering Informatics | University of Naples Federico II | Distilled segmentation | Ontology + knowledge-graph rules ★ | [Paper](https://doi.org/10.1016/j.aei.2026.104868) |
| RSS-enhanced risk assessment for autonomous vehicles: Integrating reinforcement learning and adaptive MPC for shared driving control | 2026 | Control Engineering Practice | Shenzhen University | RL path planner | Adaptive MPC and RSS shared control ○ | [Paper](https://doi.org/10.1016/j.conengprac.2026.107141) |
| Safe Hierarchical Autonomous Driving Framework: Integrating SAC-D Planning With HOCLF-HOCBF-QP Constrained Low-Level Control | 2026 | IEEE Open Journal of Vehicular Technology | The Ohio State University | Discrete SAC | High-order CLF–CBF quadratic program ◇ | [Paper](https://doi.org/10.1109/ojvt.2026.3691614) |
| SynTraj: Neuro-symbolic synergy for data-efficient autonomous driving trajectory planning in interactive traffic scenarios | 2026 | Transportation Research Part C: Emerging Technologies | Beihang University | Uncertainty-aware diffusion | Polynomial optimization △ | [Paper](https://doi.org/10.1016/j.trc.2026.105871) |
| Safe and optimal trajectory learning for autonomous racing via Deep Reinforcement Learning and Control Barrier Functions | 2026 | Engineering Applications of Artificial Intelligence | Universidade do Porto | PPO | CBF + feasibility QP + CLF ○ | [Paper](https://doi.org/10.1016/j.engappai.2026.116313) |
| Enhancing High-Speed Cruising Performance of Autonomous Vehicles Through Integrated Deep Reinforcement Learning Framework | 2025 | IEEE Transactions on Intelligent Transportation Systems | National University of Singapore | Bootstrapped DQN | MPC ○ | [Paper](https://doi.org/10.1109/tits.2024.3488519) |
| Collision Avoidance in Autonomous Vehicles Using the Control Lyapunov Function–Control Barrier Function–Quadratic Programming Approach with Deep Reinforcement Learning Decision-Making | 2025 | Electronics | The Ohio State University | DQN | CLF–CBF quadratic program ◇ | [Paper](https://doi.org/10.3390/electronics14030557) |
| Equivariant Deep Learning of Mixed-Integer Optimal Control Solutions for Vehicle Decision Making and Motion Planning | 2025 | IEEE Transactions on Control Systems Technology | University of Freiburg | Equivariant NN | QP + feasibility projection □ | [Paper](https://doi.org/10.1109/tcst.2024.3400571) |
| Evolutionary Decision-Making and Planning for Autonomous Driving Based on Safe and Rational Exploration and Exploitation | 2024 | Engineering | Tongji University | DRL | MPC ○ | [Paper](https://doi.org/10.1016/j.eng.2023.03.018) |
| Evolutionary Decision-Making and Planning for Autonomous Driving: A Hybrid Augmented Intelligence Framework | 2024 | IEEE Transactions on Intelligent Transportation Systems | Tongji University | Int-RL | MPC ○ | [Paper](https://doi.org/10.1109/tits.2023.3349198) |
| Safety assessment for autonomous vehicles: A reference driver model for highway merging scenarios | 2024 | Accident Analysis & Prevention | Heriot-Watt University | DRL | MPC ○ | [Paper](https://doi.org/10.1016/j.aap.2024.107710) |
| LF-Net: A Learning-Based Frenet Planning Approach for Urban Autonomous Driving | 2024 | IEEE Transactions on Intelligent Vehicles | The Hong Kong University of Science and Technology (Guangzhou) | LF-Net | LQR | [Paper](https://doi.org/10.1109/tiv.2023.3332885) · [Code](https://github.com/zyu494/LF-Net) |
| Distributed Model Predictive Control for Heterogeneous Platoon With Leading Human-Driven Vehicle Acceleration Prediction | 2024 | IEEE Transactions on Intelligent Transportation Systems | Wuhan University of Technology | LSTM | DDMPC ○ | [Paper](https://doi.org/10.1109/tits.2023.3330941) |
| Motion Planning for Autonomous Driving with Real Traffic Data Validation | 2024 | Chinese Journal of Mechanical Engineering | Chongqing University | GNN | MPC ○ | [Paper](https://doi.org/10.1186/s10033-023-00968-5) |
| An enhanced motion planning approach by integrating driving heterogeneity and long-term trajectory prediction for automated driving systems: A highway merging case study | 2024 | Transportation Research Part C: Emerging Technologies | Southwest Jiaotong University | Transformer-based model | Enhanced motion-planning approach □ | [Paper](https://doi.org/10.1016/j.trc.2024.104554) |
| Integration of Decision-Making and Motion Planning for Autonomous Driving Based on Double-Layer Reinforcement Learning Framework | 2024 | IEEE Transactions on Vehicular Technology | Beihang University | HRL | MPC ○ | [Paper](https://doi.org/10.1109/tvt.2023.3326548) |
| Safety-Balanced Driving-Style Aware Trajectory Planning in Intersection Scenarios With Uncertain Environment | 2023 | IEEE Transactions on Intelligent Vehicles | Anhui University | Mixture-of-experts approach | Safety-balanced value function ◇ | [Paper](https://doi.org/10.1109/tiv.2023.3239903) |
| Probabilistic Game Theory and Stochastic Model Predictive Control-Based Decision Making and Motion Planning in Uncontrolled Intersections for Autonomous Driving | 2023 | IEEE Transactions on Vehicular Technology | Seoul National University of Science and Technology | IMM | SMPC ○ | [Paper](https://doi.org/10.1109/tvt.2023.3290173) |
| Controllable probability-limited and learning-based human-like vehicle behavior and trajectory generation for autonomous driving testing in highway scenario | 2023 | Expert Systems with Applications | Chang'an University | Enhanced learning-based model | Rule-based data filtering ◇ | [Paper](https://doi.org/10.1016/j.eswa.2023.120336) |
| Lane-Change Intention Inference Based on RNN for Autonomous Driving on Highways | 2021 | IEEE Transactions on Vehicular Technology | Nanjing University of Aeronautics and Astronautics | RNN-based inference model | NMPC ○ | [Paper](https://doi.org/10.1109/tvt.2021.3079263) |
| Injecting knowledge in data-driven vehicle trajectory predictors | 2021 | Transportation Research Part C: Emerging Technologies | École Polytechnique Fédérale de Lausanne | Realistic residual block | MPC ○ | [Paper](https://doi.org/10.1016/j.trc.2021.103010) · [Code](https://github.com/vita-epfl/RRB) · [Project](https://mohammadhossein-bahari.github.io/RRB/) |
| Motion Planning With Velocity Prediction and Composite Nonlinear Feedback Tracking Control for Lane-Change Strategy of Autonomous Vehicles | 2020 | IEEE Transactions on Intelligent Vehicles | The University of Texas at Austin | Hidden Markov Model | Composite nonlinear feedback control ○ | [Paper](https://doi.org/10.1109/tiv.2019.2955366) |
| Autonomous Planning and Control for Intelligent Vehicles in Traffic | 2020 | IEEE Transactions on Intelligent Transportation Systems | Tencent (China) | MDP | Bézier curve △ | [Paper](https://doi.org/10.1109/tits.2019.2918071) |
| Autonomous Vehicles’ Turning Motion Planning for Conflict Areas at Mixed-Flow Intersections | 2020 | IEEE Transactions on Intelligent Vehicles | Tongji University | Bayesian logit model | Bézier curve + EKF ◇ | [Paper](https://doi.org/10.1109/tiv.2019.2955854) |

<a id="unified-fusion"></a>

### 3. Unified fusion

Data and mechanisms are integrated within model learning, adaptation, or optimization.

<a id="md-data-augmentation"></a>

#### 3.1. MD with data augmentation

<a id="type-d"></a>

##### d. Feature extraction

Learn features used within a mechanistic planning or control formulation.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Learning enhanced game theoretic decision-making for interaction-aware autonomous driving in urban traffic scenarios | 2027 | Accident Analysis & Prevention | Tsinghua University | Transformer | Stackelberg game + occupancy check ★ | [Paper](https://doi.org/10.1016/j.aap.2026.108843) |
| Game-theoretic motion planning method for dynamic interactive vehicles based on intent-awareness and multimodal trajectory prediction | 2026 | Advanced Engineering Informatics | Nanjing University of Aeronautics and Astronautics | GAT, LSTM and multimodal prediction | Risk field and Nash game ★ | [Paper](https://doi.org/10.1016/j.aei.2026.104383) |
| Integrating spatial-temporal risk maps with candidate trajectory trees for explainable autonomous driving planning | 2025 | Communications in Transportation Research | Tsinghua University | Interaction-aware model risk | Trajectory tree search □ | [Paper](https://doi.org/10.1016/j.commtr.2025.100161) |
| Connected Autonomous Vehicle Control Considering Human Driving Aggressive Lane Change From a Cyber-Physical Perspective | 2025 | IEEE Transactions on Vehicular Technology | Chongqing University | Cyber-physical system | CAV safety controller ○ | [Paper](https://doi.org/10.1109/tvt.2025.3533114) |
| Decision-Making for Autonomous Vehicles With Interaction-Aware Behavioral Prediction and Social-Attention Neural Network | 2025 | IEEE Transactions on Control Systems Technology | University of Michigan | Social-attention NN | Behavior model + Bayesian tree search ★ | [Paper](https://doi.org/10.1109/tcst.2024.3460650) · [Code](https://github.com/XiaoLiSean/SocialPsyFactorInMerging) · [Project](https://xiaolisean.github.io/publication/2023-10-31-TCST2024) |
| Differentiable Integrated Motion Prediction and Planning With Learnable Cost Function for Autonomous Driving | 2024 | IEEE Transactions on Neural Networks and Learning Systems | Nanyang Technological University | Neural network predictor | Differentiable nonlinear planner □ | [Paper](https://doi.org/10.1109/tnnls.2023.3283542) · [Code](https://github.com/MCZhi/DIPP) · [Project](https://mczhi.github.io/DIPP/) |
| Spatio-Temporal Corridor-Based Motion Planning of Lane Change Maneuver for Autonomous Driving in Multi-Vehicle Traffic | 2024 | IEEE Transactions on Intelligent Transportation Systems | Seoul National University | Spatio-temporal corridor | MPC ○ | [Paper](https://doi.org/10.1109/tits.2024.3388380) |
| TOFG: Temporal Occupancy Flow Graph for Prediction and Planning in Autonomous Driving | 2024 | IEEE Transactions on Intelligent Vehicles | City University of Hong Kong | GAT-enhanced TOFG approach | Sampling-based planners □ | [Paper](https://doi.org/10.1109/tiv.2023.3296209) |
| A Human-Like Trajectory Planning Method on a Curve Based on the Driver Preview Mechanism | 2023 | IEEE Transactions on Intelligent Transportation Systems | Jilin University | LSTM-based seq2seq model | PHTPM △ | [Paper](https://doi.org/10.1109/tits.2023.3285430) |
| Scenario-Based Decision-Making, Planning and Control for Interaction-Aware Autonomous Driving on Highways | 2023 | IEEE Intelligent Vehicles Symposium (IV) | University of Lübeck | Maneuver sequence forecasting | Scenario-based MPC ○ | [Paper](https://doi.org/10.1109/iv55152.2023.10186546) |
| Data-Driven Robust Predictive Control for Mixed Vehicle Platoons Using Noisy Measurement | 2023 | IEEE Transactions on Intelligent Transportation Systems | Imperial College London | Reachable set of mixed platoon | MPC ○ | [Paper](https://doi.org/10.1109/tits.2021.3128406) |
| A Unified Framework Integrating Decision Making and Trajectory Planning Based on Spatio-Temporal Voxels for Highway Autonomous Driving | 2022 | IEEE Transactions on Intelligent Transportation Systems | Beijing Institute of Technology | Voxel expansion algorithm | Responsibility-sensitive safety checker ◇ | [Paper](https://doi.org/10.1109/tits.2021.3093548) · [Project](https://github.com/zt-BIT/Spatio-temporal-Decision-making-and-Trajectory-Planning-Framework) |
| Towards the Unified Principles for Level 5 Autonomous Vehicles | 2021 | Engineering | Tsinghua University | DD deep learning | Unified safety field ◇ | [Paper](https://doi.org/10.1016/j.eng.2020.10.018) |
| A Data-Driven Approach for Autonomous Motion Planning and Control in Off-Road Driving Scenarios | 2018 | American Control Conference (ACC) | University of Michigan | Geographical information system | Local path planner □ | [Paper](https://doi.org/10.23919/acc.2018.8431069) |

<a id="type-e"></a>

##### e. Uncertainty modeling

Learn uncertainty descriptions for mechanistic prediction or optimization.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Hierarchical Path Planning and Motion Control Framework Using Adaptive Scale Based Bidirectional Search and Heuristic Learning Based Predictive Control | 2025 | IEEE Transactions on Vehicular Technology | ETH Zurich | Heuristic RL | Multi-step predictive control ○ | [Paper](https://doi.org/10.1109/tvt.2025.3532643) |
| Data-Driven Robust Optimization for Energy-Aware Safe Motion Planning of Electric Vehicles | 2025 | IEEE Transactions on Intelligent Vehicles | Indian Institute of Technology Kharagpur | Uncertainty set generator | MPC ○ | [Paper](https://doi.org/10.1109/tiv.2024.3449035) |
| Active Exploration in Iterative Gaussian Process Regression for Uncertainty Modeling in Autonomous Racing | 2025 | IEEE Transactions on Control Systems Technology | Technical University of Munich | Iterative Gaussian process | Exploration-aware MPC ○ | [Paper](https://doi.org/10.1109/tcst.2024.3423630) |
| Interaction-Aware Motion Planning for Autonomous Vehicles With Multi-Modal Obstacle Uncertainty Predictions | 2024 | IEEE Transactions on Intelligent Vehicles | Linköping University | IAIMM-KF | MPC ○ | [Paper](https://doi.org/10.1109/tiv.2023.3314709) · [Code](https://github.com/JianZhou1212/interaction-safety-aware-motion-planning) |
| Interaction-Aware Trajectory Prediction and Planning for Autonomous Vehicles in Forced Merge Scenarios | 2023 | IEEE Transactions on Intelligent Transportation Systems | University of Michigan | Leader-follower game controller | MPC ○ | [Paper](https://doi.org/10.1109/tits.2022.3216792) |
| An Improved Model Predictive Control-Based Trajectory Planning Method for Automated Driving Vehicles Under Uncertainty Environments | 2023 | IEEE Transactions on Intelligent Transportation Systems | Beijing Institute of Technology | Kalman filter fusion | MPC ○ | [Paper](https://doi.org/10.1109/tits.2022.3230680) |
| Integrated Decision Making and Planning Based on Feasible Region Construction for Autonomous Vehicles Considering Prediction Uncertainty | 2023 | IEEE Transactions on Intelligent Vehicles | Tongji University | POMDP | Vehicle dynamics model ○ | [Paper](https://doi.org/10.1109/tiv.2023.3299845) |
| Highway Decision-Making and Motion Planning for Autonomous Driving via Soft Actor-Critic | 2022 | IEEE Transactions on Vehicular Technology | Chongqing University | SAC | Bicycle kinematic model ○ | [Paper](https://doi.org/10.1109/tvt.2022.3151651) |
| Learning Interaction-Aware Guidance for Trajectory Optimization in Dense Traffic Scenarios | 2022 | IEEE Transactions on Intelligent Transportation Systems | Delft University of Technology | DRL | MPC ○ | [Paper](https://doi.org/10.1109/tits.2022.3160936) · [Project](https://github.com/tud-amr/int-mpc) |
| A Learning-Based Model Predictive Trajectory Planning Controller for Automated Driving in Unstructured Dynamic Environments | 2022 | IEEE Transactions on Vehicular Technology | Hefei Institutes of Physical Science, Chinese Academy of Sciences | Gaussian process regression | MPC ○ | [Paper](https://doi.org/10.1109/tvt.2022.3159994) |

<a id="type-f"></a>

##### f. Parameter learning

Estimate or adapt parameters of mechanistic models and controllers.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Knowledge-guided reinforcement learning for robust vehicle platoon control under communication and actuator failures | 2027 | Advanced Engineering Informatics | Northwestern Polytechnical University | Graph-attention PPO | Robust consensus and LMI screening ○ | [Paper](https://doi.org/10.1016/j.aei.2026.105220) |
| Multimodal multiscale decision-making and control for urban autonomous vehicles with memory-conditioned dynamic potential field reconstruction | 2026 | Multimodal Transportation | Tsinghua University | Multimodal memory model | Dynamic potential field + MPC ○ | [Paper](https://doi.org/10.1016/j.multra.2026.100324) |
| A Hybrid Learning and Optimization-Based Path Tracking Control Strategy for Intelligent Electric Vehicles | 2026 | World Electric Vehicle Journal | Guangxi University of Science and Technology | DDPG | Fuzzy-initialized MPC ○ | [Paper](https://doi.org/10.3390/wevj17030153) |
| Hierarchical Deep Reinforcement Learning and Model Predictive Control for Cooperative Car-Following in Autonomous Vehicle Platoons Under Onboard Sensing and V2V Communication | 2026 | Sensors | Shanghai Jiao Tong University | SAC | MPC + string-stability projection ◇ | [Paper](https://doi.org/10.3390/s26237416) |
| Learning-driven path-tracking control algorithm for fast migration across autonomous vehicles | 2026 | Control Engineering Practice | Tsinghua University | Data-based gain learning | Feedforward–feedback preview control ○ | [Paper](https://doi.org/10.1016/j.conengprac.2026.107057) |
| Automated Parking Systems Using Reinforcement Learning Assisted Model Predictive Control | 2026 | IET Cyber-Systems and Robotics | Oakland University | DQN | Constrained MPC ○ | [Paper](https://doi.org/10.1049/csy2.70052) |
| Learning to Tune Pure Pursuit in Autonomous Racing: Joint Lookahead and Steering-Gain Control With PPO | 2026 | IEEE Robotics and Automation Letters | West Virginia University | PPO parameter tuning | Pure Pursuit ○ | [Paper](https://doi.org/10.1109/LRA.2026.3669765) · [Code](https://github.com/ICPS-LAB-WVU/Learning-to-Tune-Pure-Pursuit-in-Autonomous-Racing-With-PPO) |
| DeeP-LCC: Data-EnablEd Predictive Leading Cruise Control in Mixed Traffic Flow | 2023 | IEEE Transactions on Control Systems Technology | Tsinghua University | Willems’fundamental lemma | LCC ★ | [Paper](https://doi.org/10.1109/tcst.2023.3288636) · [Code](https://github.com/soc-ucsd/DeeP-LCC) · [Project](https://soc-ucsd.github.io/DeeP-LCC/deepLCC/) |
| Autonomous Path Following using Data-Driven Predictive Control | 2023 | International Conference on System Theory, Control and Computing (ICSTCC) | University of Zagreb | Predictive path following | MPC ○ | [Paper](https://doi.org/10.1109/icstcc59206.2023.10308482) |
| Integrated Decision and Control: Toward Interpretable and Computationally Efficient Driving Intelligence | 2023 | IEEE Transactions on Cybernetics | Tsinghua University | RL | Dynamic optimal tracking □ | [Paper](https://doi.org/10.1109/tcyb.2022.3163816) |
| Learning From Naturalistic Driving Data for Human-Like Autonomous Highway Driving | 2021 | IEEE Transactions on Intelligent Transportation Systems | Peking University | Limited-memory BFGS | Motion planner □ | [Paper](https://doi.org/10.1109/tits.2020.3001131) |
| Two-timescale Mechanism-and-Data-Driven Control for Aggressive Driving of Autonomous Cars | 2021 | China Automation Congress (CAC) | Tsinghua University | Two-timescale car model | MPC ○ | [Paper](https://doi.org/10.1109/cac53003.2021.9728334) |

<a id="type-g"></a>

##### g. Dynamic compensation

Learn residual or unmodeled dynamics to complement mechanistic models.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| KPCA digital twin-enhanced real-time fault-tolerant control for autonomous vehicles | 2026 | Advanced Engineering Informatics | Ecole Nationale d'Ingénieurs de Monastir | Kernel PCA | MPC + adaptive Kalman filter ○ | [Paper](https://doi.org/10.1016/j.aei.2025.103981) |
| Hybrid offline–online Gaussian process regression-based model predictive control for autonomous vehicles trajectory tracking | 2026 | Engineering Applications of Artificial Intelligence | Fuzhou University | Offline–online sparse GPR | MPC ○ | [Paper](https://doi.org/10.1016/j.engappai.2026.115841) |
| Learning-Augmented MPC for Autonomous Vehicle Path Tracking via Ensemble Residual Dynamics Learning | 2026 | Sensors | Tongji University | Ensemble residual learner | Vehicle dynamics and MPC ○ | [Paper](https://doi.org/10.3390/s26010340) |
| Learning-Based Model Predictive Control for Autonomous Vehicles Path Tracking Based on Gaussian Processes and Snake Optimizer | 2026 | International Journal of Adaptive Control and Signal Processing | Jilin University | Gaussian process regression | Vehicle dynamics and adaptive-weight MPC ○ | [Paper](https://doi.org/10.1002/acs.70022) |
| Physics enhanced residual policy learning (PERPL) for safety cruising in mixed traffic platooning under actuator and communication delay | 2026 | Transportation Research Part C: Emerging Technologies | University of Wisconsin–Madison | Residual RL | Physics-based linear cruise policy ○ | [Paper](https://doi.org/10.1016/j.trc.2026.105792) |
| An Integrated Framework for Autonomous Driving Planning and Tracking Based on NNMPC Considering Road Surface Variations | 2025 | IEEE Transactions on Intelligent Vehicles | Jilin University | Neural network | MPC ○ | [Paper](https://doi.org/10.1109/tiv.2024.3418951) |
| Sparse Gaussian process-based strategies for two-layer model predictive control in autonomous vehicle drifting | 2025 | Transportation Research Part C: Emerging Technologies | Zhejiang University | Sparse Gaussian process | Two-layer MPC ○ | [Paper](https://doi.org/10.1016/j.trc.2025.105065) |
| Data-Driven Enhancements for MPC-Based Path Tracking Controller in Autonomous Vehicles | 2024 | Sensors | National Key Laboratory of Automotive Chassis Integration and Bionics, Changchun 130022, China | KANs and GPR | LQR ○ | [Paper](https://doi.org/10.3390/s24237657) |
| A Unified Framework for Data-Driven Optimal Control of Connected Vehicles in Mixed Traffic | 2023 | IEEE Transactions on Intelligent Vehicles | New York University | ADP | LQR ○ | [Paper](https://doi.org/10.1109/tiv.2023.3287131) |
| POMDP Motion Planning Algorithm Based on Multi-Modal Driving Intention | 2023 | IEEE Transactions on Intelligent Vehicles | Nanjing University of Aeronautics and Astronautics | RDPG | Multi-modal driving risk field ◇ | [Paper](https://doi.org/10.1109/tiv.2022.3209926) |
| Distributed Data-Driven Model Predictive Control for Heterogeneous Vehicular Platoon With Uncertain Dynamics | 2023 | IEEE Transactions on Vehicular Technology | Tianjin University | Subspace predictor | MPC ○ | [Paper](https://doi.org/10.1109/tvt.2023.3262705) |

<a id="type-h"></a>

##### h. Personalized adaptation

Adapt mechanistic planning or control to driving preferences and behavior.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Semantically parameterized MPC-CBF control for safety-critical obstacle avoidance in autonomous vehicles | 2026 | Journal of King Saud University - Computer and Information Sciences | Jilin University of Chemical Technology | LLM semantic parsing | Bounded MPC–CBF parameters ○ | [Paper](https://doi.org/10.1007/s44443-026-01234-z) |
| Energy-efficient lane-change motion planning for personalized autonomous driving | 2023 | Applied Energy | Kyushu University | Gaussian process classification | NMPC ○ | [Paper](https://doi.org/10.1016/j.apenergy.2023.120926) |
| Human Inspired Autonomous Intersection Handling Using Game Theory | 2023 | IEEE Transactions on Intelligent Transportation Systems | University of Waterloo | Behavior model estimation | Linear quadratic differential game ○ | [Paper](https://doi.org/10.1109/tits.2023.3281390) |
| Human-Like Behavior Decision-Making of Intelligent Vehicles Based on Driving Behavior Generation Mechanism | 2022 | Automotive Engineering | Jilin University | Maximum Entropy IRL | Boltzman noisily-rational model ★ | [Paper](https://doi.org/10.19562/j.chinasae.qcgc.2022.12.001) |
| Driving Behavior Modeling Using Naturalistic Human Driving Data With Inverse Reinforcement Learning | 2022 | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | IRL | Polynomial trajectory sampler △ | [Paper](https://doi.org/10.1109/tits.2021.3088935) · [Code](https://github.com/MCZhi/Driving-IRL-NGSIM) |
| Human-Tailored Data-Driven Control System of Autonomous Vehicles | 2022 | IEEE Transactions on Vehicular Technology | Deakin University | IOC | MPC ○ | [Paper](https://doi.org/10.1109/tvt.2022.3142246) |
| Personalized Trajectory Planning and Control of Lane-Change Maneuvers for Autonomous Driving | 2021 | IEEE Transactions on Vehicular Technology | Nanyang Technological University | FLPR | i-RRT □ | [Paper](https://doi.org/10.1109/tvt.2021.3076473) |

<a id="dd-mechanism-constraints"></a>

#### 3.2. DD with mechanism constraints

<a id="type-i"></a>

##### i. Feature extraction and representation

Use structured knowledge in the representations supplied to learning.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| SafeDrive: Knowledge- and data-driven risk-sensitive decision-making for autonomous vehicles with Large Language Models | 2026 | Accident Analysis & Prevention | University of Southern California | LLM | Coupled risk quantification ◇ | [Paper](https://doi.org/10.1016/j.aap.2025.108299) · [Code](https://github.com/mezzi33/SafeDrive) · [Project](https://mezzi33.github.io/SafeDrive/) |
| RiskNet: interaction-aware risk forecasting for autonomous driving in long-tail scenarios | 2026 | Transportation Research Part E: Logistics and Transportation Review | University of Wisconsin–Madison | GNN | Field-theoretic risk model ◇ | [Paper](https://doi.org/10.1016/j.tre.2025.104478) |
| Interaction-Aware and Driving Style-Aware Trajectory Prediction for Heterogeneous Vehicles in Mixed Traffic Environment | 2025 | IEEE Transactions on Intelligent Transportation Systems | Southeast University | Attention-based prediction | Driving style classification ★ | [Paper](https://doi.org/10.1109/tits.2025.3553697) |
| RAG-based explainable prediction of road users behaviors for automated driving using knowledge graphs and large language models | 2025 | Expert Systems with Applications | Universidad de Alcalá | Bayesian inference | KGE ◇ | [Paper](https://doi.org/10.1016/j.eswa.2024.125914) |
| TrajPT: A trajectory data-based pre-trained transformer model for learning multi-vehicle interactions | 2025 | Transportation Research Part C: Emerging Technologies | Beihang University | Transformer model | Spatial–temporal scene graph ★ | [Paper](https://doi.org/10.1016/j.trc.2025.105013) |
| Motion Primitives as the Action Space of Deep Q-Learning for Planning in Autonomous Driving | 2024 | IEEE Transactions on Intelligent Transportation Systems | Saarland University | DQN | Motion primitives △ | [Paper](https://doi.org/10.1109/tits.2024.3436530) |
| DriveLLM: Charting the Path Toward Full Autonomous Driving With Large Language Models | 2024 | IEEE Transactions on Intelligent Vehicles | University of Waterloo | LLM | Rule-based simulation check system ◇ | [Paper](https://doi.org/10.1109/tiv.2023.3327715) · [Project](https://github.com/yaodongC/DriveLLM) |
| DACR-AMTP: Adaptive Multi-Modal Vehicle Trajectory Prediction for Dynamic Drivable Areas Based on Collision Risk | 2024 | IEEE Transactions on Intelligent Vehicles | Guangxi University of Science and Technology | Multi-headed attention | Driveable area determination module ◇ | [Paper](https://doi.org/10.1109/tiv.2023.3321656) |
| Personalized Decision-Making and Control for Automated Vehicles Based on Generative Adversarial Imitation Learning | 2023 | IEEE International Conference on Intelligent Transportation Systems (ITSC) | Tongji University | GAIL | Expert data generator ★ | [Paper](https://doi.org/10.1109/itsc57777.2023.10422332) |
| A Multi-Task Fusion Strategy-Based Decision-Making and Planning Method for Autonomous Driving Vehicles | 2023 | Sensors | Zhejiang University | DDPG | Multi-task fusion strategy ★ | [Paper](https://doi.org/10.3390/s23167021) |
| A Learning-Based Discretionary Lane-Change Decision-Making Model With Driving Style Awareness | 2023 | IEEE Transactions on Intelligent Transportation Systems | City University of Hong Kong | DL | Driving style extraction ★ | [Paper](https://doi.org/10.1109/tits.2022.3217673) · [Code](https://github.com/Yifanny/Driving_Style_Aware_DLC_Decision_Making_Prediction) |
| Physics-informed deep reinforcement learning-based integrated two-dimensional car-following control strategy for connected automated vehicles | 2023 | Knowledge-Based Systems | University of Wisconsin–Madison | DPPO | Physics-informed state fusion ◇ | [Paper](https://doi.org/10.1016/j.knosys.2023.110485) |
| An Automated Machine Learning (AutoML) Method of Risk Prediction for Decision-Making of Autonomous Vehicles | 2021 | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | XGBoost & Bayesian optimisation | Unsupervised risk identification ◇ | [Paper](https://doi.org/10.1109/tits.2020.3002419) |
| An Intention-aware and Online Driving Style Estimation Based Personalized Autonomous Driving Strategy | 2020 | International Journal of Automotive Technology | Jilin University | MOMDP | Online driving style identification ★ | [Paper](https://doi.org/10.1007/s12239-020-0135-3) |

<a id="type-j"></a>

##### j. Data augmentation

Use mechanistic knowledge to construct or augment learning data.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| A robust guardian for autonomous driving with game-theoretic and diffusion counterfactuals | 2026 | Transportation Research Part C: Emerging Technologies | Nanyang Technological University | Diffusion + Bayesian guardian | Game-theoretic counterfactuals ★ | [Paper](https://doi.org/10.1016/j.trc.2026.105966) |
| Hybrid lane change strategy of autonomous vehicles based on SOAR cognitive architecture and deep reinforcement learning | 2025 | Neurocomputing | Hunan University | Adaptive clipping PPO | SOAR cognitive architecture ★ | [Paper](https://doi.org/10.1016/j.neucom.2024.128669) |
| Safe and Interpretable Human-Like Planning With Transformer-Based Deep Inverse Reinforcement Learning for Autonomous Driving | 2025 | IEEE Transactions on Automation Science and Engineering | Southeast University | IRL | Experts demonstrate data ★ | [Paper](https://doi.org/10.1109/tase.2025.3539340) |
| HGRL: Human-Driving-Data Guided Reinforcement Learning for Autonomous Driving | 2024 | IEEE Transactions on Intelligent Vehicles | Tongji University | RL & transformer network | Offline preference learning module ★ | [Paper](https://doi.org/10.1109/tiv.2024.3406679) |
| A Digital Twins-Assisted Multi-Autonomous Vehicle Distributed Collaborative Path Planning Algorithm With Fidelity Guarantee | 2024 | IEEE Transactions on Intelligent Transportation Systems | Chongqing University of Posts and Telecommunications | Distributed federated RL | DTs Model ◇ | [Paper](https://doi.org/10.1109/tits.2024.3454633) |
| Predictive trajectory planning for autonomous vehicles at intersections using reinforcement learning | 2023 | Transportation Research Part C: Emerging Technologies | University of Michigan | POMDP | Graph structure scene modeling ★ | [Paper](https://doi.org/10.1016/j.trc.2023.104063) |

<a id="type-k"></a>

##### k. Knowledge integration

Integrate domain knowledge into the learning process.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Closed-loop feedback optimization for autonomous vehicles using deep reinforcement learning | 2026 | Expert Systems with Applications | Beihang University | DRL and prioritized replay | MOBIL guidance and MPC ○ | [Paper](https://doi.org/10.1016/j.eswa.2026.131383) |
| DuSA: Dual-loop self-learning framework for autonomous driving with LLM-guided reinforcement learning | 2026 | Knowledge-Based Systems | Southeast University | DQN, distillation and LLM | Explicit rule-based safety filter ○ | [Paper](https://doi.org/10.1016/j.knosys.2026.116002) |
| Observer-based imitation learning with data aggregation for adaptive trajectory tracking of autonomous vehicles | 2026 | Engineering Applications of Artificial Intelligence | Northwestern Polytechnical University | Imitation learning + observer | NMPC expert + domain randomization ○ | [Paper](https://doi.org/10.1016/j.engappai.2026.115923) |
| Game-Theoretic Reinforcement Learning Framework for Local Multi-Vehicle Interactive Guided Trajectory Generation in Representative Traffic Scenarios | 2026 | Vehicles | Tongji University | PPO | Rolling-horizon local game and SQP ○ | [Paper](https://doi.org/10.3390/vehicles8080187) |
| Facilitating Autonomous Driving Tasks With Large Language Models | 2025 | IEEE Intelligent Systems | Zhejiang Sci-Tech University | LLM | Weighted Symbolic Rules ○ | [Paper](https://doi.org/10.1109/mis.2024.3466518) |
| A DDPG-based Path Following Control Strategy for Autonomous Vehicles by Integrated Imitation Learning and Feedforward Exploration | 2025 | Chinese Journal of Mechanical Engineering | East China Jiaotong University | DDPG and imitation learning | MPC expert and feedforward steering ○ | [Paper](https://doi.org/10.1186/s10033-025-01336-1) |
| A Collective and Continuous Rule Learning Framework Towards Enhanced Driving Safety and Decision Transparency | 2024 | IEEE Transactions on Vehicular Technology | Carleton University | DRL | Multi-access edge computing ◇ | [Paper](https://doi.org/10.1109/tvt.2024.3398661) |
| Semantic Traffic Law Adaptive Decision-Making for Self-Driving Vehicles | 2023 | IEEE Transactions on Intelligent Transportation Systems | Tsinghua University | RL | LTL-based semantic traffic laws ◇ | [Paper](https://doi.org/10.1109/tits.2023.3294579) |
| An Intelligent Lane-Changing Behavior Prediction and Decision-Making Strategy for an Autonomous Vehicle | 2022 | IEEE Transactions on Industrial Electronics | Beijing Institute of Technology | LSTM-based NN | Driver cognition-based fuzzy rules ★ | [Paper](https://doi.org/10.1109/tie.2021.3066943) |
| Hybrid Autonomous Driving Guidance Strategy Combining Deep Reinforcement Learning and Expert System | 2022 | IEEE Transactions on Intelligent Transportation Systems | Xidian University | DRL | ES knowledge base expansion ◇ | [Paper](https://doi.org/10.1109/tits.2021.3102432) |

<a id="type-l"></a>

##### l. Model structure embedding

Embed mechanistic components within the model architecture.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| AC4MPC: Actor-Critic Reinforcement Learning for Guiding Model Predictive Control | 2026 | IEEE Transactions on Control Systems Technology | University of Zurich | Actor–critic RL | Nonlinear MPC ○ | [Paper](https://doi.org/10.1109/tcst.2025.3620521) · [Project](https://rudolfreiter.github.io/ac4mpc_vis/) |
| Mitigating traffic oscillations in mixed traffic flow with scalable deep Koopman predictive control | 2026 | Advanced Engineering Informatics | Southeast University | Deep Koopman network | Predictive cruise control ○ | [Paper](https://doi.org/10.1016/j.aei.2025.104258) · [Code](https://github.com/HaoLyu666/AdapKoopPC) |
| Uncertainty-aware and physics-informed adaptive transformer for motion planning in autonomous driving | 2026 | Expert Systems with Applications | Beijing Institute of Technology | Transformer + MoE | Differentiable nonlinear optimizer □ | [Paper](https://doi.org/10.1016/j.eswa.2026.133424) |
| Risk-Conscious Mutations in Jump-Start Reinforcement Learning for Autonomous Racing Policy | 2025 | IEEE Transactions on Cybernetics | Beijing Institute of Technology | RCM-JSRL | NMPC ○ | [Paper](https://doi.org/10.1109/tcyb.2024.3518697) |
| Integrating Driving-Aware World Model With MPC for Autonomous Driving at Unsignalized T-Intersections | 2025 | IEEE Transactions on Intelligent Transportation Systems | Sun Yat-sen University | World model and RL | MPPI and artificial potential field □ | [Paper](https://doi.org/10.1109/tits.2025.3608433) |
| Task-Driven Autonomous Driving: Balanced Strategies Integrating Curriculum Reinforcement Learning and Residual Policy | 2024 | IEEE Robotics and Automation Letters | Xi'an Jiaotong University | CR-HRL | Rule-based planning ◇ | [Paper](https://doi.org/10.1109/lra.2024.3448237) |
| Enhance Planning with Physics-informed Safety Controller for End-to-end Autonomous Driving | 2024 | IEEE International Conference on Robotics and Biomimetics (ROBIO) | The Hong Kong University of Science and Technology (Guangzhou) | DNN | Potential field and MPC ◇ ○ | [Paper](https://doi.org/10.1109/robio64047.2024.10907482) |
| Trustworthy autonomous driving via defense-aware robust reinforcement learning against worst-case observational perturbations | 2024 | Transportation Research Part C: Emerging Technologies | Nanyang Technological University | RL | FGSA ○ | [Paper](https://doi.org/10.1016/j.trc.2024.104632) · [Code](https://github.com/TMIS-Turbo/DARRL) |
| A Self-Trajectory Prediction Approach for Autonomous Vehicles Using Distributed Decouple LSTM | 2024 | IEEE Transactions on Industrial Informatics | Beijing Institute of Technology | Distributed decouple LSTM | Closed-loop dynamics of AV ◇ | [Paper](https://doi.org/10.1109/tii.2024.3352231) |
| Hybrid Kalman Recurrent Neural Network for Vehicle Trajectory Prediction | 2024 | IEEE Transactions on Instrumentation and Measurement | Northeastern University | DL | VDM ◇ | [Paper](https://doi.org/10.1109/tim.2024.3400338) |
| Achieving accurate trajectory predicting and tracking for autonomous vehicles via reinforcement learning-assisted control approaches | 2024 | Engineering Applications of Artificial Intelligence | Gannan Normal University | Double deep Q-learning | PID and feedforward control ○ | [Paper](https://doi.org/10.1016/j.engappai.2024.108773) · [Code](https://github.com/GavenTon/Reinforcement-Learning-for-Vehicle-Lane-Changing-with-Longitudinal-and-Lateral-Control) |
| Uncertainty-Aware Model-Based Offline Reinforcement Learning for Automated Driving | 2023 | IEEE Robotics and Automation Letters | TU Dortmund University | Offline RL | Action-conditioned stochastic dynamics model ◇ | [Paper](https://doi.org/10.1109/lra.2023.3236579) |
| Risk-aware controller for autonomous vehicles using model-based collision prediction and reinforcement learning | 2023 | Artificial Intelligence | Imperial College London | RL | Vehicle dynamics & Crash prediction models ◇ | [Paper](https://doi.org/10.1016/j.artint.2023.103923) |
| Parting with Misconceptions about Learning-based Vehicle Motion Planning | 2023 | Conference on Robot Learning (CoRL) | University of Tübingen | Predictive driver model | Lane graph search algorithm ○ | [Paper](https://proceedings.mlr.press/v229/dauner23a.html) · [Code](https://github.com/autonomousvision/tuplan_garage) |
| A physics-informed Transformer model for vehicle trajectory prediction on highways | 2023 | Transportation Research Part C: Emerging Technologies | Zhejiang University | PUNN | IDM ★ | [Paper](https://doi.org/10.1016/j.trc.2023.104272) · [Code](https://github.com/qcl-0218/Physics-informed-Transformer-IDM) |
| Lane Change Strategies for Autonomous Vehicles: A Deep Reinforcement Learning Approach Based on Transformer | 2023 | IEEE Transactions on Intelligent Vehicles | Chongqing University | DRL | Position-uncertainty-aware probabilistic risk model ◇ | [Paper](https://doi.org/10.1109/tiv.2022.3227921) |
| Policy Iteration Based Approximate Dynamic Programming Toward Autonomous Driving in Constrained Dynamic Environment | 2023 | IEEE Transactions on Intelligent Transportation Systems | Tsinghua University | Multi-layer NNs in AC framework | Optimal path-tracking controller ○ | [Paper](https://doi.org/10.1109/tits.2023.3237568) |
| Research on obstacle avoidance optimization and path planning of autonomous vehicles based on attention mechanism combined with multimodal information decision-making thoughts of robots | 2023 | Frontiers in Neurorobotics | Shanghai Maritime University | Attention mechanism & LSTM | Vehicle model constraints ◇ | [Paper](https://doi.org/10.3389/fnbot.2023.1269447) |
| Interpretable Motion Planner for Urban Driving via Hierarchical Imitation Learning | 2023 | IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) | Horizon Robotics (China) | Grid-based behavior planner | Trajectory planner ○ | [Paper](https://doi.org/10.1109/iros55552.2023.10342448) |
| TransFuser: Imitation With Transformer-Based Sensor Fusion for Autonomous Driving | 2023 | IEEE Transactions on Pattern Analysis and Machine Intelligence | University of Tübingen | Multi-modal fusion transformer | PID controller ○ | [Paper](https://doi.org/10.1109/tpami.2022.3200245) · [Code](https://github.com/autonomousvision/transfuser) |
| Autonomous driving at the handling limit using residual reinforcement learning | 2022 | Advanced Engineering Informatics | Tsinghua University | SAC residual policy learning | Tracking controller ○ | [Paper](https://doi.org/10.1016/j.aei.2022.101754) |
| Multi-Modal Sensor Fusion-Based Deep Neural Network for End-to-End Autonomous Driving With Scene Understanding | 2021 | IEEE Sensors Journal | Nanyang Technological University | Deep NNs | PID controller ○ | [Paper](https://doi.org/10.1109/jsen.2020.3003121) |

<a id="type-m"></a>

##### m. Mechanism-constrained optimization

Constrain learning or optimization using mechanistic relations.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Learning safety-aware driving policies for unprotected left turns with barrier guidance | 2027 | Mechatronics | Southeast University | RL with adaptive imitation | HOCBF–CLF quadratic program ◇ | [Paper](https://doi.org/10.1016/j.mechatronics.2026.103618) |
| Large language model guided deep reinforcement learning for safe autonomous vehicle decision making | 2026 | Transportation Research Part C: Emerging Technologies | Beijing Institute of Technology | DRL | Expert policy constrained algorithm ◇ | [Paper](https://doi.org/10.1016/j.trc.2025.105511) · [Project](https://bitmobility.github.io/LGDRL/) |
| Balancing driving safety and performance in reinforcement learning via adaptive expert guidance and regional policy optimization | 2026 | Advanced Engineering Informatics | Chongqing University | Ensemble SoftMoE RL | Feasible-region constraints ◇ | [Paper](https://doi.org/10.1016/j.aei.2026.104985) |
| Safety-critical closed-loop planning and control for connected-automated vehicles amid prospective hazards via orchestrated constrained reinforcement learning | 2026 | Engineering Applications of Artificial Intelligence | Southeast University | Constrained SAC | CBF and CLF guidance ◇ | [Paper](https://doi.org/10.1016/j.engappai.2026.115460) |
| Real-time distributed predictive control of connected vehicles by neural approximation | 2026 | Transportation Research Part C: Emerging Technologies | University of Science and Technology Beijing | Model-based policy gradient | Vehicle model + collision penalties ○ | [Paper](https://doi.org/10.1016/j.trc.2026.105722) |
| DDM-Lag: A Diffusion-Based Decision-Making Model for Autonomous Vehicles With Lagrangian Safety Enhancement | 2025 | IEEE Transactions on Artificial Intelligence | Tongji University | Q-learning | Lagrangian safety constraints ◇ | [Paper](https://doi.org/10.1109/tai.2024.3497918) |
| Autonomous Driving via Knowledge-Enhanced Safe Reinforcement Learning | 2025 | IEEE Transactions on Intelligent Vehicles | Beijing University of Posts and Telecommunications | KESRL | HOCBF ◇ | [Paper](https://doi.org/10.1109/tiv.2024.3412916) |
| Generative AI-Enhanced Autonomous Driving: Innovating Decision-Making and Risk Assessment in Multi-Interactive Environments | 2025 | IEEE Transactions on Intelligent Transportation Systems | Shihezi University | Interactive RL | Noise-enhanced risk assessment ◇ | [Paper](https://doi.org/10.1109/tits.2025.3555774) |
| Behavior-Constrained Multi-Agent Proximal Policy Optimization for Cooperative Vehicle Control at Future Intersections | 2025 | Automotive Innovation | Jilin University | Multi-agent PPO | Right-of-way and behavior constraints ◇ | [Paper](https://doi.org/10.1007/s42154-024-00308-w) |
| Safe Reinforcement Learning for Autonomous Driving by Using Disturbance-Observer-Based Control Barrier Functions | 2025 | IEEE Transactions on Intelligent Vehicles | Technical University of Munich | SAC | Disturbance-observer CBF ◇ | [Paper](https://doi.org/10.1109/tiv.2024.3463468) |
| Enhancing autonomous driving safety in real lane-changing scenarios under friction variability: A friction-adaptive shield reinforcement learning framework | 2025 | Accident Analysis & Prevention | Southeast University | Shielded RL | Friction-adaptive GTTC shield ◇ | [Paper](https://doi.org/10.1016/j.aap.2025.108265) |
| Toward Trustworthy Decision-Making for Autonomous Vehicles: A Robust Reinforcement Learning Approach with Safety Guarantees | 2024 | Engineering | Nanyang Technological University | Adversarial robust AC | Responsibility-sensitive safety model ◇ | [Paper](https://doi.org/10.1016/j.eng.2023.10.005) |
| Human Knowledge Enhanced Reinforcement Learning for Mandatory Lane-Change of Autonomous Vehicles in Congested Traffic | 2024 | IEEE Transactions on Intelligent Vehicles | Tongji University | TD3 | Online guidance of experts ★ | [Paper](https://doi.org/10.1109/tiv.2023.3336768) |
| Human-Guided Deep Reinforcement Learning for Optimal Decision Making of Autonomous Vehicles | 2024 | IEEE Transactions on Systems, Man, and Cybernetics: Systems | Nanyang Technological University | DRL | Human guidance ★ | [Paper](https://doi.org/10.1109/tsmc.2024.3384992) |
| HKTSG: A Hierarchical Knowledge-guided Traffic Scene Graph Representation Learning Framework for Intelligent Vehicles | 2024 | IEEE Transactions on Intelligent Vehicles | Sun Yat-sen University | GNN | Hierarchical knowledge-guide ◇ | [Paper](https://doi.org/10.1109/tiv.2024.3384989) |
| Safety-Aware Human-in-the-Loop Reinforcement Learning With Shared Control for Autonomous Driving | 2024 | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | RL | FDPF ◇ | [Paper](https://doi.org/10.1109/tits.2024.3420959) · [Code](https://github.com/OscarHuangWind/Safe-Human-in-the-Loop-RL) |
| Identify, Estimate and Bound the Uncertainty of Reinforcement Learning for Autonomous Driving | 2023 | IEEE Transactions on Intelligent Transportation Systems | Tsinghua University | DRL | Baseline policy constraints ◇ | [Paper](https://doi.org/10.1109/tits.2023.3266885) |
| Counterfactual Evolutionary Reasoning for Virtual Driver Reinforcement Learning in Safe Driving | 2023 | IEEE Transactions on Intelligent Vehicles | Institute of Automation, Chinese Academy of Sciences | RL | Counterfactual evolutionary reasoning ★ | [Paper](https://doi.org/10.1109/tiv.2023.3322694) |
| Robust Decision Making for Autonomous Vehicles at Highway On-Ramps: A Constrained Adversarial Reinforcement Learning Approach | 2023 | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | Constrained adversarial RL | Environmental disturbance model ◇ | [Paper](https://doi.org/10.1109/tits.2022.3229518) |
| Multi-modal policy fusion for end-to-end autonomous driving | 2023 | Information Fusion | East China Normal University | RL | Conditional variational autoencoder ★ | [Paper](https://doi.org/10.1016/j.inffus.2023.101834) |
| Driving behavior explanation with multi-level fusion | 2022 | Pattern Recognition | Valeo (France) | Behavior explanation with fusion | Supervision of human driving rationale ★ | [Paper](https://doi.org/10.1016/j.patcog.2021.108421) · [Code](https://github.com/valeoai/BEEF) |
| EPSILON: An Efficient Planning System for Automated Vehicles in Highly Interactive Environments | 2022 | IEEE Transactions on Robotics | Huawei Technologies | POMDP | SSC ◇ | [Paper](https://doi.org/10.1109/tro.2021.3104254) · [Code](https://github.com/HKUST-Aerial-Robotics/EPSILON) |
| Merging in Congested Freeway Traffic Using Multipolicy Decision Making and Passive Actor-Critic Learning | 2019 | IEEE Transactions on Intelligent Vehicles | Toyota Central Research and Development Laboratories (Japan) | PAC | MPDM ○ | [Paper](https://doi.org/10.1109/tiv.2019.2904417) |

<a id="type-n"></a>

##### n. Evaluation metric constraints

Use mechanistic criteria in rewards, costs, or evaluation.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Velocity adaptive preview path tracking control for autonomous vehicles using deep reinforcement learning with Lyapunov function-based reward shaping | 2027 | Advanced Engineering Informatics | Dalian University of Technology | SAC | Preview model + Lyapunov reward ○ | [Paper](https://doi.org/10.1016/j.aei.2026.105312) |
| CLF-guided reinforcement learning for integrated stability control of four-wheel independent-drive autonomous electric vehicles | 2027 | Advanced Engineering Informatics | Guangxi University | RL torque policy | CLF reward and QP allocation ○ | [Paper](https://doi.org/10.1016/j.aei.2026.105405) |
| Traffic rule-embedded decision-making for automated vehicles in pedestrian-vehicle conflicts via deep reinforcement learning | 2026 | Accident Analysis & Prevention | Tongji University | Mamba-TD3 | MTL-informed traffic rules ◇ | [Paper](https://doi.org/10.1016/j.aap.2026.108662) |
| OA-PINN: Efficient Obstacle Avoidance for Autonomous Vehicle Safety with Physics-Informed Neural Networks | 2024 | IEEE International Conference on Electronics, Computing and Communication Technologies (CONECCT) | Indian Institute of Science Bangalore | PINN | CBF ◇ | [Paper](https://doi.org/10.1109/conecct62155.2024.10677289) |
| Motion Planning Using Physics-Informed LSTMs for Autonomous Driving | 2024 | IEEE International Conference on Intelligent Transportation Systems (ITSC) | Scania (Sweden) | PI-LSTM | Vehicle dynamics constraints ◇ | [Paper](https://doi.org/10.1109/itsc58415.2024.10920067) |
| Grounded Relational Inference: Domain Knowledge Driven Explainable Autonomous Driving | 2024 | IEEE Transactions on Intelligent Transportation Systems | Honda Research Institute, USA | GNN | GRI ◇ | [Paper](https://doi.org/10.1109/tits.2024.3424667) |
| DeepAD: An integrated decision-making framework for intelligent autonomous driving | 2024 | Transportation Research Part A: Policy and Practice | Southeast University | DQN | Multi-objective optimization ○ | [Paper](https://doi.org/10.1016/j.tra.2024.104069) |
| A Hybrid Driving Decision-Making System Integrating Markov Logic Networks and Connectionist AI | 2023 | IEEE Transactions on Intelligent Transportation Systems | Carleton University | DQN | Markov logic ★ | [Paper](https://doi.org/10.1109/tits.2022.3227122) |
| TrajGen: Generating Realistic and Diverse Trajectories With Reactive and Feasible Agent Behaviors for Autonomous Driving | 2022 | IEEE Transactions on Intelligent Transportation Systems | Institute of Automation, Chinese Academy of Sciences | RL | Route loss & collision constraints ◇ | [Paper](https://doi.org/10.1109/tits.2022.3202185) · [Code](https://github.com/gaoyinfeng/TrajGen) · [Project](https://sites.google.com/view/trajgen/) |
| Learning Robust Control Policies for End-to-End Autonomous Driving From Data-Driven Simulation | 2020 | IEEE Robotics and Automation Letters | Massachusetts Institute of Technology | Sparse reward RL | Local trajectory generation ○ | [Paper](https://doi.org/10.1109/lra.2020.2966414) · [Code](https://github.com/vista-simulator/vista) · [Project](https://vista.csail.mit.edu/) |

<a id="type-o"></a>

##### o. Post-processing optimization

Refine learned outputs using mechanistic constraints within the reviewed architecture.

| Paper | Year | Journal/Conference | Authors | DD method | MD mechanism | Link |
| --- | --- | --- | --- | --- | --- | --- |
| Autonomous racing policy using safety-critical evolution in knowledge-fusion reinforcement learning | 2027 | Applied Soft Computing | Beijing Institute of Technology | Residual RL | Adaptive safety modifier ◇ | [Paper](https://doi.org/10.1016/j.asoc.2026.116528) |
| A Model-Based Spatio-Temporal Behavior Decider for Autonomous Driving | 2026 | Machines | Xiaopeng Motors (China) | Transformer | Spatiotemporal selection + QP □ | [Paper](https://doi.org/10.3390/machines14010127) |
| PEP: Policy-Embedded Trajectory Planning for Autonomous Driving | 2024 | IEEE Robotics and Automation Letters | Zhejiang University | IL | Rule-based scoring function ◇ | [Paper](https://doi.org/10.1109/lra.2024.3490377) |
| Risk-Aware Net: An Explicit Collision-Constrained Framework for Enhanced Safety Autonomous Driving | 2024 | IEEE Robotics and Automation Letters | University of Michigan | Learning-based network | corridor-based constraint & optimization \ -based pose refinement module ◇ ○ | [Paper](https://doi.org/10.1109/lra.2024.3471448) |
| Planning-oriented Autonomous Driving | 2023 | IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) | Shanghai Artificial Intelligence Laboratory | Multi-task paradigm \ with separate head | Vehicle kinematics &collision \ avoidance constraints ◇ | [Paper](https://doi.org/10.1109/cvpr52729.2023.01712) · [Code](https://github.com/OpenDriveLab/UniAD) |
| Dynamically Conservative Self-Driving Planner for Long-Tail Cases | 2023 | IEEE Transactions on Intelligent Transportation Systems | Tsinghua University | RL-based planner | “long-tail” rate estimation ◇ | [Paper](https://doi.org/10.1109/tits.2022.3225538) |
| Imitation with Spatial-Temporal Heatmap: 2nd Place Solution for NuPlan Challenge | 2023 | arXiv (preprint) | Horizon Robotics | Imitation with spatial-temporal heatmap | Post-solver ◇ | [Paper](https://doi.org/10.48550/arXiv.2306.15700) |
| SafetyNet: Safe Planning for Real-World Self-Driving Vehicles Using Machine-Learned Policies | 2022 | IEEE International Conference on Robotics and Automation (ICRA) | Woven Planet (Toyota) | ML | Sanity checks ◇ | [Paper](https://doi.org/10.1109/icra46639.2022.9811576) |
| An Integrated Decision-Making Framework for Highway Autonomous Driving Using Combined Learning and Rule-Based Algorithm | 2022 | IEEE Transactions on Vehicular Technology | Nanjing University of Aeronautics and Astronautics | RL & IL | Rule-based long-term reward ◇ | [Paper](https://doi.org/10.1109/tvt.2022.3150343) |


<a id="driving-tasks"></a>

## Task-oriented analysis

![Distribution of DMDD-DP studies across driving tasks](driving-tasks.png)

*Distribution of DMDD-DP studies across driving tasks, counting each study once per applicable task (Figure 7 of the survey).*

This complementary index groups **177 distinct studies into 247 study–task assignments** from Table 4. Tasks follow their principal driving objectives and interaction constraints, so a study may appear under more than one task. Subtype letters refer to the method tables above; **—** indicates that Table 3 does not assign a subtype to that study.

The **Safety**, **Generalization**, and **Efficiency** columns reproduce Table 4's indicator markings (🔴, 🔵, and ⚫, respectively); **—** denotes an unmarked indicator.

[Car following / lane keeping](#task-1) · [Lane changing / overtaking](#task-2) · [Ramp merging](#task-3) · [Intersection planning](#task-4) · [Racing](#task-5) · [Navigation](#task-6)

<a id="task-1"></a>

### Car following / lane keeping

| Paper | Journal/Conference | Authors | Fusion category | Subtype | Safety | Generalization | Efficiency | Link |
| --- | --- | --- | --- | --- | :---: | :---: | :---: | --- |
| Knowledge-guided reinforcement learning for robust vehicle platoon control under communication and actuator failures | Advanced Engineering Informatics | Northwestern Polytechnical University | Unified Fusion / MD with Data Augmentation | [f](#type-f) | — | 🔵 | ⚫ | [Paper](https://doi.org/10.1016/j.aei.2026.105220) |
| Differentiable Integrated Motion Prediction and Planning With Learnable Cost Function for Autonomous Driving | IEEE Transactions on Neural Networks and Learning Systems | Nanyang Technological University | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tnnls.2023.3283542) · [Code](https://github.com/MCZhi/DIPP) · [Project](https://mczhi.github.io/DIPP/) |
| HGRL: Human-Driving-Data Guided Reinforcement Learning for Autonomous Driving | IEEE Transactions on Intelligent Vehicles | Tongji University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [j](#type-j) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tiv.2024.3406679) |
| Uncertainty-Aware Model-Based Offline Reinforcement Learning for Automated Driving | IEEE Robotics and Automation Letters | TU Dortmund University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | — | [Paper](https://doi.org/10.1109/lra.2023.3236579) |
| Risk-aware controller for autonomous vehicles using model-based collision prediction and reinforcement learning | Artificial Intelligence | Imperial College London | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.artint.2023.103923) |
| Towards Robust Decision-Making for Autonomous Driving on Highway | IEEE Transactions on Vehicular Technology | Chongqing University | Parallel Fusion | [a](#type-a) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tvt.2023.3268500) · [Project](https://github.com/Kayne0401/Robust-Decision-Making-Framework) |
| Evolutionary Decision-Making and Planning for Autonomous Driving: A Hybrid Augmented Intelligence Framework | IEEE Transactions on Intelligent Transportation Systems | Tongji University | Cascaded Fusion | [c](#type-c) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2023.3349198) |
| Mixture of Experts Framework Based on Soft Actor-Critic Algorithm for Highway Decision-Making of Connected and Automated Vehicles | Chinese Journal of Mechanical Engineering | Beijing Institute of Technology | Parallel Fusion | [a](#type-a) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1186/s10033-024-01158-7) |
| Hybrid Decision-making Strategy Combining Reinforcement Learning and Decision Rules for Highway Unmanned Driving | IEEE International Conference on Unmanned Systems (ICUS) | Hunan University | Parallel Fusion | [a](#type-a) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/icus61736.2024.10839935) |
| Trustworthy safety improvement for autonomous driving using reinforcement learning | Transportation Research Part C: Emerging Technologies | Tsinghua University | Parallel Fusion | [a](#type-a) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.trc.2022.103656) |
| Enhancing Autonomous Driving Decision: A Hybrid Deep Reinforcement Learning-Kinematic-Based Autopilot Framework for Complex Motorway Scenes | IEEE Transactions on Intelligent Transportation Systems | University of Portsmouth | Parallel Fusion | [a](#type-a) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2025.3529838) |
| Hybrid Trajectory Planning for Connected and Autonomous Vehicle Considering Communication Spoofing Attacks | IEEE Transactions on Intelligent Transportation Systems | Zhejiang University | Parallel Fusion | [b](#type-b) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2024.3373818) |
| Brain-Inspired Modeling and Decision-Making for Human-Like Autonomous Driving in Mixed Traffic Environment | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | Parallel Fusion | [b](#type-b) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2023.3273572) |
| Longitudinal Control of Automated Vehicles: A Novel Approach by Integrating Deep Reinforcement Learning With Intelligent Driver Model | IEEE Transactions on Vehicular Technology | Southwest Jiaotong University | Parallel Fusion | [b](#type-b) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tvt.2024.3376599) |
| Path Tracking for Autonomous Vehicles Integrating HOCBF-Based Reinforcement Learning and Model Predictive Control | Electronics | Tongji University | Parallel Fusion | [b](#type-b) | — | 🔵 | — | [Paper](https://doi.org/10.3390/electronics15102031) |
| Parallel self-learning adaptive strategy based on model predictive control for trajectory tracking of autonomous vehicles | Engineering Applications of Artificial Intelligence | Zhejiang University | Parallel Fusion | [b](#type-b) | — | 🔵 | — | [Paper](https://doi.org/10.1016/j.engappai.2026.114495) |
| Distributed Model Predictive Control for Heterogeneous Platoon With Leading Human-Driven Vehicle Acceleration Prediction | IEEE Transactions on Intelligent Transportation Systems | Wuhan University of Technology | Cascaded Fusion | [c](#type-c) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2023.3330941) |
| Autonomous Planning and Control for Intelligent Vehicles in Traffic | IEEE Transactions on Intelligent Transportation Systems | Tencent (China) | Cascaded Fusion | [c](#type-c) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2019.2918071) |
| Controllable probability-limited and learning-based human-like vehicle behavior and trajectory generation for autonomous driving testing in highway scenario | Expert Systems with Applications | Chang'an University | Cascaded Fusion | [c](#type-c) | — | 🔵 | — | [Paper](https://doi.org/10.1016/j.eswa.2023.120336) |
| Integration of Decision-Making and Motion Planning for Autonomous Driving Based on Double-Layer Reinforcement Learning Framework | IEEE Transactions on Vehicular Technology | Beihang University | Cascaded Fusion | [c](#type-c) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tvt.2023.3326548) |
| Integrating spatial-temporal risk maps with candidate trajectory trees for explainable autonomous driving planning | Communications in Transportation Research | Tsinghua University | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.commtr.2025.100161) |
| TOFG: Temporal Occupancy Flow Graph for Prediction and Planning in Autonomous Driving | IEEE Transactions on Intelligent Vehicles | City University of Hong Kong | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2023.3296209) |
| A Unified Framework Integrating Decision Making and Trajectory Planning Based on Spatio-Temporal Voxels for Highway Autonomous Driving | IEEE Transactions on Intelligent Transportation Systems | Beijing Institute of Technology | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2021.3093548) · [Project](https://github.com/zt-BIT/Spatio-temporal-Decision-making-and-Trajectory-Planning-Framework) |
| Data-Driven Robust Predictive Control for Mixed Vehicle Platoons Using Noisy Measurement | IEEE Transactions on Intelligent Transportation Systems | Imperial College London | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2021.3128406) |
| Highway Decision-Making and Motion Planning for Autonomous Driving via Soft Actor-Critic | IEEE Transactions on Vehicular Technology | Chongqing University | Unified Fusion / MD with Data Augmentation | [e](#type-e) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tvt.2022.3151651) |
| Learning From Naturalistic Driving Data for Human-Like Autonomous Highway Driving | IEEE Transactions on Intelligent Transportation Systems | Peking University | Unified Fusion / MD with Data Augmentation | [f](#type-f) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2020.3001131) |
| DeeP-LCC: Data-EnablEd Predictive Leading Cruise Control in Mixed Traffic Flow | IEEE Transactions on Control Systems Technology | Tsinghua University | Unified Fusion / MD with Data Augmentation | [f](#type-f) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tcst.2023.3288636) · [Code](https://github.com/soc-ucsd/DeeP-LCC) · [Project](https://soc-ucsd.github.io/DeeP-LCC/deepLCC/) |
| A Hybrid Learning and Optimization-Based Path Tracking Control Strategy for Intelligent Electric Vehicles | World Electric Vehicle Journal | Guangxi University of Science and Technology | Unified Fusion / MD with Data Augmentation | [f](#type-f) | — | — | ⚫ | [Paper](https://doi.org/10.3390/wevj17030153) |
| Hierarchical Deep Reinforcement Learning and Model Predictive Control for Cooperative Car-Following in Autonomous Vehicle Platoons Under Onboard Sensing and V2V Communication | Sensors | Shanghai Jiao Tong University | Unified Fusion / MD with Data Augmentation | [f](#type-f) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.3390/s26237416) |
| Learning-driven path-tracking control algorithm for fast migration across autonomous vehicles | Control Engineering Practice | Tsinghua University | Unified Fusion / MD with Data Augmentation | [f](#type-f) | — | 🔵 | — | [Paper](https://doi.org/10.1016/j.conengprac.2026.107057) |
| A Unified Framework for Data-Driven Optimal Control of Connected Vehicles in Mixed Traffic | IEEE Transactions on Intelligent Vehicles | New York University | Unified Fusion / MD with Data Augmentation | [g](#type-g) | — | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2023.3287131) |
| Distributed Data-Driven Model Predictive Control for Heterogeneous Vehicular Platoon With Uncertain Dynamics | IEEE Transactions on Vehicular Technology | Tianjin University | Unified Fusion / MD with Data Augmentation | [g](#type-g) | — | — | ⚫ | [Paper](https://doi.org/10.1109/tvt.2023.3262705) |
| KPCA digital twin-enhanced real-time fault-tolerant control for autonomous vehicles | Advanced Engineering Informatics | Ecole Nationale d'Ingénieurs de Monastir | Unified Fusion / MD with Data Augmentation | [g](#type-g) | — | 🔵 | — | [Paper](https://doi.org/10.1016/j.aei.2025.103981) |
| Hybrid offline–online Gaussian process regression-based model predictive control for autonomous vehicles trajectory tracking | Engineering Applications of Artificial Intelligence | Fuzhou University | Unified Fusion / MD with Data Augmentation | [g](#type-g) | — | 🔵 | ⚫ | [Paper](https://doi.org/10.1016/j.engappai.2026.115841) |
| Learning-Augmented MPC for Autonomous Vehicle Path Tracking via Ensemble Residual Dynamics Learning | Sensors | Tongji University | Unified Fusion / MD with Data Augmentation | [g](#type-g) | — | 🔵 | — | [Paper](https://doi.org/10.3390/s26010340) |
| Learning-Based Model Predictive Control for Autonomous Vehicles Path Tracking Based on Gaussian Processes and Snake Optimizer | International Journal of Adaptive Control and Signal Processing | Jilin University | Unified Fusion / MD with Data Augmentation | [g](#type-g) | — | 🔵 | — | [Paper](https://doi.org/10.1002/acs.70022) |
| Physics enhanced residual policy learning (PERPL) for safety cruising in mixed traffic platooning under actuator and communication delay | Transportation Research Part C: Emerging Technologies | University of Wisconsin–Madison | Unified Fusion / MD with Data Augmentation | [g](#type-g) | — | 🔵 | — | [Paper](https://doi.org/10.1016/j.trc.2026.105792) |
| Personalized Decision-Making and Control for Automated Vehicles Based on Generative Adversarial Imitation Learning | IEEE International Conference on Intelligent Transportation Systems (ITSC) | Tongji University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | — | 🔵 | — | [Paper](https://doi.org/10.1109/itsc57777.2023.10422332) |
| Physics-informed deep reinforcement learning-based integrated two-dimensional car-following control strategy for connected automated vehicles | Knowledge-Based Systems | University of Wisconsin–Madison | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.knosys.2023.110485) |
| DACR-AMTP: Adaptive Multi-Modal Vehicle Trajectory Prediction for Dynamic Drivable Areas Based on Collision Risk | IEEE Transactions on Intelligent Vehicles | Guangxi University of Science and Technology | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tiv.2023.3321656) |
| An Intention-aware and Online Driving Style Estimation Based Personalized Autonomous Driving Strategy | International Journal of Automotive Technology | Jilin University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1007/s12239-020-0135-3) |
| TrajPT: A trajectory data-based pre-trained transformer model for learning multi-vehicle interactions | Transportation Research Part C: Emerging Technologies | Beihang University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.trc.2025.105013) |
| RiskNet: interaction-aware risk forecasting for autonomous driving in long-tail scenarios | Transportation Research Part E: Logistics and Transportation Review | University of Wisconsin–Madison | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1016/j.tre.2025.104478) |
| A Digital Twins-Assisted Multi-Autonomous Vehicle Distributed Collaborative Path Planning Algorithm With Fidelity Guarantee | IEEE Transactions on Intelligent Transportation Systems | Chongqing University of Posts and Telecommunications | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [j](#type-j) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2024.3454633) |
| A Collective and Continuous Rule Learning Framework Towards Enhanced Driving Safety and Decision Transparency | IEEE Transactions on Vehicular Technology | Carleton University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tvt.2024.3398661) |
| Hybrid Autonomous Driving Guidance Strategy Combining Deep Reinforcement Learning and Expert System | IEEE Transactions on Intelligent Transportation Systems | Xidian University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2021.3102432) |
| A DDPG-based Path Following Control Strategy for Autonomous Vehicles by Integrated Imitation Learning and Feedforward Exploration | Chinese Journal of Mechanical Engineering | East China Jiaotong University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | — | 🔵 | — | [Paper](https://doi.org/10.1186/s10033-025-01336-1) |
| Observer-based imitation learning with data aggregation for adaptive trajectory tracking of autonomous vehicles | Engineering Applications of Artificial Intelligence | Northwestern Polytechnical University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | — | 🔵 | ⚫ | [Paper](https://doi.org/10.1016/j.engappai.2026.115923) |
| A physics-informed Transformer model for vehicle trajectory prediction on highways | Transportation Research Part C: Emerging Technologies | Zhejiang University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.trc.2023.104272) · [Code](https://github.com/qcl-0218/Physics-informed-Transformer-IDM) |
| Hybrid Kalman Recurrent Neural Network for Vehicle Trajectory Prediction | IEEE Transactions on Instrumentation and Measurement | Northeastern University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tim.2024.3400338) |
| Interpretable Motion Planner for Urban Driving via Hierarchical Imitation Learning | IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) | Horizon Robotics (China) | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing; Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/iros55552.2023.10342448) |
| Achieving accurate trajectory predicting and tracking for autonomous vehicles via reinforcement learning-assisted control approaches | Engineering Applications of Artificial Intelligence | Gannan Normal University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.engappai.2024.108773) · [Code](https://github.com/GavenTon/Reinforcement-Learning-for-Vehicle-Lane-Changing-with-Longitudinal-and-Lateral-Control) |
| Mitigating traffic oscillations in mixed traffic flow with scalable deep Koopman predictive control | Advanced Engineering Informatics | Southeast University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | — | — | ⚫ | [Paper](https://doi.org/10.1016/j.aei.2025.104258) · [Code](https://github.com/HaoLyu666/AdapKoopPC) |
| Safety-Aware Human-in-the-Loop Reinforcement Learning With Shared Control for Autonomous Driving | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2024.3420959) · [Code](https://github.com/OscarHuangWind/Safe-Human-in-the-Loop-RL) |
| Grounded Relational Inference: Domain Knowledge Driven Explainable Autonomous Driving | IEEE Transactions on Intelligent Transportation Systems | Honda Research Institute, USA | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2024.3424667) |
| DeepAD: An integrated decision-making framework for intelligent autonomous driving | Transportation Research Part A: Policy and Practice | Southeast University | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.tra.2024.104069) |
| Velocity adaptive preview path tracking control for autonomous vehicles using deep reinforcement learning with Lyapunov function-based reward shaping | Advanced Engineering Informatics | Dalian University of Technology | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | — | 🔵 | — | [Paper](https://doi.org/10.1016/j.aei.2026.105312) |
| SafetyNet: Safe Planning for Real-World Self-Driving Vehicles Using Machine-Learned Policies | IEEE International Conference on Robotics and Automation (ICRA) | Woven Planet (Toyota) | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | — | — | [Paper](https://doi.org/10.1109/icra46639.2022.9811576) |

<a id="task-2"></a>

### Lane changing / overtaking

| Paper | Journal/Conference | Authors | Fusion category | Subtype | Safety | Generalization | Efficiency | Link |
| --- | --- | --- | --- | --- | :---: | :---: | :---: | --- |
| Hierarchical Path Planning and Motion Control Framework Using Adaptive Scale Based Bidirectional Search and Heuristic Learning Based Predictive Control | IEEE Transactions on Vehicular Technology | ETH Zurich | Unified Fusion / MD with Data Augmentation | [e](#type-e) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tvt.2025.3532643) |
| AC4MPC: Actor-Critic Reinforcement Learning for Guiding Model Predictive Control | IEEE Transactions on Control Systems Technology | University of Zurich | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | — | — | ⚫ | [Paper](https://doi.org/10.1109/tcst.2025.3620521) · [Project](https://rudolfreiter.github.io/ac4mpc_vis/) |
| HGRL: Human-Driving-Data Guided Reinforcement Learning for Autonomous Driving | IEEE Transactions on Intelligent Vehicles | Tongji University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [j](#type-j) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tiv.2024.3406679) |
| Uncertainty-Aware Model-Based Offline Reinforcement Learning for Automated Driving | IEEE Robotics and Automation Letters | TU Dortmund University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | — | [Paper](https://doi.org/10.1109/lra.2023.3236579) |
| Planning-oriented Autonomous Driving | IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) | Shanghai Artificial Intelligence Laboratory | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/cvpr52729.2023.01712) · [Code](https://github.com/OpenDriveLab/UniAD) |
| A Human-Like Trajectory Planning Method on a Curve Based on the Driver Preview Mechanism | IEEE Transactions on Intelligent Transportation Systems | Jilin University | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2023.3285430) |
| Risk-aware controller for autonomous vehicles using model-based collision prediction and reinforcement learning | Artificial Intelligence | Imperial College London | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.artint.2023.103923) |
| Towards Robust Decision-Making for Autonomous Driving on Highway | IEEE Transactions on Vehicular Technology | Chongqing University | Parallel Fusion | [a](#type-a) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tvt.2023.3268500) · [Project](https://github.com/Kayne0401/Robust-Decision-Making-Framework) |
| Evolutionary Decision-Making and Planning for Autonomous Driving Based on Safe and Rational Exploration and Exploitation | Engineering | Tongji University | Cascaded Fusion | [c](#type-c) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.eng.2023.03.018) |
| Mixture of Experts Framework Based on Soft Actor-Critic Algorithm for Highway Decision-Making of Connected and Automated Vehicles | Chinese Journal of Mechanical Engineering | Beijing Institute of Technology | Parallel Fusion | [a](#type-a) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1186/s10033-024-01158-7) |
| Hybrid Decision-making Strategy Combining Reinforcement Learning and Decision Rules for Highway Unmanned Driving | IEEE International Conference on Unmanned Systems (ICUS) | Hunan University | Parallel Fusion | [a](#type-a) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/icus61736.2024.10839935) |
| Trustworthy safety improvement for autonomous driving using reinforcement learning | Transportation Research Part C: Emerging Technologies | Tsinghua University | Parallel Fusion | [a](#type-a) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.trc.2022.103656) |
| Enhancing Autonomous Driving Decision: A Hybrid Deep Reinforcement Learning-Kinematic-Based Autopilot Framework for Complex Motorway Scenes | IEEE Transactions on Intelligent Transportation Systems | University of Portsmouth | Parallel Fusion | [a](#type-a) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2025.3529838) |
| HARL-RSS: A Hierarchical Planning Framework for Autonomous Driving Based on Simplex Architecture and Responsibility-Sensitive Safety | IET Intelligent Transport Systems | Shandong University of Aeronautics | Parallel Fusion | [a](#type-a) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1049/itr2.70251) |
| Traffic Vehicles Intention Recognition Method Driven by Data and Mechanism Hybrid | Automotive Engineering | Jilin University | Parallel Fusion | [b](#type-b) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.19562/j.chinasae.qcgc.2022.07.006) |
| Brain-Inspired Modeling and Decision-Making for Human-Like Autonomous Driving in Mixed Traffic Environment | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | Parallel Fusion | [b](#type-b) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2023.3273572) |
| LF-Net: A Learning-Based Frenet Planning Approach for Urban Autonomous Driving | IEEE Transactions on Intelligent Vehicles | The Hong Kong University of Science and Technology (Guangzhou) | Cascaded Fusion | [c](#type-c) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tiv.2023.3332885) · [Code](https://github.com/zyu494/LF-Net) |
| Lane-Change Intention Inference Based on RNN for Autonomous Driving on Highways | IEEE Transactions on Vehicular Technology | Nanjing University of Aeronautics and Astronautics | Cascaded Fusion | [c](#type-c) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tvt.2021.3079263) |
| Motion Planning With Velocity Prediction and Composite Nonlinear Feedback Tracking Control for Lane-Change Strategy of Autonomous Vehicles | IEEE Transactions on Intelligent Vehicles | The University of Texas at Austin | Cascaded Fusion | [c](#type-c) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2019.2955366) |
| Autonomous Planning and Control for Intelligent Vehicles in Traffic | IEEE Transactions on Intelligent Transportation Systems | Tencent (China) | Cascaded Fusion | [c](#type-c) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2019.2918071) |
| Controllable probability-limited and learning-based human-like vehicle behavior and trajectory generation for autonomous driving testing in highway scenario | Expert Systems with Applications | Chang'an University | Cascaded Fusion | [c](#type-c) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.eswa.2023.120336) |
| Integration of Decision-Making and Motion Planning for Autonomous Driving Based on Double-Layer Reinforcement Learning Framework | IEEE Transactions on Vehicular Technology | Beihang University | Cascaded Fusion | [c](#type-c) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tvt.2023.3326548) |
| Equivariant Deep Learning of Mixed-Integer Optimal Control Solutions for Vehicle Decision Making and Motion Planning | IEEE Transactions on Control Systems Technology | University of Freiburg | Cascaded Fusion | [c](#type-c) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tcst.2024.3400571) |
| TOFG: Temporal Occupancy Flow Graph for Prediction and Planning in Autonomous Driving | IEEE Transactions on Intelligent Vehicles | City University of Hong Kong | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2023.3296209) |
| Scenario-Based Decision-Making, Planning and Control for Interaction-Aware Autonomous Driving on Highways | IEEE Intelligent Vehicles Symposium (IV) | University of Lübeck | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/iv55152.2023.10186546) |
| A Unified Framework Integrating Decision Making and Trajectory Planning Based on Spatio-Temporal Voxels for Highway Autonomous Driving | IEEE Transactions on Intelligent Transportation Systems | Beijing Institute of Technology | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2021.3093548) · [Project](https://github.com/zt-BIT/Spatio-temporal-Decision-making-and-Trajectory-Planning-Framework) |
| An Improved Model Predictive Control-Based Trajectory Planning Method for Automated Driving Vehicles Under Uncertainty Environments | IEEE Transactions on Intelligent Transportation Systems | Beijing Institute of Technology | Unified Fusion / MD with Data Augmentation | [e](#type-e) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2022.3230680) |
| Highway Decision-Making and Motion Planning for Autonomous Driving via Soft Actor-Critic | IEEE Transactions on Vehicular Technology | Chongqing University | Unified Fusion / MD with Data Augmentation | [e](#type-e) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tvt.2022.3151651) |
| Integrated Decision Making and Planning Based on Feasible Region Construction for Autonomous Vehicles Considering Prediction Uncertainty | IEEE Transactions on Intelligent Vehicles | Tongji University | Unified Fusion / MD with Data Augmentation | [e](#type-e) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2023.3299845) |
| Learning From Naturalistic Driving Data for Human-Like Autonomous Highway Driving | IEEE Transactions on Intelligent Transportation Systems | Peking University | Unified Fusion / MD with Data Augmentation | [f](#type-f) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2020.3001131) |
| Š. Ileš, Autonomous Path Following using Data-Driven Predictive Control | International Conference on System Theory, Control and Computing (ICSTCC) | University of Zagreb | Unified Fusion / MD with Data Augmentation | [f](#type-f) | 🔴 | — | — | [Paper](https://doi.org/10.1109/icstcc59206.2023.10308482) |
| Integrated Decision and Control: Toward Interpretable and Computationally Efficient Driving Intelligence | IEEE Transactions on Cybernetics | Tsinghua University | Unified Fusion / MD with Data Augmentation | [f](#type-f) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tcyb.2022.3163816) |
| Data-Driven Enhancements for MPC-Based Path Tracking Controller in Autonomous Vehicles | Sensors | National Key Laboratory of Automotive Chassis Integration and Bionics, Changchun 130022, China | Unified Fusion / MD with Data Augmentation | [g](#type-g) | 🔴 | — | — | [Paper](https://doi.org/10.3390/s24237657) |
| Human-Like Behavior Decision-Making of Intelligent Vehicles Based on Driving Behavior Generation Mechanism | Automotive Engineering | Jilin University | Unified Fusion / MD with Data Augmentation | [h](#type-h) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.19562/j.chinasae.qcgc.2022.12.001) |
| Driving Behavior Modeling Using Naturalistic Human Driving Data With Inverse Reinforcement Learning | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | Unified Fusion / MD with Data Augmentation | [h](#type-h) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2021.3088935) · [Code](https://github.com/MCZhi/Driving-IRL-NGSIM) |
| Energy-efficient lane-change motion planning for personalized autonomous driving | Applied Energy | Kyushu University | Unified Fusion / MD with Data Augmentation | [h](#type-h) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.apenergy.2023.120926) |
| Personalized Trajectory Planning and Control of Lane-Change Maneuvers for Autonomous Driving | IEEE Transactions on Vehicular Technology | Nanyang Technological University | Unified Fusion / MD with Data Augmentation | [h](#type-h) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tvt.2021.3076473) |
| Interaction-Aware and Driving Style-Aware Trajectory Prediction for Heterogeneous Vehicles in Mixed Traffic Environment | IEEE Transactions on Intelligent Transportation Systems | Southeast University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tits.2025.3553697) |
| Personalized Decision-Making and Control for Automated Vehicles Based on Generative Adversarial Imitation Learning | IEEE International Conference on Intelligent Transportation Systems (ITSC) | Tongji University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | — | 🔵 | — | [Paper](https://doi.org/10.1109/itsc57777.2023.10422332) |
| RAG-based explainable prediction of road users behaviors for automated driving using knowledge graphs and large language models | Expert Systems with Applications | Universidad de Alcalá | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.eswa.2024.125914) |
| A Multi-Task Fusion Strategy-Based Decision-Making and Planning Method for Autonomous Driving Vehicles | Sensors | Zhejiang University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.3390/s23167021) |
| A Learning-Based Discretionary Lane-Change Decision-Making Model With Driving Style Awareness | IEEE Transactions on Intelligent Transportation Systems | City University of Hong Kong | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | — | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2022.3217673) · [Code](https://github.com/Yifanny/Driving_Style_Aware_DLC_Decision_Making_Prediction) |
| DACR-AMTP: Adaptive Multi-Modal Vehicle Trajectory Prediction for Dynamic Drivable Areas Based on Collision Risk | IEEE Transactions on Intelligent Vehicles | Guangxi University of Science and Technology | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tiv.2023.3321656) |
| An Intention-aware and Online Driving Style Estimation Based Personalized Autonomous Driving Strategy | International Journal of Automotive Technology | Jilin University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1007/s12239-020-0135-3) |
| SafeDrive: Knowledge- and data-driven risk-sensitive decision-making for autonomous vehicles with Large Language Models | Accident Analysis & Prevention | University of Southern California | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.aap.2025.108299) · [Code](https://github.com/mezzi33/SafeDrive) · [Project](https://mezzi33.github.io/SafeDrive/) |
| RiskNet: interaction-aware risk forecasting for autonomous driving in long-tail scenarios | Transportation Research Part E: Logistics and Transportation Review | University of Wisconsin–Madison | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1016/j.tre.2025.104478) |
| A Digital Twins-Assisted Multi-Autonomous Vehicle Distributed Collaborative Path Planning Algorithm With Fidelity Guarantee | IEEE Transactions on Intelligent Transportation Systems | Chongqing University of Posts and Telecommunications | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [j](#type-j) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2024.3454633) |
| Hybrid lane change strategy of autonomous vehicles based on SOAR cognitive architecture and deep reinforcement learning | Neurocomputing | Hunan University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [j](#type-j) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.neucom.2024.128669) |
| Semantic Traffic Law Adaptive Decision-Making for Self-Driving Vehicles | IEEE Transactions on Intelligent Transportation Systems | Tsinghua University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2023.3294579) |
| An Intelligent Lane-Changing Behavior Prediction and Decision-Making Strategy for an Autonomous Vehicle | IEEE Transactions on Industrial Electronics | Beijing Institute of Technology | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tie.2021.3066943) |
| A Collective and Continuous Rule Learning Framework Towards Enhanced Driving Safety and Decision Transparency | IEEE Transactions on Vehicular Technology | Carleton University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tvt.2024.3398661) |
| Facilitating Autonomous Driving Tasks With Large Language Models | IEEE Intelligent Systems | Zhejiang Sci-Tech University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/mis.2024.3466518) |
| Closed-loop feedback optimization for autonomous vehicles using deep reinforcement learning | Expert Systems with Applications | Beihang University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.eswa.2026.131383) |
| Task-Driven Autonomous Driving: Balanced Strategies Integrating Curriculum Reinforcement Learning and Residual Policy | IEEE Robotics and Automation Letters | Xi'an Jiaotong University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/lra.2024.3448237) |
| Lane Change Strategies for Autonomous Vehicles: A Deep Reinforcement Learning Approach Based on Transformer | IEEE Transactions on Intelligent Vehicles | Chongqing University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2022.3227921) |
| Hybrid Kalman Recurrent Neural Network for Vehicle Trajectory Prediction | IEEE Transactions on Instrumentation and Measurement | Northeastern University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tim.2024.3400338) |
| Interpretable Motion Planner for Urban Driving via Hierarchical Imitation Learning | IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) | Horizon Robotics (China) | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/iros55552.2023.10342448) |
| Achieving accurate trajectory predicting and tracking for autonomous vehicles via reinforcement learning-assisted control approaches | Engineering Applications of Artificial Intelligence | Gannan Normal University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.engappai.2024.108773) · [Code](https://github.com/GavenTon/Reinforcement-Learning-for-Vehicle-Lane-Changing-with-Longitudinal-and-Lateral-Control) |
| Human-Guided Deep Reinforcement Learning for Optimal Decision Making of Autonomous Vehicles | IEEE Transactions on Systems, Man, and Cybernetics: Systems | Nanyang Technological University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tsmc.2024.3384992) |
| Large language model guided deep reinforcement learning for safe autonomous vehicle decision making | Transportation Research Part C: Emerging Technologies | Beijing Institute of Technology | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | — | — | ⚫ | [Paper](https://doi.org/10.1016/j.trc.2025.105511) · [Project](https://bitmobility.github.io/LGDRL/) |
| Safety-Aware Human-in-the-Loop Reinforcement Learning With Shared Control for Autonomous Driving | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2024.3420959) · [Code](https://github.com/OscarHuangWind/Safe-Human-in-the-Loop-RL) |
| Merging in Congested Freeway Traffic Using Multipolicy Decision Making and Passive Actor-Critic Learning | IEEE Transactions on Intelligent Vehicles | Toyota Central Research and Development Laboratories (Japan) | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2019.2904417) |
| EPSILON: An Efficient Planning System for Automated Vehicles in Highly Interactive Environments | IEEE Transactions on Robotics | Huawei Technologies | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tro.2021.3104254) · [Code](https://github.com/HKUST-Aerial-Robotics/EPSILON) |
| Enhancing autonomous driving safety in real lane-changing scenarios under friction variability: A friction-adaptive shield reinforcement learning framework | Accident Analysis & Prevention | Southeast University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1016/j.aap.2025.108265) |
| Balancing driving safety and performance in reinforcement learning via adaptive expert guidance and regional policy optimization | Advanced Engineering Informatics | Chongqing University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.aei.2026.104985) |
| Safety-critical closed-loop planning and control for connected-automated vehicles amid prospective hazards via orchestrated constrained reinforcement learning | Engineering Applications of Artificial Intelligence | Southeast University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.engappai.2026.115460) |
| OA-PINN: Efficient Obstacle Avoidance for Autonomous Vehicle Safety with Physics-Informed Neural Networks | IEEE International Conference on Electronics, Computing and Communication Technologies (CONECCT) | Indian Institute of Science Bangalore | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | 🔴 | — | — | [Paper](https://doi.org/10.1109/conecct62155.2024.10677289) |
| Motion Planning Using Physics-Informed LSTMs for Autonomous Driving | IEEE International Conference on Intelligent Transportation Systems (ITSC) | Scania (Sweden) | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | — | 🔵 | — | [Paper](https://doi.org/10.1109/itsc58415.2024.10920067) |
| Grounded Relational Inference: Domain Knowledge Driven Explainable Autonomous Driving | IEEE Transactions on Intelligent Transportation Systems | Honda Research Institute, USA | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2024.3424667) |
| DeepAD: An integrated decision-making framework for intelligent autonomous driving | Transportation Research Part A: Policy and Practice | Southeast University | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.tra.2024.104069) |
| A Hybrid Driving Decision-Making System Integrating Markov Logic Networks and Connectionist AI | IEEE Transactions on Intelligent Transportation Systems | Carleton University | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2022.3227122) |
| CLF-guided reinforcement learning for integrated stability control of four-wheel independent-drive autonomous electric vehicles | Advanced Engineering Informatics | Guangxi University | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.aei.2026.105405) |
| Risk-Aware Net: An Explicit Collision-Constrained Framework for Enhanced Safety Autonomous Driving | IEEE Robotics and Automation Letters | University of Michigan | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | — | — | [Paper](https://doi.org/10.1109/lra.2024.3471448) |
| An Integrated Decision-Making Framework for Highway Autonomous Driving Using Combined Learning and Rule-Based Algorithm | IEEE Transactions on Vehicular Technology | Nanjing University of Aeronautics and Astronautics | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tvt.2022.3150343) |

<a id="task-3"></a>

### Ramp merging

| Paper | Journal/Conference | Authors | Fusion category | Subtype | Safety | Generalization | Efficiency | Link |
| --- | --- | --- | --- | --- | :---: | :---: | :---: | --- |
| Interaction-Aware Trajectory Prediction and Planning for Autonomous Vehicles in Forced Merge Scenarios | IEEE Transactions on Intelligent Transportation Systems | University of Michigan | Unified Fusion / MD with Data Augmentation | [e](#type-e) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2022.3216792) |
| Risk-aware controller for autonomous vehicles using model-based collision prediction and reinforcement learning | Artificial Intelligence | Imperial College London | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.artint.2023.103923) |
| Evolutionary Decision-Making and Planning for Autonomous Driving: A Hybrid Augmented Intelligence Framework | IEEE Transactions on Intelligent Transportation Systems | Tongji University | Cascaded Fusion | [c](#type-c) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2023.3349198) |
| Safety assessment for autonomous vehicles: A reference driver model for highway merging scenarios | Accident Analysis & Prevention | Heriot-Watt University | Cascaded Fusion | [c](#type-c) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.aap.2024.107710) |
| Motion Planning for Autonomous Driving with Real Traffic Data Validation | Chinese Journal of Mechanical Engineering | Chongqing University | Cascaded Fusion | [c](#type-c) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1186/s10033-023-00968-5) |
| An enhanced motion planning approach by integrating driving heterogeneity and long-term trajectory prediction for automated driving systems: A highway merging case study | Transportation Research Part C: Emerging Technologies | Southwest Jiaotong University | Cascaded Fusion | [c](#type-c) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.trc.2024.104554) |
| Integrating spatial-temporal risk maps with candidate trajectory trees for explainable autonomous driving planning | Communications in Transportation Research | Tsinghua University | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.commtr.2025.100161) |
| Towards the Unified Principles for Level 5 Autonomous Vehicles | Engineering | Tsinghua University | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.eng.2020.10.018) |
| Decision-Making for Autonomous Vehicles With Interaction-Aware Behavioral Prediction and Social-Attention Neural Network | IEEE Transactions on Control Systems Technology | University of Michigan | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tcst.2024.3460650) · [Code](https://github.com/XiaoLiSean/SocialPsyFactorInMerging) · [Project](https://xiaolisean.github.io/publication/2023-10-31-TCST2024) |
| Learning Interaction-Aware Guidance for Trajectory Optimization in Dense Traffic Scenarios | IEEE Transactions on Intelligent Transportation Systems | Delft University of Technology | Unified Fusion / MD with Data Augmentation | [e](#type-e) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2022.3160936) · [Project](https://github.com/tud-amr/int-mpc) |
| Driving Behavior Modeling Using Naturalistic Human Driving Data With Inverse Reinforcement Learning | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | Unified Fusion / MD with Data Augmentation | [h](#type-h) | — | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2021.3088935) · [Code](https://github.com/MCZhi/Driving-IRL-NGSIM) |
| An Intention-aware and Online Driving Style Estimation Based Personalized Autonomous Driving Strategy | International Journal of Automotive Technology | Jilin University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1007/s12239-020-0135-3) |
| RiskNet: interaction-aware risk forecasting for autonomous driving in long-tail scenarios | Transportation Research Part E: Logistics and Transportation Review | University of Wisconsin–Madison | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1016/j.tre.2025.104478) |
| Predictive trajectory planning for autonomous vehicles at intersections using reinforcement learning | Transportation Research Part C: Emerging Technologies | University of Michigan | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [j](#type-j) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.trc.2023.104063) |
| DuSA: Dual-loop self-learning framework for autonomous driving with LLM-guided reinforcement learning | Knowledge-Based Systems | Southeast University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | — | 🔵 | ⚫ | [Paper](https://doi.org/10.1016/j.knosys.2026.116002) |
| Game-Theoretic Reinforcement Learning Framework for Local Multi-Vehicle Interactive Guided Trajectory Generation in Representative Traffic Scenarios | Vehicles | Tongji University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.3390/vehicles8080187) |
| Trustworthy autonomous driving via defense-aware robust reinforcement learning against worst-case observational perturbations | Transportation Research Part C: Emerging Technologies | Nanyang Technological University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.trc.2024.104632) · [Code](https://github.com/TMIS-Turbo/DARRL) |
| Toward Trustworthy Decision-Making for Autonomous Vehicles: A Robust Reinforcement Learning Approach with Safety Guarantees | Engineering | Nanyang Technological University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.eng.2023.10.005) |
| Human Knowledge Enhanced Reinforcement Learning for Mandatory Lane-Change of Autonomous Vehicles in Congested Traffic | IEEE Transactions on Intelligent Vehicles | Tongji University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2023.3336768) |
| Merging in Congested Freeway Traffic Using Multipolicy Decision Making and Passive Actor-Critic Learning | IEEE Transactions on Intelligent Vehicles | Toyota Central Research and Development Laboratories (Japan) | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2019.2904417) |
| EPSILON: An Efficient Planning System for Automated Vehicles in Highly Interactive Environments | IEEE Transactions on Robotics | Huawei Technologies | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tro.2021.3104254) · [Code](https://github.com/HKUST-Aerial-Robotics/EPSILON) |
| Robust Decision Making for Autonomous Vehicles at Highway On-Ramps: A Constrained Adversarial Reinforcement Learning Approach | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2022.3229518) |
| Generative AI-Enhanced Autonomous Driving: Innovating Decision-Making and Risk Assessment in Multi-Interactive Environments | IEEE Transactions on Intelligent Transportation Systems | Shihezi University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2025.3555774) |
| SafetyNet: Safe Planning for Real-World Self-Driving Vehicles Using Machine-Learned Policies | IEEE International Conference on Robotics and Automation (ICRA) | Woven Planet (Toyota) | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | — | — | [Paper](https://doi.org/10.1109/icra46639.2022.9811576) |
| An Integrated Decision-Making Framework for Highway Autonomous Driving Using Combined Learning and Rule-Based Algorithm | IEEE Transactions on Vehicular Technology | Nanjing University of Aeronautics and Astronautics | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tvt.2022.3150343) |

<a id="task-4"></a>

### Intersection planning

| Paper | Journal/Conference | Authors | Fusion category | Subtype | Safety | Generalization | Efficiency | Link |
| --- | --- | --- | --- | --- | :---: | :---: | :---: | --- |
| Breaking through safety performance stagnation in autonomous vehicles with dense learning | Nature Communications | Tsinghua University | Parallel Fusion | [a](#type-a) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1038/s41467-026-69761-x) · [Code](https://github.com/michigan-traffic-lab/Dense-Learning-for-AV-Training) |
| Confidence-Aware Reinforcement Learning for Self-Driving Cars | IEEE Transactions on Intelligent Transportation Systems | Tsinghua University | Parallel Fusion | [a](#type-a) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2021.3069497) |
| Differentiable Integrated Motion Prediction and Planning With Learnable Cost Function for Autonomous Driving | IEEE Transactions on Neural Networks and Learning Systems | Nanyang Technological University | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tnnls.2023.3283542) · [Code](https://github.com/MCZhi/DIPP) · [Project](https://mczhi.github.io/DIPP/) |
| Uncertainty-Aware Model-Based Offline Reinforcement Learning for Automated Driving | IEEE Robotics and Automation Letters | TU Dortmund University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | — | [Paper](https://doi.org/10.1109/lra.2023.3236579) |
| Planning-oriented Autonomous Driving | IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) | Shanghai Artificial Intelligence Laboratory | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/cvpr52729.2023.01712) · [Code](https://github.com/OpenDriveLab/UniAD) |
| Dynamically Conservative Self-Driving Planner for Long-Tail Cases | IEEE Transactions on Intelligent Transportation Systems | Tsinghua University | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tits.2022.3225538) |
| Risk-aware controller for autonomous vehicles using model-based collision prediction and reinforcement learning | Artificial Intelligence | Imperial College London | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.artint.2023.103923) |
| Towards Safe Decision-Making for Autonomous Vehicles at Unsignalized Intersections | IEEE Transactions on Vehicular Technology | Chongqing University | Parallel Fusion | [a](#type-a) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tvt.2024.3488749) |
| HARL-RSS: A Hierarchical Planning Framework for Autonomous Driving Based on Simplex Architecture and Responsibility-Sensitive Safety | IET Intelligent Transport Systems | Shandong University of Aeronautics | Parallel Fusion | [a](#type-a) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1049/itr2.70251) |
| Vulnerable Traffic Participant Trajectory Prediction Based on Gate Recurrent Unit-Attention and Ameliorative Social Force Model | IEEE Transactions on Transportation Electrification | University of Shanghai for Science and Technology | Parallel Fusion | [b](#type-b) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tte.2024.3350904) |
| Leveraging Multiagent Learning for Automated Vehicles Scheduling at Nonsignalized Intersections | IEEE Internet of Things Journal | Nanjing University | Parallel Fusion | [b](#type-b) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/jiot.2021.3054649) |
| Hybrid Trajectory Planning for Connected and Autonomous Vehicle Considering Communication Spoofing Attacks | IEEE Transactions on Intelligent Transportation Systems | Zhejiang University | Parallel Fusion | [b](#type-b) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2024.3373818) |
| LF-Net: A Learning-Based Frenet Planning Approach for Urban Autonomous Driving | IEEE Transactions on Intelligent Vehicles | The Hong Kong University of Science and Technology (Guangzhou) | Cascaded Fusion | [c](#type-c) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tiv.2023.3332885) · [Code](https://github.com/zyu494/LF-Net) |
| Safety-Balanced Driving-Style Aware Trajectory Planning in Intersection Scenarios With Uncertain Environment | IEEE Transactions on Intelligent Vehicles | Anhui University | Cascaded Fusion | [c](#type-c) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tiv.2023.3239903) |
| Probabilistic Game Theory and Stochastic Model Predictive Control-Based Decision Making and Motion Planning in Uncontrolled Intersections for Autonomous Driving | IEEE Transactions on Vehicular Technology | Seoul National University of Science and Technology | Cascaded Fusion | [c](#type-c) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tvt.2023.3290173) |
| Injecting knowledge in data-driven vehicle trajectory predictors | Transportation Research Part C: Emerging Technologies | École Polytechnique Fédérale de Lausanne | Cascaded Fusion | [c](#type-c) | — | 🔵 | ⚫ | [Paper](https://doi.org/10.1016/j.trc.2021.103010) · [Code](https://github.com/vita-epfl/RRB) · [Project](https://mohammadhossein-bahari.github.io/RRB/) |
| Autonomous Vehicles’ Turning Motion Planning for Conflict Areas at Mixed-Flow Intersections | IEEE Transactions on Intelligent Vehicles | Tongji University | Cascaded Fusion | [c](#type-c) | — | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2019.2955854) |
| Safe Hierarchical Autonomous Driving Framework: Integrating SAC-D Planning With HOCLF-HOCBF-QP Constrained Low-Level Control | IEEE Open Journal of Vehicular Technology | The Ohio State University | Cascaded Fusion | [c](#type-c) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/ojvt.2026.3691614) |
| Integrating spatial-temporal risk maps with candidate trajectory trees for explainable autonomous driving planning | Communications in Transportation Research | Tsinghua University | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.commtr.2025.100161) |
| Towards the Unified Principles for Level 5 Autonomous Vehicles | Engineering | Tsinghua University | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.eng.2020.10.018) |
| TOFG: Temporal Occupancy Flow Graph for Prediction and Planning in Autonomous Driving | IEEE Transactions on Intelligent Vehicles | City University of Hong Kong | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2023.3296209) |
| Game-theoretic motion planning method for dynamic interactive vehicles based on intent-awareness and multimodal trajectory prediction | Advanced Engineering Informatics | Nanjing University of Aeronautics and Astronautics | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.aei.2026.104383) |
| Integrated Decision and Control: Toward Interpretable and Computationally Efficient Driving Intelligence | IEEE Transactions on Cybernetics | Tsinghua University | Unified Fusion / MD with Data Augmentation | [f](#type-f) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tcyb.2022.3163816) |
| Human Inspired Autonomous Intersection Handling Using Game Theory | IEEE Transactions on Intelligent Transportation Systems | University of Waterloo | Unified Fusion / MD with Data Augmentation | [h](#type-h) | — | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tits.2023.3281390) |
| Motion Primitives as the Action Space of Deep Q-Learning for Planning in Autonomous Driving | IEEE Transactions on Intelligent Transportation Systems | Saarland University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | — | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2024.3436530) |
| DACR-AMTP: Adaptive Multi-Modal Vehicle Trajectory Prediction for Dynamic Drivable Areas Based on Collision Risk | IEEE Transactions on Intelligent Vehicles | Guangxi University of Science and Technology | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tiv.2023.3321656) |
| TrajPT: A trajectory data-based pre-trained transformer model for learning multi-vehicle interactions | Transportation Research Part C: Emerging Technologies | Beihang University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.trc.2025.105013) |
| SafeDrive: Knowledge- and data-driven risk-sensitive decision-making for autonomous vehicles with Large Language Models | Accident Analysis & Prevention | University of Southern California | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.aap.2025.108299) · [Code](https://github.com/mezzi33/SafeDrive) · [Project](https://mezzi33.github.io/SafeDrive/) |
| RiskNet: interaction-aware risk forecasting for autonomous driving in long-tail scenarios | Transportation Research Part E: Logistics and Transportation Review | University of Wisconsin–Madison | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1016/j.tre.2025.104478) |
| Safe and Interpretable Human-Like Planning With Transformer-Based Deep Inverse Reinforcement Learning for Autonomous Driving | IEEE Transactions on Automation Science and Engineering | Southeast University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [j](#type-j) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tase.2025.3539340) |
| Predictive trajectory planning for autonomous vehicles at intersections using reinforcement learning | Transportation Research Part C: Emerging Technologies | University of Michigan | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [j](#type-j) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.trc.2023.104063) |
| Semantic Traffic Law Adaptive Decision-Making for Self-Driving Vehicles | IEEE Transactions on Intelligent Transportation Systems | Tsinghua University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2023.3294579) |
| Hybrid Autonomous Driving Guidance Strategy Combining Deep Reinforcement Learning and Expert System | IEEE Transactions on Intelligent Transportation Systems | Xidian University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2021.3102432) |
| Game-Theoretic Reinforcement Learning Framework for Local Multi-Vehicle Interactive Guided Trajectory Generation in Representative Traffic Scenarios | Vehicles | Tongji University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [k](#type-k) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.3390/vehicles8080187) |
| Task-Driven Autonomous Driving: Balanced Strategies Integrating Curriculum Reinforcement Learning and Residual Policy | IEEE Robotics and Automation Letters | Xi'an Jiaotong University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/lra.2024.3448237) |
| Parting with Misconceptions about Learning-based Vehicle Motion Planning | Conference on Robot Learning (CoRL) | University of Tübingen | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | — | — | ⚫ | [Paper](https://proceedings.mlr.press/v229/dauner23a.html) · [Code](https://github.com/autonomousvision/tuplan_garage) |
| Trustworthy autonomous driving via defense-aware robust reinforcement learning against worst-case observational perturbations | Transportation Research Part C: Emerging Technologies | Nanyang Technological University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.trc.2024.104632) · [Code](https://github.com/TMIS-Turbo/DARRL) |
| Hybrid Kalman Recurrent Neural Network for Vehicle Trajectory Prediction | IEEE Transactions on Instrumentation and Measurement | Northeastern University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tim.2024.3400338) |
| Interpretable Motion Planner for Urban Driving via Hierarchical Imitation Learning | IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) | Horizon Robotics (China) | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/iros55552.2023.10342448) |
| Integrating Driving-Aware World Model With MPC for Autonomous Driving at Unsignalized T-Intersections | IEEE Transactions on Intelligent Transportation Systems | Sun Yat-sen University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2025.3608433) |
| DDM-Lag: A Diffusion-Based Decision-Making Model for Autonomous Vehicles With Lagrangian Safety Enhancement | IEEE Transactions on Artificial Intelligence | Tongji University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tai.2024.3497918) |
| Identify, Estimate and Bound the Uncertainty of Reinforcement Learning for Autonomous Driving | IEEE Transactions on Intelligent Transportation Systems | Tsinghua University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2023.3266885) |
| Counterfactual Evolutionary Reasoning for Virtual Driver Reinforcement Learning in Safe Driving | IEEE Transactions on Intelligent Vehicles | Institute of Automation, Chinese Academy of Sciences | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2023.3322694) |
| Multi-modal policy fusion for end-to-end autonomous driving | Information Fusion | East China Normal University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.inffus.2023.101834) |
| Generative AI-Enhanced Autonomous Driving: Innovating Decision-Making and Risk Assessment in Multi-Interactive Environments | IEEE Transactions on Intelligent Transportation Systems | Shihezi University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tits.2025.3555774) |
| Behavior-Constrained Multi-Agent Proximal Policy Optimization for Cooperative Vehicle Control at Future Intersections | Automotive Innovation | Jilin University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1007/s42154-024-00308-w) |
| Safe Reinforcement Learning for Autonomous Driving by Using Disturbance-Observer-Based Control Barrier Functions | IEEE Transactions on Intelligent Vehicles | Technical University of Munich | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tiv.2024.3463468) |
| Learning safety-aware driving policies for unprotected left turns with barrier guidance | Mechatronics | Southeast University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.mechatronics.2026.103618) |
| Real-time distributed predictive control of connected vehicles by neural approximation | Transportation Research Part C: Emerging Technologies | University of Science and Technology Beijing | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | — | — | ⚫ | [Paper](https://doi.org/10.1016/j.trc.2026.105722) |
| TrajGen: Generating Realistic and Diverse Trajectories With Reactive and Feasible Agent Behaviors for Autonomous Driving | IEEE Transactions on Intelligent Transportation Systems | Institute of Automation, Chinese Academy of Sciences | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2022.3202185) · [Code](https://github.com/gaoyinfeng/TrajGen) · [Project](https://sites.google.com/view/trajgen/) |
| Imitation with Spatial-Temporal Heatmap: 2nd Place Solution for NuPlan Challenge | arXiv (preprint) | Horizon Robotics | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | — | — | [Paper](https://doi.org/10.48550/arXiv.2306.15700) |
| PEP: Policy-Embedded Trajectory Planning for Autonomous Driving | IEEE Robotics and Automation Letters | Zhejiang University | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/lra.2024.3490377) |

<a id="task-5"></a>

### Racing

| Paper | Journal/Conference | Authors | Fusion category | Subtype | Safety | Generalization | Efficiency | Link |
| --- | --- | --- | --- | --- | :---: | :---: | :---: | --- |
| Safe and optimal trajectory learning for autonomous racing via Deep Reinforcement Learning and Control Barrier Functions | Engineering Applications of Artificial Intelligence | Universidade do Porto | Cascaded Fusion | [c](#type-c) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1016/j.engappai.2026.116313) |
| Active Exploration in Iterative Gaussian Process Regression for Uncertainty Modeling in Autonomous Racing | IEEE Transactions on Control Systems Technology | Technical University of Munich | Unified Fusion / MD with Data Augmentation | [e](#type-e) | — | — | ⚫ | [Paper](https://doi.org/10.1109/tcst.2024.3423630) |
| Two-timescale Mechanism-and-Data-Driven Control for Aggressive Driving of Autonomous Cars | China Automation Congress (CAC) | Tsinghua University | Unified Fusion / MD with Data Augmentation | [f](#type-f) | — | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/cac53003.2021.9728334) |
| Learning to Tune Pure Pursuit in Autonomous Racing: Joint Lookahead and Steering-Gain Control With PPO | IEEE Robotics and Automation Letters | West Virginia University | Unified Fusion / MD with Data Augmentation | [f](#type-f) | — | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/LRA.2026.3669765) · [Code](https://github.com/ICPS-LAB-WVU/Learning-to-Tune-Pure-Pursuit-in-Autonomous-Racing-With-PPO) |
| Autonomous driving at the handling limit using residual reinforcement learning | Advanced Engineering Informatics | Tsinghua University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.aei.2022.101754) |
| Risk-Conscious Mutations in Jump-Start Reinforcement Learning for Autonomous Racing Policy | IEEE Transactions on Cybernetics | Beijing Institute of Technology | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tcyb.2024.3518697) |
| Autonomous racing policy using safety-critical evolution in knowledge-fusion reinforcement learning | Applied Soft Computing | Beijing Institute of Technology | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | — | — | ⚫ | [Paper](https://doi.org/10.1016/j.asoc.2026.116528) |

<a id="task-6"></a>

### Navigation

| Paper | Journal/Conference | Authors | Fusion category | Subtype | Safety | Generalization | Efficiency | Link |
| --- | --- | --- | --- | --- | :---: | :---: | :---: | --- |
| Learning enhanced game theoretic decision-making for interaction-aware autonomous driving in urban traffic scenarios | Accident Analysis & Prevention | Tsinghua University | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.aap.2026.108843) |
| A Model-Based Spatio-Temporal Behavior Decider for Autonomous Driving | Machines | Xiaopeng Motors (China) | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.3390/machines14010127) |
| Breaking through safety performance stagnation in autonomous vehicles with dense learning | Nature Communications | Tsinghua University | Parallel Fusion | [a](#type-a) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1038/s41467-026-69761-x) · [Code](https://github.com/michigan-traffic-lab/Dense-Learning-for-AV-Training) |
| Enhancing High-Speed Cruising Performance of Autonomous Vehicles Through Integrated Deep Reinforcement Learning Framework | IEEE Transactions on Intelligent Transportation Systems | National University of Singapore | Cascaded Fusion | [c](#type-c) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tits.2024.3488519) |
| Hybrid Decision-making Strategy Combining Reinforcement Learning and Decision Rules for Highway Unmanned Driving | IEEE International Conference on Unmanned Systems (ICUS) | Hunan University | Parallel Fusion | [a](#type-a) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/icus61736.2024.10839935) |
| FASIONAD : FAst and Slow FusION Thinking Systems for Human-Like Autonomous Driving with Adaptive Feedback | arXiv (preprint) | Tsinghua University | Parallel Fusion | [a](#type-a) | 🔴 | — | — | [Paper](https://doi.org/10.48550/arXiv.2411.18013) |
| Bridging the Gap: Regularized Reinforcement Learning for Improved Classical Motion Planning with Safety Modules | arXiv (preprint) | Ben-Gurion University of the Negev | Parallel Fusion | [a](#type-a) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.48550/arXiv.2403.18524) |
| Stochastic pedestrian avoidance for autonomous vehicles using hybrid reinforcement learning | Frontiers of Information Technology & Electronic Engineering | Tsinghua University | Parallel Fusion | [b](#type-b) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1631/fitee.2200128) |
| Hybrid Trajectory Planning for Connected and Autonomous Vehicle Considering Communication Spoofing Attacks | IEEE Transactions on Intelligent Transportation Systems | Zhejiang University | Parallel Fusion | [b](#type-b) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2024.3373818) |
| Motion Planning With Velocity Prediction and Composite Nonlinear Feedback Tracking Control for Lane-Change Strategy of Autonomous Vehicles | IEEE Transactions on Intelligent Vehicles | The University of Texas at Austin | Cascaded Fusion | [c](#type-c) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2019.2955366) |
| Collision Avoidance in Autonomous Vehicles Using the Control Lyapunov Function–Control Barrier Function–Quadratic Programming Approach with Deep Reinforcement Learning Decision-Making | Electronics | The Ohio State University | Cascaded Fusion | [c](#type-c) | 🔴 | — | — | [Paper](https://doi.org/10.3390/electronics14030557) |
| A hierarchical trajectory planning framework based on diffusion models for autonomous vehicles | Advanced Engineering Informatics | Beijing Institute of Technology | Cascaded Fusion | [c](#type-c) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.aei.2026.104541) |
| A refinement and verification pipeline for learning-based planning: Temporal consistency, dynamics feasibility, and comfort | Control Engineering Practice | Hanyang University | Cascaded Fusion | [c](#type-c) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.conengprac.2026.107320) · [Project](https://github.com/ailab-hanyang/ML-Planning-Refinement-Verification) |
| A Data-Driven Approach for Autonomous Motion Planning and Control in Off-Road Driving Scenarios | American Control Conference (ACC) | University of Michigan | Unified Fusion / MD with Data Augmentation | [d](#type-d) | 🔴 | — | — | [Paper](https://doi.org/10.23919/acc.2018.8431069) |
| A Learning-Based Model Predictive Trajectory Planning Controller for Automated Driving in Unstructured Dynamic Environments | IEEE Transactions on Vehicular Technology | Hefei Institutes of Physical Science, Chinese Academy of Sciences | Unified Fusion / MD with Data Augmentation | [e](#type-e) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tvt.2022.3159994) |
| Multimodal multiscale decision-making and control for urban autonomous vehicles with memory-conditioned dynamic potential field reconstruction | Multimodal Transportation | Tsinghua University | Unified Fusion / MD with Data Augmentation | [f](#type-f) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1016/j.multra.2026.100324) |
| Human-Tailored Data-Driven Control System of Autonomous Vehicles | IEEE Transactions on Vehicular Technology | Deakin University | Unified Fusion / MD with Data Augmentation | [h](#type-h) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/tvt.2022.3142246) |
| Semantically parameterized MPC-CBF control for safety-critical obstacle avoidance in autonomous vehicles | Journal of King Saud University - Computer and Information Sciences | Jilin University of Chemical Technology | Unified Fusion / MD with Data Augmentation | [h](#type-h) | 🔴 | — | — | [Paper](https://doi.org/10.1007/s44443-026-01234-z) |
| An Automated Machine Learning (AutoML) Method of Risk Prediction for Decision-Making of Autonomous Vehicles | IEEE Transactions on Intelligent Transportation Systems | Nanyang Technological University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | 🔵 | ⚫ | [Paper](https://doi.org/10.1109/tits.2020.3002419) |
| DriveLLM: Charting the Path Toward Full Autonomous Driving With Large Language Models | IEEE Transactions on Intelligent Vehicles | University of Waterloo | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [i](#type-i) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.1109/tiv.2023.3327715) · [Project](https://github.com/yaodongC/DriveLLM) |
| A robust guardian for autonomous driving with game-theoretic and diffusion counterfactuals | Transportation Research Part C: Emerging Technologies | Nanyang Technological University | Unified Fusion / DD with Mechanism Constraints / Data Preprocessing | [j](#type-j) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1016/j.trc.2026.105966) |
| A Self-Trajectory Prediction Approach for Autonomous Vehicles Using Distributed Decouple LSTM | IEEE Transactions on Industrial Informatics | Beijing Institute of Technology | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | — | — | ⚫ | [Paper](https://doi.org/10.1109/tii.2024.3352231) |
| Research on obstacle avoidance optimization and path planning of autonomous vehicles based on attention mechanism combined with multimodal information decision-making thoughts of robots | Frontiers in Neurorobotics | Shanghai Maritime University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | ⚫ | [Paper](https://doi.org/10.3389/fnbot.2023.1269447) |
| Multi-Modal Sensor Fusion-Based Deep Neural Network for End-to-End Autonomous Driving With Scene Understanding | IEEE Sensors Journal | Nanyang Technological University | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | — | 🔵 | — | [Paper](https://doi.org/10.1109/jsen.2020.3003121) |
| Interpretable Motion Planner for Urban Driving via Hierarchical Imitation Learning | IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) | Horizon Robotics (China) | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/iros55552.2023.10342448) |
| Uncertainty-aware and physics-informed adaptive transformer for motion planning in autonomous driving | Expert Systems with Applications | Beijing Institute of Technology | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [l](#type-l) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.eswa.2026.133424) |
| É. Zablocki, P. Pérez, M. Cord, Driving behavior explanation with multi-level fusion | Pattern Recognition | Valeo (France) | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | — | [Paper](https://doi.org/10.1016/j.patcog.2021.108421) · [Code](https://github.com/valeoai/BEEF) |
| Safe Reinforcement Learning for Autonomous Driving by Using Disturbance-Observer-Based Control Barrier Functions | IEEE Transactions on Intelligent Vehicles | Technical University of Munich | Unified Fusion / DD with Mechanism Constraints / Model Architecture Design | [m](#type-m) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tiv.2024.3463468) |
| A Hybrid Driving Decision-Making System Integrating Markov Logic Networks and Connectionist AI | IEEE Transactions on Intelligent Transportation Systems | Carleton University | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | 🔴 | — | — | [Paper](https://doi.org/10.1109/tits.2022.3227122) |
| Learning Robust Control Policies for End-to-End Autonomous Driving From Data-Driven Simulation | IEEE Robotics and Automation Letters | Massachusetts Institute of Technology | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [n](#type-n) | 🔴 | 🔵 | — | [Paper](https://doi.org/10.1109/lra.2020.2966414) · [Code](https://github.com/vista-simulator/vista) · [Project](https://vista.csail.mit.edu/) |
| SafetyNet: Safe Planning for Real-World Self-Driving Vehicles Using Machine-Learned Policies | IEEE International Conference on Robotics and Automation (ICRA) | Woven Planet (Toyota) | Unified Fusion / DD with Mechanism Constraints / Model Evaluation | [o](#type-o) | 🔴 | — | — | [Paper](https://doi.org/10.1109/icra46639.2022.9811576) |

### Reading the performance indicators

The tables preserve the safety, generalization, and efficiency marks in the survey. A blank mark is not evidence of poor performance. Marks summarize the survey’s coding and do not establish cross-study rankings.

<a id="contributing"></a>

## Contributing

Suggestions for relevant papers, official code and project pages, and corrections are welcome via issues or pull requests. Please include the paper title and source link.

<a id="citation"></a>

## Citation

The survey's public bibliographic record will be added when available. Please cite the original studies when using their methods or results.

