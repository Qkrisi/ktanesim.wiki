# Creating modules

To create a new module, create a new file `name.py` in the `modules` directory where `name` is the name of the module (use underscores instead of spaces)

To find more about and their methods, take a look at the [API Reference](https://github.com/Qkrisi/ktanesim/wiki/API-Reference).

Inside the file, import the `modules` module:
```py
import modules
```

Create a class with the name of the module deriving from `modules.Module`:

```py
class ModuleName(modules.Module):pass
```

If the module needs some kind of initialization (eg. setting variables, states, etc.), create an object constructor with `bomb` and `ident` parameters and call the `modules.Module` constructor with said parameters first:

```py
def __init__(self, bomb, ident):
    super().__init__(bomb, ident)
    #Your code here
```

`bomb` is an istance of [`bomb.Bomb`](https://github.com/Qkrisi/ktanesim/wiki/Bomb#bombbomb) and `ident` is the ID of the module

Add the following fields to the class (not as instance fields):
| Name | Value |
| - | - |
| identifiers | list of names to identify the module as (usually only consists of the module's name in lowercase) |
| display_name | Name of the module (with spaces) |
| manual_name | Name of the manual/module on the [Repository of Manual Pages](https://ktane.timwi.de/) (without extension) |
| help_text | Command guide of the module. Use the `cmd` interpolation as prefix+ID (Example: `help_text = 'Use "{cmd} press" to press the button.'`)
| module_score | Score of the module on a successful solve |
| COMMANDS | A dictionary of commands. The key is a command keyword (like `"press"`), the value is the method to call (More on that later)|

Optional fields:
| Name | Value |
| - | - |
| vanilla | `True`/`False` - If True, the module will be displayed as a vanilla, otherwise as a modded module (defaults to `False` if not added)

Next, create a `get_svg` method. (Unless, you're working on a module with animations, in which case, see the [Animated render](https://github.com/Qkrisi/ktanesim/wiki/Animated-render) page instead.) This method will be called when the player runs the `view` command on the module. The returned value should be an SVG string that will be rendered and sent to the Discord channel

This method is an instance method (with a `self` parameter), other than that, it should also have a `led` parameter, which is the color of the status light of the module (indicates whether the module is solved or not). There should be a circle on the SVG filled with said color. (Usually in the top-right corner)

```py
def get_svg(self, led):
    return (f'<svg viewBox="0 0 348 348" fill="#fff" stroke-linecap="butt" stroke-linejoin="round" stroke-miterlimit="10" xmlns:xlink="http://www.w3.org/1999/xlink">'
            f'<path stroke="#000" stroke-width="2" d="M5 5h338v338h-338z"/>'
            f'<path stroke="#000" d="M38 96h100v100h-100zM144 96h100v100h-100zM38 202h100v100h-100zM144 202h100v100h-100z"/>'
            f'<circle fill="{led}" stroke="#000" cx="298" cy="40.5" r="15" stroke-width="2"/>'
            f'</svg>')
```

Next, add a command.

To do that, create an asynchronous instance method with a name of your choice, parameters are `author` and `parts`.

Add the `modules.check_solve_cmd` decorator to this method to ensure that it won't be called if it's already solved or claimed by someone else.

```py
#"press n" will press the button n times
@modules.check_solve_cmd
async def press_cmd(self, author, parts):
    if not parts or not parts[0].isdigit():
        return await self.usage(author) #Send invalid command message
    for i in range(int(parts[0])):
        self.log("Button pressed")
        #Instructions when pressed
```

| Parameter name | Value |
| - | - |
| author | The user who invoked the command. Will be passed to methods like [`handle_solve`](https://github.com/Qkrisi/ktanesim/wiki/Modules#handle_solveauthor), [`usage`](https://github.com/Qkrisi/ktanesim/wiki/Modules#usageauthor), etc. |
| parts | List of arguments of the command. For example, if the keyword (in `COMMANDS`) is "press", and "press 5" is ran, `parts` will be `["5"]`

If there are no arguments to the command, you can add the `modules.noparts` decorator to the method, and make it only have an `author` parameter

```py
@modules.check_solve_cmd
@modules.noparts
async def hold_cmd(self, author):
    self.log("Button held")
    #Instructions when held
```

To solve the module, use [`await self.handle_solve(author)`](https://github.com/Qkrisi/ktanesim/wiki/Modules#handle_solveauthor); to strike, use [`await self.handle_strike(author)`](https://github.com/Qkrisi/ktanesim/wiki/Modules#handle_strikeauthor).

You can use Python's [random](https://docs.python.org/3/library/random.html) library for randomization.

So a typical file looks like this:
```py
import modules

class ModuleName(modules.Module):
    identifiers = ["modulename"]
    display_name = "Module Name"
    manual_name = "Module Name"
    help_text = "Use `{cmd} press n` to press the button n times; use `{cmd} hold` to hold the button."
    module_score = 1

    def __init__(self, bomb, ident):
        super().__init__(bomb, ident)
        #Your code here

    def get_svg(self, led):
        return (f'<svg viewBox="0 0 348 348" fill="#fff" stroke-linecap="butt" stroke-linejoin="round" stroke-miterlimit="10" xmlns:xlink="http://www.w3.org/1999/xlink">'
                f'<path stroke="#000" stroke-width="2" d="M5 5h338v338h-338z"/>'
                f'<path stroke="#000" d="M38 96h100v100h-100zM144 96h100v100h-100zM38 202h100v100h-100zM144 202h100v100h-100z"/>'
                f'<circle fill="{led}" stroke="#000" cx="298" cy="40.5" r="15" stroke-width="2"/>'
                f'</svg>')

    @modules.check_solve_cmd
    async def press_cmd(self, author, parts):
        if not parts or not parts[0].isdigit():
            return await self.usage(author) #Send invalid command message
        for i in range(int(parts[0])):
            self.log("Button pressed")
            #Instructions when pressed

    @modules.check_solve_cmd
    @modules.noparts
    async def hold_cmd(self, author):
        self.log("Button held")
        #Instructions when held

    COMMANDS = {
        "press": press_cmd
        "hold": hold_cmd
    }
```

And that's it, you're done :D