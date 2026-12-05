**CyanRecovery team (team CR)**
Here I present a TWRP FORK! 
It's called CyanRecovery, It's TWRP Modified to look like a genuin CM Recovery, Touchable and modified by me.
If you wanna compile for your device, it may not look like, because the images are only modified to 240x480,
if you want to look like you can:
1.Fork and modify
2.Repo sync and modify images from you pc
3.Convert my images to your device's resolution
Want to suport? Please pm at xda and i might get you on the team.
To compile:
#
Repo init https://github.com/telemoveisvelhos1714-lgtm/android_bootable_recovery_CyanRecovery -b android-4.3
#
Repo sync -j$(nproc)  
#
source build/envsetup.sh
#
#
Lunch (and Select your device)
#
make -j$(nproc) bootimage (or make -j$(nproc) recovery)
#
Thanks for building for your device
