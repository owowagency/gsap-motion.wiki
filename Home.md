# @owowagency/gsap-motion

## Table of contents

### Classes

- [Marquee](../wiki/Marquee)
- [Motion](../wiki/Motion)
- [Pointer](../wiki/Pointer)
- [SecondOrderDynamics](../wiki/SecondOrderDynamics)
- [TextClipReveal](../wiki/TextClipReveal)

### Interfaces

- [MotionCleanup](../wiki/MotionCleanup)
- [MotionDestroy](../wiki/MotionDestroy)
- [MotionEffect](../wiki/MotionEffect)

### Type Aliases

- [DioramaParams](../wiki/Home#dioramaparams)
- [MarqueeDirection](../wiki/Home#marqueedirection)
- [MarqueeParams](../wiki/Home#marqueeparams)
- [MotionConfig](../wiki/Home#motionconfig)
- [MotionParams](../wiki/Home#motionparams)
- [MotionTarget](../wiki/Home#motiontarget)
- [NormalizedVec2](../wiki/Home#normalizedvec2)
- [ParallaxParams](../wiki/Home#parallaxparams)
- [TextClipRevealParams](../wiki/Home#textcliprevealparams)
- [ValueOrGetter](../wiki/Home#valueorgetter)
- [Vec2](../wiki/Home#vec2)

### Variables

- [Ease](../wiki/Home#ease)

### Functions

- [createDiorama](../wiki/Home#creatediorama)
- [createMarquee](../wiki/Home#createmarquee)
- [createMotion](../wiki/Home#createmotion)
- [createParallax](../wiki/Home#createparallax)
- [createPhysicsBasedMotion](../wiki/Home#createphysicsbasedmotion)
- [createTextClipReveal](../wiki/Home#createtextclipreveal)
- [getMousePosition](../wiki/Home#getmouseposition)
- [mousePosition](../wiki/Home#mouseposition)
- [physicsBasedMotion](../wiki/Home#physicsbasedmotion)

## Type Aliases

### DioramaParams

Ƭ **DioramaParams**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `createDOM?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`boolean`\> |
| `parallaxParams?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`ParallaxParams`](../wiki/Home#parallaxparams)\> |
| `size?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`number`\> |

#### Defined in

[lib/presets/diorama/diorama.ts:10](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/presets/diorama/diorama.ts#L10)

___

### MarqueeDirection

Ƭ **MarqueeDirection**: typeof `MARQUEE_DIRECTION`[`number`]

#### Defined in

[lib/presets/marquee/marquee.ts:27](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/presets/marquee/marquee.ts#L27)

___

### MarqueeParams

Ƭ **MarqueeParams**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `IntertiaPlugin?` | typeof `IntertiaPlugin` |
| `beforeCreate?` | () => `void` |
| `beforeDestroy?` | () => `void` |
| `createDOM?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`boolean`\> |
| `direction?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MarqueeDirection`](../wiki/Home#marqueedirection)\> |
| `draggable?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`boolean`\> |
| `draggableVars?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`Draggable.Vars`\> |
| `onCreated?` | (`api`: { `draggable?`: `Draggable`  }) => `void` |
| `onDestroyed?` | () => `void` |
| `onUpdate?` | (`progress`: `number`) => `void` |
| `scrollTriggerVars?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`ScrollTrigger.Vars`\> |
| `scrollVelocity?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`number`\> |
| `speed?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`number`\> |
| `stopOnDrag?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`boolean`\> |

#### Defined in

[lib/presets/marquee/marquee.ts:29](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/presets/marquee/marquee.ts#L29)

___

### MotionConfig

Ƭ **MotionConfig**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `debounceTime?` | `number` |
| `enable?` | `boolean` |
| `mediaQueryList?` | `MediaQueryList` |
| `observeElementResize?` | [`MotionTarget`](../wiki/Home#motiontarget) \| `ReadonlyArray`<[`MotionTarget`](../wiki/Home#motiontarget)\> |
| `observeWindowResize?` | `boolean` |

#### Defined in

[lib/utilities/motion/motion.ts:25](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/utilities/motion/motion.ts#L25)

___

### MotionParams

Ƭ **MotionParams**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `debounceTime?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`number`\> |
| `enable?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`boolean`\> |
| `mediaQueryList?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`MediaQueryList`\> |
| `observeElementResize?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MotionTarget`](../wiki/Home#motiontarget) \| readonly [`MotionTarget`](../wiki/Home#motiontarget)[]\> |
| `observeWindowResize?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`boolean`\> |

#### Defined in

[lib/utilities/motion/motion.ts:17](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/utilities/motion/motion.ts#L17)

___

### MotionTarget

Ƭ **MotionTarget**: `string` \| `Element` \| ``null``

#### Defined in

[lib/utilities/motion/motion.ts:15](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/utilities/motion/motion.ts#L15)

___

### NormalizedVec2

Ƭ **NormalizedVec2**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `nx` | `number` |
| `ny` | `number` |
| `x` | `number` |
| `y` | `number` |

#### Defined in

[lib/core/vectors.ts:3](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/core/vectors.ts#L3)

___

### ParallaxParams

Ƭ **ParallaxParams**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `createDOM?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`boolean`\> |
| `cssUnit?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`string`\> |
| `scrollTriggerVars?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`ScrollTrigger.Vars`\> |
| `speed?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`number`\> |
| `updater?` | (`progress`: `number`, `speed`: `number`) => `number` |

#### Defined in

[lib/presets/parallax/parallax.ts:16](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/presets/parallax/parallax.ts#L16)

___

### TextClipRevealParams

Ƭ **TextClipRevealParams**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `SplitText` | typeof `SplitText` |
| `childSplitVars?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`SplitText.Vars`\> |
| `fromVars?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`gsap.TweenVars`\> |
| `parentSplitVars?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`SplitText.Vars`\> |
| `toVars?` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<`gsap.TweenVars`\> |

#### Defined in

[lib/presets/textClipReveal/textClipReveal.ts:11](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/presets/textClipReveal/textClipReveal.ts#L11)

___

### ValueOrGetter

Ƭ **ValueOrGetter**<`T`\>: `T` \| () => `T`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[lib/core/valueOrGetterType.ts:1](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/core/valueOrGetterType.ts#L1)

___

### Vec2

Ƭ **Vec2**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |

#### Defined in

[lib/core/vectors.ts:1](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/core/vectors.ts#L1)

## Variables

### Ease

• `Const` **Ease**: `Object`

Easing functions.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `inBack` | (`t`: `number`, `m`: `number`) => `number` |
| `inCirc` | (`t`: `number`) => `number` |
| `inCubic` | (`t`: `number`) => `number` |
| `inElastic` | (`t`: `number`, `m`: `number`) => `number` |
| `inExpo` | (`t`: `number`) => `number` |
| `inOutBack` | (`t`: `number`, `m`: `number`) => `number` |
| `inOutCirc` | (`t`: `number`) => `number` |
| `inOutCubic` | (`t`: `number`) => `number` |
| `inOutElastic` | (`t`: `number`, `m`: `number`) => `number` |
| `inOutExpo` | (`t`: `number`) => `number` |
| `inOutQuad` | (`t`: `number`) => `number` |
| `inOutQuart` | (`t`: `number`) => `number` |
| `inOutQuint` | (`t`: `number`) => `number` |
| `inOutSine` | (`t`: `number`) => `number` |
| `inQuad` | (`t`: `number`) => `number` |
| `inQuart` | (`t`: `number`) => `number` |
| `inQuint` | (`t`: `number`) => `number` |
| `inSine` | (`t`: `number`) => `number` |
| `outBack` | (`t`: `number`, `m`: `number`) => `number` |
| `outCirc` | (`t`: `number`) => `number` |
| `outCubic` | (`t`: `number`) => `number` |
| `outElastic` | (`t`: `number`, `m`: `number`) => `number` |
| `outExpo` | (`t`: `number`) => `number` |
| `outQuad` | (`t`: `number`) => `number` |
| `outQuart` | (`t`: `number`) => `number` |
| `outQuint` | (`t`: `number`) => `number` |
| `outSine` | (`t`: `number`) => `number` |

#### Defined in

[lib/utilities/easing/easing.ts:7](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/utilities/easing/easing.ts#L7)

## Functions

### createDiorama

▸ **createDiorama**(`target`, `dioramaParams?`, `motionParams?`): [`MotionDestroy`](../wiki/MotionDestroy)

Creates a diorama animation effect on the target elements. The diorama effect involves moving the inner contents of the target elements with a delayed, parallax movement, giving a sense of depth and motion.

This function leverages the `createMotion` and `createParallax` functions to achieve this effect.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `target` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MotionTarget`](../wiki/Home#motiontarget) \| readonly [`MotionTarget`](../wiki/Home#motiontarget)[]\> | The target elements to apply the diorama effect to. Can be a single MotionTarget or an array of MotionTargets. |
| `dioramaParams` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`DioramaParams`](../wiki/Home#dioramaparams)\> | Optional parameters for the diorama effect, including whether to create a DOM, parallax parameters, and size. |
| `motionParams` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MotionParams`](../wiki/Home#motionparams)\> | Optional parameters for the motion effect, including triggers and behavior settings. |

#### Returns

[`MotionDestroy`](../wiki/MotionDestroy)

A `destroy` function to manually stop and clean up the diorama effect.

#### Defined in

[lib/presets/diorama/diorama.ts:39](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/presets/diorama/diorama.ts#L39)

___

### createMarquee

▸ **createMarquee**(`target`, `marqueeParams?`, `motionParams?`): [`MotionDestroy`](../wiki/MotionDestroy)

Creates a marquee animation effect on the target elements. The marquee effect involves moving the content of the target elements horizontally, either to the left or right, in a continuous loop.

This function leverages the `createMotion` function to achieve this effect.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `target` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MotionTarget`](../wiki/Home#motiontarget) \| readonly [`MotionTarget`](../wiki/Home#motiontarget)[]\> | The target elements to apply the marquee effect to. Can be a single MotionTarget or an array of MotionTargets. |
| `marqueeParams` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MarqueeParams`](../wiki/Home#marqueeparams)\> | Optional parameters for the marquee effect, including speed, scroll velocity, direction, whether to create a DOM, scroll trigger variables, and callbacks for update and creation events. |
| `motionParams` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MotionParams`](../wiki/Home#motionparams)\> | Optional parameters for the motion effect, including triggers and behavior settings. |

#### Returns

[`MotionDestroy`](../wiki/MotionDestroy)

A `destroy` function to manually stop and clean up the marquee effect.

#### Defined in

[lib/presets/marquee/marquee.ts:98](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/presets/marquee/marquee.ts#L98)

___

### createMotion

▸ **createMotion**(`effect`, `params?`): [`MotionDestroy`](../wiki/MotionDestroy)

Creates a motion effect with a managed lifecycle. This function initializes, runs, and cleans up the motion effect based on the provided parameters.
It can respond to various triggers such as window resize, element resize, and media query changes.

The motion effect can be enabled or disabled, and can be set to revert to its initial state upon destruction.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `effect` | [`MotionEffect`](../wiki/MotionEffect) | The motion effect to be created and managed. |
| `params` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MotionParams`](../wiki/Home#motionparams)\> | The parameters for the motion effect, including triggers and behavior settings. |

#### Returns

[`MotionDestroy`](../wiki/MotionDestroy)

A `destroy` function to manually stop and clean up the motion effect.

#### Defined in

[lib/utilities/motion/motion.ts:56](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/utilities/motion/motion.ts#L56)

___

### createParallax

▸ **createParallax**(`target`, `parallaxParams?`, `motionParams?`): [`MotionDestroy`](../wiki/MotionDestroy)

Creates a parallax scrolling effect on the target elements. The parallax effect involves moving the background content at a slower rate than the foreground content, creating an illusion of depth.

This function leverages the `createMotion` function to achieve this effect.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `target` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MotionTarget`](../wiki/Home#motiontarget) \| readonly [`MotionTarget`](../wiki/Home#motiontarget)[]\> | The target elements to apply the parallax effect to. Can be a single MotionTarget or an array of MotionTargets. |
| `parallaxParams` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`ParallaxParams`](../wiki/Home#parallaxparams)\> | Optional parameters for the parallax effect, including scroll trigger variables, speed, CSS unit for the parallax movement, and a custom updater function. |
| `motionParams` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MotionParams`](../wiki/Home#motionparams)\> | Optional parameters for the motion effect, including triggers and behavior settings. |

#### Returns

[`MotionDestroy`](../wiki/MotionDestroy)

A `destroy` function to manually stop and clean up the parallax effect.

#### Defined in

[lib/presets/parallax/parallax.ts:50](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/presets/parallax/parallax.ts#L50)

___

### createPhysicsBasedMotion

▸ **createPhysicsBasedMotion**(`speed?`, `damping?`, `response?`, `x0?`): `Readonly`<{ `update`: (`step`: `number`, `x`: `number`) => `number`  }\>

Function that implements physics based motion, using the Second Order Dynamics model.
Second Order Dynamics are a mathematical model that simulates the behavior of an object by considering forces, acceleration, velocity, and position.
It is used to create realistic animations by accurately representing the movement and forces acting on objects.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `speed` | `number` | `1` | Defines the shape of the motion (default 1) |
| `damping` | `number` | `1` | Defines how the motion settles over time (default 1) |
| `response` | `number` | `0` | Defines the acceleration of the motion (default 0) |
| `x0` | `number` | `0` | The initial value or starting point of the motion (default 0) |

#### Returns

`Readonly`<{ `update`: (`step`: `number`, `x`: `number`) => `number`  }\>

#### Defined in

[lib/utilities/secondOrderDynamics/secondOrderDynamics.ts:10](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L10)

___

### createTextClipReveal

▸ **createTextClipReveal**(`target`, `textClipRevealParams`, `motionParams?`): [`MotionDestroy`](../wiki/MotionDestroy)

Creates a text clip reveal animation effect on the target elements. The text clip reveal effect involves splitting the text into lines and revealing them with a sliding animation.

This function leverages the `createMotion` function to achieve this effect.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `target` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MotionTarget`](../wiki/Home#motiontarget) \| readonly [`MotionTarget`](../wiki/Home#motiontarget)[]\> | The target elements to apply the text clip reveal effect to. Can be a single MotionTarget or an array of MotionTargets. |
| `textClipRevealParams` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`TextClipRevealParams`](../wiki/Home#textcliprevealparams)\> | Optional parameters for the text clip reveal effect, including the SplitText GSAP plugin, split variables for child and parent elements, and tween variables for the from and to states of the animation. |
| `motionParams` | [`ValueOrGetter`](../wiki/Home#valueorgetter)<[`MotionParams`](../wiki/Home#motionparams)\> | Optional parameters for the motion effect, including triggers and behavior settings. |

#### Returns

[`MotionDestroy`](../wiki/MotionDestroy)

A `destroy` function to manually stop and clean up the text clip reveal effect.

#### Defined in

[lib/presets/textClipReveal/textClipReveal.ts:38](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/presets/textClipReveal/textClipReveal.ts#L38)

___

### getMousePosition

▸ **getMousePosition**(`...args`): `Object`

Provides a utility for interacting with various types mouse positions; client (window), page and screen.
Every type of mouse position also provides a normalized position between 0 and 1.

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [] |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `get client()` | [`NormalizedVec2`](../wiki/Home#normalizedvec2) |
| `get page()` | [`NormalizedVec2`](../wiki/Home#normalizedvec2) |
| `get screen()` | [`NormalizedVec2`](../wiki/Home#normalizedvec2) |

#### Defined in

node_modules/@mobily/ts-belt/dist/types/Function/index.d.ts:80

___

### mousePosition

▸ **mousePosition**(`...args`): `Object`

**`Deprecated`**

Deprecated; renamed to `getMousePosition`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [] |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `get client()` | [`NormalizedVec2`](../wiki/Home#normalizedvec2) |
| `get page()` | [`NormalizedVec2`](../wiki/Home#normalizedvec2) |
| `get screen()` | [`NormalizedVec2`](../wiki/Home#normalizedvec2) |

#### Defined in

node_modules/@mobily/ts-belt/dist/types/Function/index.d.ts:80

___

### physicsBasedMotion

▸ **physicsBasedMotion**(`speed?`, `damping?`, `response?`, `x0?`): `Readonly`<{ `update`: (`step`: `number`, `x`: `number`) => `number`  }\>

**`Deprecated`**

Deprecated; renamed to `createPhysicsBasedMotion`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `speed` | `number` | `1` |
| `damping` | `number` | `1` |
| `response` | `number` | `0` |
| `x0` | `number` | `0` |

#### Returns

`Readonly`<{ `update`: (`step`: `number`, `x`: `number`) => `number`  }\>

#### Defined in

[lib/utilities/secondOrderDynamics/secondOrderDynamics.ts:10](https://github.com/owowagency/gsap-motion/blob/62719a9/lib/utilities/secondOrderDynamics/secondOrderDynamics.ts#L10)
