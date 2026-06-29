# Awesome LVLM Adversarial Examples [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of papers, resources, and repositories focused on adversarial examples and attacks against Large Vision-Language Models (LVLMs). This repository aims to provide a comprehensive overview of the latest research on LVLM vulnerabilities, defense mechanisms, and adversarial robustness.

## Table of Contents

- [About LVLMs](#about-lvlms)
- [Attack Types](#attack-types)
  - [Targeted Attacks](#targeted-attacks)
  - [Untargeted Attacks](#untargeted-attacks)
  - [Multi-Modal Attacks](#multi-modal-attacks)
  - [Defense & Robustness](#defense--robustness)
- [CVPR 2024-2026 Papers](#cvpr-2024-2026-papers)
- [Recent Worshops & Benchmarks](#recent-workshops--benchmarks)
- [Repository & Code](#repositories--code)
- [Related Resources](#related-resources)
- [Contributing](#contributing)
- [License](#license)

## About LVLMs

Large Vision-Language Models (LVLMs) such as CLIP, LLaVA, GPT-4V, and Gemini-Vision are powerful multimodal AI systems that combine visual and textual understanding capabilities. While these models show impressive performance across diverse tasks including VQA, image captioning, and visual reasoning, their robustness against adversarial attacks remains a critical open question.

## Attack Types

### Targeted Attacks

Attacks designed to make LVLMs produce specific incorrect outputs or behaviors.

#### 2026 Papers

1. **V-Attack: Targeting Disentangled Value Features for Controllable Adversarial Attacks on LVLMs**
   - Authors: Sen Nie, Jie Zhang, Jianxin Yan, Shiguang Shan, Xilin Chen
   - Year: 2026
   - Venue: CVPR 2026
   - URL: https://arxiv.org/abs/2511.20223
   - PDF: https://arxiv.org/pdf/2511.20223
   - Type: Targeted Attack
   - Description: Proposes a method for generating controllable adversarial attacks on LVLMs by targeting disentangled value features, enabling fine-grained control over model outputs.

2. **A Provable Energy-Guided Test-Time Defense Boosting Adversarial Robustness of Large Vision-Language Models**
   - Authors: Mujtaba Hussain Mirza, Antonio D'Orazio, Odelia Melamed, Iacopo Masi
   - Year: 2026
   - Venue: CVPR 2026 (Main Conference)
   - URL: https://arxiv.org/abs/2603.26984
   - PDF: https://arxiv.org/pdf/2603.26984
   - Type: Defense
   - Description: Presents a provable energy-guided test-time defense mechanism to boost adversarial robustness of LVLMs with theoretical guarantees.

3. **SIF: Semantically In-Distribution Fingerprints for Large Vision-Language Models**
   - Authors: Yifei Zhao, Qian Lou, Mengxin Zheng
   - Year: 2026
   - Venue: CVPR 2026
   - URL: https://arxiv.org/abs/2604.17041
   - PDF: https://arxiv.org/pdf/2604.17041
   - Type: Model Security
   - Description: Introduces semantically in-distribution fingerprints for LVLM ownership verification and unauthorized reuse detection.

4. **AGFT: Alignment-Guided Fine-Tuning for Zero-Shot Adversarial Robustness of Vision-Language Models**
   - Authors: Yubo Cui, Xianchao Guan, Zijun Xiong, Zheng Zhang
   - Year: 2026
   - Venue: CVPR 2026
   - URL: https://arxiv.org/abs/2603.29410
   - PDF: https://arxiv.org/pdf/2603.29410
   - Type: Defense/Robustness
   - Description: Proposes alignment-guided fine-tuning to improve zero-shot adversarial robustness of vision-language models.
   - Code: https://github.com/YuboCui/AGFT

5. **Finetune Like You Pretrain: Boosting Zero-shot Adversarial Robustness in Vision-language Models**
   - Authors: Songlong Xing, Weijie Wang, Zhengyu Zhao, Jindong Gu, Philip Torr, Nicu Sebe
   - Year: 2026
   - Venue: CVPR 2026 Findings
   - URL: https://arxiv.org/abs/2604.11576
   - PDF: https://arxiv.org/pdf/2604.11576
   - Type: Defense/Robustness
   - Description: Shows how finetuning strategies inspired by pretraining can enhance zero-shot adversarial robustness in VLMs.

6. **Benchmarking Vision-Language Models under Contradictory Virtual Content Attacks in Augmented Reality**
   - Authors: Yanming Xiu, Zhengyuan Jiang, Neil Zhenqiang Gong, Maria Gorlatova
   - Year: 2026
   - Venue: CVPR 2026 Findings
   - URL: https://arxiv.org/abs/2604.05510
   - PDF: https://arxiv.org/pdf/2604.05510
   - Type: Benchmark/Attack
   - Description: Introduces ContrAR benchmark for evaluating VLM robustness against contradictory virtual content attacks in AR environments.

7. **Dynamic Token Reweighting for Robust Vision-Language Models**
   - Authors: Tanqiu Jiang, Jiacheng Liang, Rongyi Zhu, Jiawei Zhou, Fenglong Ma, Ting Wang
   - Year: 2026
   - Venue: CVPR 2026
   - URL: https://arxiv.org/abs/2505.17132
   - PDF: https://arxiv.org/pdf/2505.17132
   - Type: Defense/Robustness
   - Description: Proposes dynamic token reweighting mechanism to improve robustness of vision-language models against adversarial perturbations.

#### 2025 Papers

1. **Structure-Guided Visual Perturbation Neutralization for LVLMs**
   - Authors: Yuanhe Zhang, Xueting Wang, YanBin Ren, Haoran Gao, Xinhan Zheng, Zhenhong Zhou, Fanyu Meng, Li Sun, Sen Su
   - Year: 2026 (May 2026 announced as May 2025)
   - URL: https://arxiv.org/abs/2605.27927
   - PDF: https://arxiv.org/pdf/2605.27927
   - Type: Defense
   - Description: Proposes structure-guided approach to neutralize visual perturbations and defend against pixel-level attacks on LVLMs.

2. **Unveiling the Fragility of Vision-Language Models: Multi-Modal Adversarial Synergy via Texture-Constrained Perturbations and Cross-Modal Optimization**
   - Authors: Xiang Fang, Wanlong Fang, Changshuo Wang
   - Year: 2026
   - Venue: AAAI 2026
   - URL: https://arxiv.org/abs/2605.26501
   - PDF: https://arxiv.org/pdf/2605.26501
   - Type: Targeted Attack
   - Description: Demonstrates fragility of VLMs through multi-modal adversarial attacks combining texture-constrained perturbations and cross-modal optimization.

3. **Adversarial Orthogonal Disentanglement for LVLM Hallucination Mitigation**
   - Authors: Ruoxi Cheng, Haoxuan Ma, Zhengfei Hai, Yiyan Huang, Ranjie Duan, Tianle Zhang, Xu Yang, Ziyi Ye, Xingjun Ma
   - Year: 2026
   - URL: https://arxiv.org/abs/2605.25377
   - PDF: https://arxiv.org/pdf/2605.25377
   - Type: Defense
   - Description: Proposes adversarial orthogonal disentanglement method to mitigate hallucination in LVLMs.

### Untargeted Attacks

Attacks aimed at causing arbitrary failures or degradation in LVLM performance.

1. **Seeing No Evil: Blinding Large Vision-Language Models to Safety Instructions via Adversarial Attention Hijacking**
   - Authors: Jingru Li, Wei Ren, Tianqing Zhu
   - Year: 2026
   - Venue: ACL 2026
   - URL: https://arxiv.org/abs/2604.10299
   - PDF: https://arxiv.org/pdf/2604.10299
   - Type: Untargeted/Jailbreak Attack
   - Description: Hijacks attention mechanisms to blind LVLMs to safety instructions, bypassing alignment safeguards.
   - Code: https://github.com/Landsayy/AttentionJailbreak

2. **Focus Matters: Phase-Aware Suppression for Hallucination in Vision-Language Models**
   - Authors: Sohyeon Kim, Sang Yeon Yoon, Kyeongbo Kong
   - Year: 2026
   - URL: https://arxiv.org/abs/2604.03556
   - PDF: https://arxiv.org/pdf/2604.03556
   - Type: Defense
   - Description: Addresses object hallucinations through phase-aware suppression of unreliable visual signals.

3. **If you're waiting for a sign... that might not be it! Mitigating Trust Boundary Confusion from Visual Injections on Vision-Language Agentic Systems**
   - Authors: Jiamin Chang, Minhui Xue, Ruoxi Sun, Shuchao Pang, Salil S. Kanhere, Hammond Pearce
   - Year: 2026
   - URL: https://arxiv.org/abs/2604.19844
   - PDF: https://arxiv.org/pdf/2604.19844
   - Type: Untargeted Attack
   - Description: Analyzes visual injection attacks on vision-language agents and proposes mitigation strategies.

### Multi-Modal Attacks

Attacks exploiting both visual and textual modalities simultaneously.

1. **VisualLeakBench: Auditing the Fragility of Large Vision-Language Models against PII Leakage and Social Engineering**
   - Authors: Youting Wang, Yuan Tang, Yitian Qian, Chen Zhao
   - Year: 2026
   - URL: https://arxiv.org/abs/2603.13385
   - PDF: https://arxiv.org/pdf/2603.13385
   - Type: Benchmark/Evaluation
   - Description: Introduces benchmark for evaluating PII leakage and social engineering attacks on LVLMs.

2. **Test-Time Attention Purification for Backdoored Large Vision Language Models**
   - Authors: Zhifang Zhang, Bojun Yang, Shuo He, Weitong Chen, Wei Emma Zhang, Olaf Maennel, Lei Feng, Miao Xu
   - Year: 2026
   - URL: https://arxiv.org/abs/2603.12989
   - PDF: https://arxiv.org/pdf/2603.12989
   - Type: Defense
   - Description: Addresses backdoor attacks on LVLMs through test-time attention purification.

3. **Models as Lego Builders: Assembling Malice from Benign Blocks via Semantic Blueprints**
   - Authors: Chenxi Li, Xianggan Liu, Dake Shen, Yaosong Du, Zhibo Yao, Hao Jiang, Linyi Jiang, Chengwei Cao, Jingzhe Zhang, RanYi Peng, Peiling Bai, Xiande Huang
   - Year: 2026
   - URL: https://arxiv.org/abs/2603.07590
   - PDF: https://arxiv.org/pdf/2603.07590
   - Type: Untargeted Attack
   - Description: Demonstrates how malicious outputs can be assembled from benign blocks via semantic blueprints in LVLMs.

4. **Grounding-Driven Attack: Improving Encoder-based Adversarial Transferability against Large Vision-Language Models**
   - Authors: Xinwei Zhang, Li Bai, Tianwei Zhang, Youqian Zhang, Qingqing Ye, Yingnan Zhao, Ruochen Du, Haibo Hu
   - Year: 2026
   - URL: https://arxiv.org/abs/2602.09431
   - PDF: https://arxiv.org/pdf/2602.09431
   - Type: Targeted Attack
   - Description: Improves transferability of encoder-based adversarial attacks against LVLMs through grounding-driven approach.

5. **Pushing the Frontier of Black-Box LVLM Attacks via Fine-Grained Detail Targeting**
   - Authors: Xiaohan Zhao, Zhaoyi Li, Yaxin Luo, Jiacheng Cui, Zhiqiang Shen
   - Year: 2026
   - URL: https://arxiv.org/abs/2602.17645
   - PDF: https://arxiv.org/pdf/2602.17645
   - Type: Untargeted/Black-box Attack
   - Description: Advances black-box attacks on LVLMs by targeting fine-grained details in images.
   - Code: https://github.com/vila-lab/M-Attack-V2

6. **Visual Memory Injection Attacks for Multi-Turn Conversations**
   - Authors: Christian Schlarmann, Matthias Hein
   - Year: 2026
   - URL: https://arxiv.org/abs/2602.15927
   - PDF: https://arxiv.org/pdf/2602.15927
   - Type: Untargeted Attack
   - Description: Demonstrates memory injection attacks in multi-turn conversation scenarios with LVLMs.

7. **PA-Attack: Guiding Gray-Box Attacks on LVLM Vision Encoders with Prototypes and Attention**
   - Authors: Hefei Mei, Zirui Wang, Chang Xu, Jianyuan Guo, Minjing Dong
   - Year: 2026
   - URL: https://arxiv.org/abs/2602.19418
   - PDF: https://arxiv.org/pdf/2602.19418
   - Type: Gray-box Attack
   - Description: Proposes prototype and attention-guided gray-box attacks on LVLM vision encoders.

8. **When and Where to Attack? Stage-wise Attention-Guided Adversarial Attack on Large Vision Language Models**
   - Authors: Jaehyun Kwak, Nam Cao, Boryeong Cho, Segyu Lee, Sumyeong Ahn, Se-Young Yun
   - Year: 2026
   - URL: https://arxiv.org/abs/2602.04356
   - PDF: https://arxiv.org/pdf/2602.04356
   - Type: Untargeted Attack
   - Description: Analyzes optimal timing and location of attacks on LVLMs using stage-wise attention guidance.

9. **Text is All You Need for Vision-Language Model Jailbreaking**
   - Authors: Yihang Chen, Zhao Xu, Youyuan Jiang, Tianle Zheng, Cho-Jui Hsieh
   - Year: 2026
   - URL: https://arxiv.org/abs/2602.00420
   - PDF: https://arxiv.org/pdf/2602.00420
   - Type: Jailbreak Attack
   - Description: Introduces Text-DJ, a text-only jailbreak attack bypassing visual-based LVLM defenses.

### Defense & Robustness

Research focused on defending LVLMs against adversarial attacks and improving robustness.

1. **VALD: Multi-Stage Vision Attack Detection for Efficient LVLM Defense**
   - Authors: Nadav Kadvil, Malak Fares, Ayellet Tal
   - Year: 2026
   - URL: https://arxiv.org/abs/2602.19570
   - PDF: https://arxiv.org/pdf/2602.19570
   - Type: Defense
   - Description: Proposes multi-stage vision attack detection framework for efficient LVLM defense.

2. **Detecting Misbehaviors of Large Vision-Language Models by Evidential Uncertainty Quantification**
   - Authors: Tao Huang, Rui Wang, Xiaofei Liu, Yi Qin, Li Duan, Liping Jing
   - Year: 2026
   - Venue: ICLR 2026
   - URL: https://arxiv.org/abs/2602.05535
   - PDF: https://arxiv.org/pdf/2602.05535
   - Type: Defense
   - Description: Uses evidential uncertainty quantification to detect misbehaviors in LVLMs.
   - Code: https://github.com/HT86159/EUQ

3. **On the Adversarial Robustness of Large Vision-Language Models under Visual Token Compression**
   - Authors: Xinwei Zhang, Hangcheng Liu, Li Bai, Hao Wang, Qingqing Ye, Tianwei Zhang, Haibo Hu
   - Year: 2026
   - Venue: ICML 2026
   - URL: https://arxiv.org/abs/2601.21531
   - PDF: https://arxiv.org/pdf/2601.21531
   - Type: Defense/Analysis
   - Description: Analyzes adversarial robustness implications of visual token compression in LVLMs.

4. **Crafting Adversarial Inputs for Large Vision-Language Models Using Black-Box Optimization**
   - Authors: Jiwei Guan, Haibo Jin, Haohan Wang
   - Year: 2026
   - Venue: EACL
   - URL: https://arxiv.org/abs/2601.01747
   - PDF: https://arxiv.org/pdf/2601.01747
   - Type: Attack
   - Description: Demonstrates black-box optimization methods for crafting adversarial inputs against LVLMs.

5. **Beyond Pixels: Semantic-aware Typographic Attack for Geo-Privacy Protection**
   - Authors: Jiayi Zhu, Yihao Huang, Yue Cao, Xiaojun Jia, Qing Guo, Felix Juefei-Xu, Geguang Pu, Bin Wang
   - Year: 2026
   - URL: https://arxiv.org/abs/2511.12575
   - PDF: https://arxiv.org/pdf/2511.12575
   - Type: Privacy-preserving Attack
   - Description: Uses semantic-aware typographic attacks to protect geolocation privacy against LVLM inference.

6. **Black-Box Membership Inference Attack for LVLMs via Prior Knowledge-Calibrated Memory Probing**
   - Authors: Jinhua Yin, Peiru Yang, Chen Yang, Huili Wang, Zhiyang Hu, Shangguang Wang, Yongfeng Huang, Tao Qi
   - Year: 2026
   - URL: https://arxiv.org/abs/2511.01952
   - PDF: https://arxiv.org/pdf/2511.01952
   - Type: Privacy Attack
   - Description: Proposes memory probing attack to infer LVLM training data membership.

7. **SHIELD: Suppressing Hallucinations In LVLM Encoders via Bias and Vulnerability Defense**
   - Authors: Yiyang Huang, Liang Shi, Yitian Zhang, Yi Xu, Yun Fu
   - Year: 2026
   - Venue: ICLR 2026
   - URL: https://arxiv.org/abs/2510.16596
   - PDF: https://arxiv.org/pdf/2510.16596
   - Type: Defense
   - Description: First work to trace hallucinations to encoder components and proposes defense mechanisms.

8. **SHIELD: Classifier-Guided Prompting for Robust and Safer LVLMs**
   - Authors: Juan Ren, Mark Dras, Usman Naseem
   - Year: 2026
   - URL: https://arxiv.org/abs/2510.13190
   - PDF: https://arxiv.org/pdf/2510.13190
   - Type: Defense
   - Description: Proposes classifier-guided prompting to increase LVLM robustness against adversarial attacks.

9. **SecureWebArena: A Holistic Security Evaluation Benchmark for LVLM-based Web Agents**
   - Authors: Zonghao Ying, Yangguang Shao, Jianle Gan, Gan Xu, Wenxin Zhang, Quanchen Zou, Junzheng Shi, Zhenfei Yin, Mingchuan Zhang, Aishan Liu, Xianglong Liu
   - Year: 2026
   - Venue: ACL
   - URL: https://arxiv.org/abs/2510.10073
   - PDF: https://arxiv.org/pdf/2510.10073
   - Type: Benchmark
   - Description: Comprehensive security evaluation benchmark for LVLM-based web agents.

10. **On Epistemic Uncertainty of Visual Tokens for Object Hallucinations in Large Vision-Language Models**
    - Authors: Hoigi Seo, Dong Un Kang, Hyunjin Cho, Joohoon Lee, Se Young Chun
    - Year: 2026
    - URL: https://arxiv.org/abs/2510.09008
    - PDF: https://arxiv.org/pdf/2510.09008
    - Type: Defense/Analysis
    - Description: Analyzes epistemic uncertainty of visual tokens as source of object hallucinations.

11. **CHAI: Command Hijacking against embodied AI**
    - Authors: Luis Burbano, Diego Ortiz, Qi Sun, Siwei Yang, Haoqin Tu, Cihang Xie, Yinzhi Cao, Alvaro A Cardenas
    - Year: 2026
    - Venue: IEEE SaTML
    - URL: https://arxiv.org/abs/2510.00181
    - PDF: https://arxiv.org/pdf/2510.00181
    - Type: Attack (Embodied AI)
    - Description: Demonstrates command hijacking attacks on LVLM agents in robotic and autonomous systems.

12. **ORCA: An Agentic Reasoning Framework for Hallucination and Adversarial Robustness in Vision-Language Models**
    - Authors: Chung-En Johnny Yu, Brian Jalaian, Nathaniel D. Bastian
    - Year: 2026
    - Venue: ICCBDC 2026
    - URL: https://arxiv.org/abs/2509.15435
    - PDF: https://arxiv.org/pdf/2509.15435
    - Type: Defense
    - Description: Proposes agentic reasoning framework to address hallucinations and improve adversarial robustness.

13. **How to make Medical AI Systems safer? Simulating Vulnerabilities, and Threats in Multimodal Medical RAG System**
    - Authors: Kaiwen Zuo, Zelin Liu, Raman Dutt, Ziyang Wang, Zhongtian Sun, Fan Mo, Pietro Liò
    - Year: 2026
    - Venue: ICASSP 2026
    - URL: https://arxiv.org/abs/2508.17215
    - PDF: https://arxiv.org/pdf/2508.17215
    - Type: Domain-specific Attack
    - Description: Studies vulnerabilities of LVLMs in medical AI through poisoning attacks.

14. **Drifting Away from Truth: GenAI-Driven News Diversity Challenges LVLM-Based Misinformation Detection**
    - Authors: Fanxiao Li, Jiaying Wu, Tingchao Fu, Yunyun Dong, Bingbing Song, Wei Zhou
    - Year: 2026
    - URL: https://arxiv.org/abs/2508.12711
    - PDF: https://arxiv.org/pdf/2508.12711
    - Type: Attack/Benchmark
    - Description: Analyzes challenge of GenAI-driven news diversity for LVLM-based misinformation detection.

15. **ContextGuard-LVLM: Enhancing News Veracity through Fine-grained Cross-modal Contextual Consistency Verification**
    - Authors: Sihan Ma, Qiming Wu, Ruotong Jiang, Frank Burns
    - Year: 2026
    - URL: https://arxiv.org/abs/2508.06623
    - PDF: https://arxiv.org/pdf/2508.06623
    - Type: Defense
    - Description: Proposes cross-modal contextual consistency verification for misinformation detection.

16. **SEAgent: Self-Evolving Computer Use Agent with Autonomous Learning from Experience**
    - Authors: Zeyi Sun, Ziyu Liu, Yuhang Zang, Yuhang Cao, Xiaoyi Dong, Tong Wu, Dahua Lin, Jiaqi Wang
    - Year: 2026
    - URL: https://arxiv.org/abs/2508.04700
    - PDF: https://arxiv.org/pdf/2508.04700
    - Type: Agent Robustness
    - Description: Addresses robustness challenges for LVLM-based computer use agents through self-evolution.
    - Code: https://github.com/SunzeY/SEAgent

17. **PRISM: Programmatic Reasoning with Image Sequence Manipulation for LVLM Jailbreaking**
    - Authors: Quanchen Zou, Zonghao Ying, Moyang Chen, Wenzhuo Xu, Yisong Xiao, Yakai Li, Deyue Zhang, Dongdong Yang, Zhao Liu, Xiangzheng Zhang
    - Year: 2026
    - URL: https://arxiv.org/abs/2603.09246 (Updated version)
    - PDF: https://arxiv.org/pdf/2607.21540
    - Type: Jailbreak Attack
    - Description: Uses programmatic reasoning with image sequences to jailbreak LVLM safety mechanisms.

18. **Resource Consumption Red-Teaming for Large Vision-Language Models**
    - Authors: Haoran Gao, Yuanhe Zhang, Zhenhong Zhou, Lei Jiang, Fanyu Meng, Yujia Xiao, Li Sun, Kun Wang, Yang Liu, Junlan Feng
    - Year: 2026
    - URL: https://arxiv.org/abs/2507.18053
    - PDF: https://arxiv.org/pdf/2507.18053
    - Type: Resource Exhaustion Attack
    - Description: Studies resource consumption attacks as attack vector for LVLMs.

19. **Cross-Modal Obfuscation for Jailbreak Attacks on Large Vision-Language Models**
    - Authors: Lei Jiang, Zixun Zhang, Zizhou Wang, Xiaobing Sun, Zhen Li, Liangli Zhen, Xiaohua Xu
    - Year: 2026
    - URL: https://arxiv.org/abs/2506.16760
    - PDF: https://arxiv.org/pdf/2506.16760
    - Type: Jailbreak Attack
    - Description: Proposes cross-modal obfuscation techniques for black-box jailbreak attacks.

20. **Fighting Fire with Fire (F3): A Training-free and Efficient Visual Adversarial Example Purification Method in LVLMs**
    - Authors: Yudong Zhang, Ruobing Xie, Yiqing Huang, Jiansheng Chen, Xingwu Sun, Zhanhui Kang, Di Wang, Yu Wang
    - Year: 2026
    - Venue: ACM Multimedia 2025 (Oral)
    - URL: https://arxiv.org/abs/2506.01064
    - PDF: https://arxiv.org/pdf/2506.01064
    - Type: Defense
    - Description: Training-free method for purifying visual adversarial examples in LVLMs.

21. **The Security Threat of Compressed Projectors in Large Vision-Language Models**
    - Authors: Yudong Zhang, Ruobing Xie, Xingwu Sun, Jiansheng Chen, Zhanhui Kang, Di Wang, Yu Wang
    - Year: 2026
    - Venue: EMNLP 2025 Findings
    - URL: https://arxiv.org/abs/2506.00534
    - PDF: https://arxiv.org/pdf/2506.00534
    - Type: Vulnerability Analysis
    - Description: Analyzes security implications of compressed visual projectors in LVLMs.

22. **AMIA: Automatic Masking and Joint Intention Analysis Makes LVLMs Robust Jailbreak Defenders**
    - Authors: Yuqi Zhang, Yuchun Miao, Zuchao Li, Liang Ding
    - Year: 2026
    - URL: https://arxiv.org/abs/2505.24519
    - PDF: https://arxiv.org/pdf/2505.24519
    - Type: Defense
    - Description: Lightweight inference-only defense using automatic masking and intention analysis.

23. **Seeing the Threat: Vulnerabilities in Vision-Language Models to Adversarial Attack**
    - Authors: Juan Ren, Mark Dras, Usman Naseem
    - Year: 2026
    - URL: https://arxiv.org/abs/2505.21967
    - PDF: https://arxiv.org/pdf/2505.21967
    - Type: Vulnerability Analysis
    - Description: Systematic representational analysis of why conventional defenses fail for VLMs.

24. **Benign-to-Toxic Jailbreaking: Inducing Harmful Responses from Harmless Prompts**
    - Authors: Hee-Seon Kim, Minbeom Kim, Wonjun Lee, Kihyun Kim, Changick Kim
    - Year: 2026
    - URL: https://arxiv.org/abs/2505.21556
    - PDF: https://arxiv.org/pdf/2505.21556
    - Type: Jailbreak Attack
    - Description: Demonstrates jailbreaking from benign prompts through optimization-based approach.

25. **VEAttack: Downstream-agnostic Vision Encoder Attack against Large Vision Language Models**
    - Authors: Hefei Mei, Zirui Wang, Shen You, Minjing Dong, Chang Xu
    - Year: 2026
    - URL: https://arxiv.org/abs/2505.17440
    - PDF: https://arxiv.org/pdf/2505.17440
    - Type: Vision Encoder Attack
    - Description: Proposes downstream-agnostic attacks targeting LVLM vision encoders.

26. **Blind Spot Navigation: Evolutionary Discovery of Sensitive Semantic Concepts for LVLMs**
    - Authors: Zihao Pan, Yu Tong, Weibin Wu, Jingyi Wang, Lifeng Chen, Zhe Zhao, Jiajia Wei, Yitong Qiao, Zibin Zheng
    - Year: 2026
    - URL: https://arxiv.org/abs/2505.15265
    - PDF: https://arxiv.org/pdf/2505.15265
    - Type: Vulnerability Discovery
    - Description: Uses evolutionary algorithms to discover sensitive semantic concepts for LVLM attacks.

27. **Fooling the LVLM Judges: Visual Biases in LVLM-Based Evaluation**
    - Authors: Yerin Hwang, Dongryeol Lee, Kyungmin Min, Taegwan Kang, Yong-il Kim, Kyomin Jung
    - Year: 2026
    - Venue: EMNLP 2025 Main
    - URL: https://arxiv.org/abs/2505.15249
    - PDF: https://arxiv.org/pdf/2505.15249
    - Type: Evaluation Attack
    - Description: First study on visual biases in LVLM-based evaluation and judgment systems.

28. **QAVA: Query-Agnostic Visual Attack to Large Vision-Language Models**
    - Authors: Yudong Zhang, Ruobing Xie, Jiansheng Chen, Xingwu Sun, Zhanhui Kang, Yu Wang
    - Year: 2026
    - Venue: NAACL 2025 Main
    - URL: https://arxiv.org/abs/2504.11038
    - PDF: https://arxiv.org/pdf/2504.11038
    - Type: Query-Agnostic Attack
    - Description: Proposes query-agnostic visual attacks applicable across different VQA queries.

## CVPR 2024-2026 Papers

Organized list of papers specifically accepted or submitted to CVPR in recent years:

### CVPR 2026 (Main Conference)

- **V-Attack: Targeting Disentangled Value Features for Controllable Adversarial Attacks on LVLMs** - https://arxiv.org/abs/2511.20223
- **A Provable Energy-Guided Test-Time Defense Boosting Adversarial Robustness of Large Vision-Language Models** - https://arxiv.org/abs/2603.26984
- **SIF: Semantically In-Distribution Fingerprints for Large Vision-Language Models** - https://arxiv.org/abs/2604.17041
- **AGFT: Alignment-Guided Fine-Tuning for Zero-Shot Adversarial Robustness of Vision-Language Models** - https://arxiv.org/abs/2603.29410
- **Dynamic Token Reweighting for Robust Vision-Language Models** - https://arxiv.org/abs/2505.17132

### CVPR 2026 (Findings Track)

- **Finetune Like You Pretrain: Boosting Zero-shot Adversarial Robustness in Vision-language Models** - https://arxiv.org/abs/2604.11576
- **Benchmarking Vision-Language Models under Contradictory Virtual Content Attacks in Augmented Reality** - https://arxiv.org/abs/2604.05510

## Recent Workshops & Benchmarks

1. **VisualLeakBench** - Benchmarking LVLM vulnerability to PII leakage and social engineering
2. **ContrAR** - Benchmark for evaluating VLM robustness against contradictory virtual content attacks
3. **SecureWebArena** - Security evaluation benchmark for LVLM-based web agents

## Repositories & Code

- **AttentionJailbreak** - https://github.com/Landsayy/AttentionJailbreak
- **AGFT** - https://github.com/YuboCui/AGFT
- **M-Attack-V2** - https://github.com/vila-lab/M-Attack-V2
- **EUQ** - https://github.com/HT86159/EUQ
- **SEAgent** - https://github.com/SunzeY/SEAgent

## Related Resources

### Survey Papers and Reviews

- Papers on adversarial examples in computer vision (general)
- Papers on robustness of language models
- Papers on multimodal machine learning safety

### Datasets and Benchmarks

- ImageNet-A for adversarial robustness
- COCO Captions for vision-language tasks
- VQA datasets for visual question answering

### Related Awesome Lists

- **Awesome Vision-Language Models** - Curated list of VLM papers and resources
- **Awesome Adversarial Machine Learning** - General adversarial ML research
- **Awesome Computer Vision** - General computer vision papers and resources

## Contributing

Contributions are welcome! If you would like to add papers, resources, or fix any issues:

1. Please open a pull request with your additions
2. Follow the existing format and organization
3. Ensure papers are sorted by year and venue
4. Include paper title, authors, year, venue, arXiv link, PDF link, type, and brief description
5. Add code repositories when available

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Last Updated**: June 29, 2026

This awesome list aims to provide a comprehensive resource for researchers interested in LVLM adversarial robustness and security. For the most up-to-date research, we recommend regularly checking arXiv and Conference proceedings websites.
