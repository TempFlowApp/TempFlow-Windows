# TempFlow

See your PC's temperatures, control every fan and set your RGB lighting, all in one Windows app.

### [⬇ Download TempFlow](https://github.com/TempFlowApp/TempFlow-Windows/raw/main/TempFlow-Setup.exe)

For 64-bit Windows 10 and 11.

![TempFlow's overview: CPU and GPU temperature in the middle, with the fans around them](docs/pictures/overview.png)

## What it does

- **Temperatures:** processor, graphics card, motherboard and drives, with load and power. Anything close to its limit turns red.
- **Fans:** every fan with its own preset, fixed speed or temperature curve, or one preset for all of them.
- **Lighting:** your motherboard, memory, graphics card, keyboard, mouse and more, from almost any brand. Colors, effects and saved looks that change as you adjust them, or lights that follow your processor's temperature.
- **Screen Ambience:** lights that match your game or film, live. One color for all, a side of the screen for each light, or slow and soft for films. TempFlow asks first, looks at the screen on your PC only, and never saves or sends a picture. Lights that can't change color quickly keep their own look.
- **Sets itself up:** the first time it opens, TempFlow looks for your processor, graphics card, motherboard, fans, drives and lights, and shows you what it found.
- **13 color themes.**

<p><img src="docs/pictures/fans.png" width="49%" alt="A fan's curve on the Fans page"> <img src="docs/pictures/lighting.png" width="49%" alt="The Lighting page"></p>

## What's new in 2.6.1

- **TempFlow fills big and ultrawide screens.** From 1,600 pixels wide, every page uses the whole width, and on large screens text and controls are bigger too.

And in 2.6.0:

- **Check my fans** finds out how much power each fan needs, and keeps the ones going that get too little.
- **Safer cooling:** TempFlow remembers that your PC was too hot when its fan service starts again, and names a fan that doesn't go to full speed.
- **Brightness works on Gigabyte boards.** They may also look dimmer than before at the same setting, because TempFlow is gentler with them now.
- **A light that hangs no longer holds up the page,** and one that stopped working is opened again by itself.

## Install it

1. Close other fan apps, such as FanControl, MSI Afterburner or Armoury Crate. Two apps controlling the same fans get in each other's way.
2. [Download `TempFlow-Setup.exe`](https://github.com/TempFlowApp/TempFlow-Windows/raw/main/TempFlow-Setup.exe) and open it.
3. Windows may say **"Windows protected your PC"**, because the app isn't signed yet. Click **More info**, then **Run anyway**.
4. Click **Yes** when Windows asks for permission, then choose what TempFlow may do. You're only asked during setup.
5. If your PC doesn't have it yet, setup also adds [PawnIO](https://pawnio.eu/), the driver that reads the sensors. It shows its own terms first. If you want the lights of other brands, setup also downloads [OpenRGB](https://openrgb.org/), a free app (23 MB).
6. TempFlow opens and shows what it found on your PC. It can check what each of your fans needs, which takes less than 2 minutes and is loud. You can skip that.

To update, run the newest `TempFlow-Setup.exe`. Your settings stay.

To check your download of 2.6.1, run `Get-FileHash TempFlow-Setup.exe` in PowerShell. It has to say `CE2C624805AFFA77A05FA967D07DDA99CAEE774698A15F77314497FF4082772D`.

## Will it work on my PC?

| | |
|---|---|
| **Windows** | 64-bit Windows 10 or 11. Not PCs with an ARM processor. |
| **Temperatures** | Most Intel and AMD processors, and NVIDIA, AMD and Intel graphics cards. |
| **Fans** | Most desktop motherboards, and USB controllers and coolers from NZXT (Kraken and Grid), Arctic and Razer. Not those from Corsair or Lian Li yet. Most laptops don't let apps control their fans, so there TempFlow only shows temperatures. |
| **Lighting** | Gigabyte RGB Fusion 2 and Logitech directly. ASUS, MSI, ASRock, Corsair, Razer and many more through OpenRGB, if you choose it. [See everything OpenRGB supports](https://openrgb.org/devices.html). |

TempFlow is new and has been tried on few real PCs so far. If something is missing or looks wrong, [open an issue](https://github.com/TempFlowApp/TempFlow-Windows/issues) and name your motherboard, processor and graphics card.

## Is it safe for my PC?

- Your fans stay on automatic until you change them. **Auto** gives them all back, also fans without a speed reading and connections that TempFlow doesn't list.
- TempFlow never sets a fan below 30 %, because some fans stop when they get less. A fan that needs even more gets more, and TempFlow remembers it.
- **Check my fans** finds out what every fan needs, while the lights inside your PC change. When your motherboard gives a fan too little power on Auto, TempFlow runs that fan, and says so on the page. When TempFlow is closed, the motherboard runs it again.
- USB fan controllers have no automatic mode of their own. TempFlow leaves them alone until you set them, and when you quit, those fans keep a steady 60 %. Some older NZXT Grid controllers go to 40 % when TempFlow opens.
- If the processor reaches 90 °C or the graphics card 85 °C, every fan goes to 100 % until it has cooled down, also on Auto. If a temperature can't be read anymore, the fans that depend on it go back to automatic. A fan that doesn't follow is tried again every second, and TempFlow tells you which one it is.
- When you quit TempFlow, your motherboard takes its fans back. Closing the window only hides it: right-click the tray icon and choose **Quit**. Ending its fan service in Task Manager leaves the fans at their last speed. Open TempFlow again to have them looked after, and restart your PC to give them back. Until then TempFlow keeps cooling with them, also on Auto, and says which ones.

There are no accounts, ads or tracking. TempFlow only answers on your own PC, and copies on different PCs never connect to each other. The only thing TempFlow loads from the internet is its font, from Google Fonts.

## Uninstall it

Windows Settings > Apps > Installed apps > **TempFlow** > Uninstall. Your fans go back to automatic. PawnIO and OpenRGB have their own entries there, because other apps may use them. Your settings stay in `%LOCALAPPDATA%\TempFlow`, and you can delete that folder.

## Parts by others

TempFlow stands on LibreHardwareMonitor, PawnIO, Python and more. [THIRD-PARTY.txt](THIRD-PARTY.txt) lists them all with their licenses.
