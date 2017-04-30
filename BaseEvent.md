#Typescript-SimpleEvents :: BaseEvents

```typescript
export class BaseEvent<D, R> {
    protected add(callback: (data: D) => R): number;
    protected remove(handler: number): void;
    protected removeAll(): void;
    protected getCallbacks(): ((data: D) => R)[];
    protected getResult(data: D, defaultValueOfCallback: R | undefined = undefined): R | undefined;
}
```