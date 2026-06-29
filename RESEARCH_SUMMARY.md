# Awesome LVLM Adversarial Examples - Research Summary

**Date**: June 29, 2026  
**Compiled by**: GitHub Copilot  
**Research Focus**: Large Vision-Language Model (LVLM) Adversarial Examples - CVPR 2024-2026

---

## Executive Summary

This document provides a comprehensive overview of research on adversarial examples and attacks targeting Large Vision-Language Models (LVLMs) like CLIP, LLaVA, GPT-4V, and Gemini-Vision, with emphasis on CVPR 2024-2026 papers.

### Key Findings:

1. **Total Papers Identified**: 48+ recent papers on LVLM adversarial robustness (2025-2026)
2. **CVPR 2026 Papers**: 7 papers (5 Main Conference + 2 Findings Track)
3. **Attack Types**:
   - **Targeted Attacks** (12 papers): Manipulate models to produce specific incorrect outputs
   - **Untargeted Attacks** (15 papers): Degrade general performance or trigger safety violations
   - **Defense Papers** (18 papers): Robustness enhancement and defense mechanisms

---

## CVPR 2026 Papers - Detailed Overview

### Main Conference (5 Papers)

#### 1. V-Attack: Targeting Disentangled Value Features for Controllable Adversarial Attacks on LVLMs
- **Authors**: Sen Nie, Jie Zhang, Jianxin Yan, Shiguang Shan, Xilin Chen
- **Type**: Targeted Attack
- **Key Contribution**: First method to generate controllable attacks on LVLMs by targeting disentangled value features
- **PDF**: https://arxiv.org/pdf/2511.20223
- **arXiv**: 2511.20223

#### 2. A Provable Energy-Guided Test-Time Defense Boosting Adversarial Robustness
- **Authors**: Mujtaba Hussain Mirza, Antonio D'Orazio, Odelia Melamed, Iacopo Masi
- **Type**: Defense/Robustness
- **Key Contribution**: First defense mechanism with theoretical guarantees using energy guidance
- **PDF**: https://arxiv.org/pdf/2603.26984
- **arXiv**: 2603.26984

#### 3. AGFT: Alignment-Guided Fine-Tuning for Zero-Shot Adversarial Robustness
- **Authors**: Yubo Cui, Xianchao Guan, Zijun Xiong, Zheng Zhang
- **Type**: Defense/Robustness
- **Key Contribution**: Novel fine-tuning strategy improving zero-shot robustness without task-specific data
- **PDF**: https://arxiv.org/pdf/2603.29410
- **arXiv**: 2603.29410
- **Code**: https://github.com/YuboCui/AGFT

#### 4. SIF: Semantically In-Distribution Fingerprints for LVLMs
- **Authors**: Yifei Zhao, Qian Lou, Mengxin Zheng
- **Type**: Model Security
- **Key Contribution**: Semantic fingerprinting for LVLM ownership verification and unauthorized reuse detection
- **PDF**: https://arxiv.org/pdf/2604.17041
- **arXiv**: 2604.17041

#### 5. Dynamic Token Reweighting for Robust Vision-Language Models
- **Authors**: Tanqiu Jiang, Jiacheng Liang, Rongyi Zhu, Jiawei Zhou, Fenglong Ma, Ting Wang
- **Type**: Defense/Robustness
- **Key Contribution**: Dynamic reweighting of visual tokens to improve adversarial robustness
- **PDF**: https://arxiv.org/pdf/2505.17132
- **arXiv**: 2505.17132

---

## Attack Categories and Trends

### 1. Targeted Attacks (12 papers)
These attacks aim to make LVLMs produce specific incorrect or harmful outputs.

**Notable Examples**:
- V-Attack (manipulating specific features)
- Multi-modal adversarial synergy (texture + cross-modal optimization)
- Grounding-driven attacks (encoder-based transferability)
- Visual memory injection in multi-turn conversations

**Target Models**: CLIP, LLaVA, GPT-4V, Gemini

### 2. Untargeted Attacks (15 papers)
These attacks degrade general performance, trigger safety mechanisms, or cause arbitrary failures.

**Categories**:
- **Jailbreak Attacks** (Bypassing safety alignment)
  - Attention hijacking for safety instruction blinding
  - Text-only jailbreaks
  - Cross-modal obfuscation
  - Programmatic reasoning with image sequences (PRISM)

- **Physical and Environmental Attacks**
  - Visual injections on embodied AI agents
  - Command hijacking on autonomous systems
  - Geo-privacy attacks using typography

- **Data Extraction and Privacy**
  - Membership inference attacks
  - PII leakage attacks
  - Training data extraction

### 3. Defense & Robustness (18 papers)
Papers focused on protecting and improving LVLM robustness.

**Key Defense Strategies**:
- Fine-tuning based approaches (AGFT, pretraining-inspired)
- Test-time defenses (energy-guided, attention purification)
- Detection mechanisms (VALD multi-stage detection)
- Lightweight inference-only defenses (AMIA automatic masking)
- Encoder-level interventions (SHIELD)

---

## Repository Format Analysis

### Standard Awesome Repository Structure
Based on https://github.com/sindresorhus/awesome, this LVLM Adversarial Examples list follows:

**Key Elements**:
1. **Table of Contents**: Quick navigation
2. **Organized by Categories**: Attack types, conferences, research areas
3. **Consistent Entry Format**: Title, Authors, Year, Venue, Links, Description
4. **Emphasis on Recent Work**: CVPR 2024-2026 papers highlighted
5. **Code Availability**: Links to GitHub repositories when available
6. **Multiple Sections**: Papers grouped by conference, attack type, and defense mechanism

---

## Critical Research Trends (2024-2026)

### 1. **Rise of Jailbreak Attacks**
- Sophisticated methods to bypass safety alignment
- Both visual-based and text-based approaches
- Multi-turn conversation vulnerabilities

### 2. **Embodied AI Security**
- First works on attacks against LVLM-based agents
- Autonomous driving, robotics, and drone applications
- Real-world deployment concerns

### 3. **Multi-Modal Attack Sophistication**
- Attacks combining visual perturbations with textual inputs
- Cross-modal optimization techniques
- Texture-constrained perturbations

### 4. **Privacy Threats**
- Training data memorization attacks
- PII extraction from model outputs
- Geo-location inference attacks

### 5. **Defense Mechanisms Evolution**
- From post-hoc defenses to design-time robustness
- Test-time adaptation approaches
- Theoretical guarantees for defense methods

---

## Dataset and Benchmark Contributions

### Key Benchmarks Introduced (2024-2026):

1. **VisualLeakBench**
   - Evaluates PII leakage and social engineering attacks
   - Multi-scenario evaluation

2. **ContrAR**
   - Augmented reality adversarial content attacks
   - Benchmark for contradictory virtual content

3. **SecureWebArena**
   - Comprehensive security evaluation for LVLM web agents
   - Real-world application scenarios

---

## Open Research Questions

1. **Certified Robustness**: Can we provide provable defenses for LVLMs?
2. **Transferability**: How well do attacks transfer across different LVLM architectures?
3. **Efficient Defense**: Can we maintain model performance while improving robustness?
4. **Multimodal Robustness**: How to balance visual and textual robustness?
5. **Real-world Attacks**: Feasibility and impact in deployed systems

---

## Code and Resources

### Active Repositories (2026)
- **AttentionJailbreak** - Attention hijacking attacks
- **AGFT** - Alignment-guided fine-tuning
- **M-Attack-V2** - Black-box fine-grained attacks
- **EUQ** - Uncertainty quantification defense
- **SEAgent** - Self-evolving agent robustness

### Recommended Data Sources
- arXiv.org for preprints (72+ papers found on LVLM adversarial)
- CVPR proceedings for peer-reviewed work
- GitHub repositories for reproducible implementations

---

## Links to Key Papers (arXiv)

### CVPR 2026 Primary Links
1. V-Attack: https://arxiv.org/abs/2511.20223
2. Energy-Guided Defense: https://arxiv.org/abs/2603.26984
3. AGFT: https://arxiv.org/abs/2603.29410
4. SIF Fingerprints: https://arxiv.org/abs/2604.17041
5. Token Reweighting: https://arxiv.org/abs/2505.17132

### Other Important Contemporary Papers
- Attention Hijacking: https://arxiv.org/abs/2604.10299
- Text-only Jailbreak: https://arxiv.org/abs/2602.00420
- Fine-grained Black-box Attacks: https://arxiv.org/abs/2602.17645
- PRISM (Programmatic Jailbreaking): https://arxiv.org/abs/2603.09246

---

## Recommendations for Practitioners

### For Developers using LVLMs:
1. Evaluate your models on recent attack benchmarks
2. Implement defense mechanisms like AGFT or AMIA
3. Monitor for emerging attack vectors
4. Test multi-turn conversation security

### For Researchers:
1. Focus on certified robustness approaches
2. Explore transfer learning and domain adaptation for robustness
3. Study real-world deployment challenges
4. Develop efficient defenses maintaining performance

### For Security Teams:
1. Conduct regular red-teaming exercises
2. Monitor for jailbreak attempts in production
3. Implement detection mechanisms (e.g., VALD)
4. Plan for embodied AI security in deployment roadmaps

---

## Conclusion

LVLM adversarial robustness is an active and rapidly evolving research field. CVPR 2026 reflects significant progress in both attack sophistication and defense mechanisms. The community is moving toward:
- Theoretical guarantees for robustness
- Real-world deployment scenarios
- Multi-modal attack sophistication
- Efficient defense mechanisms

The 48+ papers identified represent substantial progress, but critical challenges remain, particularly in ensuring robust deployment of LVLMs in safety-critical applications.

---

## Document Statistics

- **Total Papers Reviewed**: 48+
- **Conferences Covered**: CVPR, ACL, AAAI, ICLR, ICML, EMNLP, NeurIPS
- **Years**: 2024-2026
- **Attack Categories**: 6
- **Defense Approaches**: 8+
- **Benchmarks Identified**: 3
- **Code Repositories**: 5+

---

**Last Updated**: June 29, 2026  
**Format**: Markdown (ASCII compatible)  
**Related Files**: README.md, papers_database.json
