<div align="center">

# Hi, I'm Donz 🐾

**From journalism to bits: LLM compression, editable memory, and low-level systems in C.**

<sub>从新闻学出发，走进比特的世界：大模型压缩、可编辑记忆，以及用 C 写的底层系统。</sub>

[![GitHub](https://img.shields.io/badge/GitHub-AvrovaDonz2026-181717?style=flat-square&logo=github)](https://github.com/AvrovaDonz2026)
[![X](https://img.shields.io/badge/X-@felificial-000000?style=flat-square&logo=x)](https://x.com/felificial)
[![Tokens Stats](https://tokens.ci/api/embed/AvrovaDonz2026/svg?graph=1&today=1&rank=total&tokens=compact&cost=compact)](https://tokens.ci/u/AvrovaDonz2026)

</div>

I studied journalism as an undergrad, then taught myself into LLMs and systems programming. These days I work on making models smaller, giving them memory they can edit, and building things close to the metal: C89 engines, compilers, and RISC-V operating systems. A journalist's habit stuck with me: check the evidence, and say plainly what a result does and doesn't show.

> 🐱 *Cat-approved code only. 只写猫主子点头的代码。*

## 🔭 Now working on

- 🧠 **MMLA (Memory-Mediated Learning Architecture)**: editable, bounded memory for language models, and [MMLA-Orbit-1B](https://huggingface.co/MMLA-ORG/MMLA-Orbit-1B), the first released MMLA model ([runtime](https://github.com/MMLA-org/MMLA-RSI), [report](https://arxiv.org/abs/2606.28876v4)).
- 🗜️ **LLM quantization**: NVFP4 / FP8 post-training quantization of Qwen for SGLang, including DGX Spark.
- 🐧 **MINIX on RISC-V 64**: porting MINIX 3 to RISC-V 64 on the QEMU virt platform.
- 🎮 **[n64gal](https://github.com/AvrovaDonz2026/n64gal)**: a C89 visual-novel engine with SIMD backends.

## 📦 Selected projects

### LLM & AI

| Project | What it is |
| --- | --- |
| [Mega-Quantification](https://github.com/AvrovaDonz2026/Mega-Quantification) | Post-training quantization of BF16 Hugging Face models into NVFP4 / FP8 checkpoints that SGLang loads directly, with recorded GPQA Diamond runs on DGX Spark. |
| [MMLA-org/mmla-memory](https://github.com/MMLA-org/mmla-memory) | The MMLA integrated technical report and companion theory papers on bounded, editable memory for reasoning. |
| [MMLA-org/MMLA-RSI](https://github.com/MMLA-org/MMLA-RSI) | Reference runtime for MMLA-RSI recursive adaptation, and the runtime that loads MMLA-Orbit-1B. |
| [CAT-YOKO](https://github.com/AvrovaDonz2026/CAT-YOKO) | A causal encoder-decoder MoE in the YOCO style, upcycled from MiniCPM5-2B and trained on ROCm. |

### Systems

| Project | What it is |
| --- | --- |
| [n64gal](https://github.com/AvrovaDonz2026/n64gal) | A library-first C89 engine for visual novels, with scalar, AVX2, NEON and RVV rendering backends. |
| [minix](https://github.com/AvrovaDonz2026/minix) | A MINIX 3 workspace with an in-progress RISC-V 64 port ("Minix Cat") that boots to a shell in QEMU. |
| [minix-tcc](https://github.com/AvrovaDonz2026/minix-tcc) | TinyCC with MINIX-targeted linker and sysroot compatibility. |
| [lfs-riscv](https://github.com/AvrovaDonz2026/lfs-riscv) | Build notes for a minimal bootable RISC-V 64 Linux with musl, BusyBox and GCC cross-compilation. |

### Web3

| Project | What it is |
| --- | --- |
| [SN111-D](https://github.com/AvrovaDonz2026/SN111-D) | Miner, validator and protocol code for Claims, a Bittensor subnet that extracts scientific claims from papers and links them to evidence. |
| [SN119-D](https://github.com/AvrovaDonz2026/SN119-D) | An offline, standard-library-only demo pipeline for a Bittensor SN119 data subnet: provenance, quality gates and policy simulation. |

### Web & Fun 🐾

| Project | What it is |
| --- | --- |
| [vdonzsi](https://github.com/AvrovaDonz2026/vdonzsi) | [v.donz.si](https://v.donz.si/): a fully static, peer-to-peer WebRTC app for video rooms, screen sharing, chat and file transfer. No accounts, no backend. |
| [KeepSilentForMe](https://github.com/AvrovaDonz2026/KeepSilentForMe) | 《请替我沉默》, a short narrative puzzle game about redacting the words a girl can't say, made for the NetEase Leihuo Game Jam. |
| [chapter-faust](https://github.com/AvrovaDonz2026/chapter-faust) | *Faust: The Knock*, a 3–5 minute, thirty-shot Chinese Faust adaptation staged in Godot 4. |
| [bbg-antiphon](https://github.com/AvrovaDonz2026/bbg-antiphon) | Antiphon · 对经, a BBG blog theme in archival paper, soot ink and terracotta. |
| [EatWhat](https://github.com/AvrovaDonz2026/EatWhat) | A static site that lists public product records side by side with their sources, without scoring or judging them. |

## 🧰 Tech stack

![C](https://img.shields.io/badge/C-C89-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![SGLang](https://img.shields.io/badge/SGLang-serving-4B8BBE?style=flat-square)
![NVFP4 / FP8](https://img.shields.io/badge/Quantization-NVFP4%20%2F%20FP8-76B900?style=flat-square&logo=nvidia&logoColor=white)
![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=flat-square&logo=riscv&logoColor=white)
![QEMU](https://img.shields.io/badge/QEMU-FF6600?style=flat-square)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478CBF?style=flat-square&logo=godotengine&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Bittensor](https://img.shields.io/badge/Bittensor-000000?style=flat-square)

## 📫 Contact

- GitHub: [@AvrovaDonz2026](https://github.com/AvrovaDonz2026)
- X / Twitter: [@felificial](https://x.com/felificial)

---

<div align="center">
<sub>🐾 Thanks for stopping by. The cat will see you out. 谢谢光临，猫会送你到门口。</sub>
</div>
