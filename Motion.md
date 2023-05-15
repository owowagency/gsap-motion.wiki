# Module: Motion

## Table of contents

### Classes

- [Motion](../wiki/Motion.Motion)

### Type Aliases

- [MotionCleanup](../wiki/Motion#motioncleanup)
- [MotionImplementation](../wiki/Motion#motionimplementation)
- [MotionParams](../wiki/Motion#motionparams)
- [MotionWatchResizeAxis](../wiki/Motion#motionwatchresizeaxis)
- [MotionWatchResizeTarget](../wiki/Motion#motionwatchresizetarget)
- [MotionWatchResizeTargetWithAxis](../wiki/Motion#motionwatchresizetargetwithaxis)

## Type Aliases

### MotionCleanup

Ƭ **MotionCleanup**: () => `any`

#### Type declaration

▸ (): `any`

##### Returns

`any`

#### Defined in

[Motion.ts:21](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L21)

___

### MotionImplementation

Ƭ **MotionImplementation**: (`self`: [`Motion`](../wiki/Motion.Motion)) => [`MotionCleanup`](../wiki/Motion#motioncleanup) \| `void` \| `undefined`

#### Type declaration

▸ (`self`): [`MotionCleanup`](../wiki/Motion#motioncleanup) \| `void` \| `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `self` | [`Motion`](../wiki/Motion.Motion) |

##### Returns

[`MotionCleanup`](../wiki/Motion#motioncleanup) \| `void` \| `undefined`

#### Defined in

[Motion.ts:22](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L22)

___

### MotionParams

Ƭ **MotionParams**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `enable?` | () => `boolean` |
| `shouldResetOnResize?` | [`MotionWatchResizeTarget`](../wiki/Motion#motionwatchresizetarget) |
| `watchMedia?` | `string` |

#### Defined in

[Motion.ts:6](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L6)

___

### MotionWatchResizeAxis

Ƭ **MotionWatchResizeAxis**: ``"vertical"`` \| ``"horizontal"``

#### Defined in

[Motion.ts:12](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L12)

___

### MotionWatchResizeTarget

Ƭ **MotionWatchResizeTarget**: `HTMLElement` \| `string` \| [`MotionWatchResizeTargetWithAxis`](../wiki/Motion#motionwatchresizetargetwithaxis)

#### Defined in

[Motion.ts:17](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L17)

___

### MotionWatchResizeTargetWithAxis

Ƭ **MotionWatchResizeTargetWithAxis**: [`HTMLElement` \| `string`, [`MotionWatchResizeAxis`](../wiki/Motion#motionwatchresizeaxis)]

#### Defined in

[Motion.ts:13](https://github.com/owowagency/gsap-motion/blob/1912bb7/lib/Motion.ts#L13)
