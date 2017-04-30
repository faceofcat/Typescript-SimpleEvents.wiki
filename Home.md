# The Typescript-SimpleEvents wiki!

## Included Event Classes

[Base Event](./Typescript-SimpleEvents-&mdash;-Base-Event) - base class used by all the other events

[Simple Event](./SimpleEvent) - simple event implementation that doesn't provide any additional data or return values.

[Simple Data Event](./SimpleDataEvent) - simple event implementation that provides data to its callbacks.

[Simple Cancelable Event](./CancelableEvent) - an event type that returns a (boolean | undefined) value allowing callback function to _cancel_ an action. 