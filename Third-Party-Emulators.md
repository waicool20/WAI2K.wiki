Unlike Android Studio Emulator, your device will not appear in the device list with a simple reload. You must connect to it using the IP address to its ADB port. This can be done under the device tab using the `IP` button. Simply enter the address in the dialog and hit connect.

![](https://cdn.discordapp.com/attachments/561821603936206851/834846725570297906/unknown.png)

**For all emulators you need to turn on USB debugging and change resolution to 2160x1080**

---

### Emulator Specific Documentation

#### Nox `127.0.0.1:62001`

Follow this guide to enable USB Debugging, root is not needed so you can skip step 3.

https://www.bignox.com/blog/how-to-connect-android-studio-with-nox-app-player-for-android-development-and-debug/

On the off-chance that connecting to IP is not working after you've enabled USB debugging, are on Android 7 and have resolution set then consult this FAQ to find the port: https://github.com/waicool20/WAI2K/wiki/FAQ#cannot-connect-to-port-62001-on-nox-emulator

#### MuMu `127.0.0.1:7555`

USB Debugging is already enabled by default.

Orange MuMu does not work, it is not a true emulator and so it doesn't provide all of the Android functionality that ADB requires. 

#### Bluestacks 5 `127.0.0.1:5555`

Go to settings and turn on `Android Debug Bridge`

![](https://cdn.discordapp.com/attachments/561821603936206851/849603206136856586/unknown.png)

Then you must enable compatibility mode or else the emulator client screen will turn black/not update after you run WAI2K

![](https://cdn.discordapp.com/attachments/561821603936206851/849603405215432704/unknown.png)

And optionally enable `Hardware decoding` of ASTC textures for better performance when using [the optimized client](https://github.com/waicool20/WAI2K/wiki/Tips-and-Tricks#improve-game-performance-and-script-reliability)

