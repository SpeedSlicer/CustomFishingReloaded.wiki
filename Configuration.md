# Configuration
This page has extensive information on how to configure the different aspects of the plugin. All default files in the plugin come with thorough comments to help get you started configuring. This page will break down the sections of the config for more in-depth of what they do and help. Some text may have annotations you can click on for more info, others may have comments that you can also read. To just view default files view [here](https://docs.illuzionzstudios.com/spigot-plugins/custom-fishing/default-files).
## Main Config
The first file to look over is the main file ```config.yml```. This just contains basic options that apply throughout the plugin.
```YAML
settings:
    # The language file to use for the plugin
    # More language files (if available) can be found in the plugins locale folder.
    locale: en_US

fishing:
    # The chance of finding a custom reward while fishing
    # can be a decimal number.
    reward-chance: 100.0 # 
    # Amount of experience to give the player when they HAVEN'T found a custom reward.
    # "x to y" indicates a range between two numbers.
    # -1 indicates to not reward exp.
    exp-reward: 1 to 6 # 
    # The minimum amount of ticks to wait for a bite. This is before processing lure and other things
    # REQUIRES 1.16+
    min-wait-time: 100 # (3)
    # The maximum amount of ticks to wait for a bite. This is before processing lure and other things
    # REQUIRES 1.16+
    max-wait-time: 600 # (4)
```
## Reward Configuration
Each custom reward is defined in it's own unique file in the ```/rewards``` directory. This section will go over each section in the reward config.
#### Placeholders
The placeholders, formatted as {placeholder}, can be used anywhere in the config and will be replaced with the appropriate value.
{player}: The player's name
### Name
This is simply the name of this reward. It is used as an identifier to tell rewards apart, isn't used in the actual physical or virtual reward.
```YAML
name: "Demo Reward"
```
### Commands
A list of commands that will be executed by the CONSOLE when the player finds this reward. For example, you can use the placeholder ```{player}``` to use the player's name. If this list is empty or set to null it won't execute any commands. This means you can remove this option from the config and no commands will be loaded.
```YAML
commands:
  - "msg {player} demo"
```

