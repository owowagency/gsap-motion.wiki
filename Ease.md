# Class: Ease

Class representing easing functions.

## Table of contents

### Constructors

- [constructor](../wiki/Ease#constructor)

### Methods

- [inBack](../wiki/Ease#inback)
- [inCirc](../wiki/Ease#incirc)
- [inCubic](../wiki/Ease#incubic)
- [inElastic](../wiki/Ease#inelastic)
- [inExpo](../wiki/Ease#inexpo)
- [inOutBack](../wiki/Ease#inoutback)
- [inOutCirc](../wiki/Ease#inoutcirc)
- [inOutCubic](../wiki/Ease#inoutcubic)
- [inOutElastic](../wiki/Ease#inoutelastic)
- [inOutExpo](../wiki/Ease#inoutexpo)
- [inOutQuad](../wiki/Ease#inoutquad)
- [inOutQuart](../wiki/Ease#inoutquart)
- [inOutQuint](../wiki/Ease#inoutquint)
- [inOutSine](../wiki/Ease#inoutsine)
- [inQuad](../wiki/Ease#inquad)
- [inQuart](../wiki/Ease#inquart)
- [inQuint](../wiki/Ease#inquint)
- [inSine](../wiki/Ease#insine)
- [outBack](../wiki/Ease#outback)
- [outCirc](../wiki/Ease#outcirc)
- [outCubic](../wiki/Ease#outcubic)
- [outElastic](../wiki/Ease#outelastic)
- [outExpo](../wiki/Ease#outexpo)
- [outQuad](../wiki/Ease#outquad)
- [outQuart](../wiki/Ease#outquart)
- [outQuint](../wiki/Ease#outquint)
- [outSine](../wiki/Ease#outsine)

## Constructors

### constructor

• **new Ease**()

## Methods

### inBack

▸ `Static` **inBack**(`t`, `m?`): `number`

Easing function that starts slow, accelerates beyond the destination and then settles back to the destination.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `t` | `number` | `undefined` | The time parameter, a value between 0 and 1. |
| `m` | `number` | `MAGNITUDE_BACK` | The magnitude parameter. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:148](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L148)

___

### inCirc

▸ `Static` **inCirc**(`t`): `number`

Easing function that starts slow, accelerates and then decelerates to a stop.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:126](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L126)

___

### inCubic

▸ `Static` **inCubic**(`t`): `number`

Easing function that accelerates from zero velocity faster than inQuad.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:48](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L48)

___

### inElastic

▸ `Static` **inElastic**(`t`, `m?`): `number`

Easing function that starts slow, accelerates, overshoots the destination and then oscillates to a stop.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `t` | `number` | `undefined` | The time parameter, a value between 0 and 1. |
| `m` | `number` | `MAGNITUDE_ELASTIC` | The magnitude parameter. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:178](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L178)

___

### inExpo

▸ `Static` **inExpo**(`t`): `number`

Easing function that starts slow, accelerates rapidly and then slows down to a stop.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:104](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L104)

___

### inOutBack

▸ `Static` **inOutBack**(`t`, `m?`): `number`

Easing function that combines inBack and outBack, creating a start and end beyond the destination with a fast middle.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `t` | `number` | `undefined` | The time parameter, a value between 0 and 1. |
| `m` | `number` | `MAGNITUDE_BACK` | The magnitude parameter. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:165](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L165)

___

### inOutCirc

▸ `Static` **inOutCirc**(`t`): `number`

Easing function that combines inCirc and outCirc, creating an acceleration and deceleration with a fast start and end.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:138](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L138)

___

### inOutCubic

▸ `Static` **inOutCubic**(`t`): `number`

Easing function that combines inCubic and outCubic, creating a faster acceleration from and deceleration to zero velocity.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:60](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L60)

___

### inOutElastic

▸ `Static` **inOutElastic**(`t`, `m?`): `number`

Easing function that combines inElastic and outElastic, creating an overshoot at both the start and end with a fast middle.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `t` | `number` | `undefined` | The time parameter, a value between 0 and 1. |
| `m` | `number` | `MAGNITUDE_ELASTIC` | The magnitude parameter. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:205](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L205)

___

### inOutExpo

▸ `Static` **inOutExpo**(`t`): `number`

Easing function that combines inExpo and outExpo, creating a rapid acceleration and deceleration with a slow start and end.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:116](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L116)

___

### inOutQuad

▸ `Static` **inOutQuad**(`t`): `number`

Easing function that combines inQuad and outQuad, creating an acceleration from and deceleration to zero velocity.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:42](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L42)

___

### inOutQuart

▸ `Static` **inOutQuart**(`t`): `number`

Easing function that combines inQuart and outQuart, creating an even faster acceleration from and deceleration to zero velocity.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:79](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L79)

___

### inOutQuint

▸ `Static` **inOutQuint**(`t`): `number`

Easing function that combines inQuint and outQuint, creating the fastest acceleration from and deceleration to zero velocity.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:97](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L97)

___

### inOutSine

▸ `Static` **inOutSine**(`t`): `number`

Easing function that combines inSine and outSine, creating a slow start and end with a fast middle.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:24](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L24)

___

### inQuad

▸ `Static` **inQuad**(`t`): `number`

Easing function that accelerates from zero velocity.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:30](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L30)

___

### inQuart

▸ `Static` **inQuart**(`t`): `number`

Easing function that accelerates from zero velocity even faster than inCubic.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:67](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L67)

___

### inQuint

▸ `Static` **inQuint**(`t`): `number`

Easing function that accelerates from zero velocity at the fastest rate.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:85](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L85)

___

### inSine

▸ `Static` **inSine**(`t`): `number`

Easing function that starts slow, accelerates and then slows down.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:12](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L12)

___

### outBack

▸ `Static` **outBack**(`t`, `m?`): `number`

Easing function that starts fast, decelerates beyond the destination and then settles back to the destination.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `t` | `number` | `undefined` | The time parameter, a value between 0 and 1. |
| `m` | `number` | `MAGNITUDE_BACK` | The magnitude parameter. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:155](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L155)

___

### outCirc

▸ `Static` **outCirc**(`t`): `number`

Easing function that starts fast, decelerates and then accelerates to a stop.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:132](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L132)

___

### outCubic

▸ `Static` **outCubic**(`t`): `number`

Easing function that decelerates to zero velocity faster than outQuad.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:54](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L54)

___

### outElastic

▸ `Static` **outElastic**(`t`, `m?`): `number`

Easing function that starts fast, decelerates, overshoots the destination and then oscillates to a stop.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `t` | `number` | `undefined` | The time parameter, a value between 0 and 1. |
| `m` | `number` | `MAGNITUDE_ELASTIC` | The magnitude parameter. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:192](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L192)

___

### outExpo

▸ `Static` **outExpo**(`t`): `number`

Easing function that starts fast, decelerates rapidly and then speeds up to a stop.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:110](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L110)

___

### outQuad

▸ `Static` **outQuad**(`t`): `number`

Easing function that decelerates to zero velocity.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:36](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L36)

___

### outQuart

▸ `Static` **outQuart**(`t`): `number`

Easing function that decelerates to zero velocity even faster than outCubic.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:73](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L73)

___

### outQuint

▸ `Static` **outQuint**(`t`): `number`

Easing function that decelerates to zero velocity at the fastest rate.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:91](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L91)

___

### outSine

▸ `Static` **outSine**(`t`): `number`

Easing function that starts fast, decelerates and then speeds up.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `t` | `number` | The time parameter, a value between 0 and 1. |

#### Returns

`number`

#### Defined in

[utilities/easing/easing.ts:18](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/easing/easing.ts#L18)
