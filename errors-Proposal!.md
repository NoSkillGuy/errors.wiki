## Current problems in 0Chain

1) Every module implements its own error interface, but the core of all the errors modules is the same! 
    - Multiple developers are working on a very similar approach, reimplementing it again and again. 
    - Having a single errors package abstraction would be beneficial 

2) Only high-level errors messages are returned.
    - Errors are passed between the multiple functions/services. if the original error is omitted at any point in the flow, we basically lost it. 
    - To debug and understand the actual error, this is a serious problem.


## our errors package proposal:
1. An error should always point to its source!
1. Since we don't have stack traces for errors, it's important that we have to implement our own way to identify where the error is coming
    
## How we achieve our errors package proposal:
> 1. An error should always point to its source!
  - We want to implement `Wrap` functionality. we wrap the error with the wrapper. So recursively going back would give us the original error! 

> 2. it's important that we have to implement our own way to identify where the error is from
  - We want to introduce `Op` (Operation), which will be a unique identifier to figure out the cause of the error
