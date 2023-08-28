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

[presets/marquee/marquee.ts:59](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/presets/marquee/marquee.ts#L59)

## Properties

### meta

• **meta**: `Required`<[`MarqueeSettings`](../wiki/MarqueeSettings)\> & { `scrollTrigger`: `_ScrollTrigger` ; `sourceDOM`: `Node`  } & `Record`<`string`, `unknown`\>

#### Inherited from

[Motion](../wiki/Motion).[meta](../wiki/Motion#meta)

#### Defined in

[utilities/motion/motion.ts:60](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/utilities/motion/motion.ts#L60)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Inherited from

[Motion](../wiki/Motion).[motionResizeObserver](../wiki/Motion#motionresizeobserver)

#### Defined in

[utilities/motion/motion.ts:59](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/utilities/motion/motion.ts#L59)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

Runs the cleanup function and resets this Motion instance.

#### Inherited from

[Motion](../wiki/Motion).[reset](../wiki/Motion#reset)

#### Defined in

[utilities/motion/motion.ts:136](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/utilities/motion/motion.ts#L136)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Inherited from

[Motion](../wiki/Motion).[subscriptions](../wiki/Motion#subscriptions)

#### Defined in

[utilities/motion/motion.ts:61](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/utilities/motion/motion.ts#L61)

___

### referenceFramerate

▪ `Static` `Readonly` **referenceFramerate**: ``60``

Target framerate

#### Inherited from

[Motion](../wiki/Motion).[referenceFramerate](../wiki/Motion#referenceframerate)

#### Defined in

[utilities/motion/motion.ts:33](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/utilities/motion/motion.ts#L33)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Inherited from

[Motion](../wiki/Motion).[resetDebounceTime](../wiki/Motion#resetdebouncetime)

#### Defined in

[utilities/motion/motion.ts:30](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/utilities/motion/motion.ts#L30)

## Accessors

### direction

• `get` **direction**(): ``"scroll"`` \| ``"ltr"`` \| ``"rtl"`` \| ``"scroll-reverse"``

#### Returns

``"scroll"`` \| ``"ltr"`` \| ``"rtl"`` \| ``"scroll-reverse"``

#### Defined in

[presets/marquee/marquee.ts:51](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/presets/marquee/marquee.ts#L51)

• `set` **direction**(`d`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `d` | ``"scroll"`` \| ``"ltr"`` \| ``"rtl"`` \| ``"scroll-reverse"`` |

#### Returns

`void`

#### Defined in

[presets/marquee/marquee.ts:55](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/presets/marquee/marquee.ts#L55)

___

### speed

• `get` **speed**(): `number`

#### Returns

`number`

#### Defined in

[presets/marquee/marquee.ts:35](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/presets/marquee/marquee.ts#L35)

• `set` **speed**(`n`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `number` |

#### Returns

`void`

#### Defined in

[presets/marquee/marquee.ts:39](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/presets/marquee/marquee.ts#L39)

___

### target

• `get` **target**(): `HTMLElement`

#### Returns

`HTMLElement`

#### Defined in

[presets/marquee/marquee.ts:31](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/presets/marquee/marquee.ts#L31)

___

### velocity

• `get` **velocity**(): `number`

#### Returns

`number`

#### Defined in

[presets/marquee/marquee.ts:43](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/presets/marquee/marquee.ts#L43)

• `set` **velocity**(`n`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `number` |

#### Returns

`void`

#### Defined in

[presets/marquee/marquee.ts:47](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/presets/marquee/marquee.ts#L47)

___

### referenceFrameTime

• `Static` `get` **referenceFrameTime**(): `number`

Time between frames in milliseconds based on `Motion.referenceFrameRate`.

#### Returns

`number`

#### Inherited from

Motion.referenceFrameTime

#### Defined in

[utilities/motion/motion.ts:38](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/utilities/motion/motion.ts#L38)

## Methods

### destroy

▸ **destroy**(): `void`

Runs the cleanup function and makes this instance elegible for garbage collection.

#### Returns

`void`

#### Inherited from

[Motion](../wiki/Motion).[destroy](../wiki/Motion#destroy)

#### Defined in

[utilities/motion/motion.ts:148](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/utilities/motion/motion.ts#L148)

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

[utilities/motion/motion.ts:53](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/utilities/motion/motion.ts#L53)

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

[presets/marquee/marquee.ts:23](https://github.com/owowagency/gsap-motion/blob/bae9998/lib/presets/marquee/marquee.ts#L23)
