# Module: motion

## Table of contents

### Classes

- [Motion](../wiki/motion.Motion)

### Type Aliases

- [MotionCleanup](../wiki/motion#motioncleanup)
- [MotionImplementation](../wiki/motion#motionimplementation)
- [MotionParams](../wiki/motion#motionparams)
- [MotionWatchResizeAxis](../wiki/motion#motionwatchresizeaxis)
- [MotionWatchResizeTarget](../wiki/motion#motionwatchresizetarget)
- [MotionWatchResizeTargetWithAxis](../wiki/motion#motionwatchresizetargetwithaxis)

## Type Aliases

### MotionCleanup

Ƭ **MotionCleanup**: () => `any`

#### Type declaration

▸ (): `any`

##### Returns

`any`

#### Defined in

[motion.ts:21](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L21)

___

### MotionImplementation

Ƭ **MotionImplementation**: (`self`: [`Motion`](../wiki/motion.Motion)) => [`MotionCleanup`](../wiki/motion#motioncleanup) \| `void` \| `undefined`

#### Type declaration

▸ (`self`): [`MotionCleanup`](../wiki/motion#motioncleanup) \| `void` \| `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `self` | [`Motion`](../wiki/motion.Motion) |

##### Returns

[`MotionCleanup`](../wiki/motion#motioncleanup) \| `void` \| `undefined`

#### Defined in

[motion.ts:22](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L22)

___

### MotionParams

Ƭ **MotionParams**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `enable?` | () => `boolean` |
| `shouldResetOnResize?` | [`MotionWatchResizeTarget`](../wiki/motion#motionwatchresizetarget) |
| `watchMedia?` | `string` |

#### Defined in

[motion.ts:6](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L6)

___

### MotionWatchResizeAxis

Ƭ **MotionWatchResizeAxis**: ``"vertical"`` \| ``"horizontal"``

#### Defined in

[motion.ts:12](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L12)

___

### MotionWatchResizeTarget

Ƭ **MotionWatchResizeTarget**: `HTMLElement` \| `string` \| [`MotionWatchResizeTargetWithAxis`](../wiki/motion#motionwatchresizetargetwithaxis)

#### Defined in

[motion.ts:17](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L17)

___

### MotionWatchResizeTargetWithAxis

Ƭ **MotionWatchResizeTargetWithAxis**: [`HTMLElement` \| `string`, [`MotionWatchResizeAxis`](../wiki/motion#motionwatchresizeaxis)]

#### Defined in

[motion.ts:13](https://github.com/owowagency/gsap-motion/blob/6589434/lib/motion.ts#L13)
