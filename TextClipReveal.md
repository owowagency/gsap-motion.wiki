# Class: TextClipReveal

**`Deprecated`**

This class is deprecated in favour of `createMotion`.

**`Example`**

```ts
// create a motion controller for a staggered text lines animation
const splitTextMotion = new Motion(
 () => {
   const splitText = new SplitText("my-text", { type: "lines" });
   const tween = gsap.fromTo(splitText.lines, { opacity: 0 }, { opacity: 1, stagger: 0.1 });

   // return a cleanup function
   return () => {
     tween.revert().kill();
     splitText.revert();
   }
 },
 {
   shouldResetOnResize: [document.body, "horizontal"]
 }
)
```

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
| `settings` | `TextClipRevealSettings` |
| `motionParams` | [`MotionParams`](../wiki/Home#motionparams) |

#### Overrides

[Motion](../wiki/Motion).[constructor](../wiki/Motion#constructor)

#### Defined in

[lib/presets/textClipReveal/textClipReveal.legacy.ts:22](https://github.com/owowagency/gsap-motion/blob/cd5020a/lib/presets/textClipReveal/textClipReveal.legacy.ts#L22)

## Properties

### meta

• **meta**: { `childSplit?`: `_SplitText` ; `parentSplit?`: `_SplitText` ; `setup?`: `Tween` ; `tween?`: `Tween`  } & `Record`<`string`, `unknown`\>

#### Inherited from

[Motion](../wiki/Motion).[meta](../wiki/Motion#meta)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:73](https://github.com/owowagency/gsap-motion/blob/cd5020a/lib/utilities/motion/motion.legacy.ts#L73)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Inherited from

[Motion](../wiki/Motion).[motionResizeObserver](../wiki/Motion#motionresizeobserver)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:72](https://github.com/owowagency/gsap-motion/blob/cd5020a/lib/utilities/motion/motion.legacy.ts#L72)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

Runs the cleanup function and resets this Motion instance.

#### Inherited from

[Motion](../wiki/Motion).[reset](../wiki/Motion#reset)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:138](https://github.com/owowagency/gsap-motion/blob/cd5020a/lib/utilities/motion/motion.legacy.ts#L138)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Inherited from

[Motion](../wiki/Motion).[subscriptions](../wiki/Motion#subscriptions)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:74](https://github.com/owowagency/gsap-motion/blob/cd5020a/lib/utilities/motion/motion.legacy.ts#L74)

___

### SplitText

▪ `Static` `Optional` **SplitText**: typeof `_SplitText`

#### Defined in

[lib/presets/textClipReveal/textClipReveal.legacy.ts:20](https://github.com/owowagency/gsap-motion/blob/cd5020a/lib/presets/textClipReveal/textClipReveal.legacy.ts#L20)

___

### referenceFramerate

▪ `Static` `Readonly` **referenceFramerate**: ``60``

Target framerate

#### Inherited from

[Motion](../wiki/Motion).[referenceFramerate](../wiki/Motion#referenceframerate)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:46](https://github.com/owowagency/gsap-motion/blob/cd5020a/lib/utilities/motion/motion.legacy.ts#L46)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Inherited from

[Motion](../wiki/Motion).[resetDebounceTime](../wiki/Motion#resetdebouncetime)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:43](https://github.com/owowagency/gsap-motion/blob/cd5020a/lib/utilities/motion/motion.legacy.ts#L43)

## Accessors

### referenceFrameTime

• `Static` `get` **referenceFrameTime**(): `number`

Time between frames in milliseconds based on `Motion.referenceFrameRate`.

#### Returns

`number`

#### Inherited from

Motion.referenceFrameTime

#### Defined in

[lib/utilities/motion/motion.legacy.ts:51](https://github.com/owowagency/gsap-motion/blob/cd5020a/lib/utilities/motion/motion.legacy.ts#L51)

## Methods

### destroy

▸ **destroy**(): `void`

Runs the cleanup function and makes this instance elegible for garbage collection.

#### Returns

`void`

#### Inherited from

[Motion](../wiki/Motion).[destroy](../wiki/Motion#destroy)

#### Defined in

[lib/utilities/motion/motion.legacy.ts:150](https://github.com/owowagency/gsap-motion/blob/cd5020a/lib/utilities/motion/motion.legacy.ts#L150)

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

[lib/utilities/motion/motion.legacy.ts:66](https://github.com/owowagency/gsap-motion/blob/cd5020a/lib/utilities/motion/motion.legacy.ts#L66)
