# Index
- [Why is not there any guide for desktops?](#why-is-not-there-any-guide-for-desktops)
- [Is my laptop compatible?](#is-my-laptop-compatible)
- [What to know before installing Mac OS X on a laptop?](#what-to-know-before-installing-mac-os-x-on-a-laptop)
- [A `config.plist` for my graphics card is not available, do I have to create one or just keep the default?](#a-configplist-for-my-graphics-card-is-not-available-do-i-have-to-create-one-or-just-keep-the-default)
- [I have used Chameleon before and afraid of Clover. I heard that Clover is hard to grasp?](#i-have-used-chameleon-before-and-afraid-of-clover-i-heard-that-clover-is-hard-to-grasp)
- [I don't know how to patch DSDT, what to do?](#i-dont-know-how-to-patch-dsdt-what-to-do)
- [I am afraid of using Terminal, what to do?](#i-am-afraid-of-using-terminal-what-to-do)

***

### Why is not there any guide for desktops?
Because I don't own a Desktop computer. If I owned one, I would make desktop guide(s) too. But if you are looking for any suggestion, I will suggest you to follow [the UniBeast Method](http://www.tonymacx86.com/el-capitan-desktop-guides/172672-unibeast-install-os-x-el-capitan-any-supported-intel-based-pc.html) from [tonymacx86.com](tonymacx86.com).

### Is my laptop compatible?
As you may have noticed already in [the website](bit.ly/mac-helper), this guide is only apply for those who have—
- A Intel PC
- A UEFI supported BIOS
- A GPT HDD/SSD

### What to know before installing Mac OS X on a laptop?
- A thorough knowledge of your hardware
- A thorough knowledge of your hardware
- A thorough knowledge of your hardware

### A `config.plist` for my graphics card is not available, do I have to create one or just keep the default?
The default `config.plist` never seems to work good on laptops. If you have a NVidia/AMD graphics only, try to inject it using Clover (`config.plist/Graphics/Inject/Nvidia=true` or `config.plist/Graphics/Inject/ATI=true`).

### I have used Chameleon before and afraid of Clover. I heard that Clover is hard to grasp?
For a newbie, everything is hard, and because something is hard doesn't mean that it doesn't worth a try. There are good tutorials available on how to use clover ([official](http://clover-wiki.zetam.org/) or [InsanelyMac's](http://www.insanelymac.com/forum/topic/282787-clover-v2-instructions/))

### I don't know how to patch DSDT, what to do?
I have created [a script](https://raw.githubusercontent.com/MuntashirAkon/Mac-OS-Installation-Helper/master/CommonTools/extract_dsdt.sh) which can extract and disassemble DSDT/SSDTs. But I have plans for creating a visual guide for newbies, in future. In the meantime, you can follow [this guide](http://www.tonymacx86.com/el-capitan-laptop-support/152573-guide-patching-laptop-dsdt-ssdts.html).

### I am afraid of using Terminal, what to do?
There's [a guide from treehouse](http://blog.teamtreehouse.com/introduction-to-the-mac-os-x-command-line).