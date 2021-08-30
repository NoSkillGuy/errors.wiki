## Current problems in 0Chain

1) Every module implements its own error interface, but the core of all the errors modules is the same! 
    - Multiple developers are working on a very similar approach, reimplementing it again and again. 
    - Having a single errors package abstraction would be beneficial 

2) Only high-level errors messages are returned.
    - Errors are passed between the multiple functions/services. if the original error is omitted at any point in the flow, we basically lost it. 
    - To debug and understand the actual error, this is a serious problem.


## our errors package proposal:
1. An error should always point to its source!
    
## How we achieve our errors package proposal:
> 1. An error should always point to its source!
  - We want to implement `Wrap` and `Unwrap` functionality. we wrap the original errors 
