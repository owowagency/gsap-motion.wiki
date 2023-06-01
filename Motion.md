# Class: Motion<Meta\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `Meta` | extends `Record`<`string`, `unknown`\> = `Record`<`string`, `unknown`\> |

## Hierarchy

- **`Motion`**

  ↳ [`Marquee`](../wiki/Marquee)

## Table of contents

### Constructors

- [constructor](../wiki/Motion#constructor)

### Properties

- [cleanup](../wiki/Motion#cleanup)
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

[motion/motion.ts:75](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L75)

## Properties

### cleanup

• `Private` `Optional` **cleanup**: [`MotionCleanup`](../wiki/Home#motioncleanup)

#### Defined in

[motion/motion.ts:54](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L54)

___

### create

• `Private` `Optional` **create**: [`MotionImplementation`](../wiki/Home#motionimplementation)<`Record`<`string`, `unknown`\>\>

#### Defined in

[motion/motion.ts:53](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L53)

___

### mediaQueryList

• `Private` `Optional` **mediaQueryList**: `MediaQueryList`

#### Defined in

[motion/motion.ts:48](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L48)

___

### meta

• **meta**: `Meta` & `Record`<`string`, `unknown`\>

#### Defined in

[motion/motion.ts:50](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L50)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Defined in

[motion/motion.ts:49](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L49)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

Runs the cleanup function and resets this Motion instance.

#### Defined in

[motion/motion.ts:111](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L111)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Defined in

[motion/motion.ts:51](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L51)

___

### referenceFramerate

▪ `Static` `Readonly` **referenceFramerate**: ``60``

Target framerate

#### Defined in

[motion/motion.ts:24](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L24)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Defined in

[motion/motion.ts:21](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L21)

## Accessors

### referenceFrameTime

• `Static` `get` **referenceFrameTime**(): `number`

Time between frames in milliseconds based on `Motion.referenceFrameRate`.

#### Returns

`number`

#### Defined in

[motion/motion.ts:29](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L29)

## Methods

### destroy

▸ **destroy**(): `void`

Runs the cleanup function and makes this instance elegible for garbage collection.

#### Returns

`void`

#### Defined in

[motion/motion.ts:125](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L125)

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

[motion/motion.ts:90](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L90)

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

[motion/motion.ts:98](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L98)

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

[motion/motion.ts:44](https://github.com/owowagency/gsap-motion/blob/51bd3bb/lib/motion/motion.ts#L44)
