# Class: Pointer

[pointer](../wiki/pointer).Pointer

Utility for doing stuff with the mouse/pointer.
Exposes a static singleton `instance` of which only one can be active at any time.

**`Example`**

```ts
// Make a custom cursor that copies the current pointer position
gsap.ticker.add(() => {
   gsap.set("#custom-cursor", {
     x: Pointer.instance.clientX,
     y: Pointer.instance.clientY
   })
})
```

## Table of contents

### Constructors

- [constructor](../wiki/pointer.Pointer#constructor)

### Properties

- [clientX](../wiki/pointer.Pointer#clientx)
- [clientY](../wiki/pointer.Pointer#clienty)
- [motion](../wiki/pointer.Pointer#motion)
- [normalX](../wiki/pointer.Pointer#normalx)
- [normalY](../wiki/pointer.Pointer#normaly)
- [observable](../wiki/pointer.Pointer#observable)
- [subscriptions](../wiki/pointer.Pointer#subscriptions)
- [viewHeight](../wiki/pointer.Pointer#viewheight)
- [viewWidth](../wiki/pointer.Pointer#viewwidth)
- [\_instance](../wiki/pointer.Pointer#_instance)

### Accessors

- [instance](../wiki/pointer.Pointer#instance)

### Methods

- [destroy](../wiki/pointer.Pointer#destroy)

## Constructors

### constructor

• **new Pointer**()

## Properties

### clientX

• **clientX**: `number`

Pointer absolute x position

#### Defined in

[pointer.ts:33](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L33)

___

### clientY

• **clientY**: `number`

Pointer absolute y position

#### Defined in

[pointer.ts:35](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L35)

___

### motion

• `Readonly` **motion**: [`Motion`](../wiki/motion.Motion)<{ `label`: `string`  }\>

Internal motion instance

#### Defined in

[pointer.ts:47](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L47)

___

### normalX

• **normalX**: `number` = `0.5`

Pointer normalized x position (0 to 1)

#### Defined in

[pointer.ts:38](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L38)

___

### normalY

• **normalY**: `number` = `0.5`

Pointer normalized y position (0 to 1)

#### Defined in

[pointer.ts:40](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L40)

___

### observable

• `Readonly` **observable**: `Observable`<`MouseEvent`\>

#### Defined in

[pointer.ts:42](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L42)

___

### subscriptions

• `Private` **subscriptions**: `Subscription`[] = `[]`

#### Defined in

[pointer.ts:25](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L25)

___

### viewHeight

• **viewHeight**: `number` = `window.innerHeight`

Window inner height

#### Defined in

[pointer.ts:30](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L30)

___

### viewWidth

• **viewWidth**: `number` = `window.innerWidth`

Window inner width

#### Defined in

[pointer.ts:28](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L28)

___

### \_instance

▪ `Static` `Private` **\_instance**: [`Pointer`](../wiki/pointer.Pointer)

#### Defined in

[pointer.ts:18](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L18)

## Accessors

### instance

• `Static` `get` **instance**(): [`Pointer`](../wiki/pointer.Pointer)

Get the current singleton Pointer instance

#### Returns

[`Pointer`](../wiki/pointer.Pointer)

#### Defined in

[pointer.ts:21](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L21)

## Methods

### destroy

▸ **destroy**(): `void`

Destroys this instance, clearing any subscriptions and making it eligible for garbage collection.
Note that referencing `Pointer.instance` will create a new instance.

#### Returns

`void`

#### Defined in

[pointer.ts:74](https://github.com/owowagency/gsap-motion/blob/0af5e81/lib/pointer.ts#L74)
