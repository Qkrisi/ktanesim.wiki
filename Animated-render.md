# Animated render

To send a gif as rendered image, you have to:

**-Import `cairosvg` and [`wand.image.Image`](https://docs.wand-py.org/en/0.6.6/wand/image.html)**

```py
import cairosvg
from wand.image import Image
```

**-Override [`modules.Module.render`](https://github.com/Qkrisi/ktanesim/wiki/Modules#renderstrike)**

That can be done by creating a method called `render` with a parameter called `strike` in the module's class.

In this case, you don't have to create a `get_svg` method.

The `strike` parameter is `True` if the module has struck, otherwise `False`.

In this method:

**-Create an [Image](https://docs.wand-py.org/en/0.6.6/wand/image.html) object**

**-Add the frames to it using [`modules.Module.gif_append`](https://github.com/Qkrisi/ktanesim/wiki/Modules#gif_appendim-blob-delay)**

**-Return the rendered image using [`modules.Module.gif_output`](https://github.com/Qkrisi/ktanesim/wiki/Modules#gif_outputim)**

```py
def get_image(self, led):
    svg = (
        f'<svg viewBox="0 0 348 348" fill="#fff" stroke-linecap="butt" stroke-linejoin="round" stroke-miterlimit="10">'
        f'<circle fill="{led}" stroke="#000" cx="298" cy="40.5" r="15" stroke-width="2"/>'
        f'</svg>')
    return cairosvg.svg2png(svg.encode())

def render(self, strike):
    with Image() as im:
        def add_frame(color):
            modules.gif_append(im, self.get_image(color), 300)

        add_frame("#f00" if strike else "#0f0")
        add_frame("#fff")

        return modules.gif_output(im)
```