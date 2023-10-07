Defining a limited set of use cases for SpaceBridge is tricky. The purpose of the library is to combine the best of client-side and server-side execution:

Client | Server
-- | --
Low latency | Works on low-end devices (no minimum requirements, guaranteed access to powerful hardware)
Cheaper for the company | Faster loading times
Not dependent on network connection | IP security – keeping proprietary code where it’s inaccessible
Resilient to server downtime | Can be implemented in languages other than JS
.  | More access to low-level APIs & native filesystem

There are a few more advantages to server-side that are probably out of the scope of current research:
 - Security - code is executing in a trusted environment
 - Guaranteed access to other layers of software

Pick one or more items from each column, and you have a new use case.
 - One company has an algorithm that's more performant when written in a language other than JS, but also needs to work without an internet connection
 - Another company has proprietary code that would melt low-end devices (and is too big to be a part of an initial page load, anyway), but also wants to minimize their server costs

Not every combination of advantages makes sense, but many do. That makes creating a comprehensive set of user stories challenging. SpaceBridge is for anyone who feels they are giving something up by committing exclusively to client-side or server-side. It's also worth noting that the general bias seems to be towards server-side. Because the server is more flexible and predictable, the default is to do everything there unless it's related to display logic or low-latency is a requirement. For the most part, we are enabling server code to run on the client, not the other way around. 

(This project focuses on the browser, but theoretically it could be rewritten as isomorphic Java code to run inside of Android and Spring, or C# to run inside of a Unity game and a .NET server.)

With that said, we can narrow things down to a few key categories:
 - Performance - sometimes it's faster to run in one place, sometimes it's faster to run in the other
   - this can be expanded to also include differences in language
 - Availability - sometimes the server is unavailable due to network problems or downtime; sometimes the client doesn't meet minimum specs or needs to download the code
 - Cost - Everyone would rather the code runs on someone else's computer

I tend to focus on performance in my discussions because it's the hardest part to solve. The "define if statement" we talk about so much is pretty simple for availability issues: 

```
if (!serverAvailable)
  executeLocally();
else if (!localExecutionAvailable)
  executeRemotely();
```

Performance is the tie-breaker. If each environment is _possible_, how do you pick which one? Even cost is basically just tweaking the threshold on that calculation--setting a range of performance deltas in which the slower option will still be preferred.

So, with all of that explaining why defining use cases is so futile... let's define some use cases:

1. Speed above all else. Just run wherever is fastest. (An offline server or underspecced client would be considered infinite execution time and would always lose)
2. Improve load times. Use the remote option while it's downloading, then pivot to any of these other strategies.
3. Client-first. Execute it on the local device, but if that device isn't supported fall back to a server
4. Server-first. Execute on the server, but if it's unavailable (network interrupt, maintenance, DDoS) execute locally
   (Both 3 and 4 could be implemented literally, where switching environments is a last resort,
   or as a threshhold, and some huge performance discrepancy is treated as effectively being unavailable)
    - introduces caching concerns
5. Save data. Use exclusively remote until some state is reached (such as a user opting in to offline availability). Then download client-side code and pivot to any of these other strategies

