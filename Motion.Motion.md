# Class: Motion<Meta\>

[Motion](../wiki/Motion).Motion

## Type parameters

| Name | Type |
| :------ | :------ |
| `Meta` | extends `Record`<`string`, `any`\> = `Record`<`string`, `any`\> |

## Table of contents

### Constructors

- [constructor](../wiki/Motion.Motion#constructor)

### Properties

- [cleanup](../wiki/Motion.Motion#cleanup)
- [create](../wiki/Motion.Motion#create)
- [label](../wiki/Motion.Motion#label)
- [mediaQueryList](../wiki/Motion.Motion#mediaquerylist)
- [meta](../wiki/Motion.Motion#meta)
- [motionResizeObserver](../wiki/Motion.Motion#motionresizeobserver)
- [reset](../wiki/Motion.Motion#reset)
- [subscriptions](../wiki/Motion.Motion#subscriptions)
- [referenceFrameRate](../wiki/Motion.Motion#referenceframerate)
- [referenceFrameTime](../wiki/Motion.Motion#referenceframetime)
- [resetDebounceTime](../wiki/Motion.Motion#resetdebouncetime)

### Methods

- [destroy](../wiki/Motion.Motion#destroy)
- [observeMedia](../wiki/Motion.Motion#observemedia)
- [observeResize](../wiki/Motion.Motion#observeresize)
- [normalizeToDeltaRatio](../wiki/Motion.Motion#normalizetodeltaratio)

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
| `create` | [`MotionImplementation`](../wiki/Motion#motionimplementation) |
| `params` | [`MotionParams`](../wiki/Motion#motionparams) |

#### Defined in

[Motion.ts:43](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L43)

## Properties

### cleanup

• `Private` `Optional` **cleanup**: [`MotionCleanup`](../wiki/Motion#motioncleanup)

#### Defined in

[Motion.ts:41](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L41)

___

### create

• `Private` `Optional` **create**: [`MotionImplementation`](../wiki/Motion#motionimplementation)

#### Defined in

[Motion.ts:40](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L40)

___

### label

• `Optional` **label**: `string`

#### Defined in

[Motion.ts:34](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L34)

___

### mediaQueryList

• `Optional` **mediaQueryList**: `MediaQueryList`

#### Defined in

[Motion.ts:36](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L36)

___

### meta

• **meta**: `Meta`

#### Defined in

[Motion.ts:38](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L38)

___

### motionResizeObserver

• `Optional` **motionResizeObserver**: `MotionResizeObserver`

#### Defined in

[Motion.ts:37](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L37)

___

### reset

• **reset**: `DebouncedFuncLeading`<() => `void`\>

#### Defined in

[Motion.ts:81](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L81)

___

### subscriptions

• **subscriptions**: `Subscription`[] = `[]`

#### Defined in

[Motion.ts:35](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L35)

___

### referenceFrameRate

▪ `Static` `Readonly` **referenceFrameRate**: ``60``

#### Defined in

[Motion.ts:28](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L28)

___

### referenceFrameTime

▪ `Static` `Readonly` **referenceFrameTime**: `number`

#### Defined in

[Motion.ts:29](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L29)

___

### resetDebounceTime

▪ `Static` `Readonly` **resetDebounceTime**: ``100``

#### Defined in

[Motion.ts:27](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L27)

## Methods

### destroy

▸ **destroy**(): `void`

#### Returns

`void`

#### Defined in

[Motion.ts:92](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L92)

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

[Motion.ts:59](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L59)

___

### observeResize

▸ `Private` **observeResize**(`target?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target?` | [`MotionWatchResizeTarget`](../wiki/Motion#motionwatchresizetarget) |

#### Returns

`void`

#### Defined in

[Motion.ts:69](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L69)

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

[Motion.ts:30](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L30)
