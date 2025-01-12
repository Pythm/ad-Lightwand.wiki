[Adaptive Lighting ](https://github.com/basnijholt/adaptive-lighting/tree/main) custom component to control brightness and color temp with support to set the maximum and  minimum brightness from automation, motion and modes.

## Configure Adaptive Lighting
There is no need to configure Adaptive Lighting with 'detect_non_ha_changes' or 'take_over_control' when you set it up, if you only use Lightwand and Adaptive Lighting as automations for light. Lightwand will set manual control with the provided Adaptive Lighting switch that you'll need to define in your room with if a state or mode does not use Adaptive lighting.

## Defining Adaptive Lighting in configuration
You can define adaptive lighting for each light in addition to room, if you want to use multiple Adaptive lighting settings in your room. Defining in both the switch defined in light will be used for that light, the switch defined in room will be used where no switch is defined in light.

```yaml
  # The swiches can be configured in the room
  adaptive_switch: switch.adaptive_lighting_yourName
  adaptive_sleep_mode: switch.adaptive_lighting_sleep_mode_yourName
  # Or in lights
    - lights:
      - light.yourLight
      adaptive_switch: switch.adaptive_lighting_yourName
      adaptive_sleep_mode: switch.adaptive_lighting_sleep_mode_yourName
```

## Configuring maximum and minimum brightness

As of version 1.3.7 the max and min is now 'max_brightness_pct' and 'min_brightness_pct' to better differentiate that they are in percent.

If max_brightness_pct is not defined with state adaptive the app will set values back to initial startup values as you configured in Adaptive Lighting. In addition to max_brightness_pct you can define min_brightness_pct. The app will not react to min_brightness_pct if not max_brightness_pct is also configured. Typical use case is to differentiate light when motion is detected, and also keep a dimmed down light in rooms that are not occupied, or dim further down with modes activated when TV/media player is turned on.

The normal 'automations' is a list. To include max and min brightness it looks like this:
```yaml
      automations:
      - state: adaptive
        max_brightness_pct: 60
        min_brightness_pct: 10
```
To use when motion configure with:
```yaml
      motionlights:
        state: adaptive
        max_brightness_pct: 80
        min_brightness_pct: 30
```

To use in mode configure with:
```yaml
      light_modes:
        - mode: your_mode
          state: adaptive
          max_brightness_pct: 100
          min_brightness_pct: 1
        - mode: your_dim_mode
          state: adaptive
          max_brightness_pct: 10
          min_brightness_pct: 1
          noMotion: True

```


### Brightness Configuration Considerations for Adaptive Lighting

When using Adaptive Lighting in automations, modes or motion lights, Lightwand does not know what brightness values Adaptive Lighting will set. This can lead to unexpected behavior, such as the brightness turning down during motion.

To mitigate this issue, I have introduced a workaround in version 1.3.6. However, there are some limitations and considerations to be aware of.

* When using motion lights with Adaptive Lighting, Lightwand does not check if the brightness set by motion light is higher than normal automations.
* If no `max` value is configured for motion, the light will be set to the brightness specified in Adaptive Lighting.


## Combining Modes and Motion Lights
Use the option 'noMotion: True' in mode configuration to block motion from setting motion setting when a mode is active.
> [!IMPORTANT]
> Define both `max_brightness_pct` and `min_brightness_pct` if you configure noMotion


If not 'noMotion' is configured the following logic applies When switching between modes and motion lights:

* **Mode:** If not using Adaptive Lighting, Lightwand will use mode brightness as 'Mode max' and 'Mode min' in the below conditions.
* **Motion:** If no minimum value is configured for mode, the value 0 is used during evaluation if motion has minimum brightness configured.

The conditions for setting mode or motion are as follows:

| Condition | Result |
| --- | --- |
| Motion `max` > Mode `max` & Motion `min` ≥ Mode `min` | Set motion |
| Motion `max` > Mode `max` (no min configured for motion) | Set motion |
| Mode `max` > Motion `max` & Mode `min` ≥ Motion `min` | Set mode |
| Mode `max` > Motion `max` (no min configured for motion) | Set mode |
