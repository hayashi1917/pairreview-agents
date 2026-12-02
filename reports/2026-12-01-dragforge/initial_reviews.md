# DragForge — ReViewGraph再実装の初期査読（英語原文）

## R1-I-001

Certainly! Here is a detailed review according to your guidelines:

---

## Review of “DragForge: Procedural Evaluation of Drag for GUI Agents”

### Summary

This paper introduces **DragForge**, a procedural benchmark for evaluating drag-based interactions in GUI agents. It focuses on tasks where the geometry of the drag path is critical, rather than just the endpoints. The benchmark covers 18 task families with 60 configurations, spanning placement, path-constrained manipulation, shape production, selection, and dynamic control. The paper evaluates five state-of-the-art screenshot-conditioned vision-language models (including both open-weight and proprietary models) on 180 procedural instances. The results highlight that strong performance in placement tasks does not necessarily translate to success in path-dependent tasks, and that most current policies fail to execute complex drags even when they correctly identify endpoints.

---

### Strengths

**1. Methodological Novelty**
- **Path-Dependent Evaluation**: The benchmark explicitly measures the agent’s ability to execute valid drag paths, not just endpoint accuracy. This addresses a significant gap in current GUI agent evaluation, where most benchmarks focus on endpoint prediction.
- **Trajectory Interventions**: The use of endpoint-preserving path interventions (replacing paths with straight lines, perturbing paths) is a clever and rigorous way to separate endpoint competence from path competence.
- **Executable, Procedural Environments**: The benchmark provides fully executable browser environments with precise state-based scoring, which allows for controlled, repeatable experiments.

**2. Motivation Clarity**
- The paper is clear in its motivation: endpoint-based evaluation is insufficient for many drag interactions, and path geometry often matters. The introductory examples (file placement vs. maze tracing) are effective and intuitive.
- The need to move beyond endpoint-only benchmarks is well justified, both in terms of technical rigor and practical relevance for GUI automation.

**3. Experimental Completeness**
- **Comprehensive Coverage**: The benchmark covers a wide range of drag-interaction types (placement, constrained transport, shape reproduction, selection, dynamics).
- **Thorough Validation**: Extensive validation is performed, including reference controllers, random baselines, and behavioral audits (success predicates, stress tests, path sensitivity).
- **Detailed Ablations and Analysis**: The paper investigates action budget limits, path intervention effects, endpoint attribution of failures, and policy progress under additional calls.
- **Comparative Evaluation**: Five leading vision-language models are benchmarked under a controlled protocol, with careful normalization and family-level analysis.

**4. Writing Fluency and Clarity**
- The writing is precise, technical, and well-structured. The introduction, methodology, and results are easy to follow even for readers new to GUI agent evaluation.
- Tables and figures are clear and informative. The appendix provides full reproducibility details.

---

### Weaknesses

**1. Limited Realism and Transfer**
- **Synthetic Environments**: The benchmark’s procedural environments, while necessary for control and repeatability, lack the visual diversity and complexity of real-world GUIs. This limits the ecological validity and hinders claims about transfer to practical desktop agents.
- **Absence of Human Baseline**: Without human performance data, it is difficult to contextualize the difficulty of the tasks or to know how much headroom remains for agent improvement.

**2. Motivation for Dynamic Tasks**
- While dynamic control tasks (e.g., flappy, ping-pong) are interesting, their connection to standard GUI workflows is less clear. Are these tasks representative of real user interactions, or are they included mainly for stress-testing? More discussion is warranted.

**3. Model Choice and Baseline Breadth**
- The paper focuses only on large vision-language models, not on specialized GUI agents or traditional RL baselines. While this is justified by action space incompatibility, a discussion or effort to adapt existing RL or hybrid approaches would strengthen the experimental claims.

**4. Path-Dependent Task Diversity**
- Among path-dependent tasks, most involve geometric tracing or spatial constraints. The benchmark might benefit from additional task types where path semantics (e.g., gesture-based commands, multi-object selection) are critical for success.

**5. Limited Statistical Analysis**
- While the paper reports bootstrap intervals and paired differences, it does not perform deeper statistical analysis of which factors (model size, architecture, training data) most affect performance. Some of this is unavoidable due to model opacity, but further insight into sources of failure would be valuable.

**6. Clarity in Some Technical Details**
- Some explanations (e.g., dynamic simulation pausing, the exact mapping from screenshots to actions) may be hard to grasp on a first reading; a diagram of the agent-environment interaction loop would help.

---

### Overall Assessment

**This paper is a significant and timely contribution to GUI agent evaluation.** It raises the bar for methodological rigor by moving beyond endpoint-only drag evaluation and provides an open, reproducible suite for benchmarking. The experimental evidence is thorough, and the negative results for current models are important for the community. The writing is clear and professional.

**However, the main limitations are the synthetic nature of the environments, the lack of human or traditional RL baselines, and some ambiguity about the real-world relevance of certain dynamic tasks.** Addressing these, even in discussion, would improve the paper.

---

### Recommendation

**Accept with minor revisions.**
This paper should be published, but the authors are encouraged to:

- Discuss limitations in ecological validity and the path to real-world transfer in greater detail.
- Justify the inclusion of dynamic tasks and clarify their relevance to GUI automation.
- If possible, provide a brief human baseline or additional discussion of what constitutes “good” performance on these tasks.
- Consider, or at least discuss, ways to adapt RL or specialized GUI agents for future comparison.

---

### Minor Suggestions

- Add a schematic figure of the agent–environment interaction protocol.
- Summarize the key findings in a table in the main text for easier reference.
- Proofread for minor typographical errors (the manuscript is already very clean).

---

**In summary:**
DragForge fills an important gap in GUI agent evaluation, and the paper is rigorous, novel, and well-executed. With minor clarifications and expanded discussion, it will be a valuable resource for the community.

## R2-I-001

Certainly! Here is a detailed peer review for the paper **"DragForge: Procedural Evaluation of Drag for GUI Agents"** according to your guidelines.

---

## Summary

The paper introduces **DragForge**, a new procedural benchmark designed to evaluate the ability of screenshot-conditioned agents to perform drag actions in GUI environments. DragForge provides 18 diverse task families (with 60 configurations) that cover placement, path-constrained manipulation, shape production, selection, and dynamic control. The benchmark focuses on evaluating not just the endpoints of drags, but the full trajectory—addressing a significant gap in most current GUI agent training and evaluation protocols.

Experiments evaluate five general-purpose vision-language models, including Claude Opus 5.5 and several large open-weight models. The results show a substantial gap between successful endpoint placement and true path-following, with even the best models frequently failing on path-dependent tasks despite correct endpoint selection.

---

## Strengths

### 1. **Motivation Clarity**
- The paper clearly articulates the motivation: current benchmarks for GUI agents focus mainly on endpoint prediction, neglecting the importance of the drag path, which is critical in many real-world applications (e.g., drawing, selection, constrained movement).
- The authors make a strong case that endpoint-based evaluation is insufficient, and demonstrate this empirically.

### 2. **Methodological Novelty**
- DragForge is a significant contribution: a procedurally generated, diverse, and extensible suite tailored to drag interactions, with explicit success predicates and trajectory-based interventions.
- The benchmark uniquely allows for *controlled trajectory interventions*: replacing successful paths with straight segments or perturbed versions to isolate the effect of path versus endpoint.
- The design includes both static and dynamic tasks, covering a wide spectrum of drag-based interactions not previously unified in a single benchmark.

### 3. **Experimental Completeness**
- The experiments are thorough: five strong models are evaluated on the same interface, with uniform scoring and detailed breakdowns by task family and type.
- The use of a privileged reference controller, random policy baseline, and systematic path interventions provides strong validation of the benchmark and its claims.
- The analysis is detailed, including ablation on waypoint budget, per-family breakdowns, endpoint correctness analysis, and discussion of failure modes.
- The code and evaluation pipeline are designed for reproducibility, with careful logging and plans for public release.

### 4. **Writing Fluency**
- The paper is very well written: the motivation, methodology, and experimental results are described with precision and clarity.
- Figures and tables are clear and informative, and the appendix is extensive and useful.
- The system and user prompts are included, which aids reproducibility and transparency.

---

## Weaknesses

### 1. **Limited Real-World Diversity**
- While DragForge’s procedural generation allows for controlled experiments and interventions, the environments are synthetic and lack the visual and workflow diversity of real-world GUIs.
- The authors acknowledge this limitation, but it is significant: transferability of results to real desktop workflows is not demonstrated.

### 2. **No Human Baseline**
- The privileged reference controller is a feasibility oracle, not a human. There is no human performance baseline, so it is unclear how the task difficulties compare to real user abilities.

### 3. **Limited Policy Diversity**
- The evaluation focuses only on general-purpose vision-language models. No specialized GUI agents or trajectory-generation models (e.g., ShowUI-π) are tested, even though the benchmark is explicitly designed for trajectory sensitivity.
- The authors justify this (as current specialized models do not support multi-waypoint actions), but it still limits the scope of the conclusions.

### 4. **Path-Perception vs. Execution Separation**
- The replay-based analysis does not fully separate perception errors (misunderstanding the environment) from execution errors (failing to generate the correct trajectory), as acknowledged by the authors.

### 5. **Statistical Power/Significance**
- For some experiments, especially those involving rare events or per-family breakdowns, the sample sizes are small (e.g., three evaluation instances per configuration), limiting statistical power.

---

## Recommendation

**Accept with Minor Revisions**

---

## Suggestions for Improvement

1. **Human Baseline:** If feasible, add a human evaluation for a subset of tasks to contextualize the reference controller and model results.
2. **Discussion of Transfer:** Expand the discussion on what would be required to bridge from synthetic DragForge tasks to real-world GUI environments. What are the main challenges?
3. **Specialized Agents:** If possible, adapt or evaluate a specialized agent capable of multi-waypoint drag actions, to establish a performance ceiling for the benchmark.
4. **Perception vs. Execution:** Consider approaches (even if only in discussion) to more cleanly disentangle perception and execution failures in path-dependent tasks.
5. **Statistical Analysis:** Where sample sizes are small, discuss implications for confidence in the results and potential for variance in future evaluations.

---

## Overall Assessment

This paper presents a substantial and much-needed advance in the evaluation of GUI agents, addressing a clear gap in current benchmarks by focusing on the geometry of drag actions. The motivation is strong, the benchmark is thoughtfully designed, and the experimental validation is thorough. While the synthetic nature and lack of a human baseline limit some conclusions, the work sets a new standard for trajectory-sensitive evaluation in GUI agent research and will be a valuable resource for the community.

## R3-I-001

Certainly! Here is a structured peer review following your guidelines for the paper **“DragForge: Procedural Evaluation of Drag for GUI Agents”**.

---

### **Summary**

This paper introduces **DragForge**, a procedural benchmark suite for evaluating GUI agents’ drag actions, focusing on the importance of the entire cursor trajectory rather than just the endpoints. The benchmark consists of 18 task families, 60 configurations, and 180 evaluation instances, covering a wide range of drag-related challenges, including placement, path-constrained manipulation, shape reproduction, region selection, and dynamic control. The authors provide reference solutions, endpoint-preserving interventions, and a thorough evaluation of five vision-language models, reporting both aggregate and family-level results.

---

### **Strengths**

**1. Technical and Methodological Novelty**
- **Trajectory-focused Evaluation:** The main contribution is shifting evaluation from endpoint-based metrics (common in previous work) to a full trajectory-based approach, which is crucial for tasks where path geometry directly affects outcomes.
- **Procedural Generation:** The use of procedural generation for both tasks and instances enables robust separation between development and evaluation splits, supporting generalization claims.
- **Controlled Interventions:** The benchmark includes interventions that hold endpoints fixed while altering paths, directly isolating the effect of path geometry—a novel and insightful experimental tool.

**2. Motivation Clarity**
- The introduction and related work sections clearly articulate the limitations of endpoint-based evaluation and the significance of path-sensitive tasks for GUI agents.
- The motivation for DragForge is well-grounded in both the shortcomings of existing benchmarks and the specific needs of trajectory-dependent GUI tasks.

**3. Experimental Completeness**
- **Comprehensive Coverage:** The benchmark covers a wide variety of drag tasks, both static and dynamic, synthetic yet representative of real GUI interactions.
- **Baselines and References:** Strong reference controllers and random baselines are provided for normalization and feasibility checks.
- **Multiple Models Evaluated:** The evaluation includes a spectrum of five large vision-language models, with family-level breakdowns, ablations, and sensitivity analyses.
- **Robustness Checks:** The authors validate task predicates, robustness to path interventions, and report not only strict success rates but also partial credit metrics.

**4. Writing Fluency and Clarity**
- The paper is clearly written, with logical structure and careful explanation of both the benchmark design and experimental choices.
- Task definitions, evaluation protocols, and model prompts are documented in detail, supporting reproducibility.
- Figures and tables are well-integrated and informative.

---

### **Weaknesses and Suggestions for Improvement**

**1. Limitations of Synthetic Tasks**
- **Domain Gap:** The benchmark, while diverse, is entirely synthetic—this limits ecological validity and may not capture the full complexity, visual diversity, or context of real-world GUI workflows.
  - *Suggestion:* Discuss potential extensions toward more realistic or application-derived tasks, or provide more justification for the choice of synthetic settings beyond practical controllability.

**2. Absence of Human Baseline**
- The reference controller is a feasibility ceiling but does not represent human-level performance. This makes it hard to interpret how well the best models perform relative to human users.
  - *Suggestion:* Even a small-scale human benchmark on a subset of tasks would provide valuable calibration.

**3. Model Selection and Specialization**
- The paper evaluates only general-purpose vision-language models, not agents specialized or trained explicitly for GUI manipulation, nor trajectory-generation models like ShowUI-π.
  - *Suggestion:* Either justify this scope limitation more clearly, or discuss the challenges of adapting specialized models to the DragForge interface.

**4. Few Evaluation Instances per Configuration**
- Only three evaluation instances per configuration may be insufficient to fully assess generalization or robustness, especially given the procedural variability possible.
  - *Suggestion:* If computationally feasible, increase the number of evaluation seeds in the release, or provide analysis of instance-level variance.

**5. Aggregation and Score Interpretability**
- The normalized score hinges on the random and reference anchors, and the sensitivity analysis (Appendix A.9) shows that scores can shift with anchor estimation.
  - *Suggestion:* Discuss the implications of this sensitivity for downstream comparison and possibly propose alternative aggregation schemes.

**6. Limited Error Analysis**
- While the paper shows that stronger models often fail in path-dependent tasks despite finding correct endpoints, there is little qualitative or quantitative analysis of the types of errors or failure modes.
  - *Suggestion:* Include more detailed examples or taxonomy of failure cases to better inform future research directions.

---

### **Minor Comments**

- The appendix is thorough and well-organized, but the main text could reference it more proactively at key points.
- Some figures (e.g., random trajectory samples) could be moved to the main text to illustrate failure cases more vividly.

---

### **Recommendation**

**Strong Accept** — This paper introduces a timely, technically novel, and well-constructed benchmark for a critical but under-evaluated aspect of GUI agent behavior. While there are some limitations, especially regarding realism and human baselines, these are acknowledged and the overall contribution is substantial. The work will likely become a standard reference for trajectory-based GUI agent evaluation.

---

### **Overall Assessment**

- **Novelty:** ★★★★☆
- **Technical Quality:** ★★★★★
- **Motivation & Clarity:** ★★★★★
- **Experimental Completeness:** ★★★★☆
- **Writing Quality:** ★★★★☆

**If addressed, the above suggestions would further strengthen the impact and usability of DragForge.**
