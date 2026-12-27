<div align="center">

# LinkedImm
### Linked data for immunological discovery

**Integrating heterogeneous immunological evidence through graph-based representations**

[2021 journal paper](https://doi.org/10.1186/s12859-021-04031-9) · [2019 BIBM paper](https://doi.org/10.1109/bibm47256.2019.8982986) · [AI-Ready Data](https://github.com/bukharilab/AI-Ready-Data)

</div>

## Research problem

Immunological evidence is distributed across biomedical sources with different representations. LinkedImm investigates graph-based integration to facilitate exploration and querying of heterogeneous immunological data, including vaccine-response research.

```mermaid
flowchart LR
 A[Immunological resources] --> B[Semantic integration]
 C[Experimental metadata] --> B
 D[Biomedical vocabularies] --> B
 B --> E[Linked data graph]
 E --> F[Integrated evidence queries]
 classDef teal fill:#d9f1ee,stroke:#087d80,color:#12313c;
 class B,E teal;
```

## Scientific publications

- Bukhari, Pawar, Mandell, Kleinstein & Cheung (2021). **LinkedImm: a linked data graph database for integrating immunological data.** BMC Bioinformatics 22, 105. [DOI](https://doi.org/10.1186/s12859-021-04031-9).
- Bukhari, Mandell, Kleinstein & Cheung (2019). **A linked data graph approach to integration of immunological data.** IEEE BIBM, 1742–1749. [DOI](https://doi.org/10.1109/bibm47256.2019.8982986).

This repository is a publication and discovery hub. The original implementation and related resources are described in the publications; no executable graph database or dataset is newly released here.

Related foundations: [CAIRR](https://github.com/bukharilab/CAIRR) · [CEDAR OnDemand](https://github.com/bukharilab/CEDAROnDemand) · [AIRR Community](https://github.com/airr-community/airr-standards) · [Research atlas](https://huggingface.co/spaces/BukhariLab/ResearchAtlas).

## Research project page

[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Project_page-efc04b?style=for-the-badge&logo=huggingface)](https://huggingface.co/spaces/BukhariLab/LinkedImm) [Bukhari Lab Research Atlas](https://huggingface.co/spaces/BukhariLab/ResearchAtlas) · [Lab portfolio](https://github.com/bukharilab)

**Trustworthy AI by Design — from data to deployment and beyond.**

## Explore this research

<a href="https://huggingface.co/spaces/BukhariLab/LinkedImm"><img src="https://github.com/bukharilab/bukharilab/raw/refs/heads/main/research-logo-LinkedImm.svg" width="250" alt="LinkedImm project identity"></a>

[![Hugging Face project](https://img.shields.io/badge/Hugging_Face-Project-DBA238?style=flat&logo=huggingface&logoColor=white)](https://huggingface.co/spaces/BukhariLab/LinkedImm) [![Research Atlas](https://img.shields.io/badge/Research-Atlas-1D6670?style=flat&logo=huggingface&logoColor=white)](https://huggingface.co/spaces/BukhariLab/ResearchAtlas)

- [Open-access paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC8385794/) · [Publisher DOI](https://doi.org/10.1186/s12859-021-04031-9)
- [2019 related study](https://pmc.ncbi.nlm.nih.gov/articles/PMC8547546/)
