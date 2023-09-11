# Class: Motion<Meta\>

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

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Meta` | extends `Record`<`string`, `unknown`\> = `Record`<`string`, `unknown`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `create` | `MotionImplementation`<`Meta`\> |
| `params` | `MotionParams` |

#### Defined in

[lib/utilities/motion/motion.legacy.ts:79](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L79)

## Properties

### cleanup

• `Private` `Optional` **cleanup**: `MotionCleanup`

#### Defined in

[lib/utilities/motion/motion.legacy.ts:77](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L77)

___

### context

• `Private` **context**: `Context`

#### Defined in

[lib/utilities/motion/motion.legacy.ts:70](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L70)

___

### create

• `Private` `Optional` **create**: `MotionImplementation`<`Record`<`string`, `unknown`\>\>

#### Defined in

[lib/utilities/motion/motion.legacy.ts:76](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L76)

___

### mediaQueryList

• `Private` `Optional` **mediaQueryList**: `MediaQueryList`

#### Defined in

[lib/utilities/motion/motion.legacy.ts:71](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L71)

___

### meta

• **meta**: `Meta` & `Record`<`string`, `unknown`\>

#### Defined in

[lib/utilities/motion/motion.legacy.ts:73](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L73)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Defined in

[lib/utilities/motion/motion.legacy.ts:72](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L72)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

Runs the cleanup function and resets this Motion instance.

#### Defined in

[lib/utilities/motion/motion.legacy.ts:130](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L130)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Defined in

[lib/utilities/motion/motion.legacy.ts:74](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L74)

___

### referenceFramerate

▪ `Static` `Readonly` **referenceFramerate**: ``60``

Target framerate

#### Defined in

[lib/utilities/motion/motion.legacy.ts:46](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L46)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Defined in

[lib/utilities/motion/motion.legacy.ts:43](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L43)

## Accessors

### referenceFrameTime

• `Static` `get` **referenceFrameTime**(): `number`

Time between frames in milliseconds based on `Motion.referenceFrameRate`.

#### Returns

`number`

#### Defined in

[lib/utilities/motion/motion.legacy.ts:51](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L51)

## Methods

### createAndSetCleanup

▸ `Private` **createAndSetCleanup**(): `void`

#### Returns

`void`

#### Defined in

[lib/utilities/motion/motion.legacy.ts:99](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L99)

___

### destroy

▸ **destroy**(): `void`

Runs the cleanup function and makes this instance elegible for garbage collection.

#### Returns

`void`

#### Defined in

[lib/utilities/motion/motion.legacy.ts:142](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L142)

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

[lib/utilities/motion/motion.legacy.ts:109](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L109)

___

### observeResize

▸ `Private` **observeResize**(`target?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target?` | `MotionWatchResizeTarget` |

#### Returns

`void`

#### Defined in

[lib/utilities/motion/motion.legacy.ts:117](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L117)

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

[lib/utilities/motion/motion.legacy.ts:66](https://github.com/owowagency/gsap-motion/blob/e0d6513/lib/utilities/motion/motion.legacy.ts#L66)
