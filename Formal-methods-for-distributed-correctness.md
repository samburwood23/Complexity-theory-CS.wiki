# Formal Methods for Distributed Correctness  
*Using models, invariants, and specifications to manage complexity.*

Formal methods provide rigor for reasoning about distributed system correctness.

---

# 1. Why Formal Methods?  
Distributed systems fail because:
- State is hidden  
- Time is approximate  
- Failures are partial  
- Observability is limited  
- Order is ambiguous  

Formal methods provide clarity and proofs.

---

# 2. Key Techniques  
- Model checking (TLA+, Alloy)  
- Temporal logic  
- Invariants  
- Property-based testing  
- State machine specifications  
- Type-theoretic guarantees  
- Abstract interpretation  

---

# 3. TLA+ in Practice  
TLA+ excels at modeling:
- Consensus  
- Replication  
- Event ordering  
- Failover  
- Cache coherence  
- Queue systems  

---

# 4. Specification Invariants  
Examples:
- “At most one leader per term”  
- “Committed logs are eventually applied”  
- “Requests are not lost”  

Invariants form the backbone of correctness.

---

# 5. Lightweight Formal Methods  
- Specify only the critical path  
- Focus on invariants, not full models  
- Use checkers to test failure scenarios  
- Integrate models into CI pipelines  

---

# 6. Related Pages  
- Abstract Interpretation  
- Consensus & Coordination Theory  
- Service Mesh Complexity  
- IaC Patterns  
- Chaos Engineering Theory  

---
