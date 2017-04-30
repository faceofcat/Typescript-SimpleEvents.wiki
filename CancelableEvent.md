# Typescript-SimpleEvents :: Simple Cancelable Event

An event type that returns a (boolean | undefined) value allowing callback function to _cancel_ an action. 

## Class Information

```typescript
export interface CancelableEvent {
    on(callback: ()=> boolean): number;
    off(handle: number): void;
    trigger(): boolean | undefined;
}

export class SimpleCancelableEvent extends BaseEvent<void, boolean> implements CancelableEvent {
    on= (callback: () => boolean): number => super.add(callback);
    off= (handle: number): void => super.remove(handle);
    trigger= (): boolean | undefined => super.getResult(undefined, false);
}
```

* __on:__ adds a callback to the invoke list and returns its handle;
* __off:__ removes a callback from the invoke list based on its handle;
* __trigger:__ invokes all the callback in order; if there are no callback registered it will return _undefined_; if there is at least one callback it will return _true_ if at least one callback returns _true_, or _false_ otherwise;

## Example Usage

the following __test.ts__ compiled into __test.js__:
```typescript
import { SimpleCancelableEvent } from "typescript-simpleevents";

class EventTest {
    readonly cancelAction = new SimpleCancelableEvent();

    doAction(index: number) {
       if (!this.cancelAction.trigger()) {
           console.log(`Action ${index}!`);
       }
    }
}

const test = new EventTest();
test.doAction(1);
const handle = test.cancelAction.on(() => true);
test.doAction(2);
test.cancelAction.off(handle);
test.doAction(3);
```

wil have the __output__:
```sh
> node test.js
Action 1!
Action 3!
```