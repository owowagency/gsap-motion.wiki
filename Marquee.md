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

• **new Marquee**(`target`, `settings?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `DOMTarget` \| () => `DOMTarget` |
| `settings` | [`MarqueeSettings`](../wiki/MarqueeSettings) |

#### Defined in

[marquee/marquee.ts:32](https://github.com/owowagency/gsap-motion/blob/d1dc84f/lib/marquee/marquee.ts#L32)

## Properties

### direction

• **direction**: ``"scroll"`` \| ``"ltr"`` \| ``"rtl"`` \| ``"scroll-reverse"``

#### Implementation of

[MarqueeSettings](../wiki/MarqueeSettings).[direction](../wiki/MarqueeSettings#direction)

#### Defined in

[marquee/marquee.ts:27](https://github.com/owowagency/gsap-motion/blob/d1dc84f/lib/marquee/marquee.ts#L27)

___

### motion

• **motion**: [`Motion`](../wiki/Motion)<`Record`<`string`, `unknown`\>\>

#### Defined in

[marquee/marquee.ts:24](https://github.com/owowagency/gsap-motion/blob/d1dc84f/lib/marquee/marquee.ts#L24)

___

### scrollTrigger

• **scrollTrigger**: `ScrollTrigger`

#### Defined in

[marquee/marquee.ts:28](https://github.com/owowagency/gsap-motion/blob/d1dc84f/lib/marquee/marquee.ts#L28)

___

### speed

• **speed**: `number`

#### Implementation of

[MarqueeSettings](../wiki/MarqueeSettings).[speed](../wiki/MarqueeSettings#speed)

#### Defined in

[marquee/marquee.ts:25](https://github.com/owowagency/gsap-motion/blob/d1dc84f/lib/marquee/marquee.ts#L25)

___

### target

• `Optional` **target**: `DOMTarget`

#### Defined in

[marquee/marquee.ts:23](https://github.com/owowagency/gsap-motion/blob/d1dc84f/lib/marquee/marquee.ts#L23)

___

### velocity

• **velocity**: `number` \| (`velocity`: `number`) => `number`

#### Implementation of

[MarqueeSettings](../wiki/MarqueeSettings).[velocity](../wiki/MarqueeSettings#velocity)

#### Defined in

[marquee/marquee.ts:26](https://github.com/owowagency/gsap-motion/blob/d1dc84f/lib/marquee/marquee.ts#L26)

## Methods

### onCreated

▸ `Optional` **onCreated**(): `void`

#### Returns

`void`

#### Implementation of

[MarqueeSettings](../wiki/MarqueeSettings).[onCreated](../wiki/MarqueeSettings#oncreated)

#### Defined in

[marquee/marquee.ts:30](https://github.com/owowagency/gsap-motion/blob/d1dc84f/lib/marquee/marquee.ts#L30)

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

[marquee/marquee.ts:29](https://github.com/owowagency/gsap-motion/blob/d1dc84f/lib/marquee/marquee.ts#L29)

___

### create

▸ `Static` **create**(`target`, `settings?`): [`Marquee`](../wiki/Marquee)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `DOMTarget` \| () => `DOMTarget` |
| `settings` | [`MarqueeSettings`](../wiki/MarqueeSettings) |

#### Returns

[`Marquee`](../wiki/Marquee)

#### Defined in

[marquee/marquee.ts:19](https://github.com/owowagency/gsap-motion/blob/d1dc84f/lib/marquee/marquee.ts#L19)
