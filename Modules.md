# Modules

## `modules.noparts(func)`

Decorator making the command method not require arguments.

## `modules.check_solve_cmd(func)`

Decorator for command methods to not run if the module is solved or claimed by someone else.

## `gif_append(im, blob, delay)`

Adds a frame to an [Image](https://docs.wand-py.org/en/0.6.6/wand/image.html)

| Argument | Value |
| - | - |
| im | [Image](https://docs.wand-py.org/en/0.6.6/wand/image.html) object to add the frame to |
| blob | png bytes of the frame (Use `cairosvg.svg2png(encoded_svg)`) to get them |
| delay | Lenght of delay in ticks (~1/100 of a second) |

## `gif_output(im)`

Render the gif.

**Return value**: tuple(<rendered image (binary string)>, filename)

| Argument | Value |
| - | - |
| im | [Image](https://docs.wand-py.org/en/0.6.6/wand/image.html) object to render |

****

# `modules.Module`

Represents a module.

| Property name | Value |
| - | - |
| bomb | The [bomb](https://github.com/Qkrisi/ktanesim/wiki/Bomb) the module is on |
| ident | The ID of the module |
| solved | Boolean value indicating whether the module is solved or not |

The following methods are instance methods of `modules.Module` (can be used in child classes (eg. a module))

## `usage(author)`

(Coroutine) Sends the module's usage info to Discord (Await it when an unknown command is given)

| Arugment | Value |
| - | - |
| author | Author of the command |

## `handle_solve(author)`

(Coroutine) Await it to solve the module

| Argument | Value |
| - | - |
| author | Author of the command that solved the module |

## `handle_strike(author)`

(Coroutine) Await it to make the module strike

| Argument | Value |
| - | - |
| author | Author of the command that made the module strike |

## `handle_unsubmittable(author)`

(Coroutine) Await it when an unsubmittable input is given (for example, a word that isn't on the module on Password)

| Argument | Value |
| - | - |
| author | Author of the command |

## `handle_next_stage(author)`

(Coroutine) Await it when a module advances to the next stage. An image of the module will get sent to the Discord channel

| Argument | Value |
| - | - |
| author | Author of the command |

## `log(msg)`

Log a message

| Argument | Value |
| - | - |
| msg | Message to log |

## `get_log()`

Returns the full module log.

## `get_manual()`

Returns the manual URL of the module.

## `get_help()`

Returns the formatted help message of the module.

## `render(strike)`

Renders the module and returns the bytes of the image (Override it for animated modules)

| Argument | Value |
| - | - |
| strike | Boolean value indicating whether the module struck by the command |