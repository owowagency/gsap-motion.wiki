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

[utilities/motion/motion.ts:78](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L78)

## Properties

### cleanup

• `Private` `Optional` **cleanup**: [`MotionCleanup`](../wiki/Home#motioncleanup)

#### Defined in

[utilities/motion/motion.ts:57](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L57)

___

### context

• `Private` **context**: `Context`

#### Defined in

[utilities/motion/motion.ts:50](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L50)

___

### create

• `Private` `Optional` **create**: [`MotionImplementation`](../wiki/Home#motionimplementation)<`Record`<`string`, `unknown`\>\>

#### Defined in

[utilities/motion/motion.ts:56](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L56)

___

### mediaQueryList

• `Private` `Optional` **mediaQueryList**: `MediaQueryList`

#### Defined in

[utilities/motion/motion.ts:51](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L51)

___

### meta

• **meta**: `Meta` & `Record`<`string`, `unknown`\>

#### Defined in

[utilities/motion/motion.ts:53](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L53)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Defined in

[utilities/motion/motion.ts:52](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L52)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

Runs the cleanup function and resets this Motion instance.

#### Defined in

[utilities/motion/motion.ts:129](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L129)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Defined in

[utilities/motion/motion.ts:54](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L54)

___

### referenceFramerate

▪ `Static` `Readonly` **referenceFramerate**: ``60``

Target framerate

#### Defined in

[utilities/motion/motion.ts:26](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L26)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Defined in

[utilities/motion/motion.ts:23](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L23)

## Accessors

### referenceFrameTime

• `Static` `get` **referenceFrameTime**(): `number`

Time between frames in milliseconds based on `Motion.referenceFrameRate`.

#### Returns

`number`

#### Defined in

[utilities/motion/motion.ts:31](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L31)

## Methods

### createAndSetCleanup

▸ `Private` **createAndSetCleanup**(): `void`

#### Returns

`void`

#### Defined in

[utilities/motion/motion.ts:98](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L98)

___

### destroy

▸ **destroy**(): `void`

Runs the cleanup function and makes this instance elegible for garbage collection.

#### Returns

`void`

#### Defined in

[utilities/motion/motion.ts:141](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L141)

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

[utilities/motion/motion.ts:108](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L108)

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

[utilities/motion/motion.ts:116](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L116)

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

[utilities/motion/motion.ts:46](https://github.com/owowagency/gsap-motion/blob/119c600/lib/utilities/motion/motion.ts#L46)
