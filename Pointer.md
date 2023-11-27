# Class: Pointer

**`Deprecated`**

This class is deprecated in favour of `getPointer`.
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

#### Overrides

[Motion](../wiki/Motion).[constructor](../wiki/Motion#constructor)

#### Defined in

[lib/utilities/pointer/pointer.legacy.ts:26](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/pointer/pointer.legacy.ts#L26)

## Properties

### clientX

• **clientX**: `number`

The pointer's absolute x-coordinate within the viewport

#### Defined in

[lib/utilities/pointer/pointer.legacy.ts:70](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/pointer/pointer.legacy.ts#L70)

___

### clientY

• **clientY**: `number`

The pointer's absolute y-coordinate within the viewport

#### Defined in

[lib/utilities/pointer/pointer.legacy.ts:72](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/pointer/pointer.legacy.ts#L72)

___

### meta

• **meta**: { `observable?`: `Observable`<`MouseEvent`\>  } & `Record`<`string`, `unknown`\>

#### Inherited from

[Motion](../wiki/Motion).[meta](../wiki/Motion#meta)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:73](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/motion/motion.legacy.ts#L73)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Inherited from

[Motion](../wiki/Motion).[motionResizeObserver](../wiki/Motion#motionresizeobserver)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:72](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/motion/motion.legacy.ts#L72)

___

### normalX

• **normalX**: `number` = `0.5`

The pointer's x-coordinate normalized to a range of 0 to 1

#### Defined in

[lib/utilities/pointer/pointer.legacy.ts:75](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/pointer/pointer.legacy.ts#L75)

___

### normalY

• **normalY**: `number` = `0.5`

The pointer's y-coordinate normalized to a range of 0 to 1

#### Defined in

[lib/utilities/pointer/pointer.legacy.ts:77](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/pointer/pointer.legacy.ts#L77)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

Runs the cleanup function and resets this Motion instance.

#### Inherited from

[Motion](../wiki/Motion).[reset](../wiki/Motion#reset)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:138](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/motion/motion.legacy.ts#L138)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Inherited from

[Motion](../wiki/Motion).[subscriptions](../wiki/Motion#subscriptions)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:74](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/motion/motion.legacy.ts#L74)

___

### viewHeight

• **viewHeight**: `number` = `window.innerHeight`

The height of the window's inner viewport

#### Defined in

[lib/utilities/pointer/pointer.legacy.ts:67](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/pointer/pointer.legacy.ts#L67)

___

### viewWidth

• **viewWidth**: `number` = `window.innerWidth`

The width of the window's inner viewport

#### Defined in

[lib/utilities/pointer/pointer.legacy.ts:65](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/pointer/pointer.legacy.ts#L65)

___

### \_instance

▪ `Static` `Private` **\_instance**: [`Pointer`](../wiki/Pointer)

#### Defined in

[lib/utilities/pointer/pointer.legacy.ts:24](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/pointer/pointer.legacy.ts#L24)

___

### referenceFramerate

▪ `Static` `Readonly` **referenceFramerate**: ``60``

Target framerate

#### Inherited from

[Motion](../wiki/Motion).[referenceFramerate](../wiki/Motion#referenceframerate)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:46](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/motion/motion.legacy.ts#L46)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Inherited from

[Motion](../wiki/Motion).[resetDebounceTime](../wiki/Motion#resetdebouncetime)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:43](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/motion/motion.legacy.ts#L43)

## Accessors

### observable

• `get` **observable**(): `undefined` \| `Observable`<`MouseEvent`\>

Returns the observable for mouse events.

#### Returns

`undefined` \| `Observable`<`MouseEvent`\>

#### Defined in

[lib/utilities/pointer/pointer.legacy.ts:82](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/pointer/pointer.legacy.ts#L82)

___

### instance

• `Static` `get` **instance**(): [`Pointer`](../wiki/Pointer)

Returns the singleton instance of the Pointer class.
If the instance does not exist, it is created.

#### Returns

[`Pointer`](../wiki/Pointer)

#### Defined in

[lib/utilities/pointer/pointer.legacy.ts:60](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/pointer/pointer.legacy.ts#L60)

___

### referenceFrameTime

• `Static` `get` **referenceFrameTime**(): `number`

Time between frames in milliseconds based on `Motion.referenceFrameRate`.

#### Returns

`number`

#### Inherited from

Motion.referenceFrameTime

#### Defined in

[lib/utilities/motion/motion.legacy.ts:51](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/motion/motion.legacy.ts#L51)

## Methods

### destroy

▸ **destroy**(): `void`

Runs the cleanup function and makes this instance elegible for garbage collection.

#### Returns

`void`

#### Inherited from

[Motion](../wiki/Motion).[destroy](../wiki/Motion#destroy)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:150](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/motion/motion.legacy.ts#L150)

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

[lib/utilities/motion/motion.legacy.ts:66](https://github.com/owowagency/gsap-motion/blob/ef78c5a/lib/utilities/motion/motion.legacy.ts#L66)
