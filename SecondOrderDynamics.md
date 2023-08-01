# Class: SecondOrderDynamics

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

• **new SecondOrderDynamics**(`speed?`, `damping?`, `response?`, `x0`)

Second Order Dynamics are a mathematical model that simulates the behavior of an object by considering forces, acceleration, velocity, and position.
It is used to create realistic animations by accurately representing the movement and forces acting on objects.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `speed` | `number` | `1` | Defines the shape of the motion |
| `damping` | `number` | `1` | Defines how the motion settles over time |
| `response` | `number` | `0` | Defines the acceleration of the motion |
| `x0` | `number` | `undefined` | The initial value or starting point of the motion |

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:17](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L17)

## Properties

### k1

• `Private` `Readonly` **k1**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:5](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L5)

___

### k2

• `Private` `Readonly` **k2**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:6](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L6)

___

### k3

• `Private` `Readonly` **k3**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:7](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L7)

___

### xp

• `Private` **xp**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:2](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L2)

___

### y

• `Private` **y**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:3](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L3)

___

### yd

• `Private` **yd**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:4](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L4)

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

[utilities/secondOrderDynamics/secondOrderDynamics.ts:36](https://github.com/owowagency/gsap-motion/blob/bb4504b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L36)
