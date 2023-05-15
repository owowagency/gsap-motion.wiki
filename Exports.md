# @owowagency/gsap-motion

## Table of contents

### Classes

- [Motion](../wiki/Motion)

### Type Aliases

- [MotionCleanup](../wiki/Exports#motioncleanup)
- [MotionImplementation](../wiki/Exports#motionimplementation)
- [MotionParams](../wiki/Exports#motionparams)
- [MotionWatchResizeAxis](../wiki/Exports#motionwatchresizeaxis)
- [MotionWatchResizeTarget](../wiki/Exports#motionwatchresizetarget)
- [MotionWatchResizeTargetWithAxis](../wiki/Exports#motionwatchresizetargetwithaxis)

## Type Aliases

### MotionCleanup

Ƭ **MotionCleanup**: () => `any`

#### Type declaration

▸ (): `any`

##### Returns

`any`

#### Defined in

[Motion.ts:21](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L21)

___

### MotionImplementation

Ƭ **MotionImplementation**: (`self`: [`Motion`](../wiki/Motion)) => [`MotionCleanup`](../wiki/Exports#motioncleanup) \| `void` \| `undefined`

#### Type declaration

▸ (`self`): [`MotionCleanup`](../wiki/Exports#motioncleanup) \| `void` \| `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `self` | [`Motion`](../wiki/Motion) |

##### Returns

[`MotionCleanup`](../wiki/Exports#motioncleanup) \| `void` \| `undefined`

#### Defined in

[Motion.ts:22](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L22)

___

### MotionParams

Ƭ **MotionParams**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `enable?` | () => `boolean` |
| `shouldResetOnResize?` | [`MotionWatchResizeTarget`](../wiki/Exports#motionwatchresizetarget) |
| `watchMedia?` | `string` |

#### Defined in

[Motion.ts:6](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L6)

___

### MotionWatchResizeAxis

Ƭ **MotionWatchResizeAxis**: ``"vertical"`` \| ``"horizontal"``

#### Defined in

[Motion.ts:12](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L12)

___

### MotionWatchResizeTarget

Ƭ **MotionWatchResizeTarget**: `HTMLElement` \| `string` \| [`MotionWatchResizeTargetWithAxis`](../wiki/Exports#motionwatchresizetargetwithaxis)

#### Defined in

[Motion.ts:17](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L17)

___

### MotionWatchResizeTargetWithAxis

Ƭ **MotionWatchResizeTargetWithAxis**: [`HTMLElement` \| `string`, [`MotionWatchResizeAxis`](../wiki/Exports#motionwatchresizeaxis)]

#### Defined in

[Motion.ts:13](https://github.com/owowagency/gsap-motion/blob/09e273a/lib/Motion.ts#L13)
