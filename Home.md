# @owowagency/gsap-motion

## Table of contents

### Classes

- [Ease](../wiki/Ease)
- [Marquee](../wiki/Marquee)
- [Motion](../wiki/Motion)
- [Pointer](../wiki/Pointer)
- [SecondOrderDynamics](../wiki/SecondOrderDynamics)
- [TextClipReveal](../wiki/TextClipReveal)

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
- [TextClipRevealSettings](../wiki/Home#textcliprevealsettings)

## Type Aliases

### MarqueeDirection

Ƭ **MarqueeDirection**: typeof `MARQUEE_DIRECTION`[`number`]

#### Defined in

[presets/marquee/marquee.ts:8](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/presets/marquee/marquee.ts#L8)

___

### MotionCleanup

Ƭ **MotionCleanup**: (`context`: `gsap.Context`) => `void`

#### Type declaration

▸ (`context`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `context` | `gsap.Context` |

##### Returns

`void`

#### Defined in

[utilities/motion/motion.ts:23](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L23)

___

### MotionImplementation

Ƭ **MotionImplementation**<`T`\>: (`self`: [`Motion`](../wiki/Motion)<`T`\>, `context`: `gsap.Context`) => [`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined` \| `Promise`<[`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Record`<`string`, `unknown`\> = `Record`<`string`, `unknown`\> |

#### Type declaration

▸ (`self`, `context`): [`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined` \| `Promise`<[`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `self` | [`Motion`](../wiki/Motion)<`T`\> |
| `context` | `gsap.Context` |

##### Returns

[`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined` \| `Promise`<[`MotionCleanup`](../wiki/Home#motioncleanup) \| `void` \| `undefined`\>

#### Defined in

[utilities/motion/motion.ts:24](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L24)

___

### MotionParams

Ƭ **MotionParams**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `enable?` | `boolean` \| () => `boolean` |
| `shouldResetOnResize?` | [`MotionWatchResizeTarget`](../wiki/Home#motionwatchresizetarget) \| () => [`MotionWatchResizeTarget`](../wiki/Home#motionwatchresizetarget) |
| `watchMedia?` | `string` \| () => `string` |

#### Defined in

[utilities/motion/motion.ts:7](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L7)

___

### MotionWatchResizeAxis

Ƭ **MotionWatchResizeAxis**: ``"vertical"`` \| ``"horizontal"``

#### Defined in

[utilities/motion/motion.ts:13](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L13)

___

### MotionWatchResizeTarget

Ƭ **MotionWatchResizeTarget**: `Window` \| `HTMLElement` \| `string` \| [`MotionWatchResizeTargetWithAxis`](../wiki/Home#motionwatchresizetargetwithaxis)

#### Defined in

[utilities/motion/motion.ts:18](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L18)

___

### MotionWatchResizeTargetWithAxis

Ƭ **MotionWatchResizeTargetWithAxis**: [`Window` \| `HTMLElement` \| `string`, [`MotionWatchResizeAxis`](../wiki/Home#motionwatchresizeaxis)]

#### Defined in

[utilities/motion/motion.ts:14](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/utilities/motion/motion.ts#L14)

___

### TextClipRevealSettings

Ƭ **TextClipRevealSettings**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `childSplitVars?` | `SplitText.Vars` \| () => `SplitText.Vars` |
| `fromVars?` | `gsap.TweenVars` \| () => `gsap.TweenVars` |
| `parentSplitVars?` | `SplitText.Vars` \| () => `SplitText.Vars` |
| `toVars?` | `gsap.TweenVars` \| () => `gsap.TweenVars` |

#### Defined in

[presets/textClipReveal/textClipReveal.ts:6](https://github.com/owowagency/gsap-motion/blob/6cf2707/lib/presets/textClipReveal/textClipReveal.ts#L6)
