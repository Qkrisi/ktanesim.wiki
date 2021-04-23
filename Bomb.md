# Bomb

## `bomb.Bomb`

Represents a bomb.

| Property name | Value |
| - | - |
| strike_count | Number of strikes issued |
| serial_number | The serial number on the bomb |
| module_count | Number of modules on the bomb |

The following methods are instance methods of `bomb.Bomb`

## `get_module_names()`

**Return value**: A list of all module names on the bomb.

## `get_solved_module_names()`

**Return value**: A list of all solved module names on the bomb.

## `get_solved_count()`

**Return value**: The number of solved modules on the bomb

## `get_widgets(type_)`

**Return value**: A list of all widgets of the specified type

| Argument | Value |
| - | - |
| type_ | A [widget type](https://github.com/Qkrisi/ktanesim/wiki/Edgework) (for ex. `edgework.BatteryWidget`). Should not be an enum type! |

## `get_battery_count(filter = edgework.BatteryType.Any)`

**Return value**: The number of batteries with the specified filter (Any, if not specified)

| Argument | Value |
| - | - |
| filter | [BatteryType](https://github.com/Qkrisi/ktanesim/wiki/Edgework#edgeworkbatterytype) value representing the type of the searched batteries (Any by default) |

## `get_holder_count()`

**Return value**: The number of battery holders

## `get_indicators()`

**Return value**: A list of [IndicatorWidget](https://github.com/Qkrisi/ktanesim/wiki/Edgework#edgeworkbatterytype) objects representing all the indicators on the bomb

## `get_lit_indicators()`

**Return value**: A list of lit [IndicatorWidgets](https://github.com/Qkrisi/ktanesim/wiki/Edgework#edgeworkbatterytype)

## `get_unlit_indicators()`

**Return value**: A list of unlit [IndicatorWidgets](https://github.com/Qkrisi/ktanesim/wiki/Edgework#edgeworkbatterytype)

## `get_indicator(code)`

| Return value | Description |
| - | - |
| `None` | Indicator isn't present |
| `True` | Indicator is lit |
| `False` | Indicator is unlit |

| Argument | Value |
| - | - |
| code | [Indicator](https://github.com/Qkrisi/ktanesim/wiki/Edgework#edgeworkindicator) to search for |

## `get_port_plates()`

**Return value**: A list of all [port plates](https://github.com/Qkrisi/ktanesim/wiki/Edgework#edgeworkindicator) on the bomb

## `get_plate_count()`

**Return value**: The number of port plates on the bomb

## `get_ports()`

**Return value**: A list of port names that are present on the bomb

## `port_count(port_type = None)`

**Return value**: Number of ports that are the given port type on the bomb

| Argument | Value |
| - | - |
| port_type | `None` or a [PortType](https://github.com/Qkrisi/ktanesim/wiki/Edgework#edgeworkporttype) value to search for. If `None`, all port types will be included. (`None` by default)|

## `has_port(port_type)`

**Return value**: `True` if a port of the given type is present, otherwise `False`

| Argument | Value |
| - | - |
| port_type | [PortType](https://github.com/Qkrisi/ktanesim/wiki/Edgework#edgeworkporttype) value to search for |

## `has_vowel()`

**Return value**: `True` if the serial number contains a vowel (AEIOU), otherwise `False`

## `get_time()`

**Return value**: Number of seconds passed since the start of the bomb

## `get_time_formatted()`

**Return value**: Time passed since the start of the bomb (H:MM:SS)