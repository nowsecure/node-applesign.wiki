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
1. Install and launch Xcode on macOS.
2. Create an empty iOS project (File -> New -> Project and choose “Single View App”).
3. Under Targets, select the app and click the “Signing & Capabilities” tab.  In the “Team” dropdown, select your existing development account or “Add an Account...” to add an existing account or create a new account.
4. Plug in your favourite non-jailbroken device.  If you haven’t previously connected it, Xcode will notify you that it is preparing the device for development.  Follow any on-screen prompts.
5. Make sure your device is selected, then build and run the application by pressing the “Play” button.  Follow any on-screen prompts.
6. If you haven’t used this account to deploy apps to the device previously, you will see an error message that prompts you to trust your Developer App certificate on your device.
Follow the instructions in the error message to do so.  For instance, in iOS 13.2.2, navigate to General -> Profiles & Device Management, then select your certificate and follow the on-screen instructions to trust it.
7. Build and run the app again.  It should successfully launch.

You have created a simple iOS app, signed it, and trusted the Developer App certificate on the device.  You now have everything necessary to re-sign an application for a jailed device.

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