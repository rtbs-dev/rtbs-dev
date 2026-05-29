I recover hidden structure from noisy, human-generated observations — then build open-source toolkits so other researchers can use the math without needing to derive it themselves. Along the way I picked up a PhD in Mechanical Engineering, spent seven years at NIST, and co-founded a community I'm still proud of.

The core loop: apply a mathematical result — *spanning forest distributions*, sparsity, Riemannian geometry — to an inference problem people are solving with heuristics. Build a prototype. Realize nobody has actually implemented this. Ship a library.

---

### Toolkits

**[Forest Pursuit](https://dissertation.rtbs.dev/)** — Algorithm for recovering *dependency structure* from node activation co-occurrence data in near-linear time, correcting the systematic clique bias that standard co-occurrence methods introduce.

**[MENDR](https://github.com/usnistgov/MENDR)** — *Measurement Error in Network Diffusion Datasets for Reconstruction.* A benchmark for your benchmarks — community metrology dataset for evaluating network recovery algorithms under known ground truth. Built with data versioning and unit tests.

**[nestor](https://pages.nist.gov/nestor/)** — Human-in-the-loop annotation toolkit for technical short text. 40k+ PyPI downloads. Adopted nationally and internationally. GE Digital R&D cited a Nestor-inspired workflow at $1.5M/yr in savings at a nuclear facility — not the most interesting metric, but the most legible one.

**[affinis](https://pages.nist.gov/affinis)** — Inference of dependency structure from binary co-occurrence data. 100–1000x faster than equivalent Scikit-Learn tooling. Part of a toolkit ecosystem alongside Contingency and MENDR.

**[Contingency](https://pages.nist.gov/Contingency)** — Vectorized, batched binary contingency metrics. Exists because the thesis computations were taking days.

---

### Research interests

*Methods:* sparsity in graphical models, spanning forest distributions, preference elicitation, geometric ML, Bayesian network inference — applied mathematics that encodes elegantly.

*Domains:* computational humanities and cultural informatics — knowledge graphs, provenance networks, archaeological field data, museum informatics. Also ML metrology and human-AI teaming as a systems engineering problem.

The overlap is not accidental. Recovering what structure actually exists from noisy expert observations is the same problem whether the data is a maintenance log, an archaeologist's field note, or an annotated archive.

---

### Selected publications

- Sexton, R.T.B., *Measuring Network Dependencies from Node Activations*. PhD dissertation, UMD, 2025. [doi:10.13016/O252-LFMI](https://doi.org/10.13016/O252-LFMI)
- Sexton & Fuge, "Using Semantic Fluency Models Improves Network Reconstruction Accuracy of Tacit Engineering Knowledge." ASME IDETC 2019. **Distinguished Paper Award.**
- Dima, Lukens, Hodkiewicz, Sexton, Brundage, "Adapting natural language processing for technical text." *Applied AI Letters*, 2021.
- Sexton & Brundage, "Nestor: A Tool for Natural Language Annotation of Short Texts." *Journal of Research of NIST*, 2019.

25+ peer-reviewed publications. [Google Scholar](https://scholar.google.com/citations?user=MzK46okAAAAJ&hl=en) · [ORCID](https://orcid.org/0000-0001-5904-2887)

---

### Community

Co-founded the [Technical Language Processing Community of Interest](https://www.nist.gov/el/technical-language-processing-community-interest) (2020–present) because I kept watching manufacturing, biomedical, and cultural heritage researchers solve the same NLP problems without finding each other. Now we run annual workshops drawing 80–100+ attendees from academia, government, and industry.

Adjunct faculty, Georgetown University, PPOL 628 "Text as Data" (2022) — built an [open textbook](https://tlp-coi.github.io/text-data-course) from scratch on the conviction that machine learning is engineering practice, not mysticism. Reproducible by design; each chapter ships with DVC-backed data loaders.

Member, Women in Network Science.

---

Also: board games that reward system thinking, baking as edible applied chemistry, Metroidvanias that respect the player's intelligence, and a garden whose lessons in graph theory are delivered the old-fashioned way — patience and root structure.

> "A desire path is no more than the trace of a decision—less than that, an impulse—to find a new way to join what we know with what we have yet to discover."
> <sub>—David Farrier</sub>

---

### Contact

- Email: rachael@tsexton.me
- LinkedIn: [rtbs-dev](https://linkedin.com/in/rtbs-dev)
- NIST profile: [nist.gov/people/rachael-t-sexton](https://www.nist.gov/people/rachael-t-sexton)
- Dissertation: [dissertation.rtbs.dev](https://dissertation.rtbs.dev)