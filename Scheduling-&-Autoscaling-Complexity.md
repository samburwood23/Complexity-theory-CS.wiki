# Scheduling & Autoscaling Complexity  
*Why workload placement and scaling are fundamentally hard problems.*

Scheduling workloads and autoscaling services seem simple but are constrained by NP-hard optimization problems and unstable feedback loops.

---

# 1. The Cluster Scheduling Problem  
Scheduling is equivalent to:
- Bin packing  
- Graph partitioning  
- Constraint satisfaction  
- Resource vector fitting  

Optimal scheduling is NP-hard.  
Real orchestrators use heuristics:
- Score-based scheduling  
- Greedy algorithms  
- Simulated annealing  
- Constraint relaxations  

---

# 2. Autoscaling as Control Theory  
Autoscaling is a delayed feedback system.

Failure modes:
1. **Oscillation**  
2. **Overreaction**  
3. **Underreaction**  

Each originates from signal noise, delays, and unpredictable traffic.

---

# 3. Queueing Theory  
Little’s Law:L = λ × W

Key insight:  
*Latency grows non-linearly as utilization approaches 100%.*

Autoscalers react too slowly to prevent queue growth entirely.

---

# 4. Predictive Autoscaling  
Predictors use:
- EWMA smoothing  
- ARIMA  
- Seasonality models  
- Reinforcement learning  

Limitations:
- Heavy-tailed traffic  
- Sudden spikes  
- Noisy signals  
- Unpredictable bursts  

---

# 5. Practical Guidance  
- Prefer queue-based signals  
- Avoid 1-minute autoscaling windows  
- Use custom metrics (KEDA / custom controllers)  
- Prevent scale-in during spikes  
- Apply damping to avoid oscillation  

---

# 6. Related Pages  
- Service Mesh Complexity  
- Infrastructure as Code Patterns  
- Complexity Boundaries  
- Chaos Engineering Theory  

---


