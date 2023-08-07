# Class: Motion<Meta\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `Meta` | extends `Record`<`string`, `unknown`\> = `Record`<`string`, `unknown`\> |

## Hierarchy

- **`Motion`**

  ↳ [`Pointer`](../wiki/Pointer)

  ↳ [`Marquee`](../wiki/Marquee)

  ↳ [`TextClipReveal`](../wiki/TextClipReveal)

## Table of contents

### Constructors

- [constructor](../wiki/Motion#constructor)

### Properties

- [cleanup](../wiki/Motion#cleanup)
- [context](../wiki/Motion#context)
- [create](../wiki/Motion#create)
- [mediaQueryList](../wiki/Motion#mediaquerylist)
- [meta](../wiki/Motion#meta)
- [motionResizeObserver](../wiki/Motion#motionresizeobserver)
- [reset](../wiki/Motion#reset)
- [subscriptions](../wiki/Motion#subscriptions)
- [referenceFramerate](../wiki/Motion#referenceframerate)
- [resetDebounceTime](../wiki/Motion#resetdebouncetime)

### Accessors

- [referenceFrameTime](../wiki/Motion#referenceframetime)

### Methods

- [createAndSetCleanup](../wiki/Motion#createandsetcleanup)
- [destroy](../wiki/Motion#destroy)
- [observeMedia](../wiki/Motion#observemedia)
- [observeResize](../wiki/Motion#observeresize)
- [applyDeltaRatio](../wiki/Motion#applydeltaratio)

## Constructors

### constructor

• **new Motion**<`Meta`\>(`create`, `params?`)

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

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Meta` | extends `Record`<`string`, `unknown`\> = `Record`<`string`, `unknown`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `create` | [`MotionImplementation`](../wiki/Home#motionimplementation)<`Meta`\> |
| `params` | [`MotionParams`](../wiki/Home#motionparams) |

#### Defined in

[utilities/motion/motion.ts:85](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L85)

## Properties

### cleanup

• `Private` `Optional` **cleanup**: [`MotionCleanup`](../wiki/Home#motioncleanup)

#### Defined in

[utilities/motion/motion.ts:64](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L64)

___

### context

• `Private` **context**: `Context`

#### Defined in

[utilities/motion/motion.ts:57](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L57)

___

### create

• `Private` `Optional` **create**: [`MotionImplementation`](../wiki/Home#motionimplementation)<`Record`<`string`, `unknown`\>\>

#### Defined in

[utilities/motion/motion.ts:63](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L63)

___

### mediaQueryList

• `Private` `Optional` **mediaQueryList**: `MediaQueryList`

#### Defined in

[utilities/motion/motion.ts:58](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L58)

___

### meta

• **meta**: `Meta` & `Record`<`string`, `unknown`\>

#### Defined in

[utilities/motion/motion.ts:60](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L60)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Defined in

[utilities/motion/motion.ts:59](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L59)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

Runs the cleanup function and resets this Motion instance.

#### Defined in

[utilities/motion/motion.ts:136](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L136)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Defined in

[utilities/motion/motion.ts:61](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L61)

___

### referenceFramerate

▪ `Static` `Readonly` **referenceFramerate**: ``60``

Target framerate

#### Defined in

[utilities/motion/motion.ts:33](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L33)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Defined in

[utilities/motion/motion.ts:30](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L30)

## Accessors

### referenceFrameTime

• `Static` `get` **referenceFrameTime**(): `number`

Time between frames in milliseconds based on `Motion.referenceFrameRate`.

#### Returns

`number`

#### Defined in

[utilities/motion/motion.ts:38](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L38)

## Methods

### createAndSetCleanup

▸ `Private` **createAndSetCleanup**(): `void`

#### Returns

`void`

#### Defined in

[utilities/motion/motion.ts:105](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L105)

___

### destroy

▸ **destroy**(): `void`

Runs the cleanup function and makes this instance elegible for garbage collection.

#### Returns

`void`

#### Defined in

[utilities/motion/motion.ts:148](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L148)

___

### observeMedia

▸ `Private` **observeMedia**(`queryString?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `queryString?` | `string` |

#### Returns

`void`

#### Defined in

[utilities/motion/motion.ts:115](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L115)

___

### observeResize

▸ `Private` **observeResize**(`target?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target?` | [`MotionWatchResizeTarget`](../wiki/Home#motionwatchresizetarget) |

#### Returns

`void`

#### Defined in

[utilities/motion/motion.ts:123](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L123)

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

#### Defined in

[utilities/motion/motion.ts:53](https://github.com/owowagency/gsap-motion/blob/96a7d2b/lib/utilities/motion/motion.ts#L53)
