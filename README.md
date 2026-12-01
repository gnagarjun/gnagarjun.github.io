<table>
  <tr>
    <td width="160" align="center" valign="middle" style="border:none;">
      <img src="profile.JPG" width="140" style="border-radius: 50%;" alt="Nagarjun Gopalaswamy" />
    </td>
    <td valign="middle" style="border:none;">
      <h1 style="margin-top: 0;">Nagarjun Gopalaswamy</h1>
      <p><strong>Independent Researcher in Quantum Computing &amp; Computer Science</strong><br>
      📍 San Francisco Bay Area, California, USA<br>
      📧  🔗 <a href="https://github.com/gnagarjun">GitHub</a> · 💼 <a href="https://www.linkedin.com/in/nagarjun-gopalaswamy/">LinkedIn</a> · ✍️ <a href="https://medium.com/@nagarjungopalaswamy/list/tech-stack-101-51566ccfd725">Medium (Tech Stack 101)</a></p>
    </td>
  </tr>
</table>

> **Research Focus:** Quantum Error Mitigation, Reversible Circuit Verification, Resource-Aware Quantum Benchmarking, and Fault-Tolerant Computational Systems. Actively seeking Ph.D. research opportunities and academic collaborations.

---

## Research Work & Preprints

### 1. Resource-Aware Quantum Error Mitigation & Noise Characterization
*How do error mitigation methods perform when calibration overhead and noise-amplified circuit executions are strictly accounted for under fixed sampling budgets?*

* **Key Contributions:**
  * Built **QEM-Bench**, an open-source, reproducible benchmarking framework using Qiskit and Qiskit Aer to evaluate readout error mitigation (REM), zero-noise extrapolation (ZNE), and combined **REM+ZNE** across Bell, GHZ (3–8 qubits), and QAOA Max-Cut circuits.
  * Evaluated **8,532 simulated conditions** (255,960 estimates) across shot budgets from 256 to 16,384 under two accounting regimes: *equal primary shots* vs. *equal total sampling budgets*.
  * Demonstrated that combined **REM+ZNE-linear** achieves a **68% median RMSE reduction** under equal total budgets (vs. 54% for REM alone), whereas standalone ZNE often loses its accuracy advantage due to sampling overhead.
  * Identified noise-scaling bias in unweighted partial gate folding and introduced **error-weighted gate selection** using effective noise-scaling factors.
* **Artifacts:**
  * 📄 **Preprint:** *Resource-Aware Evaluation of Quantum Error Mitigation Techniques Under Noisy Circuit Execution* — [Zenodo DOI: 10.5281/zenodo.24367149](https://doi.org/10.5281/zenodo.24367149) (2026)
  * 💻 **Code & Reproducibility Suite:** [github.com/gnagarjun/qem-bench](https://github.com/gnagarjun/qem-bench)

---

### 2. Computational Verification of Reversible Gates & Self-Modifiable Circuits
*Can proposed self-modifiable reversible gate architectures preserve strict mathematical bijection while dynamically switching logic functions without rewiring?*

* **Key Contributions:**
  * Designed an automated hardware-verification pipeline combining **Verilog**, **Python**, and **Icarus Verilog** to audit claims in Fiske (*Self-Modifiable Reversible Circuits*, HICSS 2026).
  * Performed exhaustive 8-state input–output bijection testing of the published &sigma;<sub>3</sub> reversible gate truth table to verify unitary one-to-one mapping.
  * Validated control-signal switching between **NAND** and **NOR** logic realizations without physical rewiring across five structural research questions.
* **Artifacts:**
  * 💻 **Verification Framework:** [GitHub – Quantum Reversible Circuits Verification](https://github.com/gnagarjun) (2026)

---

### 3. Fault-Tolerant Distributed Systems & Resilience Engineering
*How do failure-isolation mechanisms prevent retry amplification and cascading instability in large-scale distributed and hybrid computational systems?*

* **Key Contributions:**
  * Analyzed circuit-breaker threshold sensitivity, retry storms, and oscillatory recovery dynamics in distributed microservice architectures using Resilience4j.
  * Formalized systematic configuration guidelines for failure isolation applicable to high-throughput distributed and hybrid classical–quantum pipelines.
* **Artifacts:**
  * 📄 **Manuscript:** *Circuit Breaker Configuration and Failure Mitigation in Distributed Microservice Architectures* — [Zenodo DOI: 10.5281/zenodo.18217176](https://doi.org/10.5281/zenodo.18217176) (2026)

---

## Technical Writing

* **Tech Stack 101 (Medium Series)** — [medium.com/@nagarjungopalaswamy/list/tech-stack-101](https://medium.com/@nagarjungopalaswamy/list/tech-stack-101-51566ccfd725)  
  An ongoing, year-plus technical blog series breaking down distributed systems architecture, event-driven messaging (Apache Kafka), resilience patterns, and foundational system design principles.

---

## Education & Academic Training

* **M.S. in Computer Science** — *University of Southern California (USC)*, Los Angeles, CA (2018)
  * *Graduate Research Project:* **Named Entity Recognition for Kannada** — Built a 145,000-token annotated corpus and trained CRF (74.61% macro-F1) and Bi-LSTM+CNN models for low-resource NLP.
* **B.E. in Computer Science** — *B.M.S. College of Engineering*, Bangalore, India (2012)
* **Quantum Summer Cluster Workshop** — *Simons Institute for the Theory of Computing, UC Berkeley* (2025 & 2026)

---

## Industry Engineering Highlights

* **Software Development Engineer III — Expedia Group** *(2018 – 2026)*
  * Led the circuit breaker strategy workstream within a multi-pronged VRBO checkout stabilization initiative, contributing to a reduction in checkout-related revenue loss from approximately $15 million to $660,000 through improved failure isolation and fast-fail behavior.
  * Led the migration of a critical VRBO service from in-memory caching to distributed Redis, improving fault tolerance, scalability, and resilience under peak load.
  * Collaborated across multiple engineering teams to diagnose and mitigate a large-scale event storm, designing a controlled recovery strategy that prevented cascading failures and enabled stable system restoration.
  * Led the design and implementation of migrating a monolithic service's in-memory cache to a centralized cache, including development of a gRPC client integrating the monolith with a data-domain microservice.
  * Led backend engineering for Expedia Rental Cars global sale execution, collaborating with Titanium GDS on API contract negotiations and enabling EMEA deal availability for the first time.
  * Designed and implemented a backend workflow integrating data science hotel-vibes models into Hotwire.com, contributing approximately $2 million in incremental gross profit.
  * Designed, developed, and operated distributed REST and gRPC services using Java, Kotlin, Spring Boot, Redis, MongoDB, MySQL, and Kafka.
  * Deployed and operated backend services on AWS using progressive deployment strategies and production observability tools, including Splunk and Datadog.
  * Championed AWS Batch adoption to modernize legacy workloads, improving scalability, operational flexibility, and cost efficiency.
  * Mentored engineers in algorithms, distributed systems, system design, scalability, and production reliability.
* **Software Engineer — Novell / Micro Focus** *(2012 – 2016)*
  * Engineered RESTful microservices and synchronization APIs for PlateSpin hypervisor/cloud workload migration, improving server-monitoring throughput by **~40%**.
