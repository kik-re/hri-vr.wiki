Ubuntu 20.04 is sucessfully installed on Predator laptop.

We were trying to connect HTC to it. 

1. problem was that HDMI cable didnt work, so we switched to display port cable and it run on Windows normally
2. problem is that when running on Ubuntu, nothing shows into goggles, but we can see VR environement on the laptop screen. Same thing is described [here ](https://www.reddit.com/r/Vive/comments/bkq3zh/htc_vive_pro_linux_steamvr_headset_display/).

So, as in issue, i run `grep "Direct mode:" ~/.steam/steam/logs/vrcompositor.txt` and the result was disabled, so we should try to enable it.

I found this : ![Screenshot_from_2022-03-24_16-35-16](uploads/1988bbb8d4caacf73e62e9ddbf8b5fc5/Screenshot_from_2022-03-24_16-35-16.png)

And [this source](https://www.cgl.ucsf.edu/chimera/data/linux-vr-oct2018/ubuntuvr.html) also said to upgrade graphic drivers.

So i already installed nvidia384 gpu driver, but there are some more steps to do in bios and mok.

- this is maybe useful tutorial how to install driver - `https://gist.github.com/bitsurgeon/b0f4440984c9e60dcd8fe8bbc346c029`

- `sudo mokutil --import /var/lib/shim-signed/mok/MOK.der` - as i already installed package, via this we are setting password and in next computer start we can access mok, but i am not sure what to do there


3. potential problem is that in original open-vr-headset-ros they used amd cpu and amd gpu and we are using intel and have 2 gpus ![image](uploads/634caca4ca60319e724ef1347be7189a/image.png).


------------------------------------

25.3.2022

 I have tried to change SteamVR version to Beta, and old Linux version, but the result didt change.


In log file (~/.steam/steam/logs/vrcompositor.txt) i found
`CHmdWindowSDL: Failed to create direct mode surface`

I am looking for a solution in these issues:

[1](https://github.com/ValveSoftware/SteamVR-for-Linux/issues/334)
[2](https://github.com/ValveSoftware/SteamVR-for-Linux/issues/438)
[3](https://github.com/ValveSoftware/SteamVR-for-Linux/issues/438)

In [readme of steam vr for linux repo](https://github.com/ValveSoftware/SteamVR-for-Linux) they say `The VR status window isn't currently aware of direct mode being enabled or not, so the "enable direct mode" and "disable direct mode" buttons should not be used; direct mode is automatically enabled where supported` so we need to find out how to make direct mode supported

Things to try:
[write xorg.conf](https://www.reddit.com/r/Vive/comments/c16q70/how_to_enable_steamvr_direct_mode_manually_within/)

[check vulkan version](https://github.com/ValveSoftware/SteamVR-for-Linux) Vulkan version is ok, but it does not contatain direct display mode extension, which look like problem [here](https://www.reddit.com/r/Vive/comments/c16q70/how_to_enable_steamvr_direct_mode_manually_within/) .

[update nvidia version](https://github.com/ValveSoftware/SteamVR-for-Linux)

[only thing from this tutorial we didnt done is installing nvidia graphics drivers, so we should try](https://www.cgl.ucsf.edu/chimera/data/linux-vr-oct2018/linuxvr.html)



------------------------------------

28.3.2022

We solved the problem with Kik by disabling secure boot, uninstalling old nvidia driver and installing nvidia-510 driver.
