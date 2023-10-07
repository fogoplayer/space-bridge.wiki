## Load Balancers

[https://aws.amazon.com/what-is/load-balancing/#:~:text=Load%20balancers%20increase%20the%20fault,or%20upgrades%20without%20application%20downtime](https://aws.amazon.com/what-is/load-balancing/#:~:text=Load%20balancers%20increase%20the%20fault,or%20upgrades%20without%20application%20downtime)

- Static
  - Not super useful
  - Examples include round robin, weighted round robin, and IP hashing
- Dynamic
  - More applicable
  - Least connection method
  - Weighted least connection method

  - Least response time method
Details from [http://smallrye.io/smallrye-stork/1.1.1/load-balancer/response-time/](http://smallrye.io/smallrye-stork/1.1.1/load-balancer/response-time/)

    - if there is a service instance that wasn't used before - use it, otherwise:
    - if there are any service instances with collected response times - select the one for which score is the lowest, otherwise:
    - select a random instance
    - The score for an instance decreases in time if an instance is not used. This way we ensure that instances that haven't been used in a long time, are retried.

  - Resource-based method

    - Each server is running an "agent" that provides performance metrics to inform the balancer
- Global
  - Some load balancers designed for globally distributed applications take geographic proximitiy into account
- Hardware v Software
  - LBs can be implemented in hardware, but ours will be software exclusive

[http://smallrye.io/smallrye-stork/1.1.1/load-balancer/random/](http://smallrye.io/smallrye-stork/1.1.1/load-balancer/random/)

- Random is also an option

[https://developer.mozilla.org/en-US/docs/Web/API/Performance\_API/User\_timing](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API/User_timing)

- Performance API provides high resolution performance data about certain tasks. I could add marks to the wrapper function for before and after, and then track statistics using measure

Issues and Challenges of Load Balancing Techniques in Cloud Computing: A Survey; PAWAN KUMAR and RAKESH KUMAR, NITTTR, Chandigarh

- Dynamic load balancing can either be distributed or non-distributed. Distributed means each node can play a role in deciding where to handle requests
- Potential measures of success in load balancing:
  - Performance
  - Response Time
    - When you have queued up tasks, there is a difference between who can do the task the fastest and who will finish the task the soonest
  - Throughput
  - Scalability
  - Fault Tolerance
  - Migration Time from an overloaded to an underloaded server
  - Resource Use
  - Degree of Imbalance
  - Time required to make a decision
- Review page 12 about policies

Load balancing techniques in cloud computing environment: A review

- New list of metrics:
  - Resource utilization
  - Scalability
  - Throughput
  - Response Time
  - Makespan
  - Overhead
  - Fault Tolerance
  - Migration Time
  - SLA Violation

A Guide to Dynamic Load Balancing in Distributed Computer Systems (Ali M. Alakeel)

- Overhead introduced by the balancing algorithm needs to be accounted for
- Guiding principle:
 ![](RackMultipart20231006-1-y6lojf_html_7b78461400d2bd0.png)
- Stragegies
  - Information Strategy
    - there is a trade-off between the amount of information exchanged and the frequency of the exchange of this information.
    - the performance of a random algorithm which only used local information was close in performance to another algorithm which tried to utilize some global information.
    - important parameters such as job execution time, size, I/O, and memory requirements are not known until the job is executed
    - Different approach, e.g., [17], [19], [41], uses trace information about a job's behavior which is collected from a real system under study and employs this information to estimate job behavior in the future. Although this approach enhances the selections of an appropriate job for load balancing, the outcome result is only valid for the system under study and under a comparable load conditions.
  - Location Strategy
    - Random (with limited hops)
    - Probing (not helpful)
    - Negotiating (bidding)
    - Negotiating (drafting\_

[https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6176](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6176) - evaluations of different kinds of algorithsm

Using stochastic learning automata for job scheduling in distributed processing systems

## Actor Model

https://www.brianstorti.com/the-actor-model/

## Distributed Object Stores

Wikipedia has good articles on distributed object, fragmented objects, and distributed object communication

- Client calls a stub object, server interacts with a skeleton object
- Each provides a miminal implementation of the other end, deferring most actions over a network

![](RackMultipart20231006-1-y6lojf_html_ed68d6d65eac7c02.png)

1. caller calls a local procedure implemented by the stub
2. stub marshalls call type and the input arguments into a request message
3. client stub sends the message over the network to the server and blocks the current execution thread
4. server skeleton receives the request message from the network
5. skeleton unpacks call type from the request message and looks up the procedure on the called object
6. skeleton unmarshalls procedure arguments
7. skeleton executes the procedure on the called object
8. called object performs a computation and returns the result
9. skeleton packs the output arguments into a response message
10. skeleton sends the message over the network back to the client
11. client stub receives the response message from the network
12. stub unpacks output arguments from the message
13. stub passes output arguments to the caller, releases execution thread and caller then continues in execution

[https://en.wikipedia.org/wiki/Common\_Object\_Request\_Broker\_Architecture](https://en.wikipedia.org/wiki/Common_Object_Request_Broker_Architecture)

- CORBA Objects are passed by reference, while data (integers, doubles, structs, enums, etc.) are passed by value.
- CORBA's notion of location transparency has been criticized; that is, that objects residing in the same address space and accessible with a simple function call are treated the same as objects residing elsewhere (different processes on the same machine, or different machines). This is a fundamental design flaw,[7][failed verification] as it makes all object access as complex as the most complex case (i.e., remote network call with a wide class of failures that are not possible in local calls). It also hides the inescapable differences between the two classes, making it impossible for applications to select an appropriate use strategy (that is, a call with 1µs latency and guaranteed return will be used very differently from a call with 1s latency with possible transport failure, in which the delivery status is potentially unknown and might take 30s to time out).

A few options:

- Choose to race 1/n requests
- Always race
- Full least-response-time implementation
- Resource-based using options?
- AI that takes in data from the navigator?
  - Number of processing cores
  - presence of GPU
  - perhaps a benchmark that we ran
  - Network status
  - Battery status
  - Size of the function in bytes
- Allow the user to select strategies, workbox - style?

"Motivating application" Chen 2017

## Circuit Breaker Design pattern

https://en.wikipedia.org/wiki/Circuit_breaker_design_pattern
 - Breaker has 3 states: open, closed, half-closed
    - Closed - requests go through normally
    - Open - go to a default behavior (for us, probably local execution)
    - Half-closed - some requests go through, most have the default behavior
 - Breaker is normally closed. 
 - When requests start failing, breaker opens for a predetermined amount of time.
 - Breaker then shifts to half-closed, where it lets only some through
    - If requests start succeeding, it closes
    - If requests keep failing, it reopens

We get this for free with most of our proposed strategies: if the server is having trouble, the resulting performance issues will bias in favor of local execution for all algorithms. Half-closed is handled slightly differently:
 - Sampled race -  Server is only called again during a race
 - Least Response time - Server is only called again once its score drops low enough
 - ML - Server is queried for stats, but that's relatively cheap. Could be made even more resilient if necessary.
