# Class: TextClipReveal

## Hierarchy

- [`Motion`](../wiki/Motion)<{ `childSplit?`: `SplitText` ; `parentSplit?`: `SplitText` ; `setup?`: `gsap.core.Tween` ; `tween?`: `gsap.core.Tween`  }\>

  ↳ **`TextClipReveal`**

## Table of contents

### Constructors

- [constructor](../wiki/TextClipReveal#constructor)

### Properties

- [meta](../wiki/TextClipReveal#meta)
- [motionResizeObserver](../wiki/TextClipReveal#motionresizeobserver)
- [reset](../wiki/TextClipReveal#reset)
- [subscriptions](../wiki/TextClipReveal#subscriptions)
- [SplitText](../wiki/TextClipReveal#splittext)
- [referenceFramerate](../wiki/TextClipReveal#referenceframerate)
- [resetDebounceTime](../wiki/TextClipReveal#resetdebouncetime)

### Accessors

- [referenceFrameTime](../wiki/TextClipReveal#referenceframetime)

### Methods

- [destroy](../wiki/TextClipReveal#destroy)
- [applyDeltaRatio](../wiki/TextClipReveal#applydeltaratio)

## Constructors

### constructor

• **new TextClipReveal**(`target`, `settings?`, `motionParams?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `DOMTarget` |
| `settings` | [`TextClipRevealSettings`](../wiki/Home#textcliprevealsettings) |
| `motionParams` | [`MotionParams`](../wiki/Home#motionparams) |

#### Overrides

[Motion](../wiki/Motion).[constructor](../wiki/Motion#constructor)

#### Defined in

[presets/textClipReveal/textClipReveal.ts:21](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/presets/textClipReveal/textClipReveal.ts#L21)

## Properties

### meta

• **meta**: { `childSplit?`: `_SplitText` ; `parentSplit?`: `_SplitText` ; `setup?`: `Tween` ; `tween?`: `Tween`  } & `Record`<`string`, `unknown`\>

#### Inherited from

[Motion](../wiki/Motion).[meta](../wiki/Motion#meta)

#### Defined in

[utilities/motion/motion.ts:60](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/motion/motion.ts#L60)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Inherited from

[Motion](../wiki/Motion).[motionResizeObserver](../wiki/Motion#motionresizeobserver)

#### Defined in

[utilities/motion/motion.ts:59](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/motion/motion.ts#L59)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

Runs the cleanup function and resets this Motion instance.

#### Inherited from

[Motion](../wiki/Motion).[reset](../wiki/Motion#reset)

#### Defined in

[utilities/motion/motion.ts:136](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/motion/motion.ts#L136)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Inherited from

[Motion](../wiki/Motion).[subscriptions](../wiki/Motion#subscriptions)

#### Defined in

[utilities/motion/motion.ts:61](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/motion/motion.ts#L61)

___

### SplitText

▪ `Static` `Optional` **SplitText**: typeof `_SplitText`

#### Defined in

[presets/textClipReveal/textClipReveal.ts:19](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/presets/textClipReveal/textClipReveal.ts#L19)

___

### referenceFramerate

▪ `Static` `Readonly` **referenceFramerate**: ``60``

Target framerate

#### Inherited from

[Motion](../wiki/Motion).[referenceFramerate](../wiki/Motion#referenceframerate)

#### Defined in

[utilities/motion/motion.ts:33](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/motion/motion.ts#L33)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Inherited from

[Motion](../wiki/Motion).[resetDebounceTime](../wiki/Motion#resetdebouncetime)

#### Defined in

[utilities/motion/motion.ts:30](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/motion/motion.ts#L30)

## Accessors

### referenceFrameTime

• `Static` `get` **referenceFrameTime**(): `number`

Time between frames in milliseconds based on `Motion.referenceFrameRate`.

#### Returns

`number`

#### Inherited from

Motion.referenceFrameTime

#### Defined in

[utilities/motion/motion.ts:38](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/motion/motion.ts#L38)

## Methods

### destroy

▸ **destroy**(): `void`

Runs the cleanup function and makes this instance elegible for garbage collection.

#### Returns

`void`

#### Inherited from

[Motion](../wiki/Motion).[destroy](../wiki/Motion#destroy)

#### Defined in

[utilities/motion/motion.ts:148](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/motion/motion.ts#L148)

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

[utilities/motion/motion.ts:53](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/motion/motion.ts#L53)
