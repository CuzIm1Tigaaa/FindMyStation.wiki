## An overview about the files in the folder `server\plugins\FindMyStation\lang`
_**If anything is unclear please let me know!**_
***

The plugins comes with two language files, which are located in `server\plugins\FindMyStation\lang`. The files will be generated on startup, if they are not present in this folder.

English is the default language, german is also supported. To change the used language file, you have to edit it in the [`config.yml`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/config.yml) under `language`

To add a new language, simply copy one of the existing files and change the values inside the `''`.  
All messages should be easy to identify. After a change, simply reload the plugin with [`/findmystation reload`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-reload).

The following block shows the default

```yml
Messages:
  Interact:
    NoJob: '&cThis villager has no job'
    NoStation: '&cThis villager has no working station'
  Commands:
    NoPermission: '&cYou do not have permission to do that!'
    Color:
      CurrentColor: '&7Working stations are currently highlighted in %COLOR%'
      InvalidColor: '&e%COLOR% &cis not a valid color!'
      NewColor: '&7Working stations will now be highlighted in %COLOR%'
    Animation:
      CurrentAnimation: '&7Working stations are currently highlighted with animation
        &b%ANIMATION%'
      AnimationsNotActive: '&cAnimations are currently deactivated by you! &7» &c/fms
        animation enable'
      InvalidAnimation: '&e%ANIMATION% &cis not a valid animation!'
      NewAnimation: '&7Working stations will now be highlighted with animation &b%ANIMATION%'
      NoAnimations: '&cThere is no animation that you can select!'
      AnimationList: '&7List of available Animations:'
      ClickList: '&7Click here to select this animation'
      EnableAnimations: '&7Working stations are &anow &7highlighted with an animation!'
      DisableAnimations: '&7Working stations are &cno longer &7highlighted with an
        animation!'
    Reload: '&7The plugins configurations have been reloaded &8[&b%DURATION%ms&8]'

```
