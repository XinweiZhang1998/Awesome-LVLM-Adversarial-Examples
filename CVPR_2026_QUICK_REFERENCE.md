# CVPR 2024-2026 LVLM Adversarial Examples - Quick Reference

## CVPR 2026 Accepted Papers (7 Total)

### Main Conference (5 Papers)

| # | Paper Title | Authors | Type | arXiv | PDF | Code |
|---|---|---|---|---|---|---|
| 1 | V-Attack: Targeting Disentangled Value Features | Nie et al. | Targeted Attack | 2511.20223 | [PDF](https://arxiv.org/pdf/2511.20223) | - |
| 2 | Provable Energy-Guided Test-Time Defense | Mirza et al. | Defense | 2603.26984 | [PDF](https://arxiv.org/pdf/2603.26984) | - |
| 3 | AGFT: Alignment-Guided Fine-Tuning | Cui et al. | Defense | 2603.29410 | [PDF](https://arxiv.org/pdf/2603.29410) | [GitHub](https://github.com/YuboCui/AGFT) |
| 4 | SIF: Semantically In-Distribution Fingerprints | Zhao et al. | Model Security | 2604.17041 | [PDF](https://arxiv.org/pdf/2604.17041) | - |
| 5 | Dynamic Token Reweighting | Jiang et al. | Defense | 2505.17132 | [PDF](https://arxiv.org/pdf/2505.17132) | - |

### Findings Track (2 Papers)

| # | Paper Title | Authors | Type | arXiv | PDF | Code |
|---|---|---|---|---|---|---|
| 6 | Finetune Like You Pretrain | Xing et al. | Defense | 2604.11576 | [PDF](https://arxiv.org/pdf/2604.11576) | - |
| 7 | Benchmarking VLMs under ContrAR Attacks | Xiu et al. | Benchmark | 2604.05510 | [PDF](https://arxiv.org/pdf/2604.05510) | - |

---

## Paper Summaries (CVPR 2026 Main Conference)

### 1. V-Attack: Targeting Disentangled Value Features for Controllable Adversarial Attacks on LVLMs
- **Authors**: Sen Nie, Jie Zhang, Jianxin Yan, Shiguang Shan, Xilin Chen
- **arXiv ID**: 2511.20223
- **PDF**: https://arxiv.org/pdf/2511.20223
- **Contribution**: First method enabling fine-grained control over LVLM outputs by targeting disentangled value features
- **Attack Category**: Targeted
- **Key Innovation**: Disentanglement-based controllable attack framework
- **Target Models**: General LVLMs including CLIP, LLaVA
- **Evaluation Metrics**: Control accuracy, output diversity
- **Benchmark**: Evaluated on multiple LVLM architectures

---

### 2. A Provable Energy-Guided Test-Time Defense Boosting Adversarial Robustness
- **Authors**: Mujtaba Hussain Mirza, Antonio D'Orazio, Odelia Melamed, Iacopo Masi
- **arXiv ID**: 2603.26984
- **PDF**: https://arxiv.org/pdf/2603.26984
- **Contribution**: First test-time defense with theoretical robustness guarantees
- **Defense Mechanism**: Energy-guided optimization
- **Key Innovation**: Provable defense with mathematical guarantees
- **Robustness Improvement**: Significant improvement against various attack types
- **Computational Cost**: Minimal overhead at test time

---

### 3. AGFT: Alignment-Guided Fine-Tuning for Zero-Shot Adversarial Robustness
- **Authors**: Yubo Cui, Xianchao Guan, Zijun Xiong, Zheng Zhang
- **arXiv ID**: 2603.29410
- **PDF**: https://arxiv.org/pdf/2603.29410
- **Code**: https://github.com/YuboCui/AGFT
- **Contribution**: Fine-tuning strategy improving zero-shot robustness without task-specific data
- **Key Innovation**: Alignment-guided curriculum for robust learning
- **Transfer Learning**: Strong transfer to unseen attack types
- **Trade-offs**: Maintains model performance on clean data
- **Application Scenarios**: Applicable to any VLM architecture

---

### 4. SIF: Semantically In-Distribution Fingerprints for Large Vision-Language Models
- **Authors**: Yifei Zhao, Qian Lou, Mengxin Zheng
- **arXiv ID**: 2604.17041
- **PDF**: https://arxiv.org/pdf/2604.17041
- **Contribution**: Semantic fingerprint system for LVLM ownership verification
- **Security Application**: Model protection against unauthorized usage
- **Detection Approach**: In-distribution fingerprints (harder to forge than OOD)
- **Robustness**: Resistant to common adaptive attacks
- **Practical Impact**: Protects intellectual property of LVLM providers

---

### 5. Dynamic Token Reweighting for Robust Vision-Language Models
- **Authors**: Tanqiu Jiang, Jiacheng Liang, Rongyi Zhu, Jiawei Zhou, Fenglong Ma, Ting Wang
- **arXiv ID**: 2505.17132
- **PDF**: https://arxiv.org/pdf/2505.17132
- **Contribution**: Dynamic reweighting of visual tokens during inference for robustness
- **Innovation**: Adaptive token importance estimation
- **Efficiency**: Can be applied without retraining
- **Performance**: Maintains clean data accuracy while improving robustness
- **Versatility**: Compatible with different LVLM variants

---

## Finding Track Papers (CVPR 2026)

### 6. Finetune Like You Pretrain: Boosting Zero-shot Adversarial Robustness
- **Authors**: Songlong Xing, Weijie Wang, Zhengyu Zhao, Jindong Gu, Philip Torr, Nicu Sebe
- **Venue**: CVPR 2026 Findings
- **Key Insight**: Pretraining-inspired fine-tuning significantly improves zero-shot robustness
- **Practical Value**: Easy-to-implement strategy for practitioners
- **Evaluation**: Tested on multiple attack benchmarks

### 7. Benchmarking Vision-Language Models under Contradictory Virtual Content Attacks in AR
- **Authors**: Yanming Xiu, Zhengyuan Jiang, Neil Zhenqiang Gong, Maria Gorlatova
- **Venue**: CVPR 2026 Findings
- **Benchmark**: ContrAR - for evaluating VLM robustness in AR contexts
- **Practical Application**: Important for real-world AR deployments
- **Attack Scenarios**: Contradictory virtual vs. real content

---

## Additional Notable Papers (Contemporary 2025-2026)

### Related to CVPR Research Directions

1. **Seeing No Evil**: Attention hijacking for safety bypassing (ACL 2026)
2. **Text is All You Need**: Text-only jailbreaking (2026)
3. **Pushing the Frontier**: Fine-grained black-box attacks (2026)
4. **PRISM**: Programmatic reasoning for jailbreaking (2026)
5. **Fighting Fire with Fire**: Training-free defense (ACM Multimedia 2025, Oral)

---

## Attack Type Distribution (CVPR 2026)

| Type | Count | Examples |
|---|---|---|
| Targeted Attacks | 2 | V-Attack, fine-grained detail targeting |
| Defense/Robustness | 4 | Energy-guided, AGFT, Token Reweighting, Fingerprints |
| Evaluation/Benchmark | 1 | ContrAR benchmark |
| **Total** | **7** | |

---

## Defense Mechanisms Emphasized in CVPR 2026

1. **Test-Time Defenses** (Energy-Guided)
   - Provable guarantees
   - Minimal computational overhead
   - Compatible with any LVLM

2. **Fine-Tuning Strategies** (AGFT)
   - Alignment-guided curriculum
   - Zero-shot robustness transfer
   - No task-specific data needed

3. **Token-Level Adaptation** (Dynamic Reweighting)
   - Adaptive importance estimation
   - Inference-time application
   - Performance preservation

4. **Model Security** (SIF Fingerprints)
   - Semantic in-distribution fingerprints
   - Intellectual property protection
   - Ownership verification

---

## Evaluation Metrics Used

### Robustness Metrics
- Attack success rate (ASR)
- Robust accuracy
- Certified robustness bounds
- Transferability rates

### Performance Metrics
- Clean accuracy preservation
- Computational overhead
- Memory requirements
- Inference latency

---

## Recommended Reading Order

**For Practitioners**:
1. AGFT (easy to implement)
2. Dynamic Token Reweighting (inference-time)
3. Energy-Guided Defense (theoretical grounding)

**For Researchers**:
1. V-Attack (novel attack paradigm)
2. SIF (security perspective)
3. Benchmark paper (evaluation methodology)

**For Security Teams**:
1. Energy-Guided Defense (proven robustness)
2. SIF (IP protection)
3. ContrAR (real-world scenarios)

---

## Key Statistics

- **Total CVPR 2026 Papers**: 7
- **Acceptance Rate Focus**: Defense-oriented (5/7 are defense or security papers)
- **Code Available**: 1/7 (AGFT)
- **Theoretical Guarantees**: 1/7 (Energy-Guided)
- **Benchmark Contributions**: 1/7 (ContrAR)

---

## arXiv Links (All Papers)

```
V-Attack: https://arxiv.org/abs/2511.20223
Provable Defense: https://arxiv.org/abs/2603.26984
AGFT: https://arxiv.org/abs/2603.29410
SIF: https://arxiv.org/abs/2604.17041
Token Reweighting: https://arxiv.org/abs/2505.17132
Finetune Strategy: https://arxiv.org/abs/2604.11576
ContrAR Benchmark: https://arxiv.org/abs/2604.05510
```

---

## Related Conferences with LVLM Safety Papers (2026)

- **ACL 2026**: Attention hijacking, jailbreaking research
- **AAAI 2026**: Multi-modal adversarial approaches
- **ICLR 2026**: Robustness and uncertainty quantification
- **ICML 2026**: Token compression and robustness
- **EMNLP 2025**: Evaluation biases, compressed projectors
- **IEEE SaTML 2026**: Embodied AI security

---

**Document Last Updated**: June 29, 2026
**Format**: Markdown
**Purpose**: Quick reference for CVPR 2024-2026 LVLM adversarial research
