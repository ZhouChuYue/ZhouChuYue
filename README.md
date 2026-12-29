### Chuyue Zhou (周楚越)

Algorithm Researcher focusing on **LLM Mathematical Reasoning, Post-Training (SFT / RL), Formal Verification (Lean 4), and Scalable Data Systems**.

- **Current**: LLM Algorithm Researcher (Math Direction Lead) at **ModelBest / OpenBMB**
- **Background**: M.Eng. & B.Eng. in Computer Science, **Soochow University** (2018–2025); former Research Intern at **Alibaba Tongyi Lab**
- **Contact**: `1363351303@qq.com` · [Hugging Face (OpenBMB)](https://huggingface.co/openbmb)

---

### Selected Open-Source Work

- **[UltraData-Math](https://huggingface.co/datasets/openbmb/UltraData-Math)** (*First Author* · [Code](https://github.com/UltraData-OpenBMB/UltraData-Math) · [Paper](https://arxiv.org/abs/2602.09003) · [L0-Parser](https://huggingface.co/spaces/openbmb/UltraData-Math-L0-Parser) · [L3-Generator](https://huggingface.co/spaces/openbmb/UltraData-Math-L3-Generator))  
  290B+ token tiered mathematical pre-training & mid-training corpus (L1 / L2 / L3) with specialized math HTML parsing, quality curation, and multi-format synthesis. Reached **#1 on Hugging Face Datasets Trending** (Feb 2026).
- **[UltraData-SFT-2605](https://huggingface.co/datasets/openbmb/UltraData-SFT-2605)** & **[UltraData-RL-2609](https://huggingface.co/datasets/openbmb/UltraData-RL-2609)** (*Core Math Contributor*)  
  Large-scale verifiable long-CoT math SFT data (5.5M Math split) and RLVR math problem benchmark/pool (32.4K Math split, largest subset).
- **[MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)** & **[MiniCPM5-2B](https://huggingface.co/openbmb/MiniCPM5-2B)** (*Math Reasoning & Post-Training*)  
  Open-source on-device reasoning models (15B-A2.5B achieved **CMO 2026 123/126** gold medal; 2B reached **AIME25/26 86.5/86.5**). Contributed math data pipelines, curriculum SFT, critic-free RL (MGPO), open-ended math proof RL, and GVR evaluation.
- **[JustRL-II](https://huggingface.co/openbmb/JustRL-II-base-model)** (*Second Author / Math RL Data & Diagnostics*)  
  128K long-context math RL initialization, difficulty calibration, and training diagnostics.

---

### Publications & Technical Reports

- **JustRL II: Scaling Small LLMs to 128K Reasoning with a Critic**  
  Haoxuan Pan, **Chuyue Zhou**, Xin Li, et al. · *Technical Blog* (2026) · [[Model & Citation]](https://huggingface.co/openbmb/JustRL-II-base-model) · [[Data]](https://huggingface.co/datasets/openbmb/UltraData-RL-2609)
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
