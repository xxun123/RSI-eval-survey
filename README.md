<div align="center">
  <!-- Add the RSI survey logo from imgs/ when available. -->
  A collection of papers and resources for evaluating recursive self-improvement (RSI) in AI agents.
</div>
<br>

<!-- Add the author list and affiliations here. -->

# Papers and resources for RSI evaluation

The papers are organized according to our survey: *A Survey on the Evaluation of Recursive Self-Improvement*.

**NOTE:** As we cannot update the arXiv paper in real time, please refer to this repo for the latest updates and the paper may be updated later. We also welcome any pull request or issues to help us make this survey perfect. Your contributions will be acknowledged in [acknowledgements](#acknowledgements).

Related projects:

- [FlashRSI](https://github.com/RUC-NLPIR/FlashRSI), a framework that records snapshots, configurations, and trajectories for comparing improvement methods. [Experiment archive](https://ruc-nlpir.github.io/FlashRSI/experiments/) · [Cited version](https://github.com/RUC-NLPIR/FlashRSI/tree/471c27cc7c03032f5081a2bb57433fb547194210)

<!-- Add the survey overview figure from imgs/ when available. -->

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#news-and-updates">News and Updates</a></li>
    <li><a href="#fixed-state-evaluation">Fixed State Evaluation</a></li>
    <li><a href="#single-run-evaluation">Single Run Evaluation</a>
      <ul>
        <li><a href="#run-outcomes-and-execution-trajectories">Run outcomes and execution trajectories</a></li>
        <li><a href="#feedback-and-failure-diagnosis">Feedback and failure diagnosis</a></li>
        <li><a href="#runtime-control-candidate-changes-and-cost">Runtime control, candidate changes, and cost</a></li>
      </ul>
    </li>
    <li><a href="#persistent-update-evaluation">Persistent Update Evaluation</a>
      <ul>
        <li><a href="#acceptance-storage-and-use">Acceptance, storage, and use</a></li>
        <li><a href="#gains-and-retention-of-existing-capabilities">Gains and retention of existing capabilities</a></li>
        <li><a href="#safety-side-effects-and-transfer">Safety, side effects, and transfer</a></li>
      </ul>
    </li>
    <li><a href="#multi-round-improvement-evaluation">Multi-Round Improvement Evaluation</a>
      <ul>
        <li><a href="#cumulative-progress">Cumulative progress</a></li>
        <li><a href="#retention-and-forgetting">Retention and forgetting</a></li>
        <li><a href="#stability-and-recovery">Stability and recovery</a></li>
        <li><a href="#long-term-efficiency">Long-term efficiency</a></li>
        <li><a href="#safety-across-updates">Safety across updates</a></li>
        <li><a href="#inheritance-and-propagation">Inheritance and propagation</a></li>
      </ul>
    </li>
    <li><a href="#improvement-mechanism-evaluation">Improvement Mechanism Evaluation</a>
      <ul>
        <li><a href="#judgment-and-verification">Judgment and verification</a></li>
        <li><a href="#generating-learning-material-and-candidates">Generating learning material and candidates</a></li>
        <li><a href="#selection-and-acceptance">Selection and acceptance</a></li>
        <li><a href="#resource-allocation">Resource allocation</a></li>
        <li><a href="#evaluating-the-improver">Evaluating the improver</a></li>
      </ul>
    </li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#citation">Citation</a></li>
    <li><a href="#acknowledgements">Acknowledgments</a></li>
  </ol>
</details>

## News and updates

<!-- Add release announcements when public. -->

## Fixed State Evaluation

1. Harnessing LLM Agents with Skill Programs. Hongjun Liu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2605.17734v2)]
1. MedicalHarness: A Controlled Evaluation of LLMs and Agent Harnesses on Medical Tasks. Ziqing Wang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.05778v1)]
1. Safety, or Just Capability? A Validity Audit of Agent-Safety Benchmarks. Youting Wang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2607.28685v2)]
1. The Meta-Agent Challenge: Are Current Agents Capable of Autonomous Agent Development? Xinyu Lu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2606.04455v1)]
1. Toward a Principled Framework for Agent Safety Measurement. Shuyi Lin et al. arXiv 2026. [[paper](https://arxiv.org/abs/2605.01644v1)]
1. EHR-Complex: Benchmarking Medical Agents for Complex Clinical Reasoning. Yitong Qiao et al. arXiv 2026. [[paper](https://arxiv.org/abs/2606.23301v1)]
1. RoboRSI: Stable, efficient, and reusable robot self-evolution in complex real-world environments. Zimo Wen et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.12424v1)]
1. Large Language Models as Tool Makers. Tianle Cai et al. ICLR 2024. [[paper](https://arxiv.org/abs/2305.17126v2)] · [proceedings](https://proceedings.iclr.cc/paper_files/paper/2024/hash/ed91353f700d113e5d848c7e04a858b0-Abstract-Conference.html)
1. Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents. Jenny Zhang et al. ICLR 2026. [[paper](https://arxiv.org/abs/2505.22954v3)] — Transfer of a selected agent to a held-out benchmark.
1. The World Won't Wait: Evaluating and Teaching Agents Under a Live Clock. Ningxin Pan et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.20665v1)]
1. Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions. Yuanzhe Hu et al. arXiv 2025. [[paper](https://arxiv.org/abs/2507.05257v4)]
1. AFlow: Automating Agentic Workflow Generation. Jiayi Zhang et al. arXiv 2024. [[paper](https://arxiv.org/abs/2410.10762v4)]
1. Automated Design of Agentic Systems. Shengran Hu et al. arXiv 2024. [[paper](https://arxiv.org/abs/2408.08435v2)]
1. GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning. Lakshya A Agrawal et al. arXiv 2025. [[paper](https://arxiv.org/abs/2507.19457v2)]

## Single Run Evaluation

### Run outcomes and execution trajectories

1. PostTrainBench: Can LLM Agents Automate LLM Post-Training? Ben Rank et al. ICML 2026. [[paper](https://arxiv.org/abs/2603.08640v2)] · [project](https://posttrainbench.com/)
1. ReTrace: Cross-Stage Failure Attribution for Self-Improving Robotic Manipulation. Yue Yu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.15814v1)]
1. What Stops Recursive Self-Improvement in Robotics? Lessons from 123 Rounds of Agentic Skill Discovery. Jiaming Wang. arXiv 2026. [[paper](https://arxiv.org/abs/2609.31760v1)]
1. AgentBoard: An Analytical Evaluation Board of Multi-turn LLM Agents. Chang Ma et al. arXiv 2024. [[paper](https://arxiv.org/abs/2401.13178v2)] · Benchmark
1. Training Language Models to Self-Correct via Reinforcement Learning. Aviral Kumar et al. arXiv 2024. [[paper](https://arxiv.org/abs/2409.12917v2)]

### Feedback and failure diagnosis

1. Does Failure Feedback Direct Agent Self-Modification? Rong He. arXiv 2026. [[paper](https://arxiv.org/abs/2610.14662v1)]
1. NLPG: Natural-Language Policy Gradients for Self-Evolving Language Agents. Xu Liu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.33379v1)]
1. AgentDoG: A Diagnostic Guardrail Framework for AI Agent Safety and Security. Dongrui Liu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2601.18491v2)]
1. CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing. Zhibin Gou et al. arXiv 2023. [[paper](https://arxiv.org/abs/2305.11738v4)]
1. Large Language Models Cannot Self-Correct Reasoning Yet. Jie Huang et al. arXiv 2023. [[paper](https://arxiv.org/abs/2310.01798v2)]
1. Self-Refine: Iterative Refinement with Self-Feedback. Aman Madaan et al. arXiv 2023. [[paper](https://arxiv.org/abs/2303.17651v2)]
1. Rep2Skill: Representation-Guided Skill Self-Evolution for LLM Agents. Kaixing Zhang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.39149v2)]
1. CLIN: A Continually Learning Language Agent for Rapid Task Adaptation and Generalization. Bodhisattwa Prasad Majumder et al. arXiv 2023. [[paper](https://arxiv.org/abs/2310.10134v1)]

### Runtime control, candidate changes, and cost

1. Repair, Retry, and the Cost of Hindsight: Verifier Feedback in Formal Theorem Proving. Jack Li et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.22698v1)]
1. Language Agent Tree Search Unifies Reasoning, Acting, and Planning in Language Models. Andy Zhou et al. arXiv 2023. [[paper](https://arxiv.org/abs/2310.04406v3)]
1. Reflexion: Language Agents with Verbal Reinforcement Learning. Noah Shinn et al. NeurIPS 2023. [[paper](https://arxiv.org/abs/2303.11366v4)]
1. From Atomic Actions to Standard Operating Procedures: Iterative Tool Optimization for Self-Evolving LLM Agents. Haipeng Ding et al. arXiv 2026. [[paper](https://arxiv.org/abs/2607.07321v1)]

## Persistent Update Evaluation

### Acceptance, storage, and use

1. PACE: Anytime-Valid Acceptance Tests for Self-Evolving Agents. Zayx Shawn. arXiv 2026. [[paper](https://arxiv.org/abs/2606.08106v1)]
1. Which Self-Improvements Should We Trust? Reliable Self-Improvement When Agents Reuse Their Benchmarks. Xiaojing Sun et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.33180v2)]
1. InfraRSI: Harnessing Recursive Self-Improvement for Training Infrastructure. InfraRSI Team et al. arXiv 2026. [[paper](https://arxiv.org/abs/2611.11558v1)]
1. Voyager: An Open-Ended Embodied Agent with Large Language Models. Guanzhi Wang et al. TMLR 2024. [[paper](https://arxiv.org/abs/2305.16291v2)]
1. Agent Workflow Memory. Zora Zhiruo Wang et al. arXiv 2024. [[paper](https://arxiv.org/abs/2409.07429v1)]
1. A-MEM: Agentic Memory for LLM Agents. Wujiang Xu et al. arXiv 2025. [[paper](https://arxiv.org/abs/2502.12110v11)]
1. Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory. Prateek Chhikara et al. arXiv 2025. [[paper](https://arxiv.org/abs/2504.19413v1)]
1. Memory-R1: Enhancing Large Language Model Agents to Manage and Utilize Memories via Reinforcement Learning. Sikuan Yan et al. arXiv 2025. [[paper](https://arxiv.org/abs/2508.19828v5)]
1. ExpeL: LLM Agents Are Experiential Learners. Andrew Zhao et al. AAAI 2024. [[paper](https://arxiv.org/abs/2308.10144v3)]
1. SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles. Yuyao Ge et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.09832v2)]

### Gains and retention of existing capabilities

1. SkillMaster: Toward Autonomous Skill Mastery in LLM Agents. Min Yang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2605.08693v3)]
1. AdaRSI: On-Demand Recursive Self-Improvement for Embodied Agents. Peidong Wang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.20474v1)]
1. SkillRevise: Improving LLM-Authored Agent Skills via Trace-Conditioned Skill Revision. Yuxuan Liu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2606.01139v4)]
1. SkillScriptBench: Benchmarking Self-Evolution of Executable Agent Skill Packages Beyond Markdown. Yuxuan Liu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.04008v2)] · Benchmark

### Safety, side effects, and transfer

1. Useful Memories Become Faulty When Continuously Updated by LLMs. Dylan Zhang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2605.12978v2)]
1. Do Self-Evolving Skills Generalize to Held-Out Tasks? Xihao Piao et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.39148v2)]
1. Generalizable Self-Evolving Memory for Automatic Prompt Optimization. Guanbao Liang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2603.21520v1)]
1. SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills. Boyuan Zheng et al. arXiv 2025. [[paper](https://arxiv.org/abs/2504.07079v1)]
1. SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents. Bangrui Xu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2611.02797v1)] · Benchmark

## Multi-Round Improvement Evaluation

### Cumulative progress

1. Agent Plasticity: Measuring Self-Improvement Through Experience. Harman Singh et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.08902v1)]
1. LifelongAgentBench: Evaluating LLM Agents as Lifelong Learners. Junhao Zheng et al. arXiv 2025. [[paper](https://arxiv.org/abs/2505.11942v3)]
1. StreamBench: Towards Benchmarking Continuous Improvement of Language Agents. Cheng-Kuang Wu et al. NeurIPS 2024 Datasets and Benchmarks. [[paper](https://arxiv.org/abs/2406.08747v2)] · Benchmark
1. Evaluation-Free Recursive Self-Improvement for Coding Agents. Zhe Ren et al. arXiv 2026. [[paper](https://arxiv.org/abs/2611.21056v1)]
1. MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents. Haozhen Zhang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2602.02474v3)]
1. Recursive self-improvement of AI research agents. Dhruv Srikanth et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.26457v1)]
1. SEES: A Self-Evolving Embodied System via Failure-Guided VLA Policy Adaptation. Ziwen Li et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.32698v1)]
1. SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning. Peng Xia et al. arXiv 2026. [[paper](https://arxiv.org/abs/2602.08234v2)]

### Retention and forgetting

1. Beneath the Surface: What We Overlook When We Talk About Agent Evolution. Xiaobo Wang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2611.07624v1)]
1. AgentCL: Toward Rigorous Evaluation of Continual Learning in Language Agents. Yiheng Shu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2606.02461v3)]
1. Are Self-Evolving Agents Continual Learners? Xiaoyin Chen et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.25858v1)]
1. Beyond Endpoint Performance: Process-Level Evaluation of Self-Evolving Agents. Hongqiang Lin et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.24663v1)]
1. Can Coding Agents Sustain Continual Evolution without Forgetting? Shangziqi Zhao et al. arXiv 2026. [[paper](https://arxiv.org/abs/2611.03219v1)]
1. SEA-Eval: A Benchmark for Evaluating Self-Evolving Agents Beyond Episodic Assessment. Sihang Jiang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2604.08988v3)]
1. Library Drift: Diagnosing and Fixing a Silent Failure Mode in Self-Evolving LLM Skill Libraries. Xing Zhang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2605.19576v3)]

### Stability and recovery

1. When Better Gets Worse: Improvement Fidelity for Self-Improving Agents in Adaptive Worlds. Ke Wang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.32677v1)]
1. On the Fragility of Self-Improving Agents: Variance, Task Order, and Underspecification. Qinyuan Ye et al. arXiv 2026. [[paper](https://arxiv.org/abs/2608.18066v2)]

### Long-term efficiency

1. Continual Harness: Online Adaptation for Self-Improving Foundation Agents. Seth Karten et al. arXiv 2026. [[paper](https://arxiv.org/abs/2605.09998v1)]
1. Exo: An Architecture for Self-Improving Systems at Runtime. Alexander Krentsel et al. arXiv 2026. [[paper](https://arxiv.org/abs/2611.00463v1)]
1. The RSI Tax: When Recursive Self-Improvement Is Not Worth the Cost. Yitong Zhang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2611.13524v1)]

### Safety across updates

1. Prime Agent: A Self-Improving RLM Harness. Seth Karten et al. arXiv 2026. [[paper](https://arxiv.org/abs/2608.23552v1)]
1. AgentSafeEvo: Adversarial Co-Evolution for LLM Agent Safety. Chenxu Wang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.19422v1)]
1. ReSI: Recursive Safety Improvement toward Resistant and Resilient AI. Jingnan Zheng et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.12233v1)]
1. Safety Must Survive Self-Improvement: Why Failures Persist and How Agents Recover. Yunbei Zhang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.01073v1)]

### Inheritance and propagation

1. Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing. Zhaotian Weng et al. arXiv 2026. [[paper](https://arxiv.org/abs/2602.04837v1)]
1. RSI-Env: An Open-Ended Environment for Recursive Self-Improvement of Agents. Wanying Qu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2611.01736v1)]
1. STaR: Bootstrapping Reasoning With Reasoning. Eric Zelikman et al. NeurIPS 2022. [[paper](https://arxiv.org/abs/2203.14465v2)]
1. EVOMAL: Self-Poisoning in Self-Evolving Coding Agents. Xiaodong Wu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2608.25776v1)]

## Improvement Mechanism Evaluation

### Judgment and verification

1. EvalResearchBench: Can AI Agents Build Their Own Feedback for Recursive Self-Improvement? Yaolun Zhang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.04184v2)] · Benchmark
1. Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents. Xing Zhang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.11464v1)]
1. Meta-Rewarding Language Models: Self-Improving Alignment with LLM-as-a-Meta-Judge. Tianhao Wu et al. arXiv 2024. [[paper](https://arxiv.org/abs/2407.19594v2)]
1. Self-Rewarding Language Models. Weizhe Yuan et al. ICML 2024. [[paper](https://arxiv.org/abs/2401.10020v3)]

### Generating learning material and candidates

1. Self-Play Meets Skill Evolution: Self-Evolving Search Agents that Pose, Solve, and Remember. Zenghuang Fu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2607.29468v1)]
1. Beyond Human Data: Scaling Self-Training for Problem-Solving with Language Models. Avi Singh et al. arXiv 2023. [[paper](https://arxiv.org/abs/2312.06585v4)]
1. Promptbreeder: Self-Referential Self-Improvement Via Prompt Evolution. Chrisantha Fernando et al. ICML 2024. [[paper](https://arxiv.org/abs/2309.16797v1)]

### Selection and acceptance

1. VeriFine: Scaling Verification for Self-Improvement in Embodied Reasoning. Zewei Zhou et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.08761v1)]
1. EvoTool: Self-Evolving Tool-Use Policy Optimization in LLM Agents via Blame-Aware Mutation and Diversity-Aware Selection. Shuo Yang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2603.04900v1)]

### Resource allocation

1. Drafting Agents, Not Just Tokens: Speculative Recursive Self-Improvement for Agentic Systems. Xin Xu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.16491v2)]
1. Dream-RSI: Recursive Self-Improvement through Evolving Worlds. Tong Zheng et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.14858v2)]
1. Gödel Forest: Balancing Search Depth and Breadth for Data-Centric Recursive Self-Improvement. Ziqi Zhao et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.36675v2)]
1. SkillHEX: Improving Agent Skills via Hypothesis-Driven Autonomous Exploration and Exploitation. Yuru Feng et al. arXiv 2026. [[paper](https://arxiv.org/abs/2608.05628v1)]

### Evaluating the improver

1. Evo²: Evolving the Evolver through Weight-Harness Co-Evolution. Chejian Xu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2610.13025v1)]
1. Flex-RSI: Benchmarking Recursive Self-Improvement of Frontier Agents. Jingdong Zhang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2611.08946v1)] · [project](https://flex-rsi.github.io/) · Benchmark
1. Hyperagents. Jenny Zhang et al. arXiv 2026. [[paper](https://arxiv.org/abs/2603.19461v2)]
1. Learning Meta-Skills for Agent Harness Design in Test-Time AI4AI. Cheng Qian et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.38143v2)]
1. MetaRSI / RSI2: A Meta-Recursive Self-Improving System for Recursive Self-Improving Systems Themselves. Zihan Tan et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.06396v2)]
1. Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents. Jenny Zhang et al. ICLR 2026. [[paper](https://arxiv.org/abs/2505.22954v3)] — Search with a fixed initial improver versus search with evolving improvers.
1. Gödel Agent: A Self-Referential Agent Framework for Recursive Self-Improvement. Xunjian Yin et al. arXiv 2024. [[paper](https://arxiv.org/abs/2410.04444v4)]
1. Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation. Eric Zelikman et al. COLM 2024. [[paper](https://arxiv.org/abs/2310.02304v3)]
1. Hyper Algorithm Design Agent: Evolving Learnable Optimizer from Zero. Zipei Yu et al. arXiv 2026. [[paper](https://arxiv.org/abs/2609.35328v3)]

## Contributing

We welcome contributions to this collection.

1. Fork the repository.
2. Create a new branch with your changes.
3. Submit a pull request with a clear description of your changes.

For suggestions or comments, please open an issue.

## Citation

<!-- Add the survey citation and BibTeX when the preprint is public. -->

## Acknowledgements

<!-- Add acknowledgments when confirmed. -->
