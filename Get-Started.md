Distributing an Electron-based application on OS X has been made as simple as possible using the three tools:

* [`electron-packager`](https://github.com/maxogden/electron-packager)
* [`electron-osx-sign`](https://github.com/sethlu/electron-osx-sign) and `electron-osx-flat` (included in `electron-osx-sign`).

Max Ogden's [`electron-packager`](https://github.com/maxogden/electron-packager) greatly streamlines the process because it downloads the necessary Electron build instead of having to obtain and override your system-installed version, and packs your web application automatically for either of the OS X distributions.

*Note: As `electron-osx-sign` is now integrated in `electron-packager`, replacing the original `codesign` execution, it's unnecessary to have `electron-osx-sign` separately installed. However, installing it globally could give your build more customization.*

#### Prerequisites

* You must be a registered member of the [Apple Developer Program](https://developer.apple.com/programs/). Please note that you could be charged by Apple in order to get issued with the required certificates.
* You must have [Xcode](https://developer.apple.com/xcode/) installed either from [Mac App Store](https://developer.apple.com/xcode/download/) or from [Apple Developer](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12). It is not recommended to download your copy from other 3rd party sources for security reasons.
* You must have Xcode Command Line Tools installed. To check whether it is available, try `xcode-select --install` and follow the instructions.
* You must create a Mac App on [iTunes Connect](https://itunesconnect.apple.com). For this walk-through we will use the name "My App" as the application name.
* You must give your app a unique Bundle ID. For this walkthrough, we will use the Bundle ID "com.mysite.myapp"
* You must give your app a Version Number. For this walk-through, we will use the Version Number "1.0.0"
* It is recommended to have an icon file somewhere in your source path to replace the default by Electron. For this walk-through we will use "Icon.icns". The Apple utility [iconutil](https://developer.apple.com/library/mac/documentation/GraphicsAnimation/Conceptual/HighResolutionOSX/Optimizing/Optimizing.html) can be used to create the icon files for OS X applications.

*Note: We assume `npm` is already installed on your local machine if you're packing your application in a different environment from development.*

#### Certificates

In order to distribute your application either inside or outside the Mac App Store, you will have to have the following certificates from Apple after becoming a registered developer.

For distribution inside the Mac App Store:

* Mac App Distribution: `3rd Party Mac Developer Application: * (*)`
* Mac Installer Distribution: `3rd Party Mac Developer Installer: * (*)`

For distribution outside the Mac App Store:

* Developer ID Application: `Developer ID Application: * (*)`
* Developer ID Installer: `Developer ID Installer: * (*)`

*Note: They appear to come in pairs. It is preferred to have every one of them installed so not to care about which is not yet installed for future works. However, if you may only want to distribute outside the Mac App Store, there is no need to have the `3rd Party Mac Developer` ones installed; vice versa.*

##### Create your Certificates

**EITHER** from [Member Center](https://developer.apple.com/membercenter/) at Apple Developer:

In `Certificates, Identifiers & Profiles` you may find under `Mac Apps` the `Certificates`, in which request could be made for `Mac App Store` and `Developer ID` production certificates.

For distribution inside the Mac App Store, you will need the following:

* The first is a `Production > Mac App Store > Mac App Distribution` certificate.
* The second is a `Production > Mac App Store > Mac Installer Distribution` certificate.

For distribution outside the Mac App Store, you will need the following:

* The first is a `Production > Developer ID > Developer ID Application` certificate.
* The second is a `Production > Developer ID > Developer ID Installer` certificate.

After you create the necessary certifications, download them and open each so that they are installed in your keychain.

*Note: It's recommended to install them in login.keychain so `electron-osx-sign` and `electron-osx-flat` could recognize them automatically for ease of looking them up.*

**OR** in Xcode:

Under `Xcode > Preferences (⌘,) > Accounts`, you may add your Apple ID. With your team selected, the `View Details...` in the bottom right could find you the available certificates for generation/download.

#### Install The Tools

We will be installing these tools globally (-g). You may install them locally for your project however if you do you may need to adjust paths.

```
# install maxogden's electron-packager
npm install https://github.com/maxogden/electron-packager -g

# the official dist of electron-osx-sign is ok
npm install electron-osx-sign -g
```

*Note: If the installation fails with disk permissions as it being globally, please re-try these commands again with superuser, with `sudo su` and your account password. This procedure may fail if your account isn't previously assigned with a password. To do so, you may navigate to `System Preferences > Users & Groups` and set up a password for your account.*
