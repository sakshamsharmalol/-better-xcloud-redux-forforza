Better xCloud Redux Forza

A userscript for Xbox Cloud Gaming on **play.xbox.com** that adds a custom touch controller made for driving games like Forza.

> Unofficial fan project. Not affiliated with Microsoft or Xbox.

## Features

- **Arrow steering**: big left and right buttons. Steering eases in while you hold a button and returns to center when you let go, so the car does not snap to full lock.
- **Pressure pedals**: brake (LT) and gas (RT). Holding your thumb higher on a pedal gives more pressure, and a bar shows how hard you are pressing.
- **Driving buttons**: handbrake (A), rewind (Y), shift up (B), shift down (X), clutch (LB), camera (RB), horn (L3), R3, D-pad, view and menu.
- **Look arrows**: look left and right with the right stick. Swiping the empty screen also moves the camera if camera swipe is on.
- **Edit mode**: drag any button, resize it with the slider, reset the layout, and switch between the Forza layout and the standard controller layout.
- **Custom icons**: pick your own image for any button. The script also ships with built-in icons.
- **All Better xCloud features**: stream settings, Remote Play and the rest still work.

## Install

1. Install a userscript manager such as Tampermonkey or Violentmonkey.
2. Open the raw link of `better-xcloud-redux-forza.user.js` in this repo and confirm the install.
3. Open https://play.xbox.com and start a game.
4. Remove any other Better xCloud script first so two copies do not run together.

## How to use

- Open the game bar and tap **Edit controls**.
- Tap a button to select it. Drag it to move it, or use the slider to change its size.
- Tap **Icon** to pick your own image for the selected button, or **Clear icon** to go back to the built-in one.
- Tap **Layout** to switch between Forza and Standard.
- Tap **Done** to save. Positions are saved on your device separately for each layout.

## Default button mapping

| Control | Xbox button |
| --- | --- |
| Steer left / right | Left stick |
| Gas | RT |
| Brake | LT |
| Handbrake | A |
| Rewind | Y |
| Shift up | B |
| Shift down | X |
| Clutch | LB |
| Switch camera | RB |
| Horn | L3 |
| Look left / right | Right stick |

This follows the default Forza controller layout. If your in-game mapping is different, tell me which button is wrong and I will fix it, or open an issue.

## Status and known issues

- The Forza layout was tested and worked for the author.
- The built-in icons and the custom icon upload were not tested on the live site yet.
- Some games already have their own official touch layout. This script does not replace those unless you turn the custom controller on.
- Xbox can change the website at any time, which may break parts of the script.

## Credits

- [Better xCloud](https://github.com/redphx/better-xcloud) by **redphx**, the original project.
- [Better xCloud Redux](https://github.com/RubyBrz/better-xcloud-redux) by **RubyBrz**, the fork that adds support for the new play.xbox.com website.
- Forza touch layout, steering ease-in, pressure pedals, icons and custom icon upload added on top of Redux.

Please only download this script from this repository.

## License

MIT. See the `LICENSE` file. The original MIT notices of Better xCloud and Better xCloud Redux still apply to their code.
