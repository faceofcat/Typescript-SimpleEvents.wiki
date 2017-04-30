# The Typescript-SimpleEvents wiki!
============

[![Build Status](https://travis-ci.org/faceofcat/Typescript-SimpleEvents.svg?branch=master)](https://travis-ci.org/faceofcat/Typescript-SimpleEvents)
[![npm version](https://badge.fury.io/js/typescript-simpleevents.svg)](https://www.npmjs.com/package/typescript-simpleevents)

Very very simple events system for type/java script.

## Installation
------------

In order to install it you can run:

```sh
$ npm install -g typescript-simpleevents
```

or, to install it locally:
```sh
$ npm install -D typescript-simpleevents
```

## Included Event Classes
------------

[Base Event](./[Typescript-SimpleEvents]-Base-Event) - base class used by all the other events

[Simple Event](./[Typescript-SimpleEvents]-Simple-Event) - simple event implementation that doesn't provide any additional data or return values.

[Simple Data Event](./[Typescript-SimpleEvents]-Simple-Data-Event) - simple event implementation that provides data to its callbacks.

[Simple Cancelable Event](./[Typescript-SimpleEvents]-Simple-Cancelable-Event) - an event type that returns a (boolean | undefined) value allowing its callback functions to _cancel_ an action.

[Simple Cancelable Data Event](./[Typescript-SimpleEvents]-Simple-Cancelable-Data-Event) - an event type that provides data to its callbacks and returns a (boolean | undefined) value allowing callback functions to _cancel_ an action. 
