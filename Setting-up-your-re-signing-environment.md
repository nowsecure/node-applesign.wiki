The following instructions were developed using Xcode 11.2.1, iOS 13.2.2, and node-applesign 3.4.2, although they will likely work for other versions as well.

Installing node-applesign
-------------------------
These instructions assume that you have cloned the node-applesign repo and are invoking `applesign` from the `bin` directory.  You can also install `applesign` globally on your host as a command-line tool via npm:

```
$ npm install -g applesign
```

When installed in this manner, simply replace `bin/applesign.js` in the instructions with `applesign`.

Creating an Apple ID
--------------------
If you have an Apple device you already have an Apple ID, but creating one separate from your personal account is recommended for re-signing and development. 

You can create a new Apple ID from an iOS device in the Settings app.  While signed out, click the “Sign in to your iPhone” link and follow the instructions.

You can also create an Apple ID when setting up your Xcode project, as outlined in the next section.

Setting up Xcode to run our project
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