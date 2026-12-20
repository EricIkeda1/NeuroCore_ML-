# NeuroCore ML

A from-scratch neural-network learning project written in **Rattle** (Rust dialect), beginning with a small multilayer perceptron trained on XOR.

> **Status:** experimental scaffold. The source has not yet been compiled with the Rattle toolchain. This repository does not claim verified numerical correctness or formal proofs yet.

## Goals

- Implement a small dense neural network without an ML framework.
- Implement forward propagation, backpropagation, and gradient descent.
- Train and evaluate an XOR classifier.
- Add tests for numerical behavior and training convergence.
- Gradually move critical routines from the Rust dialect to native Rattle contracts and AnTT proofs.

## Current architecture

`2 → 4 → 1` multilayer perceptron:

- 2 input values
- 4 hidden neurons
- 1 output
- Rational activation: `f(x) = x / (1 + |x|)`
- Mean squared error objective
- Full-batch training over the four XOR samples

The targets are encoded as -1 and +1 to match the activation range.

## Repository layout

```text
.
├── BUILD.bazel
├── MODULE.bazel
├── README.md
└── src
    ├── activation.rt
    ├── main.rt
    └── network.rt
```

## Toolchain setup

Rattle is an experimental research preview. Its upstream project currently targets x86-64 Linux and documents a build environment with AVX2, Bazelisk, GCC, Rust toolchains, and substantial memory/disk requirements.

1. Set up an x86-64 Linux environment with AVX2 (WSL2 may work only if its environment meets the upstream requirements).
2. Clone the official Rattle repository next to this project:

   ```sh
   git clone https://github.com/anthropics/rattle.git ../rattle
   ```

3. From this project directory, run:

   ```sh
   bazel build //:neurocore_ml
   ```

The `MODULE.bazel` file uses a local path override to `../rattle`, matching the upstream project's documented external-module pattern.

## What is not claimed yet

- The code has not been compiled or executed in this repository's environment.
- Training convergence is not yet demonstrated.
- No formal AnTT proof currently establishes the network's mathematical behavior.
- Memory-safety verification and functional correctness are separate claims; a successful Rust-dialect build alone would not prove that the model learns XOR.

## Upstream references

- [Anthropic Rattle](https://github.com/anthropics/rattle)
- [Rattle guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)
- [Rattle examples](https://github.com/anthropics/rattle/tree/main/rattle/examples)
