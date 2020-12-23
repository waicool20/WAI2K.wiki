# Frequently asked questions

### Transition to home_status failing

If you are a new player, you will be lacking some buttons in your home status menu (the yellow tab on the home screen). This can be fixed by clearing unlocking Chapter 6 or editing the locations.json file in your assets folder. Typically the only 'game' requirement to use the bot is unlocking Chapter 6. 

### Bot restarts mid-battle OR timed out waiting for turn to end

Sometimes the bot will error during battle and restart (if game restart is turned on). The most common reason for this to happen is your battle timeout under 'Profile > Combat' is set too low. If you are taking a while for your battles then you may want to set this to something higher. Keep in mind that the Android emulator tends to slow down with prolonged use so if your battle timeout works initially it may not work when the emulator slows down. If you notice significant slowdown issues after prolonged use, try a higher battle timeout. 60 seconds is the default but you may need something more than 95 seconds depending on your situation. [It is also recommended to turn on GPU acceleration if you have an Nvidia GPU](https://github.com/waicool20/WAI2K/wiki/GPU-Acceleration) and [follow the tips for your CPU to speed up your emulator.](https://github.com/waicool20/WAI2K/wiki#emulator-is-slow)

### Missing tesseract / library-tesseract

Ubuntu users (and some Linux) will need to download this package: https://www.ubuntuupdates.org/package/core/focal/universe/base/tesseract-ocr