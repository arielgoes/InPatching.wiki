# InPatching configuration

After installation, you may choose to run (i) the control plane version [(Patcher\_vo)](https://github.com/arielgoes/InPatching/tree/main/Patcher_v0) or (ii) the data plane version [(InPatching (FRR))](https://github.com/arielgoes/InPatching/tree/main/FRR).


The user can define the topology in [`network.py`](https://github.com/arielgoes/InPatching/blob/main/FRR/network.py). In this case, the topology is already set as 5-ring topology, where each switch/node has an alternative link path to detour possible network link failures. See the images below:

5-RING IMAGE...

## Rule installation
The [`controller.py`](https://github.com/arielgoes/InPatching/blob/main/FRR/controller.py) file is responsible for handling P4Runtime communication objects with Bmv2 switches, 

<p>
  <img src="resources/controller_InPatching_head.png" alt="drawing" style="width:300px;"/>
</p>
<p>
    <em>Fig: InPatching controller</em>
</p>

![teste](resources/controller_InPatching_head.png)

## Time-out control
Right above, we can see a 5-ring subgraph represented by node s1, s2, s3, s4 and s5 where the main flow *f1* passes - i.e., an original flow path. If, let's say, link **s5-s1** fails for some reason (e.g., misconfiguration, port failure), *InPatching* times-out. To control packets time-outs, we define a static threshold value (for now) - variable `maxTimeOut` defined in [`controller.py`](https://github.com/arielgoes/InPatching/blob/main/FRR/controller.py).





