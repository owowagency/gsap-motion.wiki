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

• **new SecondOrderDynamics**(`frequency?`, `damping?`, `response?`, `x0`)

Second Order Dynamics is a mathematical model that simulates object behavior by considering forces, acceleration, velocity, and position. It enables realistic animations by accurately representing movement and forces acting on objects.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `frequency` | `number` | `1` | Shape of the resulting motion |
| `damping` | `number` | `1` | Shape of settling of motion |
| `response` | `number` | `0` | Acceleration of the motion |
| `x0` | `number` | `undefined` | Initial value |

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:16](https://github.com/owowagency/gsap-motion/blob/b8de57b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L16)

## Properties

### k1

• `Private` `Readonly` **k1**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:5](https://github.com/owowagency/gsap-motion/blob/b8de57b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L5)

___

### k2

• `Private` `Readonly` **k2**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:6](https://github.com/owowagency/gsap-motion/blob/b8de57b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L6)

___

### k3

• `Private` `Readonly` **k3**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:7](https://github.com/owowagency/gsap-motion/blob/b8de57b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L7)

___

### xp

• `Private` **xp**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:2](https://github.com/owowagency/gsap-motion/blob/b8de57b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L2)

___

### y

• `Private` **y**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:3](https://github.com/owowagency/gsap-motion/blob/b8de57b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L3)

___

### yd

• `Private` **yd**: `number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:4](https://github.com/owowagency/gsap-motion/blob/b8de57b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L4)

## Methods

### update

▸ **update**(`step`, `x`, `xd?`): `number`

Calculate and apply next position

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `step` | `number` | Step to calculate next position. For example; delta time. |
| `x` | `number` | Next value |
| `xd?` | `number` | Optional velocity |

#### Returns

`number`

#### Defined in

[utilities/secondOrderDynamics/secondOrderDynamics.ts:35](https://github.com/owowagency/gsap-motion/blob/b8de57b/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L35)
