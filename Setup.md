Setting up your resigning environment
=====================================

Creating an apple-id
--------------------
If you have an apple device you already have one, but maybe for testing purposes is better just to create a new appleid to resign and develop your stuff without messing with the data in your personal ID.

You can create a new apple-id from an iOS device in `Settings -> Mail -> Add Account -> iCloud -> Create AppleID`

Setting up XCode to run our project
-----------------------------------
* Install and run XCode in your OSX
* Create an empty iOS project
* Plug your favourite non-jailbroken device
* Press play
* Then it will ask for setting up the apple certificate
* Login with your credentials and press play again
* Run will fail because the device doesn't have this certificate installed

Grabbing the certificate:
-------------------------
* Open XCode -> Preferences -> Accounts
* Click in the gear icon in the bottom-left corner of the window
* Click in the 'Export Developer accounts' option
* Enter a random password and create the .developerprofile anywhere

Finding the right certificate and mobileprovisioning
----------------------------------------------------
* Run bin/ipa-resign.js --identities
* unzip foo.developerprofile
* Find the .p12 file that matches the ID you want to use for signing
* Install that .p12 in the iDevice (using Safari, or mail, ...)

Running your app
----------------
* Press play again and XCode should build+sign+install
* But fail at run because the certificate hasnt been trusted yet
* Open Settings in the iDevice
* Then go to General -> Profiles & Device Management
* In the DEVELOPER APPS block click in the cert
* Click the "Trust <id>" button
* Go to the Springboard and tap the app

Right now have been able to create a simple iOS app, get the developer certificate associated with an specific appleid (which doesn't needs to be logged in the target device) and installed everything in the device.

Resigning
---------

Let's see how to use `ipa-resign` to re-sign a random IPA to run in there.

* Open the XCode iOS project and click in the Products folder in the left column
* Drag the product app to a Terminal to grab the path
* In the terminal we will `cd` to that directory
* Copy the `embedded.mobileprovision` file to your home

We are now ready to resign!

* Use `bin/ipa-resign.js --identities` to find out the ID (hash)
* Run it like this:

```
$ bin/ipa-resign.js --identity <hashid> \
   --mobileprovision ~/embedded.mobileprovision \
   path/to/your.ipa
```

This command will create a `path/to/your-resigned.ipa` file which can be installed with ios-deploy or ideviceinstaller like this:

```
$ ios-deploy -b your.ipa
```

If you want to install the same app twice just use `--bundleid` to adjust it to a different one.

Bear in mind that you don't need a developer account to do this.