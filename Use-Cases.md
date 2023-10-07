Defining a limited set of use cases for SpaceBridge is tricky. The purpose of the library is to combine the best of client-side and server-side execution:

Client | Server
-- | --
Low latency | Works on low-end devices (no minimum requirements, guaranteed access to powerful hardware)
Cheaper for the company | Faster loading times
Not dependent on network connection | IP security – keeping proprietary code where it’s inaccessible
Resilient to server downtime | Can be implemented in languages other than JS
-  | More access to low-level APIs & native filesystem

There are a few more advantages to server-side that are probably out of the scope of current research:
 - Security - code is executing in a trusted environment
 - Guaranteed access to other layers of software

Pick one or more items from each column, and you have a new use case.
 - One company has an algorithm that's more performant when written in a language other than JS, but also needs to work without an internet connection
 - Another company has proprietary code that would melt low-end devices (and is too big to be a part of an initial page load, anyway), but also wants to minimize their server costs

Not every combination of advantages makes sense, but many do. That makes creating a comprehensive set of user stories challenging. SpaceBridge is for anyone who feels they are giving something up by committing exclusively to client-side or server-side.

With that said, we can narrow things down to a few key categories:
