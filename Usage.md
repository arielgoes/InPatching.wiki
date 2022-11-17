# InPatching configuration

After installation, you may choose to run (i) the control plane version [(Patcher\_vo)](https://github.com/arielgoes/InPatching/tree/main/Patcher_v0) or (ii) the data plane version [(InPatching (FRR))](https://github.com/arielgoes/InPatching/tree/main/FRR).


The user can define the topology in [`network.py`](https://github.com/arielgoes/InPatching/blob/main/FRR/network.py). In this case, the topology is already set as 5-ring topology, where each switch/node has an alternative link path to detour possible network link failures. See the image below:

<img src="https://github.com/arielgoes/InPatching/blob/main/resources/5-ring-topology.png" width="500px"/>

## Rule installation
The [`controller.py`](https://github.com/arielgoes/InPatching/blob/main/FRR/controller.py) file is responsible for handling P4Runtime switch objects for Bmv2 switches to mainly set primary and alternative hops based on output ports and pre-defined routes (lines 50, 53) 

<p>
  <img src="https://github.com/arielgoes/InPatching/blob/main/resources/controller_InPatching_head.png" alt="drawing" width="1000"/>
</p>
<p>
    <em>Fig: InPatching controller</em>
</p>

## InPatching implementations
### InPatching non-cooperative implementations
For now, there are two available time-out based approaches: (i) Pipeline InPatching and (ii) Stop-N-Wait InPatching. In the first, when a time-out event occurs, all incoming packets try a different alternative hop - at a broadcast fashion - and rapidly converge in a period of time close to a time-out epoch. While in the second, in a time-out event, all incoming packet must go through the same alternative hop choice until a new time-out trigger. **Note**: these are non-cooperative implementations - i.e., flows can only

### InPatching cooperative implementations
For now, there is only one [cooperative implementation](https://github.com/arielgoes/InPatching/blob/main/FRR/p4src/fast_reroute_smart_MASTER.p4) where two flows try to reduce each others' total elapsed time to convergence into a feasible path detour after a like failure is detected.

## Time-out control
Right above, we can see a 5-ring subgraph represented by node s1, s2, s3, s4 and s5 where the main flow *f1* passes - i.e., an original flow path. If, let's say, link **s5-s1** fails for some reason (e.g., misconfiguration, port failure), *InPatching* times-out. To control packets time-outs, the user defines a static threshold value (for now) in microseconds (μs) - `maxTimeOut` variable defined in [`controller.py`](https://github.com/arielgoes/InPatching/blob/main/FRR/controller.py) above (line 54)


## Running an example
1. In a terminal, start the Mininet topology: `sudo python` [`network.py`](https://github.com/arielgoes/InPatching/blob/main/FRR/network.py)
2. In a second terminal, install routing rules: `python` [`controller.py`](https://github.com/arielgoes/InPatching/blob/main/FRR/controller.py)
3. In the first terminal (step 1), open host 1 and host 2 terminals - i.e., `xterm h1 h2`
4. In h2, sniff incoming packets: `python snd-rcv-scripts/receive.py`
5. In h1, send flow *f1* packets: `python snd-rcv-scripts/send_socket_path_id_0_multiple_packets.py`