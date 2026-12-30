<p align="center"><img src="docs/presentation/images/banner-en.png" alt="ACE-Step 1.5 for DGX Spark: ACE-Step 1.5 music generation in an arm64 container for NVIDIA DGX Spark"></p>

# ACE-Step 1.5 for DGX Spark

**English** · [Tiếng Việt](README.vi.md)

A thin container wrapper that runs [ACE-Step 1.5](https://github.com/ACE-Step/ACE-Step-1.5) on NVIDIA DGX Spark. The image is built for `linux/arm64` with CUDA 13 and PyTorch, so nothing has to be compiled on the device. You need Docker with the NVIDIA container runtime and disk space for the model checkpoints.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/acestep-spark-ai-hub-en.pptx), [PDF](docs/presentation/acestep-spark-ai-hub-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What is in the image: ACE-Step 1.5; CUDA 13 on arm64; Audio saving fixed; Persistent models"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Container starts → Models arrive → Service loads → You generate"></p>

## Quick start

```bash
docker run --gpus all -p 7860:7860 \
  -v acestep-checkpoints:/app/checkpoints \
  -v acestep-hf-cache:/root/.cache/huggingface \
  ghcr.io/hitechcloudvn/acestep-spark-ai-hub:latest
```

Open <http://localhost:7860>. Models are downloaded on the first run and cached in the two volumes, so the first start is slow.

## Image

| Item | Value |
|---|---|
| Base image | `nvcr.io/nvidia/cuda:13.0.1-devel-ubuntu24.04` |
| Platform | `linux/arm64` (DGX Spark, GB10) |
| Python / PyTorch | 3.12 / 2.10.0 (cu130) |
| Interface | Gradio on port 7860 |
| Tags | `latest`, `sha-<commit>`, and the Git tag for a tagged build |

`nvidia-cublas` 13.1 or later is installed on purpose: the 13.0.2 build in the base image crashes on GB10.

## Settings

The image sets these environment variables. Override them with `docker run -e NAME=value`.

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `7860` | Port of the Gradio page |
| `ACESTEP_CONFIG_PATH` | `acestep-v15-turbo` | Music model to load |
| `ACESTEP_LM_MODEL_PATH` | `acestep-5Hz-lm-4B` | Language model to load |
| `ACESTEP_LLM_BACKEND` | `pt` | Backend of the language model |
| `ACESTEP_INIT_SERVICE` | `true` | Load the models at startup |

## Volumes

| Volume | Path in the container | Content |
|---|---|---|
| `acestep-checkpoints` | `/app/checkpoints` | ACE-Step checkpoints |
| `acestep-hf-cache` | `/root/.cache/huggingface` | Hugging Face cache |

Generated audio is written inside the container (`/app/gradio_outputs`). Download the files you need, or mount a volume on that path.

## Build and release

GitHub Actions builds the image on an arm64 runner and pushes it to GHCR for every push to `main` and every `v*` tag: [.github/workflows/publish.yml](.github/workflows/publish.yml). The build argument `ACESTEP_REF` selects the upstream branch or commit (default `main`).

## Upstream and licence

- The application is [ACE-Step 1.5](https://github.com/ACE-Step/ACE-Step-1.5) by its authors. Check the upstream licence for the code and the models before you use the output.
- This wrapper: source available for non-commercial use under the Pho Tue Non-Commercial Use License v1.0, see [LICENSE](LICENSE).

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
