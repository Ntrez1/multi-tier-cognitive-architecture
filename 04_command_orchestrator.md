# Node 04: Command & Orchestration

## Function
Resource management and strategic mapping. Bridges the harsh filtration of Node 03 and the Core.

## The 4-Stage Protocol
1. **Strategic Mapping**: Assign priority based on resonance (HIGH, MEDIUM, LOW).
2. **Priority Queuing**: MaxHeap structure ensures highest resonance acquires first Core access.
3. **Resource Allocation**: Monitors Core utilization. Buffers nodes if congestion is detected.
4. **Backpressure Management**: Halts incoming traffic if buffer reaches maximum capacity.

## Routing Consensus
- **Routed Batch**: Prioritized and allocated. Forwarded to Node 05.
- **Buffered Batch**: Held until resources are freed.
