# Interface: MarqueeSettings

## Implemented by

- [`Marquee`](../wiki/Marquee)

## Table of contents

### Properties

- [createDOMContainers](../wiki/MarqueeSettings#createdomcontainers)
- [direction](../wiki/MarqueeSettings#direction)
- [speed](../wiki/MarqueeSettings#speed)
- [velocity](../wiki/MarqueeSettings#velocity)

### Methods

- [onCreated](../wiki/MarqueeSettings#oncreated)
- [onUpdate](../wiki/MarqueeSettings#onupdate)

## Properties

### createDOMContainers

• `Optional` **createDOMContainers**: `boolean`

#### Defined in

[marquee/marquee.ts:14](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L14)

___

### direction

• `Optional` **direction**: ``"scroll"`` \| ``"ltr"`` \| ``"rtl"`` \| ``"scroll-reverse"``

#### Defined in

[marquee/marquee.ts:13](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L13)

___

### speed

• `Optional` **speed**: `number`

#### Defined in

[marquee/marquee.ts:11](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L11)

___

### velocity

• `Optional` **velocity**: `number` \| (`velocity`: `number`) => `number`

#### Defined in

[marquee/marquee.ts:12](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L12)

## Methods

### onCreated

▸ `Optional` **onCreated**(): `void`

#### Returns

`void`

#### Defined in

[marquee/marquee.ts:16](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L16)

___

### onUpdate

▸ `Optional` **onUpdate**(`progress`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `progress` | `number` |

#### Returns

`void`

#### Defined in

[marquee/marquee.ts:15](https://github.com/owowagency/gsap-motion/blob/396f889/lib/marquee/marquee.ts#L15)
