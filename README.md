# Hands-OnGraphML

Hands-on graph machine learning.

## GraphNeuralNetworks/
Each notebook runs top to bottom and ends with asserts; no dataset downloads (they use NetworkX's built-in karate club graph).

| Notebook | You'll learn | Key result |
|---|---|---|
| `01-NetworkX-Fundamentals.ipynb` | Building graphs, attributes, shortest paths, centrality, communities | Greedy modularity recovers 32 of 34 real club memberships |
| `02-PyTorch-Geometric-GCN.ipynb` | NetworkX to PyG `Data`, a 2-layer GCN | From 2 labelled nodes, a GCN classifies the other 32 with ~97% accuracy |
| `Graph Neural Networks-NetworkX.ipynb` | The original 4-cell NetworkX stub | |

Setup: `pip install networkx matplotlib torch torch_geometric jupyter`. Tested with torch 2.9 and torch_geometric 2.8; torch 2.16 fails to import torch_geometric 2.8 (`torch.jit.script` missing), so pin `torch<2.12` for now.
