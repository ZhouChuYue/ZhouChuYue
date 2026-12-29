<div align="center">

<h2>Chuyue Zhou (周楚越)</h2>

<p>LLM Math Reasoning &amp; Post-Training @ ModelBest / OpenBMB</p>

<p>
  <samp>
    <a href="https://zhouchuyue.github.io">homepage</a> ·
    <a href="https://huggingface.co/datasets/openbmb/UltraData-Math">ultradata-math</a> ·
    <a href="https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B">minicpm5</a> ·
    <a href="https://huggingface.co/openbmb">openbmb</a> ·
    <a href="mailto:1363351303@qq.com">email</a>
  </samp>
</p>

</div>

I work on **LLM mathematical reasoning across the full stack** — tiered pre-training/mid-training data systems, long-CoT SFT & RL, olympiad-level open-ended theorem proving, and formal/tool-augmented mathematical reasoning.

M.Eng. & B.Eng. in Computer Science, **Soochow University** (2018–2025). Previously Research Intern at **Alibaba Tongyi Lab**.

### Open-Source Highlights

| Project | Role | Highlights | Links |
| :--- | :--- | :--- | :--- |
| **UltraData-Math** | First Author | 290B+ token tiered math corpus (L1/L2/L3); **#1 HF Datasets Trending** (Feb 2026) | [HF](https://huggingface.co/datasets/openbmb/UltraData-Math) · [Code](https://github.com/UltraData-OpenBMB/UltraData-Math) · [Paper](https://arxiv.org/abs/2602.09003) · [Spaces](https://huggingface.co/spaces/openbmb/UltraData-Math-L0-Parser) |
| **Ultra-FineWeb-L3 & L1** | Second Author (L3) / Co-Author (L1) | **600B+** EN/ZH L3 synthetic pre-training corpus & **1T+** L1 filtered Common Crawl corpus | [L3](https://huggingface.co/datasets/openbmb/Ultra-FineWeb-L3) · [L1](https://huggingface.co/datasets/openbmb/Ultra-FineWeb-L1) |
| **MiniCPM5-15B-A2.5B** | Math Direction Lead | Open-ended proof & reasoning MoE (**CMO 2026 123/126** gold medal, **IMO 2026 32/42**, **IMO-ProofBench 64.1**) | [Model](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) · [imo-harness](https://github.com/OpenBMB/MiniCPM/blob/main/eval/imo-harness/README.md) |
| **MiniCPM5-2B** | Core Math Contributor | On-device reasoning model (**AIME25/26 86.5/86.5**, **HMMT 63.8**, **MATH-500 94.6**) | [Model](https://huggingface.co/openbmb/MiniCPM5-2B) |
| **UltraData-SFT / RL** | Core Math Contributor | Verifiable long-CoT SFT (5.5M Math) & RLVR problem pool (32.4K Math, 37.7%) | [SFT-2605](https://huggingface.co/datasets/openbmb/UltraData-SFT-2605) · [RL-2609](https://huggingface.co/datasets/openbmb/UltraData-RL-2609) |
| **JustRL-II** | Second Author | 128K long-context math RL initialization, difficulty calibration & diagnostics | [Base Model](https://huggingface.co/openbmb/JustRL-II-base-model) |

### Publications & Technical Reports

- **JustRL II: Scaling Small LLMs to 128K Reasoning with a Critic**  
  Haoxuan Pan, **Chuyue Zhou**, Xin Li, et al. · *Technical Blog* (2026) · [[Model & Citation]](https://huggingface.co/openbmb/JustRL-II-base-model)
- **Data Science and Technology Towards AGI Part I: Tiered Data Management**  
  Yudong Wang\*, Zixuan Fu\*, Hengyu Zhao\*, Chen Zhao\*, **Chuyue Zhou**\*, et al. · *arXiv:2602.09003* (2026) · [[Paper]](https://arxiv.org/abs/2602.09003)
- **ALW: Adaptive Layer-Wise Contrastive Decoding Enhancing Reasoning Ability in Large Language Models**  
  Yuechi Zhou, **Chuyue Zhou**, Jianxin Zhang, Juntao Li, Min Zhang · *Findings of ACL 2025* · [[Paper]](https://aclanthology.org/2025.findings-acl.447/)
- **MiniCPM4: Ultra-Efficient LLMs on End Devices**  
  MiniCPM Team (**Chuyue Zhou**, co-author) · *arXiv:2506.07900* (2025) · [[Paper]](https://arxiv.org/abs/2506.07900)
- **The Benefits in Shallow: Merge Decoding Across Large Language Model Layers**  
  Yuechi Zhou\*, **Chuyue Zhou**\*, Wenjing Xie, Xinrui Wang, Jiuchang Chen, Zhenghua Ni, Juntao Li · *NLPCC 2024 (Oral, **Outstanding Paper**)* · [[Paper]](https://link.springer.com/chapter/10.1007/978-981-97-9434-8_30)
- **INFORM: Information eNtropy based multi-step reasoning FOR large language Models**  
  **Chuyue Zhou**, Wangjie You, Juntao Li, Jing Ye, Kehai Chen, Min Zhang · *EMNLP 2023 (Main)* · [[Paper]](https://aclanthology.org/2023.emnlp-main.216/)
