# Information Theory in Distributed Systems  
*Understanding entropy, uncertainty, and the hard limits of observability.*

Distributed systems are shaped by the flow (and loss) of information. Information theory gives us the tools to understand why observability is limited and debugging is probabilistic.

---

# 1. Why Information Theory Matters  
It explains:
- Why logs and traces can never capture full system state  
- Why sampling is required  
- Why telemetry pipelines lose data  
- Why distributed debugging feels probabilistic  
- Why “ground truth” is often unknowable  

---

# 2. Entropy in System State  
Each service only holds a partial view of total system state.  
As services interact, entropy grows:

