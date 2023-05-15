# Class: Motion<Meta\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `Meta` | extends `Record`<`string`, `any`\> = `Record`<`string`, `any`\> |

## Table of contents

### Constructors

- [constructor](../wiki/Motion#constructor)

### Properties

- [cleanup](../wiki/Motion#cleanup)
- [create](../wiki/Motion#create)
- [label](../wiki/Motion#label)
- [mediaQueryList](../wiki/Motion#mediaquerylist)
- [meta](../wiki/Motion#meta)
- [motionResizeObserver](../wiki/Motion#motionresizeobserver)
- [reset](../wiki/Motion#reset)
- [subscriptions](../wiki/Motion#subscriptions)
- [referenceFrameRate](../wiki/Motion#referenceframerate)
- [referenceFrameTime](../wiki/Motion#referenceframetime)
- [resetDebounceTime](../wiki/Motion#resetdebouncetime)

### Methods

- [destroy](../wiki/Motion#destroy)
- [observeMedia](../wiki/Motion#observemedia)
- [observeResize](../wiki/Motion#observeresize)
- [normalizeToDeltaRatio](../wiki/Motion#normalizetodeltaratio)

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
| `create` | [`MotionImplementation`](../wiki/Exports#motionimplementation) |
| `params` | [`MotionParams`](../wiki/Exports#motionparams) |

#### Defined in

[Motion.ts:43](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L43)

## Properties

### cleanup

• `Private` `Optional` **cleanup**: [`MotionCleanup`](../wiki/Exports#motioncleanup)

#### Defined in

[Motion.ts:41](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L41)

___

### create

• `Private` `Optional` **create**: [`MotionImplementation`](../wiki/Exports#motionimplementation)

#### Defined in

[Motion.ts:40](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L40)

___

### label

• `Optional` **label**: `string`

#### Defined in

[Motion.ts:34](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L34)

___

### mediaQueryList

• `Optional` **mediaQueryList**: `MediaQueryList`

#### Defined in

[Motion.ts:36](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L36)

___

### meta

• **meta**: `Meta`

#### Defined in

[Motion.ts:38](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L38)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Defined in

[Motion.ts:37](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L37)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

#### Defined in

[Motion.ts:81](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L81)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Defined in

[Motion.ts:35](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L35)

___

### referenceFrameRate

▪ `Static` `Readonly` **referenceFrameRate**: ``60``

#### Defined in

[Motion.ts:28](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L28)

___

### referenceFrameTime

▪ `Static` `Readonly` **referenceFrameTime**: `number`

#### Defined in

[Motion.ts:29](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L29)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Defined in

[Motion.ts:27](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L27)

## Methods

### destroy

▸ **destroy**(): `void`

#### Returns

`void`

#### Defined in

[Motion.ts:92](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L92)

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

[Motion.ts:59](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L59)

___

### observeResize

▸ `Private` **observeResize**(`target?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target?` | [`MotionWatchResizeTarget`](../wiki/Exports#motionwatchresizetarget) |

#### Returns

`void`

#### Defined in

[Motion.ts:69](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L69)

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

[Motion.ts:30](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L30)
