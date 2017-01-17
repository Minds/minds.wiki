# Getting Started with Minds

Want to help build and create Minds? Make it better? Add features? Well, you can! Minds is Open Source which lets you contribute and help shape the platform. We're excited to have you here.

This is a friendly guide on everything you need to know to get Minds installed on your machine to develop with!

**Having a problem? Don't worry!** We got you covered.

1. First off, install Vagrant here: https://www.vagrantup.com/downloads.html
2. Second, install VirtualBox from here: https://www.virtualbox.org/wiki/Downloads

Ubuntu Server Installation Instructions:

1. apt-get vagrant virtualbox nfs-common nfs-kernel-server

VirtualBox lets you emulate the server environment of Minds and Vagrant makes it easy for developers to run VirtualBox and make sure it is configured for Minds.

Then update `/etc/hosts` on Linux or Mac and on Windows `%SystemRoot%\system32\drivers\etc\hosts` by adding

```
10.54.0.111 dev.minds.io
```

to the end of the file. This will let you access the development version of minds when it runs on your computer via the browser URL of `dev.minds.io`! Make sure you copy it exactly.

Notes: Shared VirtualBox folders don't work so well on encrypted drives in Ubuntu. And on Windows you might need to check the VirtualBox Networking preferences if you have problems connecting. Let us know if you have any problems and we'll help you out! Also, file names can be case sensitive with PHP, just as a warning.

**Next up!**

We'll finally want to clone minds source code! In your command line terminal do this:

`git clone https://github.com/minds/minds`

This might take a while the first time, just as a warning. There have been over 14K commits! And we're excited to have you join the movement and contribute.

Once it is cloned, enter into the directory by running `cd minds`. Now you are in the source code! However, Minds is split out into several different modules. We need to install them also. Thankfully we have a script to do it for you! Just run

`bash ./init.sh`

You should now have an `engine` and `front` sub folder.

Please note that it is important to delete engine/settings.php, you can do this by running `rm engine/settings.php` from the current directory (the Minds folder). Be careful about using the `rm` command though.

Before we run vagrant, lets check on something. Do you have less than 8GB of RAM on your machine (ignore the rest of this paragraph if you have 8GB or more)? If so, you'll want to first update the `Vagrantfile` (open it in your favorite code editor). Depending upon your operating system, look for a line like this """mem = `sysctl -n hw.memsize`.to_i / 1024 / 1024 / 4""" and change the last number, of 4 to 2. This will now use half of your systems memory. Without enough memory Cassandra, the database, won't work.

One last note, is you may need a patch to engine/Core/Data/Cassandra/Prepared/System.php and engine/Core/Provisioned/Provisioners/CassandraProvisioner.php, however both of these should already be in the latest code by now. If something doesn't work, let us know.

Finally! We can tell Vagrant to run and setup Minds! Run the following command from inside of the Minds folder:

`vagrant up`

This will take probably about a half hour the first time.

If it doesn't say Minds installed successfully, do `vagrant destroy` and check the steps above and re-run.

**Next up!**

If it succeeds, then try to load dev.minds.io in your browser!

If dev.minds.io won't load, then wait a minute and try again. If it still doesn't work then go into the front directory by doing `cd front` from the Minds folder and run these commands:

`npm install`
`gulp build`
`gulp build.index`

(Note that this assumes you already have NodeJS on your system. You can get it here: https://nodejs.org/en/download/ . You may need to install gulp globally by doing `npm install --global gulp-cli` or `npm install --global gulp`)

After this, Vagrant should still be running so just try reloading your browser. However, if Vagrant has stopped running just run this command (in the root Minds directory, not a sub folder) `vagrant up` again. It should be faster now.

**Next up!**

Last couple steps to check in on:

Go ahead and try to register and login on your local development version.

If registration gets stuck (if it doesn't change pages), this means you might need to give Minds more RAM, you'll want to start from scratch again using the step where you increase the RAM.

If that worked, you should be good to go now! Try posting statuses and stuff.

Now you should be able to edit the code in the Minds folders and see the changes (you'll probably have to re-run the gulp commands though)! Let us know what awesomeness you build!

Again, if you have any problems, just let us know! :)

Last thing you should be aware of - sometimes using an Ad Blocker in the browser causes Minds to not load correctly. So if you are getting weird UI issues just temporarily disable any ad blockers while you develop.

Next up try building something by following the [[create|create]] page!