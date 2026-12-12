# Deep Learning Optimizer Benchmarking — SGD, AdamW, Cautious AdamW, Muon & Cautious Muon

> **Controlled Multi-Seed PyTorch Benchmark on CIFAR-10 (ResNet-18 & ResNet-32)**  
> Trained checkpoints, notebooks, CSV logs, and plots hosted on Hugging Face: [**PrakharCodee/Cifar_Benchmark**](https://huggingface.co/PrakharCodee/Cifar_Benchmark/tree/main)

---

## Key Findings

- **Muon & Cautious Muon consistently outperform AdamW and SGD (momentum)** across both ResNet-18 and 3-seed ResNet-32 evaluations on CIFAR-10.
- On **ResNet-18**, **Cautious Muon** achieved the highest validation accuracy (**94.90%**), while **Muon** reached **94.87%** in **78,000 steps** — **21,000 steps faster** than SGD (99,000 steps, 93.87%).
- On **ResNet-32 (3-seed evaluation: seeds 7, 42, 123)**, **Cautious Muon** led best validation accuracy (**94.74% ± 0.14%**) and **Muon** achieved the highest final accuracy with the tightest variance (**94.64% ± 0.06%**).

---

## Benchmark Results

### 1. ResNet-18 (CIFAR-10)

| Optimizer | Best Val Acc (%) | Final Val Acc (%) | Best Step |
|---|---:|---:|---:|
| **Cautious Muon** | **94.90%** | 94.52% | 83,000 |
| **Muon** | 94.87% | **94.60%** | **78,000** |
| AdamW | 94.40% | 94.14% | 94,000 |
| Cautious AdamW | 94.21% | 94.12% | 98,000 |
| SGD (momentum) | 93.87% | 93.60% | 99,000 |

![ResNet-18 CIFAR-10 Optimizer Comparison](https://huggingface.co/PrakharCodee/Cifar_Benchmark/resolve/main/Resnet18/Resnet18/benchmark_cifar10_bar.png)

---

### 2. ResNet-32 Multi-Seed Evaluation (CIFAR-10, 3 Seeds: `7`, `42`, `123`)

| Optimizer | Best Val Acc (Mean ± Std) | Final Val Acc (Mean ± Std) | Seeds |
|---|---:|---:|---:|
| **Cautious Muon** | **94.74% ± 0.14%** | 94.33% ± 0.09% | 3 |
| **Muon** | 94.71% ± 0.05% | **94.64% ± 0.06%** | 3 |
| AdamW | 94.32% ± 0.09% | 94.02% ± 0.02% | 3 |
| Cautious AdamW | 94.21% ± 0.09% | 94.00% ± 0.03% | 3 |
| SGD (momentum) | 93.93% ± 0.21% | 93.64% ± 0.18% | 3 |

![ResNet-32 Multi-Seed Optimizer Benchmark](https://huggingface.co/PrakharCodee/Cifar_Benchmark/resolve/main/Resnet32/benchmark_resnet34_multiseed.png)

---

## Artifacts & Reproducibility (Hugging Face)

All trained PyTorch weights (`.pt`), per-epoch CSV logs, Jupyter notebooks, and charts are publicly archived on Hugging Face:

- **ResNet-18 Experiments:** [PrakharCodee/Cifar_Benchmark/Resnet18](https://huggingface.co/PrakharCodee/Cifar_Benchmark/tree/main/Resnet18/Resnet18)
- **ResNet-32 Multi-Seed Experiments:** [PrakharCodee/Cifar_Benchmark/Resnet32](https://huggingface.co/PrakharCodee/Cifar_Benchmark/tree/main/Resnet32)
- **Dataset Files:** [PrakharCodee/Cifar_Benchmark/data](https://huggingface.co/PrakharCodee/Cifar_Benchmark/tree/main/data)
