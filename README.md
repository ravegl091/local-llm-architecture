# Nine local LLMs on one RX 7900 XTX, layer by layer

**Live page:** https://ravegl091.github.io/local-llm-architecture/

Every model drawn layer by layer to the same scale, with its architecture read from the GGUF
header and what it costs on a 24 GB AMD card measured: speed, memory, cache per token. Each
model has a step-by-step walkthrough of one token, also as a short video in `videos/`.

Hardware: RX 7900 XTX 24 GB, Ryzen 7 7800X3D, 64 GB DDR5, Samsung 990 PRO, Linux Mint 22.3.
Engines: llama.cpp on Vulkan (b10480, v1.1.1, 1.2.0-dev build 13517), Strata on HIP.

One box, mostly single runs, so treat the speeds as one data point. Corrections welcome
in Issues.
