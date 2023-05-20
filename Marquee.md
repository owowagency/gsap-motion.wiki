# Class: Marquee

## Hierarchy

- [`Motion`](../wiki/Motion)<`MarqueeMeta` & `Record`<`string`, `unknown`\>\>

  ↳ **`Marquee`**

## Table of contents

### Constructors

- [constructor](../wiki/Marquee#constructor)

### Properties

- [meta](../wiki/Marquee#meta)
- [motionResizeObserver](../wiki/Marquee#motionresizeobserver)
- [reset](../wiki/Marquee#reset)
- [subscriptions](../wiki/Marquee#subscriptions)
- [referenceFramerate](../wiki/Marquee#referenceframerate)
- [resetDebounceTime](../wiki/Marquee#resetdebouncetime)

### Accessors

- [direction](../wiki/Marquee#direction)
- [speed](../wiki/Marquee#speed)
- [target](../wiki/Marquee#target)
- [velocity](../wiki/Marquee#velocity)
- [referenceFrameTime](../wiki/Marquee#referenceframetime)

### Methods

- [destroy](../wiki/Marquee#destroy)
- [applyDeltaRatio](../wiki/Marquee#applydeltaratio)
- [create](../wiki/Marquee#create)

## Constructors

### constructor

• **new Marquee**(`target`, `settings?`, `motionParams?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `DOMTarget` \| () => `DOMTarget` |
| `settings` | [`MarqueeSettings`](../wiki/MarqueeSettings) |
| `motionParams` | [`MotionParams`](../wiki/Home#motionparams) |

#### Overrides

[Motion](../wiki/Motion).[constructor](../wiki/Motion#constructor)

#### Defined in

[marquee/marquee.ts:58](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/marquee/marquee.ts#L58)

## Properties

### meta

• **meta**: `Required`<[`MarqueeSettings`](../wiki/MarqueeSettings)\> & { `scrollTrigger`: `_ScrollTrigger` ; `sourceDOM`: `Node`  } & `Record`<`string`, `unknown`\>

#### Inherited from

[Motion](../wiki/Motion).[meta](../wiki/Motion#meta)

#### Defined in

[motion/motion.ts:50](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L50)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Inherited from

[Motion](../wiki/Motion).[motionResizeObserver](../wiki/Motion#motionresizeobserver)

#### Defined in

[motion/motion.ts:49](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L49)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

Runs the cleanup function and resets this Motion instance.

#### Inherited from

[Motion](../wiki/Motion).[reset](../wiki/Motion#reset)

#### Defined in

[motion/motion.ts:111](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L111)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Inherited from

[Motion](../wiki/Motion).[subscriptions](../wiki/Motion#subscriptions)

#### Defined in

[motion/motion.ts:51](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L51)

___

### referenceFramerate

▪ `Static` `Readonly` **referenceFramerate**: ``60``

Target framerate

#### Inherited from

[Motion](../wiki/Motion).[referenceFramerate](../wiki/Motion#referenceframerate)

#### Defined in

[motion/motion.ts:24](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L24)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Inherited from

[Motion](../wiki/Motion).[resetDebounceTime](../wiki/Motion#resetdebouncetime)

#### Defined in

[motion/motion.ts:21](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L21)

## Accessors

### direction

• `get` **direction**(): ``"scroll"`` \| ``"ltr"`` \| ``"rtl"`` \| ``"scroll-reverse"``

#### Returns

``"scroll"`` \| ``"ltr"`` \| ``"rtl"`` \| ``"scroll-reverse"``

#### Defined in

[marquee/marquee.ts:50](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/marquee/marquee.ts#L50)

• `set` **direction**(`d`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `d` | ``"scroll"`` \| ``"ltr"`` \| ``"rtl"`` \| ``"scroll-reverse"`` |

#### Returns

`void`

#### Defined in

[marquee/marquee.ts:54](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/marquee/marquee.ts#L54)

___

### speed

• `get` **speed**(): `number`

#### Returns

`number`

#### Defined in

[marquee/marquee.ts:34](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/marquee/marquee.ts#L34)

• `set` **speed**(`n`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `number` |

#### Returns

`void`

#### Defined in

[marquee/marquee.ts:38](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/marquee/marquee.ts#L38)

___

### target

• `get` **target**(): `HTMLElement`

#### Returns

`HTMLElement`

#### Defined in

[marquee/marquee.ts:30](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/marquee/marquee.ts#L30)

___

### velocity

• `get` **velocity**(): `number`

#### Returns

`number`

#### Defined in

[marquee/marquee.ts:42](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/marquee/marquee.ts#L42)

• `set` **velocity**(`n`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `number` |

#### Returns

`void`

#### Defined in

[marquee/marquee.ts:46](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/marquee/marquee.ts#L46)

___

### referenceFrameTime

• `Static` `get` **referenceFrameTime**(): `number`

Time between frames in milliseconds based on `Motion.referenceFrameRate`.

#### Returns

`number`

#### Inherited from

Motion.referenceFrameTime

#### Defined in

[motion/motion.ts:29](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L29)

## Methods

### destroy

▸ **destroy**(): `void`

Runs the cleanup function and makes this instance elegible for garbage collection.

#### Returns

`void`

#### Inherited from

[Motion](../wiki/Motion).[destroy](../wiki/Motion#destroy)

#### Defined in

[motion/motion.ts:125](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L125)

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

[motion/motion.ts:44](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L44)

___

### create

▸ `Static` **create**(`target`, `settings?`, `motionParams?`): [`Marquee`](../wiki/Marquee)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `DOMTarget` \| () => `DOMTarget` |
| `settings` | [`MarqueeSettings`](../wiki/MarqueeSettings) |
| `motionParams` | [`MotionParams`](../wiki/Home#motionparams) |

#### Returns

[`Marquee`](../wiki/Marquee)

#### Defined in

[marquee/marquee.ts:22](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/marquee/marquee.ts#L22)
