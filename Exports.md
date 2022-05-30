# dualsense-ts

## Table of contents

### Enumerations

- [Brightness](../wiki/Brightness)
- [CommandScopeA](../wiki/CommandScopeA)
- [CommandScopeB](../wiki/CommandScopeB)
- [InputId](../wiki/InputId)
- [LedOptions](../wiki/LedOptions)
- [PlayerID](../wiki/PlayerID)
- [PulseOptions](../wiki/PulseOptions)
- [TriggerMode](../wiki/TriggerMode)

### Classes

- [Accelerometer](../wiki/Accelerometer)
- [Analog](../wiki/Analog)
- [Axis](../wiki/Axis)
- [Dpad](../wiki/Dpad)
- [Dualsense](../wiki/Dualsense)
- [DualsenseHID](../wiki/DualsenseHID)
- [Gyroscope](../wiki/Gyroscope)
- [Input](../wiki/Input)
- [Momentary](../wiki/Momentary)
- [Motion](../wiki/Motion)
- [Mute](../wiki/Mute)
- [Touchpad](../wiki/Touchpad)
- [Trigger](../wiki/Trigger)
- [Unisense](../wiki/Unisense)

### Interfaces

- [AnalogParams](../wiki/AnalogParams)
- [DpadParams](../wiki/DpadParams)
- [DualSenseCommand](../wiki/DualSenseCommand)
- [DualsenseHIDState](../wiki/DualsenseHIDState)
- [DualsenseParams](../wiki/DualsenseParams)
- [InputParams](../wiki/InputParams)
- [UnisenseParams](../wiki/UnisenseParams)

### Type aliases

- [Degrees](../wiki/Exports#degrees)
- [Force](../wiki/Exports#force)
- [InputEvent](../wiki/Exports#inputevent)
- [Magnitude](../wiki/Exports#magnitude)
- [Radians](../wiki/Exports#radians)

### Functions

- [mapAxis](../wiki/Exports#mapaxis)
- [mapTrigger](../wiki/Exports#maptrigger)

## Type aliases

### Degrees

Ƭ **Degrees**: `number`

A numeric value between 0 and 360.

#### Defined in

[src/math.ts:9](https://github.com/nsfm/dualsense-ts/blob/913735c/src/math.ts#L9)

___

### Force

Ƭ **Force**: `number`

A numeric value between -1 and 1.

#### Defined in

[src/math.ts:19](https://github.com/nsfm/dualsense-ts/blob/913735c/src/math.ts#L19)

___

### InputEvent

Ƭ **InputEvent**: ``"change"`` \| ``"input"`` \| ``"press"`` \| ``"release"``

#### Defined in

[src/input.ts:42](https://github.com/nsfm/dualsense-ts/blob/913735c/src/input.ts#L42)

___

### Magnitude

Ƭ **Magnitude**: `number`

A numeric value between 0 and 1.

#### Defined in

[src/math.ts:14](https://github.com/nsfm/dualsense-ts/blob/913735c/src/math.ts#L14)

___

### Radians

Ƭ **Radians**: `number`

A numeric value between ±Math.PI.

#### Defined in

[src/math.ts:4](https://github.com/nsfm/dualsense-ts/blob/913735c/src/math.ts#L4)

## Functions

### mapAxis

▸ **mapAxis**(`value`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`number`

#### Defined in

[src/hid/dualsense_hid.ts:51](https://github.com/nsfm/dualsense-ts/blob/913735c/src/hid/dualsense_hid.ts#L51)

___

### mapTrigger

▸ **mapTrigger**(`value`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`number`

#### Defined in

[src/hid/dualsense_hid.ts:56](https://github.com/nsfm/dualsense-ts/blob/913735c/src/hid/dualsense_hid.ts#L56)
