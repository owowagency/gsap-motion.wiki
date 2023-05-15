# Class: Pointer

## Table of contents

### Constructors

- [constructor](../wiki/Pointer#constructor)

### Properties

- [clientX](../wiki/Pointer#clientx)
- [clientY](../wiki/Pointer#clienty)
- [motion](../wiki/Pointer#motion)
- [normalX](../wiki/Pointer#normalx)
- [normalY](../wiki/Pointer#normaly)
- [observable](../wiki/Pointer#observable)
- [subscriptions](../wiki/Pointer#subscriptions)
- [viewHeight](../wiki/Pointer#viewheight)
- [viewWidth](../wiki/Pointer#viewwidth)
- [\_instance](../wiki/Pointer#_instance)

### Accessors

- [instance](../wiki/Pointer#instance)

### Methods

- [destroy](../wiki/Pointer#destroy)

## Constructors

### constructor

• `Private` **new Pointer**()

Utility for doing stuff with the mouse/pointer.

_This class exposes a static singleton `instance`,
and does **not** have to be created using `new Pointer();`_

**`Example`**

```ts
// Make a custom cursor that copies the current pointer position.
gsap.ticker.add(() => {
   gsap.set("#custom-cursor", {
     x: Pointer.instance.clientX,
     y: Pointer.instance.clientY
   })
})
```

#### Defined in

[pointer.ts:23](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L23)

## Properties

### clientX

• **clientX**: `number`

Pointer absolute x position

#### Defined in

[pointer.ts:42](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L42)

___

### clientY

• **clientY**: `number`

Pointer absolute y position

#### Defined in

[pointer.ts:44](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L44)

___

### motion

• `Readonly` **motion**: [`Motion`](../wiki/Motion)<{ `label`: `string`  }\>

Internal motion instance

#### Defined in

[pointer.ts:56](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L56)

___

### normalX

• **normalX**: `number` = `0.5`

Pointer normalized x position (0 to 1)

#### Defined in

[pointer.ts:47](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L47)

___

### normalY

• **normalY**: `number` = `0.5`

Pointer normalized y position (0 to 1)

#### Defined in

[pointer.ts:49](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L49)

___

### observable

• `Readonly` **observable**: `Observable`<`MouseEvent`\>

#### Defined in

[pointer.ts:51](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L51)

___

### subscriptions

• `Private` **subscriptions**: `Subscription`[] = `[]`

#### Defined in

[pointer.ts:34](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L34)

___

### viewHeight

• **viewHeight**: `number` = `window.innerHeight`

Window inner height

#### Defined in

[pointer.ts:39](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L39)

___

### viewWidth

• **viewWidth**: `number` = `window.innerWidth`

Window inner width

#### Defined in

[pointer.ts:37](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L37)

___

### \_instance

▪ `Static` `Private` **\_instance**: [`Pointer`](../wiki/Pointer)

#### Defined in

[pointer.ts:6](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L6)

## Accessors

### instance

• `Static` `get` **instance**(): [`Pointer`](../wiki/Pointer)

Get the current singleton Pointer instance.

#### Returns

[`Pointer`](../wiki/Pointer)

#### Defined in

[pointer.ts:30](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L30)

## Methods

### destroy

▸ **destroy**(): `void`

Destroys this instance, clearing any subscriptions and making it eligible for garbage collection.
Note that referencing `Pointer.instance` will create a new instance.

#### Returns

`void`

#### Defined in

[pointer.ts:83](https://github.com/owowagency/gsap-motion/blob/2a1a3f3/src/pointer.ts#L83)
