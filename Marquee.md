# Class: Marquee

## Implements

- [`MarqueeSettings`](../wiki/MarqueeSettings)

## Table of contents

### Constructors

- [constructor](../wiki/Marquee#constructor)

### Properties

- [direction](../wiki/Marquee#direction)
- [motion](../wiki/Marquee#motion)
- [scrollTrigger](../wiki/Marquee#scrolltrigger)
- [speed](../wiki/Marquee#speed)
- [target](../wiki/Marquee#target)
- [velocity](../wiki/Marquee#velocity)

### Methods

- [onCreated](../wiki/Marquee#oncreated)
- [onUpdate](../wiki/Marquee#onupdate)
- [create](../wiki/Marquee#create)

## Constructors

### constructor

• **new Marquee**(`target`, `settings?`, `motionParams?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `DOMTarget` \| () => `DOMTarget` |
| `settings` | [`MarqueeSettings`](../wiki/MarqueeSettings) |
| `motionParams` | [`MotionParams`](../wiki/Home#motionparams) |

#### Defined in

[marquee/marquee.ts:37](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L37)

## Properties

### direction

• **direction**: ``"scroll"`` \| ``"ltr"`` \| ``"rtl"`` \| ``"scroll-reverse"``

#### Implementation of

[MarqueeSettings](../wiki/MarqueeSettings).[direction](../wiki/MarqueeSettings#direction)

#### Defined in

[marquee/marquee.ts:32](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L32)

___

### motion

• **motion**: [`Motion`](../wiki/Motion)<`Record`<`string`, `unknown`\>\>

#### Defined in

[marquee/marquee.ts:29](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L29)

___

### scrollTrigger

• **scrollTrigger**: `ScrollTrigger`

#### Defined in

[marquee/marquee.ts:33](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L33)

___

### speed

• **speed**: `number`

#### Implementation of

[MarqueeSettings](../wiki/MarqueeSettings).[speed](../wiki/MarqueeSettings#speed)

#### Defined in

[marquee/marquee.ts:30](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L30)

___

### target

• `Optional` **target**: `DOMTarget`

#### Defined in

[marquee/marquee.ts:28](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L28)

___

### velocity

• **velocity**: `number` \| (`velocity`: `number`) => `number`

#### Implementation of

[MarqueeSettings](../wiki/MarqueeSettings).[velocity](../wiki/MarqueeSettings#velocity)

#### Defined in

[marquee/marquee.ts:31](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L31)

## Methods

### onCreated

▸ `Optional` **onCreated**(): `void`

#### Returns

`void`

#### Implementation of

[MarqueeSettings](../wiki/MarqueeSettings).[onCreated](../wiki/MarqueeSettings#oncreated)

#### Defined in

[marquee/marquee.ts:35](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L35)

___

### onUpdate

▸ `Optional` **onUpdate**(`progress`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `progress` | `number` |

#### Returns

`void`

#### Implementation of

[MarqueeSettings](../wiki/MarqueeSettings).[onUpdate](../wiki/MarqueeSettings#onupdate)

#### Defined in

[marquee/marquee.ts:34](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L34)

___

### create

▸ `Static` **create**(`target`, `settings?`, `motionParams?`): [`Marquee`](../wiki/Marquee)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `DOMTarget` \| () => `DOMTarget` |
| `settings` | [`MarqueeSettings`](../wiki/MarqueeSettings) |
| `motionParams` | [`MotionParams`](../wiki/Home#motionparams) |

#### Returns

[`Marquee`](../wiki/Marquee)

#### Defined in

[marquee/marquee.ts:20](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L20)
