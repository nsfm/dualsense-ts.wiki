# Interface: DualsenseParams

Optional configuration for a controller and all nested inputs.

## Hierarchy

- [`InputParams`](../wiki/InputParams)

  ↳ **`DualsenseParams`**

## Table of contents

### Properties

- [circle](../wiki/DualsenseParams#circle)
- [create](../wiki/DualsenseParams#create)
- [cross](../wiki/DualsenseParams#cross)
- [dpad](../wiki/DualsenseParams#dpad)
- [hid](../wiki/DualsenseParams#hid)
- [icon](../wiki/DualsenseParams#icon)
- [left](../wiki/DualsenseParams#left)
- [mute](../wiki/DualsenseParams#mute)
- [name](../wiki/DualsenseParams#name)
- [options](../wiki/DualsenseParams#options)
- [parent](../wiki/DualsenseParams#parent)
- [ps](../wiki/DualsenseParams#ps)
- [right](../wiki/DualsenseParams#right)
- [square](../wiki/DualsenseParams#square)
- [threshold](../wiki/DualsenseParams#threshold)
- [touchpad](../wiki/DualsenseParams#touchpad)
- [triangle](../wiki/DualsenseParams#triangle)

## Properties

### circle

• `Optional` **circle**: [`InputParams`](../wiki/InputParams)

Override settings for the circle button.

#### Defined in

[src/dualsense.ts:48](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L48)

___

### create

• `Optional` **create**: [`InputParams`](../wiki/InputParams)

Override settings for the create button.

#### Defined in

[src/dualsense.ts:40](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L40)

___

### cross

• `Optional` **cross**: [`InputParams`](../wiki/InputParams)

Override settings for the cross button.

#### Defined in

[src/dualsense.ts:52](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L52)

___

### dpad

• `Optional` **dpad**: [`DpadParams`](../wiki/DpadParams)

Override settings for the dpad/hat.

#### Defined in

[src/dualsense.ts:60](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L60)

___

### hid

• `Optional` **hid**: ``null`` \| [`DualsenseHID`](../wiki/DualsenseHID)

Override the DualsenseHID module for debugging purposes.
When null, the controller will receive no input.

Omit this option to achieve the default behavior.

#### Defined in

[src/dualsense.ts:23](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L23)

___

### icon

• `Optional` **icon**: `string`

#### Inherited from

[InputParams](../wiki/InputParams).[icon](../wiki/InputParams#icon)

#### Defined in

[src/input.ts:6](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L6)

___

### left

• `Optional` **left**: [`UnisenseParams`](../wiki/UnisenseParams)

Override settings for inputs on the left half of the controller.

#### Defined in

[src/dualsense.ts:64](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L64)

___

### mute

• `Optional` **mute**: [`InputParams`](../wiki/InputParams)

Override settings for the mute button.

#### Defined in

[src/dualsense.ts:32](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L32)

___

### name

• `Optional` **name**: `string`

#### Inherited from

[InputParams](../wiki/InputParams).[name](../wiki/InputParams#name)

#### Defined in

[src/input.ts:5](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L5)

___

### options

• `Optional` **options**: [`InputParams`](../wiki/InputParams)

Override settings for the options button.

#### Defined in

[src/dualsense.ts:36](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L36)

___

### parent

• `Optional` **parent**: [`Input`](../wiki/Input)<`unknown`\>

#### Inherited from

[InputParams](../wiki/InputParams).[parent](../wiki/InputParams#parent)

#### Defined in

[src/input.ts:8](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L8)

___

### ps

• `Optional` **ps**: [`InputParams`](../wiki/InputParams)

Override settings for the PS home button.

#### Defined in

[src/dualsense.ts:28](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L28)

___

### right

• `Optional` **right**: [`UnisenseParams`](../wiki/UnisenseParams)

Override settings for inputs on the right half of the controller.

#### Defined in

[src/dualsense.ts:68](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L68)

___

### square

• `Optional` **square**: [`InputParams`](../wiki/InputParams)

Override settings for the square button.

#### Defined in

[src/dualsense.ts:56](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L56)

___

### threshold

• `Optional` **threshold**: `number`

#### Inherited from

[InputParams](../wiki/InputParams).[threshold](../wiki/InputParams#threshold)

#### Defined in

[src/input.ts:7](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L7)

___

### touchpad

• `Optional` **touchpad**: [`InputParams`](../wiki/InputParams)

Override settings for the touchpad.

#### Defined in

[src/dualsense.ts:72](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L72)

___

### triangle

• `Optional` **triangle**: [`InputParams`](../wiki/InputParams)

Override settings for the triangle button.

#### Defined in

[src/dualsense.ts:44](https://github.com/nsfm/dualsense-ts/blob/913735c/src/dualsense.ts#L44)
