# claude-artifacts

Research notes and tools — generated from explorations in AI systems, GPU programming, and distributed training.

Deployed to [kapilsharma.dev/claude-artifacts](https://www.kapilsharma.dev/claude-artifacts/).

## Artifacts

| Artifact | Kind | Description |
|---|---|---|
| [OS Fundamentals for AI Systems](public/ai-systems-notes/) | Notes | Machine anatomy, virtual memory, CPU scheduling, I/O + networking (4 interactive modules) |
| [PyTorch Allocator Map](public/pytorch-allocator-map/index.html) | Reference | Block states, pool kinds, segment lifecycle, and caching allocator internals |
| [PyTorch CUDA Graphs](public/cuda-graphs/index.html) | Reference | Capture lifecycle, private memory pools, graph-safe RNG, conditional nodes, and Inductor CUDA graph trees |
| [CUDA Graphs Deep Dive](public/cuda-graphs-deep-dive/index.html) | Reference | CUDA 13.5 runtime model: stream capture rules, update, conditional and memory nodes, device launch, field gotchas |
| [RDMA and IBGDA Deep Dive](public/rdma-ibgda-deep-dive/index.html) | Reference | RDMA from PCIe to the GPU kernel: NIC hardware, WQE and doorbell bytes, GPU memory ordering, IBGDA and CPU proxies, one-GPU lab, glossary, 50 puzzles |
| [NCCL Algorithms Deep Dive](public/nccl-algorithms-deep-dive/index.html) | Reference | All eight NCCL collectives, from AllReduce to AlltoAll: each algorithm with a looping data-flow animation, and the cost model that selects the kernel for each message size. For each algorithm, how it uses NVLink, NVSwitch multicast, and the network (RDMA or TCP). Also a comparison with published measurements. |
| [GPU Network Engines Deep Dive](public/gpu-network-engines-deep-dive/index.html) | Reference | Who operates the NIC for a GPU collective: the NCCL CPU proxy, IBGDA in NCCL (GIN), MSCCL++, and UCCL. How these engines join NVLink and the network in one hierarchical collective. With looping animations, a rate chart, a calculator, and 16 puzzles. |
| [NCCL Numerics Deep Dive](public/nccl-numerics-deep-dive/index.html) | Reference | Which bits NCCL guarantees, where each algorithm adds and rounds, and which environment variables change the result. With measured data, an order explorer, a procedure to find a difference, and 12 puzzles. |
| [NCCL Point-to-Point Deep Dive](public/nccl-p2p-deep-dive/index.html) | Reference | How NCCL matches, plans, and moves a send and a receive: the round schedule, channels, protocols, and the P2P, SHM, and network paths. The traps: deadlocks, count mismatches, and connection memory. With measured data, a plan explorer, and 16 puzzles. |

## Development

```
npm install
npm run dev      # local dev server
npm run build    # build to docs/
npm run lint     # eslint
```

Built with React + Vite, deployed to GitHub Pages via `docs/`.