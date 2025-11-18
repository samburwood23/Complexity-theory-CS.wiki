# Incident & Operational Complexity Theory  
*Why incidents are emergent complexity events.*

Incidents are not just failures — they are spikes in systemic entropy that exceed human cognitive capacity.

---

# 1. Cognitive Load Explosion  
Cognitive load ≈ Signals × Ambiguity × Time Pressure

As signals multiply, decision-making degrades.

---

# 2. Causal Graphs  
Incidents form DAGs:
- Nodes → contributing factors  
- Edges → causal influence  
- Cycles → feedback loops  

Many edges are hidden, missing, or misleading.

---

# 3. Cascading Failures  
Causes include:
- Retry amplification  
- Queue saturation  
- Misconfigured circuit breakers  
- Mesh routing misbehavior  
- Backpressure collapse  

This aligns with your Service Mesh Complexity page.

---

# 4. Work-as-Imagined vs Work-as-Done  
Documentation diverges from reality during incidents.  
This is a form of **state divergence**, similar to configuration drift.

---

# 5. Runbook Branching  
Runbooks form decision trees:
- Branch factor increases with system size  
- Unpredictable intermediate states  
- Human error magnifies variance  

---

# 6. SRE Heuristics  
- Collapse signals into fewer dashboards  
- Prefer isolation over repair during early triage  
- Automate “first steps”  
- Use chaos testing to reduce unknown unknowns  

---


---
