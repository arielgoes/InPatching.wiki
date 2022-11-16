# InPatching configuration

After installation, you may choose to run (i) the control plane version [(Patcher\_vo)](https://github.com/arielgoes/InPatching/tree/main/Patcher_v0) or (ii) the data plane version [(InPatching (FRR))](https://github.com/arielgoes/InPatching/tree/main/FRR).

## InPatching

The user can define the topology in [`network.py`](https://github.com/arielgoes/InPatching/blob/main/FRR/network.py). In this case, the topology is already set as 5-ring topology, where each switch/node has an alternative link path to detour possible network link failures. See the image below:


