[Adaptive Lighting ](https://github.com/basnijholt/adaptive-lighting/tree/main) custom component can control brightness and color temp with support to set the maximum and minimum brightness from automation, motion and modes.

## Configure Adaptive Lighting
There is no need to configure Adaptive Lighting with 'detect_non_ha_changes' or 'take_over_control' when you set it up, if you only use Lightwand and Adaptive Lighting as automations for light. Lightwand is programmed to not change light if changed outside app until there is a change in sensors for room. If you change light manually then check Adaptive Lightings documetation for information if you need 'detect_non_ha_changes' or 'take_over_control'. Lightwand will set manual control with the provided "Adaptive Lighting" switch that you'll need to define. If a state or mode does not use Adaptive lighting Lightwand will update manual control to true, and then give back control when state is again `adaptive`.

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

As of version 1.3.7 the max and min is now `max_brightness_pct` and `min_brightness_pct` to better differentiate that they are in percent.
The logic has been updated in version 1.3.8.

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

> [!IMPORTANT]
> When using motion lights with Adaptive Lighting, Lightwand does not check if the brightness set by motion light is lower than normal automations.

> [!IMPORTANT]
> If no `max` value is configured for motion, the light will be set to the brightness specified in Adaptive Lighting.

## Combining Modes and Motion Lights

Use the option 'noMotion: True' in mode configuration to stop motion from setting motion setting when the mode is active.

If not 'noMotion' is configured the following logic applies When switching between modes and motion lights:

> [!IMPORTANT]
> When motion and/or mode contains Adaptive Lighting, not defining min_brightness_pct will set minimum brightness to 0 for mode if motionlights contains min_brightness_pct.

* **Mode:** If not using Adaptive Lighting in active mode, Lightwand will check if mode brightness is higher than active brightness if mode is activated during motion. If mode is active when motion is not active: FIXME...

> [!NOTE]
> There is a difference in logic if the mode is activated when motion is already detected, and the new mode does not have state adaptive. If the mode brightness is higher that current brightness the mode will be activated. This is part of the logic for Lightwand configured without Adaptive Lighting and will not change.

The conditions for setting mode or motion are as follows:

| Condition | Result |
| --- | --- |
| If mode does not have adaptive lighting: | |
| Mode `brightness` > Motion `max_brightness_pct` | Set mode |
| If both `max_brightness_pct` and `min_brightness_pct` is configured in motionlights:| |
| Motion `max_brightness_pct` > Mode `max_brightness_pct` & Motion `min_brightness_pct` ≥ Mode `min_brightness_pct` | Set motion |
| Mode `max_brightness_pct` > Motion `max_brightness_pct` & Mode `min_brightness_pct` ≥ Motion `min_brightness_pct` | Set mode |
| If only `max_brightness_pct` is configured in motionlights:| |
| Motion `max_brightness_pct` > Mode `max_brightness_pct` | Set motion |
| Mode `max_brightness_pct` > Motion `max_brightness_pct` | Set mode |

If none of the above triggers, the light will not change

It is created a [issue #16](https://github.com/Pythm/ad-Lightwand/issues/16) where you can post any unwanted behaviour when using Adaptive Lighting.