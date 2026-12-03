# Learning Acyclic Supports for Efficient Multi-Commodity Flow

Zishang Chen, Yunan Li, Zhiyuan Julian Su, and Qi Qi. AAAI 2027.

## Materials

- `Technical_Appendix.pdf`: proofs, detailed experimental setup, algorithms, and additional results.
- `PSOF_Supplementary_Materials.zip`: the technical appendix, source files, and the original submission's code and road-network data.

The archive contains `code/`, `data/TransportationNetworks/`, and `requirements.txt`. The code covers DAGNet support prediction, FlowGD, restricted LP, and preprocessing. The data directory contains the 12 transportation networks used in the paper.

## Environment

The experiments use Python 3.11, PyTorch 2.7.1, CUDA 12.6, NumPy 1.26.4, SciPy 1.13.1, Numba 0.61.2, NetworkX 3.3, and Gurobi 13.0.1. See the technical appendix for the experimental protocol and hardware details.

## Citation

```text
Zishang Chen, Yunan Li, Zhiyuan Julian Su, and Qi Qi.
Learning Acyclic Supports for Efficient Multi-Commodity Flow.
Proceedings of the AAAI Conference on Artificial Intelligence, 2027.
```
