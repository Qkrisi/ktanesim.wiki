# Edgework

## `edgework.BatteryType`

An enumeration holding the types of batteries used for [filtering](https://github.com/Qkrisi/ktanesim/wiki/Bomb#get_battery_countfilter--edgeworkbatterytypeany).

Enum values: `Any`, `D`, `AA`

## `edgework.BatteryWidget`

Represents a battery holder.

| Attribute | Value |
| - | - |
| battery_count | 1 if the it's a D battery, 2 if AA |

## `edgework.Indicator`

An enumeration holding all the indicator labels.

Enum values: `SND`, `CLR`, `CAR`, `IND`, `FRQ`, `SIG`, `NSA`, `MSA`, `TRN`, `BOB`, `FRK`

## `edgework.IndicatorWidget`

Represents an indicator.

| Attribute | Value |
| - | - |
| code | [Indicator](https://github.com/Qkrisi/ktanesim/wiki/Edgework#edgeworkindicator) instance representing the code of this indicator |
| lit | `True` if the indicator is lit, `False` if unlit |

## `edgework.PortType`

An enumeration holding all the port types.

Enum values: `Serial`, `Parallel`, `DVI`, `PS2`, `RJ45`, `StereoRCA`

## `edgework.PortPlateWidget`

Represents a port plate.

| Attribute | Value |
| - | - |
| ports | List of [Port Types](https://github.com/Qkrisi/ktanesim/wiki/Edgework#edgeworkporttype) representing the present ports on the plate|