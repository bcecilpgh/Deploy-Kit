# Deploy Kit

A free Q-SYS plugin that sets up Q-SYS peripherals from Designer. It finds the devices on the network, renames them to match your design, sets their network addressing, and confirms each change with the device itself.

By [Fresh AV Labs](https://freshavlabs.com). MIT licensed.

## What it does

- **Finds devices** by listening for the announcements Q-SYS devices send on the network.
- **Pairs devices to your design** by renaming each one to its inventory name. It can set the LAN A address in the same step.
- **Pairs by ID button:** arm the plugin, press the ID button on the device, and it pairs that one.
- **Runs device actions:** reboot, set DHCP, set a static address, and flash the ID light.
- **Sets, changes and removes device passwords**, on one device or on every listed device.
- **Exports a device record** as CSV and JSON for your job file.

## Requirements

- Q-SYS Designer and a Core. Tested with 10.4.1 and 10.5.2. The plugin file format needs Designer 9.10 or later.
- Devices on firmware 10 or later. Many older devices announce themselves without a MAC address. The plugin can hear those but cannot pair them.
- Multicast working between the Core and the devices.

## Install

1. Download `Deploy_Kit.qplugx2` from the latest release.
2. Double-click it to install it in Q-SYS Designer.
3. In Designer, open **Plugins > Fresh AV Labs** and drag **Deploy Kit** into your design.
4. Run the design on a Core.

Then read the [operator manual](MANUAL.md).

## Tested on

| Device | Firmware | What was tested |
|---|---|---|
| Core Nano | 10.4.1, 10.5.2 | Runs the plugin |
| QIO-ML2x2 | 10.4.1 | Pairing from the list and by ID light, static address, DHCP, reboot |
| QIO-ML2x2 | 10.5.2 | Static address, DHCP |
| TSC-70-G3, TSC-101-G3 | 10.4.1 | Between the two: pairing, static address, DHCP, reboot, ID light, passwords |
| CX-Q 4K8 | 10.4.1 | Pairing with a device password set |

The released build itself was tested on the QIO-ML2x2 at 10.4.1: pairing and reboot. The other results come from earlier development builds.

Not yet tested on hardware:

- Pressing the ID button on a device with this build.
- Replacing a failed device with a second one of the same model.
- Two touchscreens or amplifiers that claim the same name.
- Touchscreens and amplifiers on firmware 10.x older than the Core's.
- Sites with hundreds of devices.

**Do not swap or unplug a device while an action is running on it.** Another device that takes over its address can receive the settings. See [Before you start](MANUAL.md#2-before-you-start).

**Passwords:** if you lose a device's password, recovery needs a factory reset of that device. Deploy Kit cannot recover it.

## Support

[freshavlabs.com/support](https://freshavlabs.com/support/) or [support@freshavlabs.com](mailto:support@freshavlabs.com).

## Credits

Deploy Kit builds on ideas from two MIT-licensed projects: [FastDeploy](https://github.com/qsc-bartforpahl/FastDeploy) by Bart Forpahl, and [QDP-Device-Discovery](https://github.com/bcecilpgh/QDP-Device-Discovery) by Brandon Cecil. See [NOTICE](NOTICE).

Q-SYS is a trademark of QSC, LLC. Fresh AV Labs is not affiliated with QSC.
