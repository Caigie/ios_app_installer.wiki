This ruby gem lets you install and delete Apps from iOS-devices

The methods are mostly copied from [mokagio/ios-deploy-gem](https://github.com/mokagio/ios-deploy-gem) and [phonegap/ios-deploy](https://github.com/phonegap/ios-deploy)


After installing the gem you can use the ios_app_installer command from command-line.


Following options are available:

  -u, --uninstall              uninstall an app (requires -b)

  -r, --reinstall              uninstall an app and then install an app (requires -b for uninstall and -p for install)

  -i, --isinstalled            check if the app is installed or not (requires -b)

  -d, --device <device_udid>   the id of the device to connect to (use all devices if not set?)

  -p, --path <bundle.app>      the path to the app bundle (.ipa) which should be installed

  -b, --bundle <bundle id>     specify bundle id


  use only -p or -p and -d to install an app


The device should be connected to your Mac via USB