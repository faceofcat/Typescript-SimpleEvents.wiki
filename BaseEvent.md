#Typescript-SimpleEvents :: BaseEvents

This is the base interface that all the others provided event types use.

One could also use this to create one's own event type.

```typescript
export class BaseEvent<D, R> {
    protected add(callback: (data: D) => R): number;
    protected remove(handle: number): void;
    protected removeAll(): void;
    protected getCallbacks(): ((data: D) => R)[];
    protected getResult(data: D, defaultValueOfCallback: R | undefined = undefined): R | undefined;
}
```

* __<D>:__ data type of the event data.
* __<R>:__ data type of the event result.

* __add:__  adds a callback to the invoke list and returns its handle.
* __remove:__ removes a callback from the invoke list based on its handle.
* __removeAll:__ clears the invoke list.
* __getCallbacks:__ returns the current invoke list.
* __getResult:__ calls the invoke list in order returning the first valid result. (_valid_ as in not null, not undefined, not 0 and not false)