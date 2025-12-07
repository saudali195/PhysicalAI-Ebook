## Formulas for Chapter 10

### System Utilization (Rate Monotonic Scheduling)
$$U = \sum_{i=1}^{n} \frac{C_i}{T_i}$$

Where $C_i$ is the worst-case execution time of task $i$, $T_i$ is the period of task $i$, and $n$ is the number of tasks.

### Schedulability Condition
$$U \leq n(2^{1/n} - 1)$$

Where $n$ is the number of tasks in the system.

### Communication Bandwidth Requirement
$$B = \sum_{i=1}^{m} R_i \cdot S_i$$

Where $B$ is required bandwidth, $R_i$ is the data rate of connection $i$, $S_i$ is the message size of connection $i$, and $m$ is the number of connections.

### Real-time Task Deadline Miss Rate
$$MR = \frac{\text{Number of missed deadlines}}{\text{Total number of task executions}}$$

### System Reliability
$$R_{system} = \prod_{i=1}^{n} R_i$$

Where $R_i$ is the reliability of subsystem $i$, and $n$ is the number of subsystems.

### Latency in Communication Chain
$$L_{total} = \sum_{i=1}^{k} L_i + \sum_{j=1}^{k-1} P_j$$

Where $L_i$ is the processing latency of component $i$, $P_j$ is the propagation delay between components, and $k$ is the number of components in the chain.