# NeuroCore ML

A from-scratch neural-network engine written in **Rattle**, using its Rust dialect for the initial numerical implementation.

> **Status: experimental research project.** The current code has not yet been compiled or executed with the Rattle toolchain. No training accuracy or formal-correctness claim is made until the project is built and its tests pass.

## Current experiment: deep multiclass classification

The initial XOR demonstration has been upgraded to a deeper, reusable multilayer perceptron trained on a generated three-class spiral dataset.

### Architecture

`2 → 32 → 32 → 3`

- 2 input features
- 2 hidden dense layers, each with 32 neurons
- 3 output classes
- ReLU hidden activations
- Numerically stabilized softmax output
- Categorical cross-entropy objective
- Backpropagation
- Adam optimizer with bias correction
- Deterministic Xavier-style weight initialization
- Deterministic train/validation split
- Validation accuracy and loss
- 3 × 3 confusion matrix

The spiral dataset is generated in code, so the first experiment does not require downloading external data.

## Project structure

```text
.
├── BUILD.bazel
├── MODULE.bazel
├── README.md
└── src/
    ├── activation.rt
    ├── dataset.rt
    ├── main.rt
    ├── metrics.rt
    └── network.rt
```

## Build environment

Rattle is an experimental research preview. Follow the official setup instructions and ensure the machine meets the upstream Linux x86-64 and AVX2 requirements.

This project expects the Rattle repository to be cloned next to this repository:

```sh
git clone https://github.com/anthropics/rattle.git ../rattle
bazel build //:neurocore_ml
```

The local Bazel module override in `MODULE.bazel` points to `../rattle`.

## Current limitations

- The code has not yet been compiled against the official Rattle toolchain.
- The implementation uses the Rust dialect; it is not yet a fully native Rattle implementation.
- The optimizer currently applies Adam updates per sample (online Adam), not accumulated mini-batches.
- The dataset is synthetic and deterministic; there is no external dataset loader yet.
- No formal AnTT proofs have been added.
- Convergence and generalization must be measured after running the experiment.

## Roadmap

1. Compile and fix compatibility issues against the official Rattle version.
2. Add gradient-check tests using finite differences.
3. Add deterministic shuffling and mini-batch gradient accumulation.
4. Add CSV dataset loading and a real benchmark dataset.
5. Add model serialization and inference-only mode.
6. Specify and prove selected invariants with AnTT contracts.
7. Benchmark performance and document reproducible results.

## Upstream

- [Anthropic Rattle](https://github.com/anthropics/rattle)
- [Rattle guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)
- [Rattle examples](https://github.com/anthropics/rattle/tree/main/rattle/examples)
