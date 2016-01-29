# Objectives
- Get iMessage to work
- Create a stable serial number and uuid for your Hackintosh

# Requirements
- [Clover Bootloader](http://sourceforge.net/projects/cloverefiboot/)
- [Clover Configurator](http://www.tonymacx86.com/downloads.php?do=file&id=276)
- Working network connection (to log in to iMessage)
- A unblocked Apple ID*

# Steps
## Creating suitable Config.plist
- Open your `config.plist` with `CloverConfigurator.app`.
- Select `SMBIOS` from the sidebar.
- Click on the `Magic Wand` located at the right side of the app.
- Select the appropriate device from the list.
- Choose the appropriate version of device from the list.
- A serial number will be generated. Use the two `shake` buttons to generate more random serials and check them at [https://checkcoverage.apple.com/](https://checkcoverage.apple.com/) to see whether the serial is already exists. If exists, try again and if not exists, you are good to go.
- Put the serial number in the `Board Serial Number` field. Board serial number is a 17 digit hex code. So, append more five (5) hex code (as you like) in the field.
- Open `Terminal.app` (located at `/Applications/Utilities/`) and run: `uuidgen`.
- Copy the output and paste it in the `SmUUID` field.
- Save the file.
## Configuring (and/or Wiping) System
- Download <a href="https://raw.githubusercontent.com/MuntashirAkon/Mac-OS-Installation-Helper/master/CommonTools/imessage_helper.sh" download>this script</a> and run it in the Terminal like this:
```shell
cd ~/Downloads && chmod 755 imessage_helper.sh && bash imessage_helper.sh
```
- Open `Disk Utility.app` and click on `first aid`.
- Now restart.

## Final Test
- Open `iMessage.app`.
- Log in with your Apple ID*.
- Done.

\* If you get an error, you are most likely to be blacklisted. In this case you have to use another Apple Account.