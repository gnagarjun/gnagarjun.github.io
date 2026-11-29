Nagarjun Gopalaswamy
Independent Researcher in Quantum Computing | Ph.D. Applicant

Quantum Information Science · Quantum Error Mitigation · Reversible Computing · Reliable Quantum Computation

📍 Fremont, California, USA
📧 gnagarjun1990@gmail.com
💻 GitHub · LinkedIn

About Me

I am an independent researcher in quantum computing and computer science, with an M.S. in Computer Science from the University of Southern California (USC) and over 10 years of professional experience building large-scale distributed systems.

My current research focuses on improving the reliability, accuracy, and resource efficiency of quantum computation. I am particularly interested in quantum error mitigation, reversible computing, quantum-circuit verification, and the evaluation of noisy quantum circuits.

I approach quantum computing research through computational experimentation, reproducible benchmarking, statistical analysis, and automated verification. My work combines quantum-circuit simulation, hardware-description languages, and software engineering methodologies to investigate problems at the intersection of quantum information science and reliable computation.

Previously, I worked at Expedia Group and Novell / Micro Focus, developing scalable distributed systems, fault-tolerant services, and production infrastructure.

I am seeking Ph.D. research opportunities in Quantum Information Science, Quantum Computing, Quantum Algorithms, and Reliable Quantum Computation.

Research Interests
Quantum Information Science and Quantum Computing
Quantum Error Mitigation and Noise Characterization
Quantum Algorithms and Quantum Circuit Design
Quantum Circuit Verification and Validation
Reversible Computing and Reversible Logic
Resource-Efficient Quantum Computation
Hybrid Classical–Quantum Systems
Fault Tolerance and Reliability in Computational Systems
Research Projects
1. Resource-Aware Evaluation of Quantum Error Mitigation Techniques Under Noisy Circuit Execution

Independent Research Project · 2026

![Zenodo Preprint](https://img.shields.io/badge/Zenodo-Preprint-blue)

Investigating the accuracy, statistical uncertainty, and sampling-cost trade-offs of quantum error mitigation techniques under noisy quantum-circuit execution.

Research contributions:

Designed and implemented QEM-Bench, a reproducible benchmarking framework using Qiskit and Qiskit Aer.
Evaluated Readout Error Mitigation (REM), Zero-Noise Extrapolation (ZNE), and combined REM+ZNE approaches.
Studied Bell, GHZ (3–8 qubits), and QAOA Max-Cut circuits under controlled phenomenological noise models.
Conducted experiments across multiple noise intensities and shot budgets, with 30 independent repetitions per experimental condition.
Evaluated 8,532 simulated conditions and generated 255,960 estimates.
Compared equal-primary-shot and equal-total-sampling-budget regimes, accounting for calibration and noise-amplified circuit executions.
Applied RMSE, bias–variance analysis, bootstrap confidence intervals, paired Wilcoxon signed-rank tests, Benjamini–Hochberg correction, and Pareto-frontier analysis.
Observed a 68% median RMSE reduction with combined REM+ZNE-linear under equal total sampling budgets, compared with 54% for REM alone.
Investigated noise-scaling bias in partial gate folding and developed an error-weighted gate-selection approach.

Research artifact: QEM-Bench, including experimental configurations, simulation artifacts, and reproduction scripts.

Read the preprint: https://doi.org/10.5281/zenodo.24367149

This is a simulation-based study; no physical quantum-hardware experiments are claimed.

2. Verification of Reversible Gates and Self-Modifiable Reversible Circuits

Independent Research Project · 2026

Investigating functional correctness and reversible-logic properties of a published self-modifiable reversible-gate architecture.

Research contributions:

Developed an automated verification workflow integrating Verilog, Python, and Icarus Verilog.
Verified the published σ₃ reversible-gate truth table and conditional operating modes.
Performed exhaustive input-state and bijection checks across all eight 3-bit basis states.
Implemented testbenches for NAND and NOR realization within the proposed architecture.
Examined control-signal switching between gate functions without physical rewiring.
Developed a reproducible simulation and verification suite organized around five research questions.

Reference: M. S. Fiske, HICSS 2026.
https://doi.org/10.24251/HICSS.2026.843

3. Understanding and Configuring Circuit Breakers in Distributed Systems Using Resilience4j

Independent Technical Research · 2026

An investigation into circuit-breaker configuration and failure mitigation in distributed systems, using Resilience4j as the implementation framework.

Research focus:

Understanding circuit-breaker states, transitions, and configuration parameters.
Examining failure detection, recovery behavior, and resilience patterns in distributed systems.
Investigating the relationship between retry policies, cascading failures, and system stability.
Exploring configuration strategies to balance failure-detection sensitivity, recovery latency, and operational stability.
Connecting practical resilience engineering principles with broader questions of fault isolation and reliability in large-scale computational systems.

Read the preprint: https://doi.org/10.5281/zenodo.18217176

Publications & Research Preprints
Gopalaswamy, N. (2026). Resource-Aware Evaluation of Quantum Error Mitigation Techniques Under Noisy Circuit Execution. Independent research preprint, Zenodo.
DOI: 10.5281/zenodo.24367149
Gopalaswamy, N. (2026). Understanding and Configuring Circuit Breakers in Distributed Systems Using Resilience4j. Independent technical research preprint, Zenodo.
DOI: 10.5281/zenodo.18217176

These are independent research outputs hosted on Zenodo and are not represented as peer-reviewed journal or conference publications.

Education
University of Southern California (USC)

M.S. in Computer Science · May 2018
Los Angeles, California, USA

B.M.S. College of Engineering

B.E. in Computer Science · June 2012
Bangalore, India

Graduate Research Project: Named Entity Recognition for Kannada

Developed named-entity recognition models for Kannada, a morphologically rich, low-resource language.
Explored Conditional Random Fields (CRF) with handcrafted linguistic features and Bi-LSTM+CNN architectures with character-aware embeddings.
Achieved macro-F1 scores of 74.61% with CRF and 73.54% with neural-network models.
Open-sourced the annotated corpus, pretrained word vectors, and trained models.
Academic Workshops & Training
Quantum Summer Cluster Workshop

Simons Institute for the Theory of Computing, University of California, Berkeley · 2025 & 2026

Participated in a week-long research workshop covering foundational topics in quantum algorithms, quantum complexity theory, and quantum information.

Artificial Intelligence Coursework

Instructors: Sebastian Thrun and Peter Norvig

Studied probabilistic reasoning, statistical learning algorithms, and mathematical foundations of artificial intelligence.

Professional Experience
Expedia Group

Software Development Engineer III · June 2018 – April 2026

Led the circuit-breaker strategy workstream within a VRBO checkout-stabilization initiative, contributing to a reduction in checkout-related revenue loss from approximately $15 million to $660,000.
Led migration of critical services from in-memory caching to distributed Redis infrastructure, improving fault tolerance, horizontal scalability, and resilience.
Designed high-throughput backend services and distributed caching architectures using Java, Kotlin, Spring Boot, Redis, and gRPC.
Led backend engineering for Expedia Rental Cars global-sale execution, enabling EMEA deal availability through integration with Titanium GDS.
Developed a machine-learning-driven hotel recommendation pipeline for Hotwire.com, contributing approximately $2 million in incremental gross profit.
Built and operated distributed services using AWS, Kafka, MongoDB, MySQL, and production observability platforms.
Mentored engineers in algorithms, distributed-systems design, and production reliability.
Novell / Micro Focus

Software Engineer · July 2012 – July 2016

Developed RESTful microservices for PlateSpin products supporting enterprise server monitoring and automated workload migration.
Designed synchronization APIs for workload-migration job states across desktop and web clients.
Improved workload-monitoring throughput by approximately 40% through configurable monitoring intervals.
Contributed to architectural refactoring, API design, code reviews, and enterprise software development.
Technical Skills
Area	Technologies and Methods
Quantum Computing	Qiskit, Qiskit Aer, Quantum Circuit Simulation, REM, ZNE, Richardson Extrapolation, Circuit Folding
Quantum Research	Noise Modeling, Experimental Design, Statistical Analysis, Circuit Verification, Reversible Logic
Programming	Python, Java, Kotlin, SQL, Verilog
Scientific Computing	NumPy, SciPy, pandas, Statistical Hypothesis Testing, Bootstrap Analysis
Distributed Systems	Microservices, Fault Tolerance, Circuit Breakers, REST, gRPC, Kafka, Redis
Tools & Platforms	Icarus Verilog, Git, GitHub, Docker, AWS
Mathematical Foundations	Linear Algebra, Probability, Statistics, Discrete Mathematics, Algorithms, Optimization Fundamentals
Academic & Technical Engagement
Open-Source Research Software

Developing reproducible quantum-computing experiments, benchmarking frameworks, and automated circuit-verification tools.

GitHub Profile

Technical Writing

Author of the Tech Stack 101 series covering distributed systems, resilience engineering, and software architecture.

Read on Medium

Technical Mentorship

Mentoring software engineers in algorithmic problem solving, system design, scalability, and production reliability.

Research Philosophy

I am interested in understanding how computational systems can be made more reliable, efficient, and verifiable.

My transition from large-scale distributed systems to quantum computing is motivated by a broader research interest:

How can we design, evaluate, and verify computational systems when resources are constrained and errors are unavoidable?

I hope to contribute to research that advances practical quantum computation through rigorous experimentation, resource-aware algorithm design, and reliable quantum-circuit execution.

Contact

I welcome opportunities to collaborate with researchers and academic groups working in quantum information science, quantum computing, quantum algorithms, and reliable computation.

GitHub: github.com/gnagarjun
LinkedIn: https://www.linkedin.com/in/gnagarjun/

Independent Researcher in Quantum Computing | Ph.D. Applicant | M.S. Computer Science, University of Southern California
