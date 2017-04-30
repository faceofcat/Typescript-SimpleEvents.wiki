An event type that provides data to its callbacks and returns a (boolean | undefined) value allowing callback functions to _cancel_ an action. 

## Class Information

```typescript
export interface CancelableDataEvent<D> {
    on(callback: (data: D) => boolean): number;
    off(handle: number): void;
    trigger(data: D): boolean | undefined;
}

export class SimpleCancelableDataEvent<D> extends BaseEvent<D, boolean> implements CancelableDataEvent<D> {
    on= (callback: (data: D) => boolean): number => super.add(callback);
    off= (handle: number): void => super.remove(handle);
    trigger= (data: D): boolean | undefined => super.getResult(data, false);
}
```

* __on:__ adds a callback to the invoke list and returns its handle;
* __off:__ removes a callback from the invoke list based on its handle;
* __trigger:__ invokes all the callback in order; if there are no callback registered it will return _undefined_; if there is at least one callback it will return _true_ if at least one callback returns _true_, or _false_ otherwise;

## Example Usage

the following __test.ts__ compiled into __test.js__:
```typescript
import { SimpleCancelableDataEvent as CancelableDataEvent } from "typescript-simpleevents";

class EventTest {
    readonly cancelAction = new CancelableDataEvent<number>();

    doAction(index: number) {
       if (!this.cancelAction.trigger(index)) {
           console.log(`Action ${index}!`);
       }
    }
}

const test = new EventTest();
const handle = test.cancelAction.on(x => x == 2);
test.doAction(1);
test.doAction(2);
test.doAction(3);
```

wil have the __output__:
```sh
> node test.js
Action 1!
Action 3!
```