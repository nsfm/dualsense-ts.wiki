# Class: Dualsense

## Hierarchy

- [`Input`](../wiki/Input)<[`Dualsense`](../wiki/Dualsense)\>

  ↳ **`Dualsense`**

## Table of contents

### Constructors

- [constructor](../wiki/Dualsense#constructor)

### Properties

- [circle](../wiki/Dualsense#circle)
- [create](../wiki/Dualsense#create)
- [cross](../wiki/Dualsense#cross)
- [dpad](../wiki/Dualsense#dpad)
- [hid](../wiki/Dualsense#hid)
- [id](../wiki/Dualsense#id)
- [lastChange](../wiki/Dualsense#lastchange)
- [lastInput](../wiki/Dualsense#lastinput)
- [left](../wiki/Dualsense#left)
- [mute](../wiki/Dualsense#mute)
- [options](../wiki/Dualsense#options)
- [ps](../wiki/Dualsense#ps)
- [right](../wiki/Dualsense#right)
- [square](../wiki/Dualsense#square)
- [state](../wiki/Dualsense#state)
- [threshold](../wiki/Dualsense#threshold)
- [touchpad](../wiki/Dualsense#touchpad)
- [triangle](../wiki/Dualsense#triangle)
- [captureRejectionSymbol](../wiki/Dualsense#capturerejectionsymbol)
- [captureRejections](../wiki/Dualsense#capturerejections)
- [defaultMaxListeners](../wiki/Dualsense#defaultmaxlisteners)
- [errorMonitor](../wiki/Dualsense#errormonitor)

### Accessors

- [active](../wiki/Dualsense#active)

### Methods

- [addListener](../wiki/Dualsense#addlistener)
- [emit](../wiki/Dualsense#emit)
- [eventNames](../wiki/Dualsense#eventnames)
- [getMaxListeners](../wiki/Dualsense#getmaxlisteners)
- [listenerCount](../wiki/Dualsense#listenercount)
- [listeners](../wiki/Dualsense#listeners)
- [next](../wiki/Dualsense#next)
- [off](../wiki/Dualsense#off)
- [on](../wiki/Dualsense#on)
- [once](../wiki/Dualsense#once)
- [prependListener](../wiki/Dualsense#prependlistener)
- [prependOnceListener](../wiki/Dualsense#prependoncelistener)
- [promise](../wiki/Dualsense#promise)
- [rawListeners](../wiki/Dualsense#rawlisteners)
- [removeAllListeners](../wiki/Dualsense#removealllisteners)
- [removeListener](../wiki/Dualsense#removelistener)
- [setMaxListeners](../wiki/Dualsense#setmaxlisteners)
- [toString](../wiki/Dualsense#tostring)
- [getEventListeners](../wiki/Dualsense#geteventlisteners)
- [listenerCount](../wiki/Dualsense#listenercount-1)
- [on](../wiki/Dualsense#on-1)
- [once](../wiki/Dualsense#once-1)
- [setMaxListeners](../wiki/Dualsense#setmaxlisteners-1)

## Constructors

### constructor

• **new Dualsense**(`params?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`DualsenseParams`](../wiki/DualsenseParams) |

#### Overrides

Input&lt;Dualsense\&gt;.constructor

#### Defined in

[src/dualsense.ts:105](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L105)

## Properties

### circle

• `Readonly` **circle**: [`Momentary`](../wiki/Momentary)

#### Defined in

[src/dualsense.ts:85](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L85)

___

### create

• `Readonly` **create**: [`Momentary`](../wiki/Momentary)

#### Defined in

[src/dualsense.ts:82](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L82)

___

### cross

• `Readonly` **cross**: [`Momentary`](../wiki/Momentary)

#### Defined in

[src/dualsense.ts:86](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L86)

___

### dpad

• `Readonly` **dpad**: [`Dpad`](../wiki/Dpad)

#### Defined in

[src/dualsense.ts:89](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L89)

___

### hid

• `Readonly` **hid**: ``null`` \| [`DualsenseHID`](../wiki/DualsenseHID) = `null`

#### Defined in

[src/dualsense.ts:96](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L96)

___

### id

• `Readonly` **id**: `symbol`

#### Inherited from

[Input](../wiki/Input).[id](../wiki/Input#id)

#### Defined in

[src/input.ts:70](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L70)

___

### lastChange

• **lastChange**: `number`

Timestamp of the last received input that changed the state.

#### Inherited from

[Input](../wiki/Input).[lastChange](../wiki/Input#lastchange)

#### Defined in

[src/input.ts:75](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L75)

___

### lastInput

• **lastInput**: `number`

Timestamp of the last received input, even if it didn't change the state.

#### Inherited from

[Input](../wiki/Input).[lastInput](../wiki/Input#lastinput)

#### Defined in

[src/input.ts:80](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L80)

___

### left

• `Readonly` **left**: [`Unisense`](../wiki/Unisense)

#### Defined in

[src/dualsense.ts:91](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L91)

___

### mute

• `Readonly` **mute**: [`Mute`](../wiki/Mute)

#### Defined in

[src/dualsense.ts:79](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L79)

___

### options

• `Readonly` **options**: [`Momentary`](../wiki/Momentary)

#### Defined in

[src/dualsense.ts:81](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L81)

___

### ps

• `Readonly` **ps**: [`Momentary`](../wiki/Momentary)

#### Defined in

[src/dualsense.ts:78](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L78)

___

### right

• `Readonly` **right**: [`Unisense`](../wiki/Unisense)

#### Defined in

[src/dualsense.ts:92](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L92)

___

### square

• `Readonly` **square**: [`Momentary`](../wiki/Momentary)

#### Defined in

[src/dualsense.ts:87](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L87)

___

### state

• `Readonly` **state**: [`Dualsense`](../wiki/Dualsense)

#### Overrides

Input.state

#### Defined in

[src/dualsense.ts:76](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L76)

___

### threshold

• **threshold**: `number` = `0`

Ignore state changes smaller than this threshold (numeric inputs only).

#### Inherited from

[Input](../wiki/Input).[threshold](../wiki/Input#threshold)

#### Defined in

[src/input.ts:85](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L85)

___

### touchpad

• `Readonly` **touchpad**: [`Touchpad`](../wiki/Touchpad)

#### Defined in

[src/dualsense.ts:94](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L94)

___

### triangle

• `Readonly` **triangle**: [`Momentary`](../wiki/Momentary)

#### Defined in

[src/dualsense.ts:84](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L84)

___

### captureRejectionSymbol

▪ `Static` `Readonly` **captureRejectionSymbol**: typeof [`captureRejectionSymbol`](../wiki/Dualsense#capturerejectionsymbol)

#### Inherited from

[Input](../wiki/Input).[captureRejectionSymbol](../wiki/Input#capturerejectionsymbol)

#### Defined in

node_modules/@types/node/events.d.ts:301

___

### captureRejections

▪ `Static` **captureRejections**: `boolean`

Sets or gets the default captureRejection value for all emitters.

#### Inherited from

[Input](../wiki/Input).[captureRejections](../wiki/Input#capturerejections)

#### Defined in

node_modules/@types/node/events.d.ts:306

___

### defaultMaxListeners

▪ `Static` **defaultMaxListeners**: `number`

#### Inherited from

[Input](../wiki/Input).[defaultMaxListeners](../wiki/Input#defaultmaxlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:307

___

### errorMonitor

▪ `Static` `Readonly` **errorMonitor**: typeof [`errorMonitor`](../wiki/Dualsense#errormonitor)

This symbol shall be used to install a listener for only monitoring `'error'`
events. Listeners installed using this symbol are called before the regular
`'error'` listeners are called.

Installing a listener using this symbol does not change the behavior once an
`'error'` event is emitted, therefore the process will still crash if no
regular `'error'` listener is installed.

#### Inherited from

[Input](../wiki/Input).[errorMonitor](../wiki/Input#errormonitor)

#### Defined in

node_modules/@types/node/events.d.ts:300

## Accessors

### active

• `get` **active**(): `boolean`

#### Returns

`boolean`

#### Overrides

Input.active

#### Defined in

[src/dualsense.ts:98](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L98)

## Methods

### addListener

▸ **addListener**(`eventName`, `listener`): [`Dualsense`](../wiki/Dualsense)

Alias for `emitter.on(eventName, listener)`.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`Dualsense`](../wiki/Dualsense)

#### Inherited from

[Input](../wiki/Input).[addListener](../wiki/Input#addlistener)

#### Defined in

node_modules/@types/node/events.d.ts:327

___

### emit

▸ **emit**(`event`, ...`args`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | [`InputEvent`](../wiki/Exports#inputevent) |
| `...args` | [[`Input`](../wiki/Input)<[`Dualsense`](../wiki/Dualsense)\>, [`Input`](../wiki/Input)<`unknown`\> \| [`Input`](../wiki/Input)<[`Dualsense`](../wiki/Dualsense)\>] |

#### Returns

`boolean`

#### Inherited from

[Input](../wiki/Input).[emit](../wiki/Input#emit)

#### Defined in

[src/input.ts:53](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L53)

___

### eventNames

▸ **eventNames**(): (`string` \| `symbol`)[]

Returns an array listing the events for which the emitter has registered
listeners. The values in the array are strings or `Symbol`s.

```js
const EventEmitter = require('events');
const myEE = new EventEmitter();
myEE.on('foo', () => {});
myEE.on('bar', () => {});

const sym = Symbol('symbol');
myEE.on(sym, () => {});

console.log(myEE.eventNames());
// Prints: [ 'foo', 'bar', Symbol(symbol) ]
```

**`since`** v6.0.0

#### Returns

(`string` \| `symbol`)[]

#### Inherited from

[Input](../wiki/Input).[eventNames](../wiki/Input#eventnames)

#### Defined in

node_modules/@types/node/events.d.ts:642

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/Dualsense#defaultmaxlisteners).

**`since`** v1.0.0

#### Returns

`number`

#### Inherited from

[Input](../wiki/Input).[getMaxListeners](../wiki/Input#getmaxlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:499

___

### listenerCount

▸ **listenerCount**(`eventName`): `number`

Returns the number of listeners listening to the event named `eventName`.

**`since`** v3.2.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event being listened for |

#### Returns

`number`

#### Inherited from

[Input](../wiki/Input).[listenerCount](../wiki/Input#listenercount)

#### Defined in

node_modules/@types/node/events.d.ts:589

___

### listeners

▸ **listeners**(`eventName`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`.

```js
server.on('connection', (stream) => {
  console.log('someone connected!');
});
console.log(util.inspect(server.listeners('connection')));
// Prints: [ [Function] ]
```

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Inherited from

[Input](../wiki/Input).[listeners](../wiki/Input#listeners)

#### Defined in

node_modules/@types/node/events.d.ts:512

___

### next

▸ **next**(): `Promise`<`IteratorResult`<[`Dualsense`](../wiki/Dualsense), `any`\>\>

Resolves on the next change to this input's state.

#### Returns

`Promise`<`IteratorResult`<[`Dualsense`](../wiki/Dualsense), `any`\>\>

#### Inherited from

[Input](../wiki/Input).[next](../wiki/Input#next)

#### Defined in

[src/input.ts:101](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L101)

___

### off

▸ **off**(`eventName`, `listener`): [`Dualsense`](../wiki/Dualsense)

Alias for `emitter.removeListener()`.

**`since`** v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`Dualsense`](../wiki/Dualsense)

#### Inherited from

[Input](../wiki/Input).[off](../wiki/Input#off)

#### Defined in

node_modules/@types/node/events.d.ts:472

___

### on

▸ **on**(`event`, `listener`): [`Dualsense`](../wiki/Dualsense)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | [`InputEvent`](../wiki/Exports#inputevent) |
| `listener` | (`input`: [`Input`](../wiki/Input)<[`Dualsense`](../wiki/Dualsense)\>, `changed`: [`Input`](../wiki/Input)<`unknown`\>) => `unknown` |

#### Returns

[`Dualsense`](../wiki/Dualsense)

#### Inherited from

[Input](../wiki/Input).[on](../wiki/Input#on)

#### Defined in

[src/input.ts:46](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L46)

___

### once

▸ **once**(`eventName`, `listener`): [`Dualsense`](../wiki/Dualsense)

Adds a **one-time**`listener` function for the event named `eventName`. The
next time `eventName` is triggered, this listener is removed and then invoked.

```js
server.once('connection', (stream) => {
  console.log('Ah, we have our first user!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

By default, event listeners are invoked in the order they are added. The`emitter.prependOnceListener()` method can be used as an alternative to add the
event listener to the beginning of the listeners array.

```js
const myEE = new EventEmitter();
myEE.once('foo', () => console.log('a'));
myEE.prependOnceListener('foo', () => console.log('b'));
myEE.emit('foo');
// Prints:
//   b
//   a
```

**`since`** v0.3.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`Dualsense`](../wiki/Dualsense)

#### Inherited from

[Input](../wiki/Input).[once](../wiki/Input#once)

#### Defined in

node_modules/@types/node/events.d.ts:387

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`Dualsense`](../wiki/Dualsense)

Adds the `listener` function to the _beginning_ of the listeners array for the
event named `eventName`. No checks are made to see if the `listener` has
already been added. Multiple calls passing the same combination of `eventName`and `listener` will result in the `listener` being added, and called, multiple
times.

```js
server.prependListener('connection', (stream) => {
  console.log('someone connected!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v6.0.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`Dualsense`](../wiki/Dualsense)

#### Inherited from

[Input](../wiki/Input).[prependListener](../wiki/Input#prependlistener)

#### Defined in

node_modules/@types/node/events.d.ts:607

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`Dualsense`](../wiki/Dualsense)

Adds a **one-time**`listener` function for the event named `eventName` to the_beginning_ of the listeners array. The next time `eventName` is triggered, this
listener is removed, and then invoked.

```js
server.prependOnceListener('connection', (stream) => {
  console.log('Ah, we have our first user!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v6.0.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`Dualsense`](../wiki/Dualsense)

#### Inherited from

[Input](../wiki/Input).[prependOnceListener](../wiki/Input#prependoncelistener)

#### Defined in

node_modules/@types/node/events.d.ts:623

___

### promise

▸ **promise**(): `Promise`<[`Dualsense`](../wiki/Dualsense)\>

Resolves on the next change to this input's state.

#### Returns

`Promise`<[`Dualsense`](../wiki/Dualsense)\>

#### Inherited from

[Input](../wiki/Input).[promise](../wiki/Input#promise)

#### Defined in

[src/input.ts:112](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L112)

___

### rawListeners

▸ **rawListeners**(`eventName`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`,
including any wrappers (such as those created by `.once()`).

```js
const emitter = new EventEmitter();
emitter.once('log', () => console.log('log once'));

// Returns a new Array with a function `onceWrapper` which has a property
// `listener` which contains the original listener bound above
const listeners = emitter.rawListeners('log');
const logFnWrapper = listeners[0];

// Logs "log once" to the console and does not unbind the `once` event
logFnWrapper.listener();

// Logs "log once" to the console and removes the listener
logFnWrapper();

emitter.on('log', () => console.log('log persistently'));
// Will return a new Array with a single function bound by `.on()` above
const newListeners = emitter.rawListeners('log');

// Logs "log persistently" twice
newListeners[0]();
emitter.emit('log');
```

**`since`** v9.4.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Inherited from

[Input](../wiki/Input).[rawListeners](../wiki/Input#rawlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:542

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`Dualsense`](../wiki/Dualsense)

Removes all listeners, or those of the specified `eventName`.

It is bad practice to remove listeners added elsewhere in the code,
particularly when the `EventEmitter` instance was created by some other
component or module (e.g. sockets or file streams).

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | `string` \| `symbol` |

#### Returns

[`Dualsense`](../wiki/Dualsense)

#### Inherited from

[Input](../wiki/Input).[removeAllListeners](../wiki/Input#removealllisteners)

#### Defined in

node_modules/@types/node/events.d.ts:483

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`Dualsense`](../wiki/Dualsense)

Removes the specified `listener` from the listener array for the event named`eventName`.

```js
const callback = (stream) => {
  console.log('someone connected!');
};
server.on('connection', callback);
// ...
server.removeListener('connection', callback);
```

`removeListener()` will remove, at most, one instance of a listener from the
listener array. If any single listener has been added multiple times to the
listener array for the specified `eventName`, then `removeListener()` must be
called multiple times to remove each instance.

Once an event is emitted, all listeners attached to it at the
time of emitting are called in order. This implies that any`removeListener()` or `removeAllListeners()` calls _after_ emitting and_before_ the last listener finishes execution will
not remove them from`emit()` in progress. Subsequent events behave as expected.

```js
const myEmitter = new MyEmitter();

const callbackA = () => {
  console.log('A');
  myEmitter.removeListener('event', callbackB);
};

const callbackB = () => {
  console.log('B');
};

myEmitter.on('event', callbackA);

myEmitter.on('event', callbackB);

// callbackA removes listener callbackB but it will still be called.
// Internal listener array at time of emit [callbackA, callbackB]
myEmitter.emit('event');
// Prints:
//   A
//   B

// callbackB is now removed.
// Internal listener array [callbackA]
myEmitter.emit('event');
// Prints:
//   A
```

Because listeners are managed using an internal array, calling this will
change the position indices of any listener registered _after_ the listener
being removed. This will not impact the order in which listeners are called,
but it means that any copies of the listener array as returned by
the `emitter.listeners()` method will need to be recreated.

When a single function has been added as a handler multiple times for a single
event (as in the example below), `removeListener()` will remove the most
recently added instance. In the example the `once('ping')`listener is removed:

```js
const ee = new EventEmitter();

function pong() {
  console.log('pong');
}

ee.on('ping', pong);
ee.once('ping', pong);
ee.removeListener('ping', pong);

ee.emit('ping');
ee.emit('ping');
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`Dualsense`](../wiki/Dualsense)

#### Inherited from

[Input](../wiki/Input).[removeListener](../wiki/Input#removelistener)

#### Defined in

node_modules/@types/node/events.d.ts:467

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`Dualsense`](../wiki/Dualsense)

By default `EventEmitter`s will print a warning if more than `10` listeners are
added for a particular event. This is a useful default that helps finding
memory leaks. The `emitter.setMaxListeners()` method allows the limit to be
modified for this specific `EventEmitter` instance. The value can be set to`Infinity` (or `0`) to indicate an unlimited number of listeners.

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v0.3.5

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `number` |

#### Returns

[`Dualsense`](../wiki/Dualsense)

#### Inherited from

[Input](../wiki/Input).[setMaxListeners](../wiki/Input#setmaxlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:493

___

### toString

▸ **toString**(): `string`

Render a convenient debugging string.

#### Returns

`string`

#### Inherited from

[Input](../wiki/Input).[toString](../wiki/Input#tostring)

#### Defined in

[src/input.ts:121](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L121)

___

### getEventListeners

▸ `Static` **getEventListeners**(`emitter`, `name`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`.

For `EventEmitter`s this behaves exactly the same as calling `.listeners` on
the emitter.

For `EventTarget`s this is the only way to get the event listeners for the
event target. This is useful for debugging and diagnostic purposes.

```js
const { getEventListeners, EventEmitter } = require('events');

{
  const ee = new EventEmitter();
  const listener = () => console.log('Events are fun');
  ee.on('foo', listener);
  getEventListeners(ee, 'foo'); // [listener]
}
{
  const et = new EventTarget();
  const listener = () => console.log('Events are fun');
  et.addEventListener('foo', listener);
  getEventListeners(et, 'foo'); // [listener]
}
```

**`since`** v15.2.0, v14.17.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `EventEmitter` \| `DOMEventTarget` |
| `name` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Inherited from

[Input](../wiki/Input).[getEventListeners](../wiki/Input#geteventlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:270

___

### listenerCount

▸ `Static` **listenerCount**(`emitter`, `eventName`): `number`

A class method that returns the number of listeners for the given `eventName`registered on the given `emitter`.

```js
const { EventEmitter, listenerCount } = require('events');
const myEmitter = new EventEmitter();
myEmitter.on('event', () => {});
myEmitter.on('event', () => {});
console.log(listenerCount(myEmitter, 'event'));
// Prints: 2
```

**`since`** v0.9.12

**`deprecated`** Since v3.2.0 - Use `listenerCount` instead.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `EventEmitter` | The emitter to query |
| `eventName` | `string` \| `symbol` | The event name |

#### Returns

`number`

#### Inherited from

[Input](../wiki/Input).[listenerCount](../wiki/Input#listenercount-1)

#### Defined in

node_modules/@types/node/events.d.ts:242

___

### on

▸ `Static` **on**(`emitter`, `eventName`, `options?`): `AsyncIterableIterator`<`any`\>

```js
const { on, EventEmitter } = require('events');

(async () => {
  const ee = new EventEmitter();

  // Emit later on
  process.nextTick(() => {
    ee.emit('foo', 'bar');
    ee.emit('foo', 42);
  });

  for await (const event of on(ee, 'foo')) {
    // The execution of this inner block is synchronous and it
    // processes one event at a time (even with await). Do not use
    // if concurrent execution is required.
    console.log(event); // prints ['bar'] [42]
  }
  // Unreachable here
})();
```

Returns an `AsyncIterator` that iterates `eventName` events. It will throw
if the `EventEmitter` emits `'error'`. It removes all listeners when
exiting the loop. The `value` returned by each iteration is an array
composed of the emitted event arguments.

An `AbortSignal` can be used to cancel waiting on events:

```js
const { on, EventEmitter } = require('events');
const ac = new AbortController();

(async () => {
  const ee = new EventEmitter();

  // Emit later on
  process.nextTick(() => {
    ee.emit('foo', 'bar');
    ee.emit('foo', 42);
  });

  for await (const event of on(ee, 'foo', { signal: ac.signal })) {
    // The execution of this inner block is synchronous and it
    // processes one event at a time (even with await). Do not use
    // if concurrent execution is required.
    console.log(event); // prints ['bar'] [42]
  }
  // Unreachable here
})();

process.nextTick(() => ac.abort());
```

**`since`** v13.6.0, v12.16.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `EventEmitter` | - |
| `eventName` | `string` | The name of the event being listened for |
| `options?` | `StaticEventEmitterOptions` | - |

#### Returns

`AsyncIterableIterator`<`any`\>

that iterates `eventName` events emitted by the `emitter`

#### Inherited from

[Input](../wiki/Input).[on](../wiki/Input#on-1)

#### Defined in

node_modules/@types/node/events.d.ts:221

___

### once

▸ `Static` **once**(`emitter`, `eventName`, `options?`): `Promise`<`any`[]\>

Creates a `Promise` that is fulfilled when the `EventEmitter` emits the given
event or that is rejected if the `EventEmitter` emits `'error'` while waiting.
The `Promise` will resolve with an array of all the arguments emitted to the
given event.

This method is intentionally generic and works with the web platform [EventTarget](https://dom.spec.whatwg.org/#interface-eventtarget) interface, which has no special`'error'` event
semantics and does not listen to the `'error'` event.

```js
const { once, EventEmitter } = require('events');

async function run() {
  const ee = new EventEmitter();

  process.nextTick(() => {
    ee.emit('myevent', 42);
  });

  const [value] = await once(ee, 'myevent');
  console.log(value);

  const err = new Error('kaboom');
  process.nextTick(() => {
    ee.emit('error', err);
  });

  try {
    await once(ee, 'myevent');
  } catch (err) {
    console.log('error happened', err);
  }
}

run();
```

The special handling of the `'error'` event is only used when `events.once()`is used to wait for another event. If `events.once()` is used to wait for the
'`error'` event itself, then it is treated as any other kind of event without
special handling:

```js
const { EventEmitter, once } = require('events');

const ee = new EventEmitter();

once(ee, 'error')
  .then(([err]) => console.log('ok', err.message))
  .catch((err) => console.log('error', err.message));

ee.emit('error', new Error('boom'));

// Prints: ok boom
```

An `AbortSignal` can be used to cancel waiting for the event:

```js
const { EventEmitter, once } = require('events');

const ee = new EventEmitter();
const ac = new AbortController();

async function foo(emitter, event, signal) {
  try {
    await once(emitter, event, { signal });
    console.log('event emitted!');
  } catch (error) {
    if (error.name === 'AbortError') {
      console.error('Waiting for the event was canceled!');
    } else {
      console.error('There was an error', error.message);
    }
  }
}

foo(ee, 'foo', ac.signal);
ac.abort(); // Abort waiting for the event
ee.emit('foo'); // Prints: Waiting for the event was canceled!
```

**`since`** v11.13.0, v10.16.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `NodeEventTarget` |
| `eventName` | `string` \| `symbol` |
| `options?` | `StaticEventEmitterOptions` |

#### Returns

`Promise`<`any`[]\>

#### Inherited from

[Input](../wiki/Input).[once](../wiki/Input#once-1)

#### Defined in

node_modules/@types/node/events.d.ts:157

▸ `Static` **once**(`emitter`, `eventName`, `options?`): `Promise`<`any`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `DOMEventTarget` |
| `eventName` | `string` |
| `options?` | `StaticEventEmitterOptions` |

#### Returns

`Promise`<`any`[]\>

#### Inherited from

[Input](../wiki/Input).[once](../wiki/Input#once-1)

#### Defined in

node_modules/@types/node/events.d.ts:162

___

### setMaxListeners

▸ `Static` **setMaxListeners**(`n?`, ...`eventTargets`): `void`

By default `EventEmitter`s will print a warning if more than `10` listeners are
added for a particular event. This is a useful default that helps finding
memory leaks. The `EventEmitter.setMaxListeners()` method allows the default limit to be
modified (if eventTargets is empty) or modify the limit specified in every `EventTarget` | `EventEmitter` passed as arguments.
The value can be set to`Infinity` (or `0`) to indicate an unlimited number of listeners.

```js
EventEmitter.setMaxListeners(20);
// Equivalent to
EventEmitter.defaultMaxListeners = 20;

const eventTarget = new EventTarget();
// Only way to increase limit for `EventTarget` instances
// as these doesn't expose its own `setMaxListeners` method
EventEmitter.setMaxListeners(20, eventTarget);
```

**`since`** v15.3.0, v14.17.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `n?` | `number` |
| `...eventTargets` | (`EventEmitter` \| `DOMEventTarget`)[] |

#### Returns

`void`

#### Inherited from

[Input](../wiki/Input).[setMaxListeners](../wiki/Input#setmaxlisteners-1)

#### Defined in

node_modules/@types/node/events.d.ts:290
