![logo_large.png](https://bitbucket.org/repo/aejyXX/images/3385888514-logo_large.png)

**Pyglet:** a cross-platform windowing and multimedia library for Python.

[Home](Home) | [Read the Docs](https://pyglet.readthedocs.io/en/latest/) | [Roadmap](Roadmap) | [Contribute](Contribute) | [Discord](https://discord.gg/QXyegWe)

*Pyglet* is developed and maintained by many individual volunteers and gladly accepts any others who wish to join. If you wish to contribute take a look at some ideas below and be sure to join us over on [Discord](https://discord.gg/QXyegWe) to get in contact with other devs and stay up to date. 


# Contributing Ideas:

This page lists things that would be nice to work on, but are not considered critical. If you want to get involved with pyglet, you can use this list for ideas. 
**Improve the documentation.**

The documentation can always use improvements, and is a good place to start for new contributors.

**Allow passing loaded Font instance to text objects.**

Currently all text objects require you to supply the name of the font. However if you have loaded a custom font, it seems more logical to be able to pass the font object instead.

**Enhance the ImageGrid & TextureGrid to allow setting image anchors**

Currently, you must manually iterate over all of the resultant image slices and set their anchors. An idea would be to allow passing these x/y anchor values into the ImageGrid on creation.

**Add support for Animated mouse cursors**

The `pyglet.window.ImageMouseCursor` exists for setting a custom image as a cursor. A similar `AnimatedMouseCursor` could be created allowing animated cursors.

# Issue Tracker

You can use the [issue tracker](https://github.com/pyglet/pyglet/issues) to report any bug or compatibility issue.

We prefer the tracker to address discussions on specific bugs, and address broader topics of Pyglet in the mailing list. Quick questions may be better on Discord. 

# Contributing to the Source

If you want to contribute to Pyglet, we suggest the following:

* Fork the [official repository](https://github.com/pyglet/pyglet/fork).
* Apply your changes to your fork.
* Submit a [pull request](https://github.com/pyglet/pyglet/pulls) describing the changes you have made.
* Alternatively you can create a patch and submit it to the issue tracker.

# Contributing to the Documentation

When asking to have your changes pulled into master, check that you have addressed its respective documentation, both within the code docstrings and the programming guide (if applicable). It is very important to all of us that the documentation matches the latest code and vice-versa.

Consequently, an error in the documentation, either because it is hard to understand or because it doesn't match the code, is a bug that deserves to be reported on a ticket.

A good way to start contributing to a component of pyglet is by its documentation. When studying the code you are going to work with, also read the associated docs. If you don't understand the code with the help of the docs, it is a sign that the docs should be improved.

# Contact

*Pyglet* is developed by many individual volunteers, and there is no central point of contact. If you have a question about developing with *Pyglet*, or you wish to contribute, please join the [mailing list](http://groups.google.com/group/pyglet-users) or the [Discord channel](https://discord.gg/QXyegWe).

For legal issues, please contact [Alex Holkner](mailto:Alex.Holkner@gmail.com).