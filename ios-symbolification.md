There are some simple bash build scripts in `bin/build-{ios,android}.sh` which are partitioned into a two step build process to emulate a 3rd party framework consumer.  The first pass will build a shared library (a "framework" for iOS) using CMAke (polly is used to convert the iOS *.dylib to a framework in a post-build step), and.  The second pass will create a simple test app that uses the shared library or framework.  We will look at both iOS and Android re-symbolification.  Let's start with iOS.

### iOS build

Currently, the framework must be embedded in the application project manually through Xcode.  Since those “copy” fields aren’t mapped to attributes, I don’t know if that can be automated easily.  For now, we will need to finish the framework ingestion manually.

Let's start with the build script itself.  You will need to obtain your iOS identity for code signing to work:

```
cd symbolification
export MY_IOS_IDENTITY="iPhone Developer: You Name (XXXXXXXXXX)"
./bin/build-ios.sh
```

If you run `tree mylib/_framework`, you should see something like this:

```
tree mylib/_framework/
mylib/_framework/
└── ios-10-1-dep-8-0-hid-sections
    └── mylib.framework
        ├── Headers
        │   ├── mylib.hpp
        │   └── mylib_export.h
        ├── Info.plist
        ├── _CodeSignature
        │   └── CodeResources
        └── mylib
```

There will also be a CMake generated Xcode project in the build tree of the sample app:

```
yourapp/_builds/ios-10-1-dep-8-0-hid-sections/yourapp.xcodeproj
```

You will need to open this to finish the import of the framework.

1. File -> Add Files To Your App : `mylib/_framework/${TOOLCHAIN}/mylib.framework`
2. Target = yourapp; General -> Embed Binaries -> + -> `mylib.framework`

Note: http://stackoverflow.com/a/39714542

You can then run the project and it should call some functions in the framework that lead to a crash.  Ideally, this will leave a `*.stack` file.