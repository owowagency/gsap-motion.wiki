# @owowagency/gsap-motion

## Table of contents

### Classes

- [Motion](../wiki/Motion)
- [Pointer](../wiki/Pointer)

### Type Aliases

- [MotionCleanup](../wiki/Home#motioncleanup)
- [MotionImplementation](../wiki/Home#motionimplementation)
- [MotionParams](../wiki/Home#motionparams)
- [MotionWatchResizeAxis](../wiki/Home#motionwatchresizeaxis)
- [MotionWatchResizeTarget](../wiki/Home#motionwatchresizetarget)
- [MotionWatchResizeTargetWithAxis](../wiki/Home#motionwatchresizetargetwithaxis)

## Type Aliases

### MotionCleanup

Ƭ **MotionCleanup**: () => `any`

#### Type declaration

▸ (): `any`

##### Returns

`any`

#### Defined in

[motion.ts:15](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/motion.ts#L15)

___

### MotionImplementation

Ƭ **MotionImplementation**<`T`\>: (`self`: [`Motion`](../wiki/Motion)<`T`\>) => [`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Record`<`string`, `any`\> = `Record`<`string`, `any`\> |

#### Type declaration

▸ (`self`): [`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `self` | [`Motion`](../wiki/Motion)<`T`\> |

##### Returns

[`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined`

#### Defined in

[motion.ts:16](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/motion.ts#L16)

___

### MotionParams

Ƭ **MotionParams**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `enable?` | () => `boolean` |
| `shouldResetOnResize?` | [`MotionWatchResizeTarget`](../wiki/Home#motionwatchresizetarget) |
| `watchMedia?` | `string` |

#### Defined in

[motion.ts:6](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/motion.ts#L6)

___

### MotionWatchResizeAxis

Ƭ **MotionWatchResizeAxis**: ``"vertical"`` \| ``"horizontal"``

#### Defined in

[motion.ts:12](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/motion.ts#L12)

___

### MotionWatchResizeTarget

Ƭ **MotionWatchResizeTarget**: `HTMLElement` \| `string` \| [`MotionWatchResizeTargetWithAxis`](../wiki/Home#motionwatchresizetargetwithaxis)

#### Defined in

[motion.ts:14](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/motion.ts#L14)

___

### MotionWatchResizeTargetWithAxis

Ƭ **MotionWatchResizeTargetWithAxis**: [`HTMLElement` \| `string`, [`MotionWatchResizeAxis`](../wiki/Home#motionwatchresizeaxis)]

#### Defined in

[motion.ts:13](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/motion.ts#L13)
