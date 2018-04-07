# KeePit

**7TH APRIL 2018** - Thanks to the good folks over at [UBPorts](https://ubports.com/) development of KeePit is now back in motion. To begin with I'll be getting back up to speed with the current state of the Touch ecosystem, re-configuring my development environment to get builds working again (looking forward to using clickable as it appears a useful development & deployment tool) and merging in some outstanding pull requests.

**3RD JUNE 2017** - I have uploaded the latest version (2.0) of KeePit to the OpenStore for those that have requested it.

[OpenStore](https://open.uappexplorer.com/app/keepit.dannygb)

**On a more general note** - I currently have no way to test future changes in KeePit due to the loss of my one and only ubuntu device (see below), this pretty much rules out any future updates.

I would however like to continue development of KeePit so if you are aware of a way I could get my hands on a device or if you have a device you would like to donate to KeePit this would allow me the opportunity to grow the product and I would gratefully receive it. Please get in touch if you think you can help.

In the meantime I hope that KeePit as it is works for you and of course if you wish to continue development of a KeePass compatible application outside of KeePit you can fork the github repo and make your own way.

***

I'M AFRAID MY UBUNTU PHONE WAS DROPPED DOWN SOME STAIRS BY MY YOUNG SON AND IT IS VERY BROKEN. SO DEVELOPMENT IS SOMEWHAT ON HOLD AS I DON'T SEEM TO BE ABLE TO FIND A REPLACEMENT. HOPEFULLY WE'LL BE BACK UP AND RUNNING SOON

KeePiT is a port of KeePass line of applications onto the Ubuntu Touch platform using QML and C++ technologies.

It is currently a personal project that fixes a problem specific to me, namely to open an existing KeePass KDBX file that is encrypted using both a password and key file and display limited information from the database on screen for use. As such it is missing a lot of features available in the original application and also the many other ports that currently exist.

A list of the implemented functionality can be found on this wiki.

The application has not been peer-reviewed and I cannot guarantee it is either secure or fit for purpose.
I am not a QML, or C++ expert (I usually live in the managed code world!) so the codebase is more than likely sub-optimal to say the least.

Having said all that I hope you find it useful and if you can offer any assistance please feel free to fork me and submit a pull request!

**_Special mention should go out to [the creators of the KeePass2 application](http://keepass.info/) and also [the creator of Beru](http://rschroll.github.io/beru/) as this port couldn't have happened without their code being available for me to study_**

# FAQ

**Q: Can I create a new KDBX database**  
A: It is not currently possible to create a new database but this feature is in the roadmap

**Q: Can I add a new entry or update an existing one**  
A: It is not currently possible to edit a database but this feature is in the roadmap

**Q: How do I open a database**  
A: Due to the restricted rules under which applications on Ubuntu Touch run, they cannot read or write files outside of their own sandboxed area (see: apparmour). So the only way to open a database is to use the import feature of the application

**Q: What authentication methods does KeePiT support**  
A: KeePiT supports password only and password/pass key authentication (currently only keys created by KeePass are supported)

**Q: Can KeePiT read gzip compressed databases**  
A: It is not currently possible to read gzip compressed databases using KeePiT but this feature is in the roadmap

**Q: How do I get the password from KeePiT to my external application**  
A: You must open the entry in KeePiT and use the "Copy" button in the page header alternatively you can click the green button to show the password, select it with a double tap and use the copy command

**Q: What devices are supported**  
A: KeePiT has been developed using a bq Aquaris E5 device, it may work on others

