# Two kinds of optimistic updates

## 1. Mutate cache
- Good when you need to update multiple components
- No exit animation
- Tricky rollback with concurrent mutations
- Surgical rollbacks, not snapshot (unless safe)
- Don't use for deleting items



## 2. Via UI



## Tips
in onmutate create a function that does both forward and backward mutation (rollback).  
Call it once with forwards props.  
Create a function
```tsx
const rollback = () => {
    rollbackX()
    rollbackY()
}
```
Must return this function via return and read in onError. Because if you just surgically rollback in onerror... if onMutate throws, this function will not reach onError. If onmutate throws, there's nothing to roll back.