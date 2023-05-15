# Class: Motion<Meta\>

[motion](../wiki/motion).Motion

## Type parameters

| Name | Type |
| :------ | :------ |
| `Meta` | extends `Record`<`string`, `any`\> = `Record`<`string`, `any`\> |

## Table of contents

### Constructors

- [constructor](../wiki/motion.Motion#constructor)

### Properties

- [cleanup](../wiki/motion.Motion#cleanup)
- [create](../wiki/motion.Motion#create)
- [label](../wiki/motion.Motion#label)
- [mediaQueryList](../wiki/motion.Motion#mediaquerylist)
- [meta](../wiki/motion.Motion#meta)
- [motionResizeObserver](../wiki/motion.Motion#motionresizeobserver)
- [reset](../wiki/motion.Motion#reset)
- [subscriptions](../wiki/motion.Motion#subscriptions)
- [referenceFrameRate](../wiki/motion.Motion#referenceframerate)
- [referenceFrameTime](../wiki/motion.Motion#referenceframetime)
- [resetDebounceTime](../wiki/motion.Motion#resetdebouncetime)

### Methods

- [destroy](../wiki/motion.Motion#destroy)
- [observeMedia](../wiki/motion.Motion#observemedia)
- [observeResize](../wiki/motion.Motion#observeresize)
- [normalizeToDeltaRatio](../wiki/motion.Motion#normalizetodeltaratio)

## Constructors

### constructor

• **new Motion**<`Meta`\>(`create`, `params?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Meta` | extends `Record`<`string`, `any`\> = `Record`<`string`, `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `create` | [`MotionImplementation`](../wiki/motion#motionimplementation) |
| `params` | [`MotionParams`](../wiki/motion#motionparams) |

#### Defined in

[motion.ts:43](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L43)

## Properties

### cleanup

• `Private` `Optional` **cleanup**: [`MotionCleanup`](../wiki/motion#motioncleanup)

#### Defined in

[motion.ts:41](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L41)

___

### create

• `Private` `Optional` **create**: [`MotionImplementation`](../wiki/motion#motionimplementation)

#### Defined in

[motion.ts:40](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L40)

___

### label

• `Optional` **label**: `string`

#### Defined in

[motion.ts:34](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L34)

___

### mediaQueryList

• `Optional` **mediaQueryList**: `MediaQueryList`

#### Defined in

[motion.ts:36](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L36)

___

### meta

• **meta**: `Meta`

#### Defined in

[motion.ts:38](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L38)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Defined in

[motion.ts:37](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L37)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

#### Defined in

[motion.ts:81](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L81)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Defined in

[motion.ts:35](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L35)

___

### referenceFrameRate

▪ `Static` `Readonly` **referenceFrameRate**: ``60``

#### Defined in

[motion.ts:28](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L28)

___

### referenceFrameTime

▪ `Static` `Readonly` **referenceFrameTime**: `number`

#### Defined in

[motion.ts:29](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L29)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Defined in

[motion.ts:27](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L27)

## Methods

### destroy

▸ **destroy**(): `void`

#### Returns

`void`

#### Defined in

[motion.ts:92](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L92)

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

[motion.ts:59](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L59)

___

### observeResize

▸ `Private` **observeResize**(`target?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target?` | [`MotionWatchResizeTarget`](../wiki/motion#motionwatchresizetarget) |

#### Returns

`void`

#### Defined in

[motion.ts:69](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L69)

___

### normalizeToDeltaRatio

▸ `Static` **normalizeToDeltaRatio**(`value`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`number`

#### Defined in

[motion.ts:30](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L30)
