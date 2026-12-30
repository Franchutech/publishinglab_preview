<div align="center">

# Publishing Lab
### Multi-Agent Enterprise · Intelligent Editorial Automation

**A practical exploration of the fully virtual companies of the future.**

[![Project portfolio](https://img.shields.io/badge/EXPLORE_PROJECT-61375E?style=for-the-badge&logo=vercel&logoColor=white)](https://nebula-francellarojas.vercel.app/universe)
[![LinkedIn](https://img.shields.io/badge/CONTACT_FRANCELLA-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/francellarojascastillo/)

[![Publishing Lab virtual headquarters](assets/island.webp)](assets/island.webp)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![EPUB](https://img.shields.io/badge/EPUB-Editorial_production-587F34?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-Spatial_prototype-171717?style=flat-square&logo=threedotjs&logoColor=white)

</div>

## The vision

What would a company look like if its departments existed entirely in software and specialized agents coordinated the work?

Publishing Lab approaches that vision through a real editorial business workflow. Rather than relying on one prompt, it organizes research, planning, editorial production, quality control, distribution preparation and commercial follow-up into traceable stages. The virtual headquarters is the spatial expression of an evolving agent-coordinated enterprise.

## Two complementary layers

| Virtual headquarters | Inside the laboratory |
| :---: | :---: |
| [![Virtual headquarters](assets/island.webp)](assets/island.webp) | [![3D office interior](assets/interior.webp)](assets/interior.webp) |
| A prototype of a virtual enterprise that can evolve with its departments. | A rendered spatial prototype, separate from the operational workflow. |

*These are captures of the actual 3D prototype, not screenshots of a fully integrated autonomous business platform.*

The working operational layer is a private local Python application with a CEO console, workflow state, editorial tooling and persistent records. The spatial prototype represents the longer-term interface vision.

## Functional architecture

```mermaid
flowchart TD
    CEO["CEO · operational console"] --> ORCH["Workflow coordination"]
    ORCH --> MARKET["Market intelligence · opportunity research"]
    MARKET --> G1{"Commercial review"}
    G1 -->|Approved| EDIT["Editorial planning · writing · formatting"]
    EDIT --> QA["Quality review · artifact validation"]
    QA --> G2{"Editorial approval"}
    G2 -->|Revision| EDIT
    G2 -->|Approved| DIST["Distribution preparation"]
    DIST --> G3{"Publication authorization"}
    G3 -->|Manual release| PUB["Publishing platform"]
    PUB --> SALES["Sales tracking · reconciliation"]
    SALES --> CEO
    ORCH --> STATE[("Local SQLite records · workflow evidence")]
    QA --> STATE
```

The diagram illustrates functional roles and decision gates, not private agent prompts or proprietary workflow code. Specialized tasks exchange structured deliverables; the coordinator tracks the next valid step. Review states and exact artifact identity prevent stale approvals from carrying over to revised content. Human authorization is retained at publishing decisions.

## AI applied to production

| Business function | Practical implementation |
| :--- | :--- |
| Market intelligence | Research and contrast opportunities against commercial criteria before production. |
| Production | Structured editorial missions, manuscript and cover preparation, versioned outputs. |
| Quality assurance | EPUB structural checks, navigation and asset validation, evidence-based review. |
| Coordination | Stateful workflow, task handoffs, approval gates, traceability and controlled rework. |
| Commercial operations | Distribution drafts, normalized sales records and reconciliation. |
| Cost and data control | Local operational application; private assets and business records kept outside the public showcase. |

## Real outcome

**From research to a published digital product.** Editorial workflows built through Publishing Lab have supported Kindle publications with limited human intervention, including an illustrated mystery and puzzles book. This is tangible evidence of AI-enabled production rather than a chatbot demonstration alone.

### Published example · Family Detective Night

| Result | Details |
| :--- | :--- |
| **Title** | Family Detective Night: Six Illustrated Mysteries to Solve Together |
| **Format** | Illustrated interactive Kindle eBook, English edition |
| **Audience** | Young detectives ages 8–12 and their families |
| **Content** | Six mystery adventures, 18 puzzles and decoding challenges, hints and solutions |
| **Evidence** | [View the published listing on Amazon Kindle (Spain)](https://www.amazon.es/dp/B0HX198Q9S) |

[![View the published book](https://img.shields.io/badge/VIEW_PUBLISHED_BOOK-Amazon_Kindle-F3A847?style=for-the-badge&logo=amazon&logoColor=black)](https://www.amazon.es/dp/B0HX198Q9S)

The listing is a concrete example of an editorial product outcome, not a claim that the marketplace itself is fully automated.

The current local system supports editorial workflow and quality controls. Fully autonomous marketplace execution and a completely integrated 3D enterprise remain the product vision; publication and distribution are subject to approval. No private manuscripts, publishing account details, sales figures or commercial research are disclosed here.

The v0.25.0 release documentation records a **119-test Python run (114 passed, 5 skipped because private resources were not present)** and JavaScript syntax verification for the recent workflow release. This is a documented development verification, not a live marketplace integration test.

---

## Resumen en español

Publishing Lab explora la empresa virtual del futuro: agentes especializados que coordinan investigación, producción editorial, validación y operaciones comerciales. El resultado editorial publicado demuestra una aplicación real de la IA a la producción. La oficina 3D es el prototipo visual de esa visión.

## Source code & technical review

This public repository is a curated engineering case study. Implementation, editorial assets and internal business information are intentionally excluded.

**Recruiters and technical reviewers:** to request a code walkthrough, workflow demonstration or access for technical evaluation, contact **Francella Rojas** through her [interactive portfolio](https://nebula-francellarojas.vercel.app/) or [LinkedIn](https://www.linkedin.com/in/francellarojascastillo/).


<p align="center"><a href="https://github.com/Franchutech">Francella Rojas · GitHub</a> · <a href="https://nebula-francellarojas.vercel.app/">NÉBULA · Live portfolio</a></p>
