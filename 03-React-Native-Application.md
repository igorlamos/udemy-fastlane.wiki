- Section `01` [Introduction](https://github.com/igorlamos/udemy-fastlane/wiki/01-Introduction)
- Section `02` [Let's Get Started](https://github.com/igorlamos/udemy-fastlane/wiki/02-Let's-Get-Started)
- **Section `03`** [**React Native Application**](https://github.com/igorlamos/udemy-fastlane/wiki/03-React-Native-Application)
- Section `04` [Fastlane](https://github.com/igorlamos/udemy-fastlane/wiki/04-Fastlane)
- Section `05` [Fastlane for iOS](https://github.com/igorlamos/udemy-fastlane/wiki/05-Fastlane-for-iOS)
- Section `06` [Fastlane for Android](https://github.com/igorlamos/udemy-fastlane/wiki/06-Fastlane-for-Android)
- Section `07` [Bitrise](https://github.com/igorlamos/udemy-fastlane/wiki/07-Bitrise)
- Section `08` [Bitrise for iOS](https://github.com/igorlamos/udemy-fastlane/wiki/08-Bitrise-for-iOS)
- Section `09` [Bitrise for Android](https://github.com/igorlamos/udemy-fastlane/wiki/09-Bitrise-for-Android)
- Section `10` [Screenshots](https://github.com/igorlamos/udemy-fastlane/wiki/10-Screenshots)
- Section `11` [Advanced](https://github.com/igorlamos/udemy-fastlane/wiki/11-Advanced)
- Section `12` [Conclusion](https://github.com/igorlamos/udemy-fastlane/wiki/12-Conclusion)


# Section `03` React Native Application

- Lecture **`01`** [Why to Start from Scratch](#lecture-01-why-to-start-from-scratch)
- Lecture **`02`** [Create the Application](#lecture-02-create-the-application)
- Lecture **`03`** [Fine-Tune Your Application](#lecture-03-fine-tune-your-application)
- Lecture **`04`** [Test Your Changes](#lecture-04-test-your-changes)


## Lecture `01` Why to Start from Scratch

_Transcript_

Yes, I know with a probability bordering on the certainty that you already have your own **React Native** application. Great! You have an experience and that's more than good. **But** ...

Let's go through this course with my **Example** application. If you are familiar with **React Native**, **react-native-cli**, **React Packager** and all related tools, feel free to skip this Section. Just download my **Example** application source code (and maybe investigate it in a few seconds).

**WHY?** That's simple. Let's concentrate primarily on **Fastlane**, not on potential problems that may arise during your application integration. Once you understand **Fastlane**, the integration of your custom application will be a matter of minutes. I promise. You will know that the **Fastlane** setup is fine and you can better solve a few (potential) inconsistencies in your own application.

So the basics are clear, let's go on ...


## Lecture `02` Create the Application

**React Native** is distributed as two `npm` packages, `react-native-cli` and `react-native`. The first one is a lightweight package and should be installed globally (`npm install -g react-native-cli`), while the second one contains the actual **React Native framework code** and is installed locally into your project when you run `react-native init`.

- [`https://facebook.github.io/react-native/docs/understanding-cli.html`](https://facebook.github.io/react-native/docs/understanding-cli.html)

**`react-native-cli`** is a shell for accessing the CLI embedded in the **React Native** of each project. Your commands and their effects are dependent on the version of the module of `react-native` **in context of the project**.

`react-native-cli` this is the most basic way to create an empty **React Native** project, so let's try it:

1. Install `react-native` CLI _(these commands will update it if you have the CLI already installed)_:
   ```bash
   npm install -g react-native-cli
   # or 
   yarn global add react-native-cli
   ```

2. Create `react-native` Project _(this command will create an `UdemyFastlane` folder in the folder where the command was executed)_:
   ```bash
   react-native init UdemyFastlane && cd UdemyFastlane
   ```

3. _Optional_. You can test it by using:
   ```bash
   react-native run-ios
   # or
   react-native run-android
   ```

   Alternatively opening the `./ios/UdemyFastlane.xcodeproj` in **XCode** and hitting the "**Run**" button. 

   **Note**: Easiest way to test Android project is by having **Android Emulator** opened (or Android device connected). To run Android emulator, simply issue the following command:

   ```bash
   /usr/local/share/android-sdk/emulator/emulator -no-boot-anim -avd <AVD_Name>
   ```
   
   _**AVD_NAME** stands for a name of your Android Virtual Device configured._


### Alternative way by using `create-react-native-app`

- [`https://facebook.github.io/react-native/blog/2017/03/13/introducing-create-react-native-app.html`](https://facebook.github.io/react-native/blog/2017/03/13/introducing-create-react-native-app.html)
- [`https://github.com/react-community/create-react-native-app`](https://github.com/react-community/create-react-native-app)

1. Install `create-react-native-app`:
   ```bash
   npm install -g create-react-native-app
   # or 
   yarn global add create-react-native-app
   ```

2. Create `react-native` Project:
   ```bash
   mkdir UdemyFastlane && cd UdemyFastlane && create-react-native-app . 
   # or 
   create-react-native-app UdemyFastlane && cd UdemyFastlane
   ```

   Create React Native App script creates React Native App with usage of **Expo**. You can learn more about Expo [here](https://expo.io). In this course, I would like to show you how to build and automate those builds without using Expo (and their builds), so we will `eject` from `create-react-native-app` and do not use Expo at all (which will, by the way, create nearly identical project to the one created in the previous Lesson).

3. Run `yarn eject` and answer "React Native: I'd like a regular React Native project." to first question "How would you like to eject from create-react-native-app?" Respond adequately to the rest of the questions provided.


## Lecture `03` Fine-Tune Your Application

`react-native-cli` automatically generates a proper `.gitignore` file so you commit only required files to your repository.

**Note**: If you are on a Mac OSX, do not add `.DS_Store` file to your Project's `.gitignore` file. You should have this file added in your Global `.gitignore` file. To find out how to create one, take a look [here](https://help.github.com/articles/ignoring-files/#create-a-global-gitignore). The same situation is for `.idea` directory for users with some kind of IntelliJ IDEs.

I pay attention to details, so I'am going to make some "tweaks" to our current Project's structure and some of the files.

1. Open the project in your favourite editor (I am using **Atom**), so: `atom .`

1. I change Android `package` name to reflect our bundle identifier. In my case, I will use `io.beplus.udemy.fastlane`.

   - Move `./android/app/src/main/java/com/udemyfastlane` to `./android/app/src/main/java/io/beplus/udemy/fastlane`
   - Change `package com.udemyfastlane` to `io.beplus.udemy.fastlane` in `MainActivity.java` and `MyApplication.java`
   - Change `package="com.udemyfastlane"` attribute in `AndroidManifest.xml` to `io.beplus.udemy.fastlane`
   - Change `applicationId com.udemyfastlane` to `applicationId io.beplus.udemy.fastlane` in `app/build.gradle`
   - _For consistency reasons only, change `package = "com.mysimpleapp"` to `package = "io.beplus.udemy.fastlane"` in `app/BUCK`

1. I do the same for **iOS** project in **Xcode**.

1. I make some cleanup in the **XCode** project ... this time, removing **tvOS** targets / schemes etc.

1. I will made some small changes to versions ... `react-native init` wrote **version** `0.0.1` into `package.json` file; for iOS project, you can see **Version** `1.0` in XCode; for Android project you can see **versionName** `1.0` in `app/build.gradle` file (and in `app/src/AndroidManifest.xml`). I'm using [Semantic Versioning](http://semver.org) ... Before the first production release, I will unify the versions to `0.1.0`.

   You can do it in **XCode** for **iOS** project. For **Android**, open `AndroidManifest.xml` file and remove:
   ```
   android:versionCode="1"
   android:versionName="1.0"
   ```

   You can safely remove this attributes as they will be added automatically when building, based on values stored in `build.gradle` file. Now, let's open `build.gradle` file in the `app` directory and set the same `versionName` as for **iOS**.

   I'll cover more on the versioning later.

Now, you have very simple & pure **React Native** project with consistent naming and versioning for both platforms.


## Lecture `04` Test Your Changes

You can test your project for both platforms using the following commands:
- `react-native run-ios` - for iOS project.
- `react-native run-android` - for Android project.

_alternatively_ to only build the projects:

- iOS:
  ```bash
  cd ios && xcodebuild clean build CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED="NO" CODE_SIGN_ENTITLEMENTS="" CODE_SIGNING_ALLOWED="NO" -project MySimpleApp.xcodeproj -configuration Debug -scheme MySimpleApp 
  ```
- Android:
  ```bash
  cd android && ./gradlew assembleDebug
  ```

**Make sure your builds succeed.** You'll avoid later troubleshooting.
