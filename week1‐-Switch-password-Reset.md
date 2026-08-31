> **Lab:** Password Recovery on Switch and Router
> **Tools:** PuTTY, Console Cable
> **Connection:** COM3, 9600 baud, 8 data bits, no parity, 1 stop bit

## Table of Contents
- [ Install and Configure PuTTY](#-install-and-configure-putty)
- [ Connect to the Switch](#-connect-to-the-switch)
- [ Initialize Flash and Rename Config](#-initialize-flash-and-rename-config)
- [ Reset the Switch Password](#-reset-the-switch-password)
- [ Router Password Recovery](#️-router-password-recovery)
- [ Troubleshooting](#️-troubleshooting)

##  Install and Configure PuTTY

**Local machine**

    Search "PuTTY" on Google > select the official download link > run installer with default options

**Why I ran this:** Needed a terminal client capable of serial console connections to talk to the switch and router directly, since neither had a network config yet.

**Result:** PuTTY installed and opened successfully, ready to configure a serial session.

<img width="452" height="442" alt="image" src="https://github.com/user-attachments/assets/9266eb04-82c6-4226-9665-f111c01302e8" />

##  Connect to the Switch

**PuTTY - Serial Session**

    Session type: Serial
    Serial line: COM3
    Speed: 9600
    Data bits: 8
    Stop bits: 1
    Parity: None
    Flow control: XON/XOFF

**Why I ran this:** The switch only exposes a console port, so a serial session over COM3 at the switch's default line settings was required to get a terminal prompt.

**Result:** Terminal opened successfully. Unplugged the switch, plugged it back in, and held the Mode button until the SYST LED started flashing, which confirmed I caught the boot interrupt.

<img width="451" height="447" alt="{3CCA1D8E-7BBF-4FA3-8DF8-0988723696C7}" src="https://github.com/user-attachments/assets/580170ad-27ed-4acc-b659-9a479146dca9" />

## Initialize Flash and Rename Config

**Switch terminal**

    switch: flash_init
    switch: load_helper
    switch: dir flash:
    switch: rename flash:config.text flash:config.text.old
    switch: boot

**Why I ran this:** `flash_init` brings up the flash filesystem so it can be read, `dir flash:` confirms the actual config filename, and renaming it to `config.text.old` makes the switch boot without loading the existing configuration, which includes the unknown password.

**Result:** Switch booted clean with no configuration loaded, dropping into the initial setup dialog.

## Reset the Switch Password

**Switch terminal**

    Would you like to enter the initial configuration dialog? [yes/no]: no
    Switch> enable
    Switch# rename flash:config.text.old flash:config.text
    Switch# copy flash:config.text running-config
    Destination filename [running-config]?
    Switch# configure terminal
    Switch(config)# enable secret badpassword
    Switch(config)# exit
    Switch# write memory
    Switch# reload

**Why I ran this:** Skipping the setup dialog gets to a plain `Switch>` prompt. Renaming the config file back and copying it into `running-config` restores the original settings (VLANs, hostname, interfaces) without touching the password, since the enable secret is set fresh right after. `write memory` saves the change to startup-config so it survives the reload.

**Result:** New enable secret set and saved. Switch reloaded with original configuration intact and the new password active.

<img width="587" height="249" alt="{196C8735-7899-413E-92E8-0DE7526E9C2F}" src="https://github.com/user-attachments/assets/2d612427-0492-483f-9292-8e0606b35116" />

## Router Password Recovery

**Router terminal**

    Router> enable
    Router# confreg 0x2142
    Router# config t
    Router(config)# exit
    Router# copy startup-config running-config
    Router# configure terminal
    Router(config)# enable secret badpassword
    Router(config)# config-register 0x2102
    Router(config)# end
    Router# write memory

**Why I ran this:** Setting the config register to `0x2142` tells the router to ignore the startup config on the next boot, which is what lets you in without the old password. Once in, copying `startup-config` into `running-config` restores the saved interface and routing settings. Setting a new enable secret updates the password, and putting the config register back to `0x2102` (the normal boot value) makes sure the router boots normally and loads the startup config again going forward.

**Result:** Router accessible with new enable secret, running with the original configuration restored, and config register back to default.

<img width="629" height="564" alt="{4E4D4ECF-3E01-48BC-8B6F-C02E8E0A1D0B}" src="https://github.com/user-attachments/assets/6de68d3b-d18d-400a-94c3-dfe6c5249cb2" />

## Troubleshooting

- **`confreg` "Bad IP address or host name" error:** Ran `confreg 0x2142` in privileged EXEC mode before dropping into global config, which the IOS parser read as an attempt to resolve a hostname. Needed to be run either from ROMMON or as `config-register 0x2142` inside global configuration mode.
- **`write me` and `write m` rejected as invalid input:** IOS didn't accept the abbreviated forms in that context. Typing the full `write memory` resolved it.
- **`enable secret` and `enable password` set to the same value:** The router warned that having both identical isn't recommended, since `enable secret` is encrypted and takes priority. Left `enable secret` as the only one set going forward to avoid the conflict.
- **Boot interrupt failed (still saw `Switch>` or `MultiLayerSwitch>` prompt):** Means the Mode button wasn't caught in time. Unplugged the power completely and repeated the process, holding Mode down before power was reapplied.