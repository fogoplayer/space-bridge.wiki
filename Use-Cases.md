Defining a limited set of use cases for SpaceBridge is tricky. The purpose of the library is to combine the best of client-side and server-side execution:

Client | Server
-- | --
Low latency | Works on low-end devices (no minimum requirements)
Cheaper for the company | Faster loading times
Not dependent on network connection | Guaranteed access to other software layers
Resilient to server downtime | Can be implemented in languages other than JS
  | More access to low-level APIs & native filesystem
  | IP security – keeping critical code where it’s inaccessible
  | Security - code is executing in a trusted environment

Pick one or more items from each column, and you have a new use case. Here's a few I came up with by literally rolling dice:
 - 