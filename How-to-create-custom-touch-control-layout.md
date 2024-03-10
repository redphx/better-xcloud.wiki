## Requirements
- Have Chrome/Edge or any Chromium browsers installed.
- Have an Android device with Kiwi Browser installed if you want to test on real device.
- Basic knowgledge about:
    - [JSON format](https://www.freecodecamp.org/news/what-is-json-a-json-file-example/)
    - [Chrome DevTools](https://developer.chrome.com/docs/devtools/) and its [Console Panel](https://developer.chrome.com/docs/devtools/console)
- Get familiar with the [Touch Adaptation Kit](https://learn.microsoft.com/en-us/gaming/gdk/_content/gc/system/overviews/game-streaming/game-streaming-touch-touch-adaptation-kit-overview). This is the same tech that is being used to create touch control layouts in xCloud and Better xCloud. The tool isn't provided publicly so we have to create the layout manually.

## Preparations for testing on desktop
1. Open the xCloud website in Chrome/Edge/Chromium browser.
2. Open the `Chrome DevTools`.  
3. Click on the `Toggle device emulation` button and set `Dimensions` to any device you want. I prefer `iPhone SE` because it has 16:9 screen ratio. Don't select Android devices or Chrome will become fullscreen every time you load a game.   
    <img width="352" alt="image" src="https://github.com/redphx/better-xcloud/assets/96280/38e27f71-9148-4eb4-873c-81d3b1184a3e">  

    <img width="285" alt="image" src="https://github.com/redphx/better-xcloud/assets/96280/0ee0fcf6-58a6-4828-b3d6-2f9838035f27">
4. Reload the page. This step is necessary, don't skip it.
5. Make sure the `Touch controller > Availability` setting is set to `All games`. Reload the page if needed.  

    <img width="455" alt="image" src="https://github.com/redphx/better-xcloud/assets/96280/1ba3118d-9680-4adc-9e66-3aa5b27e89e0">
6. Done.

## Preparations for testing on Android device
...

## Getting started
1. Do all the preparation steps.
2. Open Chrome DevTools, enable `Toggle device emulation`, reload page.
3. Load the game you want to create custom layout for. It must not having official touch support. In this guide I'll pick [DOOM (1993)](https://www.xbox.com/en-US/play/games/doom-1993/9PLZPHBNHTMF).  
    ![image](https://github.com/redphx/better-xcloud/assets/96280/d57753b2-3b2b-4ed9-89bf-35ad4a6d99cd)
4. Switch to `Console panel` in `Chrome DevTools`. Click on the 🚫 button to clear the console.
5. We'll pass the custom layout to the `BX_EXPOSED.test_touch_control()` function to test it. Paste this code into the console then press Enter to reset back to default layout:
```javascript
BX_EXPOSED.test_touch_control(
{
  "left": {
    "inner": [
      {
        "type": "joystick",
        "expand": false,
        "axis": {
          "input": "axisXY",
          "output": "leftJoystick",
          "deadzone": {
            "threshold": 0.05,
            "radial": true
          }
        }
      }
    ],
    "outer": [
      null,
      null,
      [
        {
          "type": "directionalPad"
        }
      ],
      {
        "type": "button",
        "action": "leftThumb"
      },
      null,
      {
        "type": "button",
        "action": "leftTrigger"
      },
      {
        "type": "button",
        "action": "leftBumper"
      }
    ]
  },
  "right": {
    "inner": [
      {
        "type": "button",
        "action": "gamepadY"
      },
      {
        "type": "button",
        "action": "gamepadB"
      },
      {
        "type": "button",
        "action": "gamepadA"
      },
      {
        "type": "button",
        "action": "gamepadX"
      }
    ],
    "outer": [
      {
        "type": "button",
        "action": "rightBumper"
      },
      {
        "type": "button",
        "action": "rightTrigger"
      },
      null,
      {
        "type": "button",
        "action": "rightThumb"
      },
      [
        {
          "type": "joystick",
          "axis": {
            "input": "axisXY",
            "output": "rightJoystick",
            "deadzone": {
              "threshold": 0.05,
              "radial": true
            }
          }
        }
      ]
    ]
  },
  "upper": {
    "right": [
      {
        "type": "button",
        "action": "menu"
      },
      {
        "type": "button",
        "action": "view"
      }
    ]
  }
}
)
```
6. Use the [Touch Adaptation Kit documentation](https://learn.microsoft.com/en-us/gaming/gdk/_content/gc/system/overviews/game-streaming/game-streaming-touch-touch-adaptation-kit-overview) to design your own layout. You can also look at [other custom layouts](https://github.com/redphx/better-xcloud/tree/gh-pages/touch-layouts/layouts) for references.
