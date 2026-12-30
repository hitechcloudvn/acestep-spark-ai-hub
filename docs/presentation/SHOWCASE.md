<p align="center"><img src="images/banner-en.png" alt="ACE-Step 1.5 for DGX Spark"></p>

# ACE-Step 1.5 for DGX Spark: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

ACE-Step 1.5 music generation in an arm64 container for NVIDIA DGX Spark.

Download: [PowerPoint](acestep-spark-ai-hub-en.pptx) · [PDF](acestep-spark-ai-hub-en.pdf)

## What the wrapper takes care of

| Before | With this project |
| --- | --- |
| Most audio model images are built for x86 | This image is linux/arm64 for the GB10 chip |
| Installing CUDA, Python and PyTorch by hand takes time | They are already in the image, versions chosen to work together |
| Models are downloaded again after each container | Two named volumes keep checkpoints and the Hugging Face cache |

## What is in the image

<img src="images/features-en.png" alt="ACE-Step 1.5; CUDA 13 on arm64; Audio saving fixed; Persistent models">

## From docker run to the first track

<img src="images/flow-en.png" alt="Container starts → Models arrive → Service loads → You generate">

## Files in this repository

| Part | What it does |
| --- | --- |
| Dockerfile | CUDA 13 base, Python 3.12, PyTorch, ACE-Step source and its dependencies |
| launch.py | Startup patch for torchaudio.save, then the upstream application |
| .github/workflows/publish.yml | Builds the arm64 image and pushes it to GHCR |

## Run it on a DGX Spark

1. Check that docker run --gpus all works on the machine
2. Start the container with the two volumes shown here
3. Wait for the first model download, then open port 7860

```bash
docker run --gpus all -p 7860:7860 \
  -v acestep-checkpoints:/app/checkpoints \
  -v acestep-hf-cache:/root/.cache/huggingface \
  ghcr.io/hitechcloudvn/acestep-spark-ai-hub:latest

# then open http://localhost:7860
```

## Before you rely on it

- **Upstream version is not pinned.** The build clones the main branch of ACE-Step 1.5, so two builds can differ
- **Generated files stay in the container.** Output folders are not covered by the two volumes; download what you want to keep
- **No login on the page.** Keep port 7860 on a trusted network or behind a proxy with authentication

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](acestep-spark-ai-hub-en.pdf)
