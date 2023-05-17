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

[pointer/pointer.ts:24](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L24)

## Properties

### clientX

• **clientX**: `number`

Pointer absolute x position

#### Defined in

[pointer/pointer.ts:39](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L39)

___

### clientY

• **clientY**: `number`

Pointer absolute y position

#### Defined in

[pointer/pointer.ts:41](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L41)

___

### motion

• `Readonly` **motion**: [`Motion`](../wiki/Motion)<{ `label`: `string`  }\>

Internal motion instance

#### Defined in

[pointer/pointer.ts:53](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L53)

___

### normalX

• **normalX**: `number` = `0.5`

Pointer normalized x position (0 to 1)

#### Defined in

[pointer/pointer.ts:44](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L44)

___

### normalY

• **normalY**: `number` = `0.5`

Pointer normalized y position (0 to 1)

#### Defined in

[pointer/pointer.ts:46](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L46)

___

### observable

• `Readonly` **observable**: `Observable`<`MouseEvent`\>

#### Defined in

[pointer/pointer.ts:48](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L48)

___

### viewHeight

• **viewHeight**: `number` = `window.innerHeight`

Window inner height

#### Defined in

[pointer/pointer.ts:36](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L36)

___

### viewWidth

• **viewWidth**: `number` = `window.innerWidth`

Window inner width

#### Defined in

[pointer/pointer.ts:34](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L34)

___

### \_instance

▪ `Static` `Private` **\_instance**: [`Pointer`](../wiki/Pointer)

#### Defined in

[pointer/pointer.ts:7](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L7)

## Accessors

### instance

• `Static` `get` **instance**(): [`Pointer`](../wiki/Pointer)

Get the current singleton Pointer instance.

#### Returns

[`Pointer`](../wiki/Pointer)

#### Defined in

[pointer/pointer.ts:29](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L29)

## Methods

### destroy

▸ **destroy**(): `void`

Destroys this instance, clearing any subscriptions and making it eligible for garbage collection.
Note that referencing `Pointer.instance` will create a new instance.

#### Returns

`void`

#### Defined in

[pointer/pointer.ts:80](https://github.com/owowagency/gsap-motion/blob/bb50c3a/lib/pointer/pointer.ts#L80)
