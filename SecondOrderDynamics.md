# Class: SecondOrderDynamics

**`Deprecated`**

Deprecated in favour of `physicsBasedMotion`
Second Order Dynamics are a mathematical model that simulates the behavior of an object by considering forces, acceleration, velocity, and position.
It is used to create realistic animations by accurately representing the movement and forces acting on objects.

**`Param`**

Defines the shape of the motion

**`Param`**

Defines how the motion settles over time

**`Param`**

Defines the acceleration of the motion

**`Param`**

The initial value or starting point of the motion

## Table of contents

### Constructors

- [constructor](../wiki/SecondOrderDynamics#constructor)

### Properties

- [k1](../wiki/SecondOrderDynamics#k1)
- [k2](../wiki/SecondOrderDynamics#k2)
- [k3](../wiki/SecondOrderDynamics#k3)
- [xp](../wiki/SecondOrderDynamics#xp)
- [y](../wiki/SecondOrderDynamics#y)
- [yd](../wiki/SecondOrderDynamics#yd)

### Methods

- [update](../wiki/SecondOrderDynamics#update)

## Constructors

### constructor

• **new SecondOrderDynamics**(`speed?`, `damping?`, `response?`, `x0?`)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `speed` | `number` | `1` |
| `damping` | `number` | `1` |
| `response` | `number` | `0` |
| `x0` | `number` | `0` |

#### Defined in

[lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts:18](https://github.com/owowagency/gsap-motion/blob/9b8dea8/lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts#L18)

## Properties

### k1

• `Private` `Readonly` **k1**: `number`

#### Defined in

[lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts:14](https://github.com/owowagency/gsap-motion/blob/9b8dea8/lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts#L14)

___

### k2

• `Private` `Readonly` **k2**: `number`

#### Defined in

[lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts:15](https://github.com/owowagency/gsap-motion/blob/9b8dea8/lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts#L15)

___

### k3

• `Private` `Readonly` **k3**: `number`

#### Defined in

[lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts:16](https://github.com/owowagency/gsap-motion/blob/9b8dea8/lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts#L16)

___

### xp

• `Private` **xp**: `number`

#### Defined in

[lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts:11](https://github.com/owowagency/gsap-motion/blob/9b8dea8/lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts#L11)

___

### y

• `Private` **y**: `number`

#### Defined in

[lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts:12](https://github.com/owowagency/gsap-motion/blob/9b8dea8/lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts#L12)

___

### yd

• `Private` **yd**: `number`

#### Defined in

[lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts:13](https://github.com/owowagency/gsap-motion/blob/9b8dea8/lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts#L13)

## Methods

### update

▸ **update**(`step`, `x`, `xd?`): `number`

Calculates and applies the next position of the object based on the provided step and value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `step` | `number` | The step size used to calculate the next position. Typically, this is the delta time. |
| `x` | `number` | The next value or target of the motion |
| `xd?` | `number` | Optional parameter to provide the velocity |

#### Returns

`number`

The updated position of the object

#### Defined in

[lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts:37](https://github.com/owowagency/gsap-motion/blob/9b8dea8/lib/utilities/secondOrderDynamics/secondOrderDynamics.legacy.ts#L37)
