# Knowledge Base Update Log

## 2026-11-01

* **DDoS defense**: Added a DDoS detection and mitigation concept recording the largest single attack at up to approximately 750,000 unique source IP addresses, measured by Jordan's tools, with compromised and misconfigured hosts across attacks and customer service maintained; attack date, vector, bandwidth, and mitigation mechanics remain open.
* **OKF v0.2 metadata migration**: Replaced the legacy `timestamp` field with `generated.by` and `generated.at` in CDN Platform, Cloud Platform Experience, Local AI and ML Experience, Network Infrastructure, PrimeBGP, PrimeFlow, and Production Health Monitoring, keeping each timestamp as the last meaningful content update. Moved Open Source Contributions citations into frontmatter `sources` with source-keyed footnotes. No factual content changed.
* **Provenance correction**: Changed the DDoS concept's `generated.by` to `agent/claude-opus-5-5`, because the agent drafted the text from Jordan's confirmed answers; Jordan's confirmation remains in `verified`.

## 2026-08-11

* **ISPRIME technical leadership**: Confirmed that Jordan led major technical projects and engineering work throughout his entire time at ISPRIME, representing more than 15 years across the documented 2001-2014 and 2018-2019 tenures.
* **Leadership and project ownership**: Recorded leadership of as many as 10 employees and near-universal end-to-end ownership of ISPRIME projects, from unclear problem through architecture and implementation.
* **Advantive CI scope**: Recorded Azure Pipelines support for about 12 teams, including reusable workflows, pipeline templates, deployment gates, and self-hosted runners, with confirmed qualitative reductions in manual work and developer time plus quicker releases.
* **Developer productivity**: Recorded confirmed experience with large monorepo environments, remote builds through GitHub and Azure, GitHub Actions, Azure Pipelines, extensive CLI and developer-facing service development, GitHub automation, and container-orchestrated delivery.
* **Package ecosystems**: Recorded direct use of npm, Yarn, NuGet, pip, Poetry, Cargo, FreeBSD Ports and `pkg`, APT, `dpkg`, RPM, `yum`, Homebrew, and other package or dependency-management systems without inventing scale or outcomes.
* **Nix boundary**: Recorded that direct Nix-related exposure is limited to the merged cachix/secretspec contribution and does not support a claim of broad Nix/NixOS expertise or large-scale Nix package management.

## 2026-08-02

* **Cloud platforms**: Confirmed direct experience with AWS, Google Cloud Platform, and Microsoft Azure while preserving open questions about services, production scope, and ownership.
* **Production monitoring**: Recorded Jordan's personal authorship of numerous ISPRIME health-check and monitoring systems, including `sitecheck`, `slugd`, and `php-seclogd`, without inferring undocumented implementation or automation behavior.
* **Production network architecture**: Recorded multi-provider BGP, direct and exchange peering, privately lit dark-fiber links between PoPs, and large route/connection scope at ISPRIME.
* **CDN traffic steering**: Recorded that the CDN used anycast DNS and GeoDNS during different periods while preserving the open questions around Jordan's individual configuration and software ownership.
* **Multi-accelerator boundary**: Confirmed that Jordan has not run ML inference or training with a model partitioned across more than one GPU or other accelerator.

## 2026-08-01

* **Nexus**: Added the active personal AI-harness project, its TypeScript implementation, and the migration from Electron to Tauri; preserved “OS” as an unverified scope description pending architecture details.
* **Nexus architecture**: Expanded the project with its implemented local-first task engine, declarative multi-agent workflows, approval and default-deny permission systems, tool ecosystem, immutable audit model, OKF knowledge layer, model-routing controls, CLI, React Web UI, and Tauri desktop client.
* **Nexus terminology**: Confirmed “agentic operating system” as a control-plane description while explicitly excluding an unsupported claim that Nexus is a hardware-hosting kernel or conventional operating-system replacement.
* **Desktop architecture decision**: Recorded the early Electron-to-Tauri migration and its smaller footprint, lower memory use, faster startup, and capability-based security rationale without inventing project-specific measurements.
* **Local AI and ML**: Recorded at least two years of experience, much through personal projects, with hands-on LM Studio, llama.cpp, Ollama, and LM Studio Bionic plus familiarity with MLX, TensorFlow, Hugging Face Transformers, and CUDA.
* **Desktop applications**: Added Inform as a primarily C# desktop application Jordan worked on for DDI System, now Advantive, while leaving features and ownership scope open.
* **Inform integrations**: Added Jordan's confirmed work on WebCom and PrintCom connectivity to a UniVerse database backend, OAuth 2.0 email support, SellerCloud integration, and a product-catalog update integration whose product name remains unknown.
* **Performance engineering**: Recorded CPU profiling and optimization experience using GDB, Valgrind, and Linux perf; did not infer GPU profiling.
* **Open source**: Verified Jordan's merged cachix/secretspec pull request adding a Rust Azure Key Vault provider with authentication modes, validation, tests, documentation, and review-driven fixes.
* **Work location**: Confirmed that Jordan is willing and able to work in person in New York City.
* **Programming languages**: Recorded 20+ years centered on C, C++ used intermittently across that career, and approximately 20 years of periodic Python use without claiming continuous daily specialization or expert-level Python proficiency.
* **AI/ML evidence boundary**: Confirmed that Jordan has not modified inference-engine internals and has not profiled GPUs; retained CPU-focused profiling as the supported performance claim.

## 2026-07-31

* **PrimeBGP**: Added confirmed design and implementation ownership for a passive BGP4 speaker that accepted peering sessions, processed route updates, and stored prefixes in an in-memory red-black tree for policy-based rerouting.
* **PrimeFlow**: Added confirmed design and implementation ownership for a NetFlow v5 collector daemon with a modular processing pipeline and companion `pcap`-based flow generator.
* **Network infrastructure**: Recorded ISPRIME familiarity with Cisco, Juniper, and Foundry equipment; SNMP and NetFlow monitoring; and hands-on datacenter design, setup, migration, and operations.
* **Evidence boundaries**: Left languages, individual-tool deployment scale, routing topology, device models, specific configuration ownership, and unconfirmed protocols as open questions.
* **ISPRIME mentoring**: Recorded that Jordan created internal training documentation and trained the majority of ISPRIME employees over the years.
* **Leadership development**: Recorded that Jordan personally mentored two beginners over several years into technical experts and eventual ISPRIME leaders.
* **Evidence boundary**: Preserved trainee counts, leadership titles, training topics, and the mentees' later IT careers as qualitative or open details rather than inventing specifics.

## 2026-07-30

* **Advantive role**: Added confirmed current-role responsibilities covering Architecture Team participation, platform engineering, developer tooling, Docker, Kubernetes, Terraform, Azure DevOps, CI/CD, security scanning, shared libraries, documentation, and AI-assisted engineering workflows.
* **Evidence boundary**: Recorded that current evidence supports qualitative platform-workflow claims but not Kubernetes scheduler/control-plane ownership or quantified team impact.
* **OKF migration**: Upgraded the `knowledge/` bundle declaration and all indexed concepts from OKF v0.1 timestamp metadata to OKF v0.2 `generated.at` metadata.
* **Evidence boundaries**: Added or clarified evidence-quality sections for project, platform, technology-experience, career-timeline, and profile concepts without changing the underlying factual claims.
* **Governance**: Added ADR 0022 and updated the OKF conventions to cover v0.2 provenance, verification, freshness, structured sources, claim-level source footnotes, and attested computation.
* **PrimeHTTPD clarification**: Recorded that PrimeHTTPD was intentionally architected around the C10K concurrency problem and that Jordan selected a non-blocking, event-driven `kqueue` design as the most efficient approach for the problem.
* **Historical boundary**: Recorded the narrower, resume-safe context that Jordan was not aware of a publicly released event-driven web server solving the same need at the time, without claiming universal or industry-wide priority.
* **Evidence quality**: Classified PrimeHTTPD concurrency motivation, production scale, estimated infrastructure scale, and historical context; expanded open questions for dates and contemporaneous benchmark evidence.

## 2026-07-15

* **Creation**: Added Jordan Newman's professional-profile concept.
* **Confirmation**: Recorded `https://www.linkedin.com/in/jordan-newman-aa3b19b2/` as the canonical LinkedIn URL for future career artifacts.
* **Confirmation**: Recorded `https://github.com/phoem` as the canonical GitHub URL for future career artifacts.
* **Creation**: Added a confirmed career-timeline concept for employment dates and titles.
* **Correction**: Standardized Advantive to June 2022 - Present; DDI System to October 2021 - July 2022 as Senior Development Specialist; ISPRIME CEO to March 2018 - December 2019; DDI System (2017) to April 2017 - March 2018; and ISPRIME Owner and CIO to January 2001 - December 2014.
* **Synchronization**: Updated all three canonical generic resume sources to use the confirmed timeline.

## 2026-07-13

* **Creation**: Added a confirmed technology-experience concept for Kubernetes and container runtimes.
* **Clarification**: Recorded production Kubernetes workflow experience separately from experimental use of kubelet, containerd, and runc.
* **Boundary**: Recorded familiarity with NRI plugin development concepts without claiming that an NRI plugin has been written.
* **Resume update**: Updated the Netflix JR39731 resume with evidence-safe container runtime language.
* **Creation**: Added a confirmed Linux kernel experience concept.
* **Clarification**: Recorded strong Linux kernel familiarity while explicitly excluding Linux kernel-module authorship and upstream contribution claims.
* **Resume update**: Updated the Netflix JR39731 resume with accurate Linux-kernel positioning backed by production FreeBSD kernel development.

## 2026-07-12

* **Rename**: Renamed the repository from `MyResumes` to `CareerPortfolio`.
* **Migration**: Renamed the OKF bundle directory from `portfolio/` to `knowledge/`.
* **Documentation**: Updated workflow and repository references to use `phoem/CareerPortfolio` and `knowledge/`.

## 2026-07-11

* **Standardization**: Adopted Google Cloud Open Knowledge Format v0.1 for the project-knowledge bundle.
* **Documentation**: Added bundle navigation, local OKF conventions, and agent workflow requirements.
* **Update**: Converted existing project records to OKF concept documents with YAML frontmatter while preserving confirmed facts and open questions.
* **Creation**: Established project concepts for PrimeHTTPD, the CDN platform, VirtualDir, PrimeDump, PrimeDNSTop, KeepClean, StatCache, TAFOS, and the AVR smart smoke/CO2 detector.
