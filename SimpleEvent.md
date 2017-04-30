# Typescript-SimpleEvents :: Simple Event

This is the simplest type of all the provided events..

## Class Information

```typescript
export interface Event {
    on(callback: () => void): number;
    off(handle: number): void;
    trigger(): void;
}

export class SimpleEvent extends BaseEvent<void, void> implements Event {
    on= (callback: () => void): number => super.add(callback);
    off= (handler: number): void => super.remove(handler);
    trigger= (): void => super.getResult(undefined);
}
```

* __on:__  adds a callback to the invoke list and returns its handle;
* __off:__ removes a callback from the invoke list based on its handle;
* __trigger:__ invokes all the callback in order;

## Example Usage

the following __test.ts__ compiled into __test.js__:
```typescript
import { SimpleEvent } from "typescript-simpleevents";

class EventTest {
    readonly action = new SimpleEvent();

    doAction() {
        this.action.trigger();
    }
}

const test = new EventTest();
test.action.on(() => { console.log('Action!'); });
test.doAction()
```

wil have the __output__:
```sh
> node test.js
Action!
```