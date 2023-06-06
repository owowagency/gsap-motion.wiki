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

Utility for doing stuff with the mouse/pointer.

_This class exposes a static singleton `instance`,
and does **not** have to be created using `new Pointer();`_

**`Example`**

```ts
// Make a custom cursor that copies the current pointer position.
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

[utilities/pointer/pointer.ts:24](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/pointer/pointer.ts#L24)

## Properties

### clientX

• **clientX**: `number`

Pointer absolute x position

#### Defined in

[utilities/pointer/pointer.ts:64](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/pointer/pointer.ts#L64)

___

### clientY

• **clientY**: `number`

Pointer absolute y position

#### Defined in

[utilities/pointer/pointer.ts:66](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/pointer/pointer.ts#L66)

___

### meta

• **meta**: { `observable?`: `Observable`<`MouseEvent`\>  } & `Record`<`string`, `unknown`\>

#### Inherited from

[Motion](../wiki/Motion).[meta](../wiki/Motion#meta)

#### Defined in

[utilities/motion/motion.ts:53](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/motion/motion.ts#L53)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Inherited from

[Motion](../wiki/Motion).[motionResizeObserver](../wiki/Motion#motionresizeobserver)

#### Defined in

[utilities/motion/motion.ts:52](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/motion/motion.ts#L52)

___

### normalX

• **normalX**: `number` = `0.5`

Pointer normalized x position (0 to 1)

#### Defined in

[utilities/pointer/pointer.ts:69](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/pointer/pointer.ts#L69)

___

### normalY

• **normalY**: `number` = `0.5`

Pointer normalized y position (0 to 1)

#### Defined in

[utilities/pointer/pointer.ts:71](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/pointer/pointer.ts#L71)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

Runs the cleanup function and resets this Motion instance.

#### Inherited from

[Motion](../wiki/Motion).[reset](../wiki/Motion#reset)

#### Defined in

[utilities/motion/motion.ts:129](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/motion/motion.ts#L129)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Inherited from

[Motion](../wiki/Motion).[subscriptions](../wiki/Motion#subscriptions)

#### Defined in

[utilities/motion/motion.ts:54](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/motion/motion.ts#L54)

___

### viewHeight

• **viewHeight**: `number` = `window.innerHeight`

Window inner height

#### Defined in

[utilities/pointer/pointer.ts:61](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/pointer/pointer.ts#L61)

___

### viewWidth

• **viewWidth**: `number` = `window.innerWidth`

Window inner width

#### Defined in

[utilities/pointer/pointer.ts:59](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/pointer/pointer.ts#L59)

___

### \_instance

▪ `Static` `Private` **\_instance**: [`Pointer`](../wiki/Pointer)

#### Defined in

[utilities/pointer/pointer.ts:7](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/pointer/pointer.ts#L7)

___

### referenceFramerate

▪ `Static` `Readonly` **referenceFramerate**: ``60``

Target framerate

#### Inherited from

[Motion](../wiki/Motion).[referenceFramerate](../wiki/Motion#referenceframerate)

#### Defined in

[utilities/motion/motion.ts:26](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/motion/motion.ts#L26)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Inherited from

[Motion](../wiki/Motion).[resetDebounceTime](../wiki/Motion#resetdebouncetime)

#### Defined in

[utilities/motion/motion.ts:23](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/motion/motion.ts#L23)

## Accessors

### observable

• `get` **observable**(): `undefined` \| `Observable`<`MouseEvent`\>

#### Returns

`undefined` \| `Observable`<`MouseEvent`\>

#### Defined in

[utilities/pointer/pointer.ts:73](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/pointer/pointer.ts#L73)

___

### instance

• `Static` `get` **instance**(): [`Pointer`](../wiki/Pointer)

Get the current singleton Pointer instance.

#### Returns

[`Pointer`](../wiki/Pointer)

#### Defined in

[utilities/pointer/pointer.ts:54](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/pointer/pointer.ts#L54)

___

### referenceFrameTime

• `Static` `get` **referenceFrameTime**(): `number`

Time between frames in milliseconds based on `Motion.referenceFrameRate`.

#### Returns

`number`

#### Inherited from

Motion.referenceFrameTime

#### Defined in

[utilities/motion/motion.ts:31](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/motion/motion.ts#L31)

## Methods

### destroy

▸ **destroy**(): `void`

Runs the cleanup function and makes this instance elegible for garbage collection.

#### Returns

`void`

#### Inherited from

[Motion](../wiki/Motion).[destroy](../wiki/Motion#destroy)

#### Defined in

[utilities/motion/motion.ts:141](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/motion/motion.ts#L141)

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

[utilities/motion/motion.ts:46](https://github.com/owowagency/gsap-motion/blob/d798af2/lib/utilities/motion/motion.ts#L46)
