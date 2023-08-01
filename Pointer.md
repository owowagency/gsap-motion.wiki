# Class: Pointer

## Hierarchy

- [`Motion`](../wiki/Motion)<{ `observable?`: `Observable`<`MouseEvent`\>  }\>

  ↳ **`Pointer`**

## Table of contents

### Constructors

- [constructor](../wiki/Pointer#constructor)

### Properties

- [clientX](../wiki/Pointer#clientx)
- [clientY](../wiki/Pointer#clienty)
- [meta](../wiki/Pointer#meta)
- [motionResizeObserver](../wiki/Pointer#motionresizeobserver)
- [normalX](../wiki/Pointer#normalx)
- [normalY](../wiki/Pointer#normaly)
- [reset](../wiki/Pointer#reset)
- [subscriptions](../wiki/Pointer#subscriptions)
- [viewHeight](../wiki/Pointer#viewheight)
- [viewWidth](../wiki/Pointer#viewwidth)
- [\_instance](../wiki/Pointer#_instance)
- [referenceFramerate](../wiki/Pointer#referenceframerate)
- [resetDebounceTime](../wiki/Pointer#resetdebouncetime)

### Accessors

- [observable](../wiki/Pointer#observable)
- [instance](../wiki/Pointer#instance)
- [referenceFrameTime](../wiki/Pointer#referenceframetime)

### Methods

- [destroy](../wiki/Pointer#destroy)
- [applyDeltaRatio](../wiki/Pointer#applydeltaratio)

## Constructors

### constructor

• `Private` **new Pointer**()

The Pointer class is a utility for interacting with the mouse/pointer.
It extends the Motion class and provides an observable for mouse events.

This class is implemented as a singleton, meaning only one instance of it exists.
Therefore, it does not need to be instantiated using `new Pointer();`. Instead, use `Pointer.instance`.

**`Example`**

```ts
// Create a custom cursor that mirrors the current pointer position.
gsap.ticker.add(() => {
   gsap.set("#custom-cursor", {
     x: Pointer.instance.clientX,
     y: Pointer.instance.clientY
   })
})
```

#### Overrides

[Motion](../wiki/Motion).[constructor](../wiki/Motion#constructor)

#### Defined in

[utilities/pointer/pointer.ts:25](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/pointer/pointer.ts#L25)

## Properties

### clientX

• **clientX**: `number`

The pointer's absolute x-coordinate within the viewport

#### Defined in

[utilities/pointer/pointer.ts:69](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/pointer/pointer.ts#L69)

___

### clientY

• **clientY**: `number`

The pointer's absolute y-coordinate within the viewport

#### Defined in

[utilities/pointer/pointer.ts:71](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/pointer/pointer.ts#L71)

___

### meta

• **meta**: { `observable?`: `Observable`<`MouseEvent`\>  } & `Record`<`string`, `unknown`\>

#### Inherited from

[Motion](../wiki/Motion).[meta](../wiki/Motion#meta)

#### Defined in

[utilities/motion/motion.ts:60](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L60)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Inherited from

[Motion](../wiki/Motion).[motionResizeObserver](../wiki/Motion#motionresizeobserver)

#### Defined in

[utilities/motion/motion.ts:59](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L59)

___

### normalX

• **normalX**: `number` = `0.5`

The pointer's x-coordinate normalized to a range of 0 to 1

#### Defined in

[utilities/pointer/pointer.ts:74](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/pointer/pointer.ts#L74)

___

### normalY

• **normalY**: `number` = `0.5`

The pointer's y-coordinate normalized to a range of 0 to 1

#### Defined in

[utilities/pointer/pointer.ts:76](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/pointer/pointer.ts#L76)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

Runs the cleanup function and resets this Motion instance.

#### Inherited from

[Motion](../wiki/Motion).[reset](../wiki/Motion#reset)

#### Defined in

[utilities/motion/motion.ts:136](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L136)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Inherited from

[Motion](../wiki/Motion).[subscriptions](../wiki/Motion#subscriptions)

#### Defined in

[utilities/motion/motion.ts:61](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L61)

___

### viewHeight

• **viewHeight**: `number` = `window.innerHeight`

The height of the window's inner viewport

#### Defined in

[utilities/pointer/pointer.ts:66](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/pointer/pointer.ts#L66)

___

### viewWidth

• **viewWidth**: `number` = `window.innerWidth`

The width of the window's inner viewport

#### Defined in

[utilities/pointer/pointer.ts:64](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/pointer/pointer.ts#L64)

___

### \_instance

▪ `Static` `Private` **\_instance**: [`Pointer`](../wiki/Pointer)

#### Defined in

[utilities/pointer/pointer.ts:7](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/pointer/pointer.ts#L7)

___

### referenceFramerate

▪ `Static` `Readonly` **referenceFramerate**: ``60``

Target framerate

#### Inherited from

[Motion](../wiki/Motion).[referenceFramerate](../wiki/Motion#referenceframerate)

#### Defined in

[utilities/motion/motion.ts:33](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L33)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Inherited from

[Motion](../wiki/Motion).[resetDebounceTime](../wiki/Motion#resetdebouncetime)

#### Defined in

[utilities/motion/motion.ts:30](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L30)

## Accessors

### observable

• `get` **observable**(): `undefined` \| `Observable`<`MouseEvent`\>

Returns the observable for mouse events.

#### Returns

`undefined` \| `Observable`<`MouseEvent`\>

#### Defined in

[utilities/pointer/pointer.ts:81](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/pointer/pointer.ts#L81)

___

### instance

• `Static` `get` **instance**(): [`Pointer`](../wiki/Pointer)

Returns the singleton instance of the Pointer class.
If the instance does not exist, it is created.

#### Returns

[`Pointer`](../wiki/Pointer)

#### Defined in

[utilities/pointer/pointer.ts:59](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/pointer/pointer.ts#L59)

___

### referenceFrameTime

• `Static` `get` **referenceFrameTime**(): `number`

Time between frames in milliseconds based on `Motion.referenceFrameRate`.

#### Returns

`number`

#### Inherited from

Motion.referenceFrameTime

#### Defined in

[utilities/motion/motion.ts:38](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L38)

## Methods

### destroy

▸ **destroy**(): `void`

Runs the cleanup function and makes this instance elegible for garbage collection.

#### Returns

`void`

#### Inherited from

[Motion](../wiki/Motion).[destroy](../wiki/Motion#destroy)

#### Defined in

[utilities/motion/motion.ts:148](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L148)

___

### applyDeltaRatio

▸ `Static` **applyDeltaRatio**(`value`): `number`

Multiplies a given `value` by the current gsap ticker's delta ratio,
so the rate of change will always be consistent even if the frame rate fluctuates.

Implements `gsap.ticker.deltaRatio()`

**`Example`**

```ts
// move `myObject` by 3 points on every tick.
myObject.x += Motion.applyDeltaRatio(3);
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | Value to multiply by delta ratio. |

#### Returns

`number`

#### Inherited from

[Motion](../wiki/Motion).[applyDeltaRatio](../wiki/Motion#applydeltaratio)

#### Defined in

[utilities/motion/motion.ts:53](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L53)
