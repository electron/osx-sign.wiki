#### About Entitlements

All apps that are submitted to the Mac App Store must run inside the "App Sandbox." This basically means that the app runs with a limited set of permissions. If your application requires additional capabilities, it must include a list of *entitlements*, which are specified during the code signing process. Entitlements are simply capabilities and/or permissions that are needed by the application. Entitlements include things such as read/write permission to files outside of the application directory, network connectivity or direct access to hardware such as the camera. A [full list of entitlements](https://developer.apple.com/library/mac/documentation/Miscellaneous/Reference/EntitlementKeyReference/Chapters/EnablingAppSandbox.html#//apple_ref/doc/uid/TP40011195-CH4-SW1) can be found on the Apple developer documentation site.

Entitlements are specified using a specially formatted plist (XML) file that is provided when you sign your application. You must provide an entitlement file for each binary or framework within your app bundle, and a separate entitlement file for the app bundle itself. (The app bundle uses the "default" entitlement file and the binaries inside it use the "inherited" entitlement file).

#### Specifying An Entitlement File

When using electron-osx-sign to sign your app, by default two entitlement files are used which do not specify any permissions beyond those of the default sandbox. You can find these two files in the root of the `electron-osx-sign` installation folder nameed `mas.default.plist` and `mas.inherit.default.plist`.

If you require additional permissions then you must provide a path to your own custom entitlement files as arguments, for example:

```
electron-osx-sign "$APP_PATH" --entitlements=path/to/my.default.plist --entitlements-inherit=path/to/my.inherited.plist --verbose
```

#### The Default 'mas.default.plist' file:

This is the file that is used by `electron-osx-sign` by default. The easiest way to add entitlements is to simply customize this file by adding your additional entitlements. An example is provided below.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>com.apple.security.app-sandbox</key>
    <true/>
  </dict>
</plist>
```

#### The Default 'mas.inherited.default.plist' file:

This is the default inherited file. You can generally leave this file as-is because all of the binaries signed with this file will inherit whatever entitlements were specified in the default file. (This is because it has a key "com.apple.security.inherit" with a value of <true/>)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>com.apple.security.app-sandbox</key>
    <true/>
    <key>com.apple.security.inherit</key>
    <true/>
  </dict>
</plist>
```

#### A Custom Entitlement File Example:

The following example is a plist for an app that will write to the "Downloads" folder as well as make network requests to external servers. Notice that it simply provides an additional "key" for each of these capabilities. For example "com.apple.security.files.downloads.read-write" specifies permission to read/write to the user's downloads folder and "com.apple.security.network.client" specifies permission to make network requests.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>com.apple.security.app-sandbox</key>
    <true/>
    <key>com.apple.security.network.client</key>
    <true/>
	<key>com.apple.security.files.downloads.read-write</key>
	<true/>
  </dict>
</plist>
```

If you refer to the [full list of entitlements](https://developer.apple.com/library/mac/documentation/Miscellaneous/Reference/EntitlementKeyReference/Chapters/EnablingAppSandbox.html#//apple_ref/doc/uid/TP40011195-CH4-SW1) you can find the "keys" for all of the permissions that are available to your app.

Simply add as many of these entitlements to the plist file as is require by your app. Follow the key/value format of the two entitlements in this example.

You may notice that a sandbox app does not have full-access to every aspect of the machine. For example you cannot read/write to any location on the machine. Your app is limited to specific folders such as Downloads, Music, Pictures, etc. There are additional [Temporary Entitlement Exceptions](https://developer.apple.com/library/mac/documentation/Miscellaneous/Reference/EntitlementKeyReference/Chapters/AppSandboxTemporaryExceptionEntitlements.html#//apple_ref/doc/uid/TP40011195-CH5-SW1) that allow you to access files outside of these areas. Temporary exceptions come with their own requirements, for example the user must specifically select a location with an Open File dialog. You app may then have temporary permission to that location.

If your app attempts to access a feature or permission for which you have not specified entitlements, then the operating system will block the operation and your app will throw an error or crash. However you will not see these errors in your debug build, so it is important that you test your applications production MAS build before submitting it to the App Store.

Good Luck!
---

