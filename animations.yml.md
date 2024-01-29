## An overview about the file `animations.yml`
_**If anything is unclear please let me know!**_
***

The following block shows the default animations.yml. It will be generated, if the file is not existing.  
The file generates with an defautl animation, where every section is commented

After a change, simply reload the plugin with [`/findmystation reload`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-reload).

```yml
# The following entry is just an example and can safely be deleted ;)
RGB:
  # This determines, how fast the colors will switch
  # The value indicates the ticks (1 tick = 50ms)
  # before the next color will be selected
  interval: 2
  # This determines, if players need the permission "findmystation.animation.<name>" to use it.
  # Please notice, if this is set to true, a player also needs the permission "findmystation.utils.animations"
  # This section is not needed, if the animation should be used without permission
  requirePermission: true
  # This is a list of colors in a sequence
  # Colors can be written as hexadecimal values (as '#FFFFFF'),
  # Minecraft color codes (as '&c') or rgb values (r:g:b, each between 0 and 255)
  colors:
  - '#FF0000'
  - 255:127:0
  - 255:255:0
  - 127:255:0
  - '#00FF00'
  - 0:255:127
  - 0:255:255
  - 0:127:255
  - '#0000FF'
  - 127:0:255
  - 255:0:255
  - 255:0:127
```

Quick guide:

- RGB
  - RGB would be the name of the animation. The name is listed with this name, when executing [`/findmystation animation list`]() and can be selected with this name using [`/findmystation animation select <name>`]()

- interval: 2
  - The interval determines, how long a single color of the list will be shown, before switching to the next one. The value indicates the minecraft ticks, so 1 = 50ms, 2 = 100ms, etc.
  - Please note, that the interval should not be too high, because the animation will also only be shown with the duration configured in [`config.yml`]()

- requirePermission
  - This determines, if a player needs the permission [`findmystation.animations.<name>`]() to use this animation
  - if this section is missing OR it is set to false, no permission is required for the animation

- colors
  - A list of colors, either as hexadecimal (e.g. #FFFFFF for white), minecraft color code (e.g. &a for green) or RGB value, displayed as RRR:GGG:BBB (e.g. 255:0:0 for red)