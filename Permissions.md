## This is the page for the `Permissions` 
### Here you can find all permission-nodes of this plugin, including a description for parameters and a short description what this permission allows a player to do 
_**If anything is unclear please let me know!**_
***

#### `findmystation.*`
**Description:**<br/>This permission grants access to **all** permissions of this plugin

**Children:**
  - [`findmystation.animations.*`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Permissions#findmystationanimations)
  - [`findmystation.commands.*`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Permissions#findmystationcommands)
  - [`findmystation.utils.*`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Permissions#findmystationutils)

---

#### `findmystation.animations.*`
**Description:**<br/>This permission grants access to **all** animations configured in the [`animations.yml`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/animations.yml) file

If you only want specific animations to be used, please use the permission `findmystation.animations.<animation>` where \<animation> is the name of the section in the [`animations.yml`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/animations.yml) file

**Children:**
- `findmystation.utils.animations`
  - Allows a player to use animated highlighting. This must also be enabled in the [`config.yml`]

---

#### `findmystation.commands.*`
**Description:**<br/>This permission grants access to **all** bypass permissions of this plugin

**Children:**
- `findmystation.commands.animation.*`
  - Allows a player to use the entire [`/findmystation animation`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-animation) command
  <br/>**Children:**
    - `findmystation.commands.animation`
      - Allows a player to use the [`/findmystation animation <enable|disable|toggle>`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-animation-enabledisabletoggle) command
    - `findmystation.commands.listanimation`
      - Allows a player to use the [`/findmystation animation list`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-animation-list) command
    - `findmystation.commands.selectanimation`
      - Allows a player to use the [`/findmystation animation select`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-animation-select-) command
- `findmystation.commands.color`
  - Allows a player to use the [`/findmystation color`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-color-color) command
- `findmystation.commands.reload`
  - Allows a player to use the [`/findmystation reload`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-reload) command

---

#### `findmystation.utils.*`
**Description:**<br/>This permission grants access to **all** bypass permissions of this plugin

**Children:**
- `findmystation.utils.animations`
  - Allows a player to use animated highlighting. This must also be enabled in the [`config.yml`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/config.yml)
- `findmystation.utils.useplugin`
  - Allows a player to use highlighting
  - This is set to true by default!