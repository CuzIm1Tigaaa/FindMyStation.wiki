## An overview about all `Commands`
### Here you can find any command of this plugin, including a description for parameters and a short description what this command is supposed to do. 
_**If anything is unclear please let me know!**_
***

### The default command is `/findmystation`. You can always replace it with `/fms`!

Note: Parameters in Brackets `[]` are optional, Parameters in Chevrons `<>` are required!
* [`/findmystation color [Color]`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-color-color)
* [`/findmystation animation`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands/_edit#findmystation-animation)
  * [`/findmystation animation list`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands/_edit#findmystation-animation-list)
  * [`/findmystation animation select <animation>`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands/_edit#findmystation-animation-select-)
  * [`/findmystation animation <toggle|enable|disable>`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands/_edit#findmystation-animation-enabledisabletoggle)
* [`/findmystation reload`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-reload)

***

### /findmystation color [Color]
**Description:**
<br/>This command lets you change the color of the highlighting

![current_color](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/2515c59b-0dbb-427b-ba34-b675893c781e)

Without an argument it will just tell you your current set color

![new_color](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/b950c206-a956-42e3-8c8a-5e21ed29094c)

#### Parameters: 
  - `[Color]` » the new color of the highlighting. Can be a hexadecimal code `#FFFFFF` or a minecraft color code `&f`

#### Aliases: 
  - `/fms color [Color]`

#### Permissions:
  - [`findmystation.commands.color`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Permissions#)
---

### /findmystation animation [SubCommand]
**Description:**
<br/>This command will tell you which animation you have currently selected

![current_animation](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/8f30d047-f13e-40fd-acc6-5040a723587f)

The sub commands are listed below this section!

#### Aliases: 
  - `/fms animation [SubCommand]`

#### Permissions:
  - [`findmystation.commands.animation`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Permissions#)

***

### /findmystation animation list
**_SubCommand of `/findmystation animation`_**
<br/>**Description:**
<br/>This command will list you all available animations. Available means that either no permission is required or all required permissions are granted

![animation_list](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/10cf55a8-579e-470b-9045-ec30b323dafd)

You can also click on the yellow names, to automatically select an animation

![animation_list_click](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/d832f1bd-e9db-4b0f-9217-541604c114d2)

#### Permissions:
  - [`findmystation.commands.listanimation`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Permissions#)

***

### /findmystation animation select <animation>
**_SubCommand of `/findmystation animation`_**
<br/>**Description:**
<br/>This command will change the animation you have selected

![new_animation](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/70d73abe-ae1e-42ab-bba3-915d0ed6dacf)

#### Permissions:
  - [`findmystation.commands.selectanimation`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Permissions#)

***

### /findmystation animation <enable|disable|toggle>
**_SubCommand of `/findmystation animation`_**
<br/>**Description:**
<br/>This command will enable/disable or toggle if animations are enabled for yourself

![animation_disable](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/8e9a5e49-72aa-4c60-b2fa-1b0d48aa571f)

![animation_enable](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/046ca6c9-d13f-4dca-b7c5-df5e9285175a)

---

### /findmystation reload
**Description:**<br/>This command will reload the config.yml

![reload](https://github.com/CuzIm1Tigaaa/FindMyStation/assets/59174057/051a1b60-fa34-4b25-8952-1933b08e3c9b)

#### Aliases: 
  - `/fms rl`

#### Permissions:
  - [`findmystation.commands.reload`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Permissions#)
