## Gemma3:4B NV - Text-only Inference Model

NV stands for No Vision. A text-only Ollama package of Google's Gemma3:4B model. 

## What is this?

This community package makes Google's original Gemma 3:4B language-model component 
available for local text-only inference in hardware-constrained environments.

By excluding the separately packaged vision component, it provides an opportunity 
for more users to experiment with and use Google's open-weight model locally, 
including for sensitive workloads where keeping inference on-device is important.

The original language-model GGUF is included without modification, preserving 
its underlying model weights and capabilities.

## What has changed?

- The original Gemma 3:4B language-model GGUF is included without modification.
- The separately packaged vision component is excluded from this Ollama package.
- The Ollama Modelfile provides the packaging and prompt-template configuration for text-only inference.

No model training, fine-tuning, weight conversion, or re-quantization has been performed.

## Technical verification

The included language-model GGUF retains the original 444 tensors and SHA-256 digest:

sha256-f06e91e18fc74295d0c781bf91622508c75655e2c18ed869d52447ffe1e667e1

The original language-model GGUF is unchanged.

By excluding the separately packaged vision component:

- The overall Ollama package has a smaller disk footprint.
- The Ollama runner does not need to load the vision component, reducing runtime memory requirements for text-only inference

## Validation

The package has been exercised with text-only CPU-based domain inference under a 4 GiB memory pressure in the author's test environment.
Actual memory consumption and inference performance depend on the host system, runtime and workload.

## Download from Ollama
https://ollama.com/devarcon/gemma3

## Usage

```bash

ollama run devarcon/gemma3:4b-nv

```

## Attribution

Gemma 3:4B is Google's model. This is an independent Ollama packaging of its original language-model component.

This package is not an official Google release and is not endorsed by Google.

## Terms and use restrictions

Gemma is subject to Google's Gemma Terms of Use, including the incorporated Gemma Prohibited Use Policy.

- [Gemma Terms of Use](https://gemma.ai/resources/terms/)
- [Gemma Prohibited Use Policy](https://gemma.ai/resources/prohibited\_use\_policy/)

See the accompanying Notice and inspect the complete Gemma Terms of Use and distribution information embedded in the model using:

ollama show devarcon/gemma3:4b-nv --license
