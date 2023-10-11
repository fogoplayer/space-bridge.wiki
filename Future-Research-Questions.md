What trade-offs do different load balancing algorithms make?
 - Can we train a machine-learning model to effectively predict the ideal environment based purely on observation?

Approach | Pros | Cons
-- | -- | --
Random | Simplest algorithm | Only 50% expected accuracy
Always race | Guaranteed minimum execution time | Maximized resource usage, much of it wasted
Sampled race Every x requests or t period of time (likely the min of the two), race requests. Winner is the default execution environment until the next race | Reduced resource usage compared to always race Reasonable expectation of minimum execution time | Does not react to new circumstances Still elevated resource usage
Least Response Time Track the response time for each environment, save it as a score. Send tasks to environment with lowest score. Score decreases over time, causing churn | Frequency of reevaluation is based on performance delta between the two environments | More applicable for larger pools of environments
Resource-based Balancer polls environments and asks for information about status | Zero wasted execution1 server-side; everything is based on real-world performance | Requires exposing server status via API Server and client are heterogenous, so decision criteria are still unclear Must Stall execution while waiting for information (slow) Periodically request information (wasteful) Rely on old information (ex. Prev request) (inaccurate)
ML Algorithm SpaceBridge is a classification problem: is this a local situation or a remote situation? Make an MLP to take in data about client and server status (could be combined with agent from resource-based) and makes a decision | Actually zero wasted execution Relatively fast once trained Resistant to unusual combinations of parameters Potential to find novel considerations | Creating training data would be prohibitively difficult Probably the most complicated to implement

How can we secure client-side code?

Can we have clients use each other as execution environments? Your workstation beefs up your laptop?

Can we provide an abstraction on top of the file system using something like IndexedDB?

Retry vs circuit breaker--how do we want to handle this?