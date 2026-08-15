# Mihir Karandikar — Profile Dump

## Professional Snapshot
- Software developer at D. E. Shaw India.
- IIT Indore Computer Science graduate with a 9.55/10 CGPA.
- Experience across real-time trading systems, distributed systems, backend infrastructure, full-stack development, machine learning, and research.
- Strong foundation in algorithms and competitive programming; solved 1,200+ problems.

## Education

### IIT Indore | 2020–2024
- B.Tech. in Computer Science and Engineering.
- CGPA: 9.55/10.
- Location: Indore, Madhya Pradesh.

### MP Junior College | 2020
- Senior Secondary, Maharashtra State Board.
- Score: 93.7%.
- Location: Pune, Maharashtra.

### Vidya Valley School | 2018
- Secondary, ICSE Board.
- Score: 94.7%.
- Location: Pune, Maharashtra.
- Discipline Prefect, 2017–2018.

## Test Scores
- JEE Advanced: AIR 1212.
- GRE: 335/340 (168Q/167V).
- TOEFL: 118/120 (6.0 band)

## Professional Experience

### D. E. Shaw India — Software Developer | June 2024–Present
- Work on a Kafka-based, real-time trading system
- Maintain and modernize a performance-monitoring dashboard used by traders.
- Refactored the dashboard for faster performance and cleaner architecture using modern design patterns.
- Developed high-volume portfolio data infrastructure and core business logic.
- Designed consistent APIs for portfolio data access.
- Introduced Redis caching at the Node layer.
- Built external cache invalidation through Kafka listeners.

### D. E. Shaw India — Software Developer Intern | May–June 2023
- Automated and streamlined private-credit deal onboarding.
- Integrated the onboarding tool with existing internal systems.
- Worked with Python, React, SQL, MongoDB, caching layers, and internal frameworks.
- Location: Hyderabad.

## Personal (Hobby) Projects

### Assistant Gateway
- Stack: Python, FastAPI, Celery, Redis, Anthropic Claude, MCP, httpx.
- Built a modular framework for connecting LLM agents to backend services.
- Exposed pluggable chat-session APIs for creation, messaging, and interaction.
- Designed provider-agnostic agent and tool abstractions.
- Converted registered tools into Claude SDK functions with MCP support.
- Built RESTTool with layered input overrides and automatic JSON Schema generation.
- Created ClauqBTM, a Celery–Redis distributed task manager.
- Added FIFO execution, WebSocket event streaming, lifecycle events, and graceful sync fallback.
- Repository: https://github.com/MihirK1212/assistant-gateway

### Chrono Cache
- Stack: C++, Kafka, Redis protocol.
- Built a thread-safe hash map and sorted set from scratch.
- Used bucket chaining, a balanced BST, and slice locking.
- Implemented RESP parsing and serialization for Redis-like client requests.
- Built a multithreaded TCP server with `poll()`-based event loops.
- Logged cache mutations to a compacted Kafka topic for auditing and state replay.
- Repository: https://github.com/MihirK1212/chrono-cache

### 2D Racer Game & RL Agent
- Stack: C++, SFML, Python, PPO, Gymnasium, Stable-Baselines3.
- Built a 60 FPS top-down racing game with two cars.
- Implemented a parametric track, OBB collision detection, checkpoint-based lap tracking, and wrong-way respawning.
- Designed lock-step C++/Python IPC using POSIX shared memory with zero network overhead.
- Trained a PPO agent on a 12-dimensional observation space.
- Designed rewards around progress, laps, collisions, and overtaking.
- Repository: https://github.com/MihirK1212/2d-racer-game-and-rl-agent

### Route Planning for Optimized On-Time Delivery
- Stack: Python, FastAPI, Next.js, MongoDB, C++.
- Built for Inter-IIT 2023.
- Created a unified workflow for scanning, logging, dispatching, and monitoring goods.
- Supported warehouse managers, scanning teams, and delivery personnel.
- Repository: https://github.com/MihirK1212/route-planning

### RYU-Mininet SDN Controller
- Stack: Python, Linux, RYU, Mininet, computer networking.
- Discovered network topology and computed shortest paths between hosts.
- Supported connection requests by source, destination, IPv4/MAC service, and bandwidth.
- Repository: https://github.com/MihirK1212/ryu-mininet-sdn-routing

### Online Examination System
- Stack: MERN.
- Built workflows for administering, taking, and evaluating online examinations.
- Supported administrator, instructor, and student roles.
- Repository: https://github.com/MihirK1212/online-examination-system

### Central Web System
- Stack: MERN.
- Built a centralized website for IIT Indore clubs and departments.
- Led the project as its primary contributor.
- Developed most of the backend.
- Repository: https://github.com/MihirK1212/central-website

### SaaS Metrics Analyser
- Stack: Python, machine learning, ETL.
- Built for Inter-IIT 2022.
- Created an ETL pipeline to extract SaaS metrics from SEC EDGAR filings.
- Analyzed metrics such as LTV and ARR to score company growth sentiment.
- Achieved class-wise F1 scores of 0.933, 0.804, and 0.794 for bad, neutral, and good sentiment.
- Repository: https://github.com/Web-Team-IITI-Gymkhana/data-bot

## Research & Publications

### Post-Disaster Resource Classification
- Co-authored “A contrastive topic-aware attentive framework with label encodings for post-disaster resource classification.”
- Published in Elsevier’s *Knowledge-Based Systems*.
- This study proposes **Crisis Resource Finder (CRFinder)**, a framework for identifying disaster-related resource needs and availability from social media. CRFinder combines **text embeddings, label features, and topic information** using multi-level text-label attention, contrastive text-topic attention, topic injection, and selective contextualization to capture richer semantic and thematic context. Experiments on the Nepal earthquake, Italy earthquake, and Chennai floods datasets show average weighted F1 improvements of **7.12%, 6.44%, and 7.89%**, respectively, over state-of-the-art methods. These results demonstrate CRFinder’s potential to enable faster and more accurate resource identification for disaster response.
- DOI: https://doi.org/10.1016/j.knosys.2024.112526

### Human Activity Recognition
- Co-authored “Lightweight human activity recognition system for resource constrained environments.”
- Published in the *Journal of Electronic Imaging*.
- As the elderly population in need of assisted living arrangements continues to grow, the imperative to ensure their safety is paramount. Though effective, traditional surveillance methods, notably RGB cameras, raise significant privacy concerns. This paper highlights the advantages of a surveillance system addressing these issues by utilizing skeleton joint sequences extracted from depth data. The focus on non-intrusive parameters aims to mitigate ethical and privacy concerns. Moreover, the proposed work prioritizes resource efficiency, acknowledging the often limited computing resources in assisted living environments. We strive for a method that can run efficiently even in the most resource-constrained environments. Performance evaluation and a prototypical implementation of our method on a resource-constraint device confirm the efficacy and suitability of the proposed method in real-world applications. 
- DOI: https://doi.org/10.1117/1.JEI.33.4.043025

### Multimodal Reasoning (Not yet accepted - Under Review)
- KALM-Net: Knowledge-Constrained Multimodal Reasoning for Crisis Understanding
- Submitted to AAAI 2027 Artificial Intelligence for Social Impact Track
- Multimodal social media provides valuable situational awareness during disasters, but the associated image--text pairs are often noisy, incomplete, and weakly aligned, making reliable crisis understanding challenging. Existing multimodal methods primarily rely on unconstrained cross-modal attention, which captures statistical correlations but lacks explicit semantic guidance, limiting robustness under real-world conditions. We propose \textbf{KALM-Net} (\textbf{K}nowledge-Constrained \textbf{A}lignment via \textbf{L}atent \textbf{M}odeling), a graph-guided multimodal framework that explicitly regulates cross-modal interactions using structured semantic knowledge. KALM-Net constructs a concept-level heterogeneous knowledge graph from visual relational triplets and corpus-level topics, and introduces Concept-Anchored Graph Modulation (CAGM) to inject graph-derived relational constraints into cross-modal attention while preserving adaptive feature learning. A consensus-based fusion module further integrates perceptual, symbolic, and latent representations to produce robust multimodal features. Experiments on the MEDIC and TSEqD benchmarks demonstrate that KALM-Net consistently outperforms strong multimodal baselines, achieving improvements of 2.45% and 3.16% in Macro F1, respectively. These results show that explicitly incorporating structured semantic knowledge significantly improves the robustness and generalization of multimodal crisis understanding.

### Multimodal Classification (Not yet accepted - Under Review)
- Context-Aligned Topic Conditioning and Calibrated Fusion for Multimodal Crisis Informatics
- Submitted to ACM Web Conference 2027
- Multimodal classification of disaster-related social media is challenging because text and image signals are often noisy, weakly aligned, and unequally informative across instances. Existing approaches typically rely on generic encoders and late fusion, which neither ground feature extraction in domain semantics nor account for the varying reliability of each modality before fusion. We argue that robust multimodal classification under such conditions requires three coupled mechanisms: shared semantic grounding before feature extraction, non-monotonic reliability calibration before fusion, and interaction modeling that respects calibrated subspaces. We instantiate this design in CAFuNet (Context-Aligned Fusion Network), which introduces (i) a dual-topic conditioning mechanism that injects a single shared set of corpus-induced topic embeddings into both vision and language encoders from the first layer, enabling cross-modal co-adaptation through bidirectional gradient flow; (ii) a Context-Gated Calibration (CGC) module that models feature reliability as a learnable mixture of three complementary profiles, such as Gaussian, sigmoid, and trapezoidal, capturing the non-monotonic relationship between activation strength and reliability that single-gate mechanisms cannot express; and (iii) a Projected Bilinear Block Fusion head that captures low-rank multiplicative interactions over calibrated, topic-aligned representations. On the CrisisMMD and TSEqD benchmarks, CAFuNet improves macro-F1 by 4.35 and 2.56 points, respectively, over the strongest prior methods and generalizes to out-of-domain multimodal tasks (MVSA-Single, Hateful Memes). Ablations confirm that the three mechanisms are co-dependent: the gains arise from their joint operation, not from any single component.
	

	### COT Graph based multimodal reasoning (Not yet accepted - planning to submit)
	- COT KG
	- Planning to submit to IEEE TKDE
- Understanding events from noisy, weakly aligned multimodal social media streams demands reasoning beyond statistical co-occurrence---models must chain together heterogeneous evidence (visual damage cues, sparse captions, domain semantics) into coherent, verifiable conclusions. Existing multimodal fusion methods lack explicit mechanisms to enforce semantic validity of cross-modal interactions, making them brittle under real-world noisy data. We present \textbf{CoTKG} (\textbf{C}hain-\textbf{o}f-\textbf{T}hought \textbf{K}nowledge \textbf{G}raph), a framework that unifies LLM-guided chain-of-thought knowledge graph construction, concept-anchored contrastive alignment, and graph-modulated sequential decoding for multimodal event understanding. An LLM generates a structured multi-step rationale from visual relational triplets and corpus-level topic clusters, which is parsed into a per-instance heterogeneous knowledge graph (HKG). Concept-anchored contrastive learning then exploits HKG neighbourhood structure to select semantically challenging hard negatives. Finally, a graph-modulated CoT transformer (GMCoT) decodes the rationale steps sequentially under HKG adjacency constraints, grounding each intermediate reasoning state in structured domain knowledge. On two challenging multimodal benchmarks, CoTKG achieves state-of-the-art macro F1 scores, outperforming strong baselines by substantial margins. Ablations and robustness studies confirm that every component contributes independently and that the generated rationales are factually grounded and decision-relevant.

## Technical Skills

### Languages
- Python, C++, JavaScript, TypeScript, Java, HTML, CSS.

### Frameworks & Technologies
- FastAPI, Flask, Django, Node.js, NestJS, React, Next.js.
- TensorFlow, PyTorch, Gymnasium, Stable-Baselines3.
- Kafka, Redis, Celery, MongoDB, SQL, NoSQL.
- REST APIs, WebSockets, MCP, distributed systems, real-time streaming.

### Developer Tools & Platforms
- Git, Docker, AWS.
- Windows and Linux.

### Core Areas
- Backend and full-stack development.
- Distributed systems and caching.
- Data structures and algorithms.
- Computer networking.
- Machine learning and reinforcement learning.
- Database and data infrastructure.

## Key Coursework

### Computer Science
- Data Structures and Algorithms.
- Design and Analysis of Algorithms — Exceptional Performance grade.
- Computer Networks — Exceptional Performance grade.
- Database and Information Systems.
- Operating Systems.
- Computer Architecture.
- Compiler Techniques.
- Software Engineering.

### Mathematics
- Calculus.
- Linear Algebra.
- Differential Equations.
- Complex Analysis.
- Numerical Methods.

## Achievements
- Bronze Medal, IIT Bombay Techfest — 2022.
- Bronze Medal, Inter-IIT — 2022.
- KVPY Fellow, Indian Institute of Science Bangalore — 2020.
- Codeforces peak rating: 1609, Expert — 2023.
- Solved 1,200+ problems across Codeforces, LeetCode, and InterviewBit.

## Leadership & Responsibility

### Student’s Gymkhana Web Team, IIT Indore
- Club Head, February 2022–February 2023.
- Member from October 2021.
- Led the Central Web System and contributed most of its backend.

### Inter-IIT 2023
- Team Lead for Grow Simplee’s High Prep problem statement.
- Led development of an optimized on-time delivery and warehouse workflow platform.

### Cynaptics Club, IIT Indore
- Member, Projects and Events Team from August 2021.
- Led a computer vision competition team.

### Programming Club, IIT Indore
- Recruited Volunteer from February 2021.

### IITISoC 2021
- Team Leader.

### Vidya Valley School
- Discipline Prefect, 2017–2018.





