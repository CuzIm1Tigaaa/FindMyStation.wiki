## An overview about all `commands`
### Here you can find any command of this plugin, including a description for parameters and a short description what this command is supposed to do. 
_**If anything is unclear please let me know!**_
***

### The default command is `/findmystation`. You can always replace it with `/fms`!

Note: Parameters in Brackets `[]` are optional, Parameters in Chevrons `<>` are required!
* [`/findmystation color [Color]`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-color-color)
* [`/findmystation animation`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-color-color)
  * [`/findmystation animation select [animation]`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-color-color)
  * [`/findmystation animation list`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-color-color)
  * [`/findmystation animation <toggle|enable|disable>`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-color-color)
* [`/findmystation reload`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#reload)

***

### /findmystation color [Color]
**Description:**<br/>This command lets you change the color of the highlighting

![current_color](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/2515c59b-0dbb-427b-ba34-b675893c781e)

Without an argument it will just tell you your current set color

![new_color](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/b950c206-a956-42e3-8c8a-5e21ed29094c)

#### Parameters: 
  - `[Color]` » the new color of the highlighting. Can be a hexadecimal code `#FFFFFF` or a minecraft color code `&f`

#### Aliases: 
  - `/fms color [Color]`

#### Permissions:
  - [`findmystation.command.color`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Permissions#)
---


### /findmystation rgb [enable|disable]
**Description:**<br/>This command lets you enable and disable the rgb mode. Without the parameter its toggling between the modes<br\>Requires the config value for RGB to be enabled

#### Parameters: 
  - `[enable|disable]` » whether rgb should be enabled or disabled

#### Aliases: 
  - `/fms rgb [enable|disable]`

#### Permissions:
  - [`findmystation.command.rgb`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Permissions#)
---
### /findmystation reload
**Description:**<br/>This command will reload the config.yml

![reload](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/051a1b60-fa34-4b25-8952-1933b08e3c9b)

#### Aliases: 
  - `/fms rl`

#### Permissions:
  - [`findmystation.command.reload`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Permissions#)

---