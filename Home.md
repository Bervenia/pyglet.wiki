![logo_large.png](https://bitbucket.org/repo/aejyXX/images/3385888514-logo_large.png)

**Pyglet:** a cross-platform windowing and multimedia library for Python.

[Home](Home) | [Read the Docs](https://pyglet.readthedocs.io/en/latest/) | [Roadmap](Roadmap) | [Contribute](Contribute) | [Discord](https://discord.gg/QXyegWe)

## First Steps:

Getting started with a new library or framework can be daunting, so for those of you new to *Pyglet* we'll start by creating a simple window with text. The complete code for this and many other *Pyglet* examples can be found [here](https://github.com/pyglet/pyglet/tree/master/examples).

To start off with Pyglet installed, import the *Pyglet* package:
```python
import pyglet
```
With *Pyglet* imported, we can create a **Window** instance using its default constructor:
```python
window = pyglet.window.Window()
```
Next we can create a **Label** to display text. Keyword arguments can be used to set the font, position and anchorage of the label:
```python
label = pyglet.text.Label('Hello, world',
                          font_name='Times New Roman',
                          font_size=36,
                          x=window.width//2, y=window.height//2,
                          anchor_x='center', anchor_y='center')
```
In order for the text to be drawn to the window we'll need to create **on_draw()** event handler. Pyglet provides several ways to attach event handlers to objects; a simple way is to use a decorator:
```python
@window.event
def on_draw():
    window.clear()
    label.draw()
```
Within the on_draw() handler the window is cleared to the default background color (black), and the label is drawn.

Finally, to run this on start up call:
```python
pyglet.app.run()
```
This will enter Pyglet’s default event loop, and let *Pyglet* respond to application events such as the mouse and keyboard. Your event handlers will now be called as required, and the run() method will return only when all application windows have been closed.

If you are coming from another library or just starting out, *Pyglet* offers a powerful library for developing games and other visually-rich applications on Windows, Mac OS X and Linux.


## Contact:

*Pyglet* is developed by many individual volunteers, and there is no central point of contact. If you have a question about developing with *Pyglet*, or you wish to contribute, please join the [mailing list](http://groups.google.com/group/pyglet-users) or the [Discord channel](https://discord.gg/QXyegWe), and [download](Download) the SDK today!

For legal issues, please contact [Alex Holkner](mailto:Alex.Holkner@gmail.com).