# @owowagency/gsap-motion

## Table of contents

### Classes

- [Marquee](../wiki/Marquee)
- [Motion](../wiki/Motion)
- [Pointer](../wiki/Pointer)

### Interfaces

- [MarqueeSettings](../wiki/MarqueeSettings)

### Type Aliases

- [MarqueeDirection](../wiki/Home#marqueedirection)
- [MotionCleanup](../wiki/Home#motioncleanup)
- [MotionImplementation](../wiki/Home#motionimplementation)
- [MotionParams](../wiki/Home#motionparams)
- [MotionWatchResizeAxis](../wiki/Home#motionwatchresizeaxis)
- [MotionWatchResizeTarget](../wiki/Home#motionwatchresizetarget)
- [MotionWatchResizeTargetWithAxis](../wiki/Home#motionwatchresizetargetwithaxis)

## Type Aliases

### MarqueeDirection

Ƭ **MarqueeDirection**: typeof `MARQUEE_DIRECTION`[`number`]

#### Defined in

[marquee/marquee.ts:8](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/marquee/marquee.ts#L8)

___

### MotionCleanup

Ƭ **MotionCleanup**: () => `void`

#### Type declaration

▸ (): `void`

##### Returns

`void`

#### Defined in

[motion/motion.ts:15](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L15)

___

### MotionImplementation

Ƭ **MotionImplementation**<`T`\>: (`self`: [`Motion`](../wiki/Motion)<`T`\>) => [`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Record`<`string`, `unknown`\> = `Record`<`string`, `unknown`\> |

#### Type declaration

▸ (`self`): [`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `self` | [`Motion`](../wiki/Motion)<`T`\> |

##### Returns

[`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined`

#### Defined in

[motion/motion.ts:16](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L16)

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

[motion/motion.ts:6](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L6)

___

### MotionWatchResizeAxis

Ƭ **MotionWatchResizeAxis**: ``"vertical"`` \| ``"horizontal"``

#### Defined in

[motion/motion.ts:12](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L12)

___

### MotionWatchResizeTarget

Ƭ **MotionWatchResizeTarget**: `HTMLElement` \| `string` \| [`MotionWatchResizeTargetWithAxis`](../wiki/Home#motionwatchresizetargetwithaxis)

#### Defined in

[motion/motion.ts:14](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L14)

___

### MotionWatchResizeTargetWithAxis

Ƭ **MotionWatchResizeTargetWithAxis**: [`HTMLElement` \| `string`, [`MotionWatchResizeAxis`](../wiki/Home#motionwatchresizeaxis)]

#### Defined in

[motion/motion.ts:13](https://github.com/owowagency/gsap-motion/blob/7ea28c8/lib/motion/motion.ts#L13)
