## An overview about the file `config.yml`
_**If anything is unclear please let me know!**_
***

The following block shows the default config.yml. It will be generated, if the file is not existing.  
Every section has its very own description above.

After a change, simply reload the plugin with [`/findmystation reload`](https://github.com/CuzIm1Tigaaa/FindMyStation/wiki/Commands#findmystation-reload).

```yml
# This is the configuration file of the plugin. Everything should be self-explanatory
# If there is anything unclear, first take a look into the GitHub wiki:
# https://github.com/CuzIm1Tigaaa/FindMyStation/wiki

Settings:
  
  # Specify which language file should be used by the plugin
  # You can also add new languages! :)
  Language: en_US
  
  # This determines how long the working station will be highlighted
  # This value indicates the seconds
  Duration: 5
  
  # This allows players to select a different villager
  # while another working station is still highlighted
  OverrideHighlight: true
  
  # this is the default color of the highlighting for every player as a hexadecimal color code
  # Players with the permission "findmystation.commands.color" can change the color for themselves
  DefaultColor: '#FFFFFF'
  
  # If this is set to true, the highlighting will animated. The animations can be configured (view colors.yml)
  # A player also needs the permission "findmystation.animations.<name>" and "findmystation.utils.animations"
  # or just "findmystation.animations.*" for this to have an effect
  Animations: false

```

Quick guide:

- Language: Defines, which language file should be used
  - You can create own language files, these have to be located in the folder `server\plugins\FindMyStation\lang`

- Duration: The value indicates the duration in seconds, how long a working station will be highlighted
  - 5 seconds is the default value

- OverrideHighlight
  - If this is set to true, a new working station can be highlighted directly after a working station has been highlighted.
  - This means, that if this is set to false, a player has to wait the configured Duration before he can select another villager/working station 

- DefaultColor
  - The default color is a hexadecimal color code, that determines in which color a working station will be highlighted by default (if no animations are enabled/players did not changed the color with the command)

- Animations
  - Default to false, determines if animations can be used