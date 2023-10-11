## Summary
Last week I was able to sit down and spell out the potential use cases for this tool. I came up with three main considerations that lead to five general types of users:

User Considerations:

1.  **Performance**
    1.  Run in the most performant environment
    2.  Implement the server-side version using native languages/APIs
3.  **Availability**
    1.  network problems interrupt client/server communication
    2.  client doesn't meet minimum specs
    3.  client-side code has not been downloaded
    4.  server is down (maintenance/overloaded)
    5.  client isn't using a supported JS version
5.  **Cost**
    1.  Cheaper for customer for code to run on the server
    2.  Cheaper for company for code to run on the client

Types of users:

1.  **Speed above all else** - Just run wherever is fastest.

    1.  An offline server or underspecced client would be considered infinite execution time and would always lose

3.  **Improve load times** - Use the remote option while it's downloading, then pivot to any of these other strategies.
4.  **Save data** - Use exclusively remote until some state is reached (such as a user opting-in to offline availability). Then download client-side code and pivot to any of these other strategies
5.  **Client-first** - Execute it on the local device, but if that device isn't supported fall back to a server
6.  **Server-first** - Execute on the server, but if it's unavailable (network interrupt, maintenance, DDoS) execute locally

    _(Both 4 and 5 could be implemented literally, where switching environments is a last resort, or as a threshold where some huge performance discrepancy is treated as effectively being unavailable)_

    1.  introduces caching concerns

Based on that, here's my spec for the demo I plan to build:

-   3 pages

    -   blocks rendering until everything loads
    -   uses remote while logic downloads
    -   uses remote until the user triggers it.

-   All 3 pages let you perform some expensive computation (AI image generation seems like a good option).\
    "Expensive" is both in terms of lots of code to load over the network and CPU time to perform the calculation
-   Have a side panel that:

    -   allows the user to control the bias
    -   simulate server/client unavailability
    -   simulate network throttling (is that possible?)
    -   simulate faster/slower server/client
    -   see stats/logs of requests
  -   see estimated costs (approximated through CPU time used on client/server?)

## Details
Defining a limited set of use cases for SpaceBridge is tricky. The purpose of the library is to combine the best of client-side and server-side execution:

Client | Server
-- | --
Low latency | Works on low-end devices (no minimum requirements, guaranteed access to powerful hardware)
Cheaper for the company | Cheaper for the customer 
Not dependent on network connection | Faster loading times 
Resilient to server downtime | Can be implemented in languages other than JS
.  | More access to low-level APIs & native filesystem
.  | IP security – keeping proprietary code where it’s inaccessible

There are a few more advantages to server-side that are probably out of the scope of current research:
 - Security - code is executing in a trusted environment
 - Guaranteed access to other layers of software

Pick one or more items from each column, and you have a new use case.
 - One company has an algorithm that's more performant when written in a language other than JS, but also needs to work without an internet connection
 - Another company has proprietary code that would melt low-end devices (and is too big to be a part of an initial page load, anyway), but also wants to minimize their server costs

Not every combination of advantages makes sense, but many do. That makes creating a comprehensive set of user stories challenging. SpaceBridge is for anyone who feels they are giving something up by committing exclusively to client-side or server-side. It's also worth noting that the general bias seems to be towards server-side. Because the server is more flexible and predictable, the default is to do everything there unless it's related to display logic or low-latency is a requirement. For the most part, we are enabling server code to run on the client, not the other way around. 

(This project focuses on the browser, but theoretically it could be rewritten as isomorphic Java code to run inside of Android and Spring, or C# to run inside of a Unity game and a .NET server.)

With that said, we can narrow things down to a few key categories:
 - Performance
    - Run in the most performant environment
    - Implement the server-side version using native languages/APIs
 - Availability 
    - network problems interrupt client/server communication
    - client doesn't meet minimum specs
    - client-side code has not been downloaded
    - server is down (maintenance/overloaded)
    - client doesn't support your version of JS
 - Cost 
    - Cheaper for customer to run on the server
    - Cheaper for company to run on the client

I tend to focus on performance in my discussions because it's the hardest part to solve. The "define if statement" we talk about so much is pretty simple for availability issues: 

```
if (!serverAvailable)
  executeLocally();
else if (!localExecutionAvailable)
  executeRemotely();
```

Performance is the tie-breaker. If each environment is _possible_, how do you pick which one? Even cost is basically just tweaking the threshold on that calculation--setting a range of performance deltas in which the slower option will still be preferred.

So, with all of that explaining why defining use cases is so futile... let's define some use cases:

1. **Speed above all else.** Just run wherever is fastest. (An offline server or underspecced client would be considered infinite execution time and would always lose)
2. **Improve load times.** Use the remote option while it's downloading, then pivot to any of these other strategies.
3. **Save data.** Use exclusively remote until some state is reached (such as a user opting in to offline availability). Then download client-side code and pivot to any of these other strategies
4. **Client-first.** Execute it on the local device, but if that device isn't supported fall back to a server
5. **Server-first.** Execute on the server, but if it's unavailable (network interrupt, maintenance, DDoS) execute locally
   (Both 4 and 5 could be implemented literally, where switching environments is a last resort,
   or as a threshhold, and some huge performance discrepancy is treated as effectively being unavailable)
    - introduces caching concerns

So how do we demonstrate this? Some of these use cases are mutually exclusive. You can't use 2 and 3 at the same time for the same thing, nor 4 and 5. We either need:
 - different demo apps
 - different parts of the same demo app
 - a way for the user to change them on the fly

Dynamically changing seems good for 4 and 5. Pretty easy to set up a bias system that runs from 0 to `Infinity` (a valid JS value). The bias would be multiplied against the estimated runtime on client side, so 0 is always run on client, Infinity is always run on server, anything in between defines the performance delta. Probably make the user selection a log scale, since 1 needs to be the midpoint between 0 and Infinity.

(I suppose it could also run from -Inf - +Inf and some sort of addition, rather than multiplication, combination. It's tricky because it would still have to be normalized against wildly different runtimes; the number can't be a performance delta in seconds because that could mean nothing in a process designed to run for hours.)
(Maybe I just make it so a negative bias becomes -1/n...)

2 and 3 would be tough to do as a slider, though I suppose we could set a cookie and then ask the user to refresh the page. Better to make different demos (perhaps the same demo but on 3 different web pages)

So right now here is the spec for a demo:
 - 3 pages. One blocks rendering while the library loads. One uses lazy loading. One uses remote until the user triggers it.
 - All 3 pages let you perform some expensive computation (AI image generation seems like a good option)
 - Have a side panel that:
    - allows the user to control the bias
    - simulate server/client unavailability
    - simulate network throttling (is that possible?)
    - simulate faster/slower server/client
    - see stats/logs of requests
    - see estimated costs (approximated through CPU time used on client/server?)
 - perhaps a 4th page where the server-side code is implemented in native code, just to show we can

I kinda don't want to support min requirements in a spec kind of way
 - limited access to specs through browser APIs
 - if a user is OK with something taking forever, why stop them?
 - Performance deltas feel more flexible anyway
 
One more side note: bridging a functional UX library like React would be a bonkers fun project
