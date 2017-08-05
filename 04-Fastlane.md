- Section `01` [Introduction](https://github.com/igorlamos/udemy-fastlane/wiki/01-Introduction)
- Section `02` [Let's Get Started](https://github.com/igorlamos/udemy-fastlane/wiki/02-Let's-Get-Started)
- Section `03` [React Native Application](https://github.com/igorlamos/udemy-fastlane/wiki/03-React-Native-Application)
- **Section `04`** [**Fastlane**](https://github.com/igorlamos/udemy-fastlane/wiki/04-Fastlane)
- Section `05` [Fastlane for iOS](https://github.com/igorlamos/udemy-fastlane/wiki/05-Fastlane-for-iOS)
- Section `06` [Fastlane for Android](https://github.com/igorlamos/udemy-fastlane/wiki/06-Fastlane-for-Android)
- Section `07` [Bitrise](https://github.com/igorlamos/udemy-fastlane/wiki/07-Bitrise)
- Section `08` [Bitrise for iOS](https://github.com/igorlamos/udemy-fastlane/wiki/08-Bitrise-for-iOS)
- Section `09` [Bitrise for Android](https://github.com/igorlamos/udemy-fastlane/wiki/09-Bitrise-for-Android)
- Section `10` [Screenshots](https://github.com/igorlamos/udemy-fastlane/wiki/10-Screenshots)
- Section `11` [Advanced](https://github.com/igorlamos/udemy-fastlane/wiki/11-Advanced)
- Section `12` [Conclusion](https://github.com/igorlamos/udemy-fastlane/wiki/12-Conclusion)


# Section `04` Fastlane

- Lecture **`01`** [Overview](#lecture-01-overview)
- Lecture **`02`** [Code Signing Guide](#lecture-02-code-signing-guide)
- Lecture **`03`** [Pre-installation Steps](#lecture-03-pre-installation-steps)
- Lecture **`04`** [Fastlane Installation](#lecture-04-fastlane-installation)


## Lecture `01` Overview

[**Fastlane**](https://fastlane.tools/) is the easiest way to automate beta deployments and releases for your iOS and Android apps. It handles all tedious tasks, like dealing with code signing and releasing your application (with generating screenshots, uploading app's metadata etc.).

### Meet the fastlane family

#### iOS
- [**`produce`**](https://github.com/fastlane/fastlane/tree/master/produce): Create new iOS app on iTunes Connect and Dev Portal
- [_`spaceship`_](https://github.com/fastlane/fastlane/tree/master/spaceship): Ruby library to access the Apple Dev Center and iTunes Connect
- [_`cert`_](https://github.com/fastlane/fastlane/tree/master/cert): Automatically create and maintain iOS code signing certificates
- [_`sigh`_](https://github.com/fastlane/fastlane/tree/master/sigh): Create, renew, download and repair provisioning profiles for your iOS app
- [**`match`**](https://github.com/fastlane/fastlane/tree/master/match): Easily sync your certificates and profiles across your team using Git
- [`snapshot`](https://github.com/fastlane/fastlane/tree/master/snapshot): Automate taking localized screenshots of your iOS app on every device
- [`frameit`](https://github.com/fastlane/fastlane/tree/master/frameit): Quickly put your screenshots into the right device frames
- [`boarding`](https://github.com/fastlane/boarding): The easiest way to invite your TestFlight beta testers
- [**`pilot`**](https://github.com/fastlane/fastlane/tree/master/pilot): The best way to manage your TestFlight testers and builds from your terminal
- [**`gym`**](https://github.com/fastlane/fastlane/tree/master/gym): Building your iOS apps has never been easier
- [`scan`](https://github.com/fastlane/fastlane/tree/master/scan): The easiest way to run tests for your iOS app
- [`precheck`](https://github.com/fastlane/fastlane/tree/master/precheck): Check your app using a community driven set of App Store review rules to avoid being rejected
- [`deliver`](https://github.com/fastlane/fastlane/tree/master/deliver): Upload your iOS app with screenshots & metadata to the App Store
- [_`pem`_](https://github.com/fastlane/fastlane/tree/master/pem): Automatically generate and renew your push notification profiles for iOS app

#### Android
- [`screengrab`](https://github.com/fastlane/fastlane/tree/master/screengrab): Automate taking localized screenshots of your Android app on every device
- [`supply`](https://github.com/fastlane/fastlane/tree/master/supply): Upload your Android app with its metadata to Google Play Store

### Links
- https://fastlane.tools
- https://docs.fastlane.tools
- https://github.com/fastlane/fastlane

### Why use Fastlane?
- Save days of preparing application submission and releasing the application
- Don't rely on one person releasing updates.
- Increase software quality and reaction time with more frequent and smaller releases.
- Ship your mobile application from any computer or server.


## Lecture `02` Code Signing Guide

[`https://codesigning.guide`](https://codesigning.guide/)

A best practices guide on how to manage certificates and provisioning profiles in your development team.

See also [Apple's docs](https://developer.apple.com/support/code-signing/) for more info.


## Lecture `03` Pre-installation Steps

### Setup separate Apple ID for Fastlane

Best practice is to [create separate Apple ID](https://appleid.apple.com/account) for your Fastlane deployments. I have devised a fictitious identity called **Linda** to do automated such tasks for me. Her email is `linda@be.plus`, so I've created an Apple ID for her with this email. After you have created separate Apple ID, you have to do the following:

- Invite this user to your Team at **Apple Developer Portal** as an **Admin**. Login to [**Apple Developer Portal**](https://developer.apple.com/account), select "**People**" in the left menu and click "**Invite**" blue button in the middle-top of the screen. Enter Apple ID email address that was just created in the "**Invite as Admin**" textbox. You have to confirm the invitation in the email sent to this email address.
- Add this user to [**iTunes Connect**](https://itunesconnect.apple.com) in the "**Users and Roles**" as an "**App Manager**" for "**All apps**".


### Create new PRIVATE repository for holding Apple certificates

As discussed in the previous [Lecture](#lecture-02-code-signing-guide), you have to create a separate **PRIVATE** Git repository, which will be holding your certificates and provisioning profiles for iOS Code Signing. I will use it later in this course. **Important note here**: **You need only one repository for this purpose for all your projects, not separate one for each of your projects**. For example, I'm using: [`https://github.com/beplus/apple-certificates`](https://github.com/beplus/apple-certificates). In this repository, I have all certificates and all provisioning profiles for all of my mobile apps.


### Create separate VCS account for Fastlane

I've created **Linda Bot** ([`https://github.com/linda-bot`](https://github.com/linda-bot)). Using this account, you will be working with your Git repositories - either project's or the special one for Apple certificates.

Setup access to your Git repositories **using this newly created account** from your computer using SSH.

1. Generate SSH key:
   ```bash
   ssh-keygen -t rsa -b 4096 -C "linda@be.plus"
   ```
1. Add the key to SSH agent (if you want to access Github from your local computer):
   ```bash
   # Start the ssh-agent in the background.
   eval "$(ssh-agent -s)"

   # Add your SSH private key to the ssh-agent.
   ssh-add -K ~/.ssh/linda@be.lus-id_rsa
   ```
1. Copy the contents of **Public Key** to Clipboard
   ```bash
   # Copy the contents of the linda@be.lus-id_rsa.pub file to your clipboard.
   pbcopy < ~/.ssh/linda@be.lus-id_rsa.pub
   ```

#### GitHub

You can find a simple guide for **Github** here:
- https://help.github.com/articles/connecting-to-github-with-ssh/

1. Add your new SSH public key to your Github account: **Github** > **Settings** > **SSH and GPG keys** > **New SSH key** > paste the contents from Clipboard > **Add SSH key**.
1. Add the separate user account (Linda for me) as a collaborator with **Write** access to your repositories (project & Apple certificates).

#### Gitlab

You can find a simple guide for **Gitlab** here:
- https://docs.gitlab.com/ce/ssh/README.html
- https://about.gitlab.com/2014/03/04/add-ssh-key-screencast

1. Add your new SSH public key to your Gitlab account: **Gitlab** > **Settings** > **SSH keys** tab > paste the contents from Clipboard to Textarea and provide **Title** > **Add key**.
1. Add the separate user account (Linda for me) as a collaborator with **Write** access to your repositories (project & Apple certificates).


#### Bitbucket

You can find a simple guide for **Bitbucket** here:
- https://confluence.atlassian.com/bitbucket/add-an-ssh-key-to-an-account-302811853.html

1. Add your new SSH public key to your Bitbucket account: **Bitbucket** > **Bitbucket settings** > **SSH keys** in the left menu > **Add key** > paste the contents from Clipboard to Textarea and provide **Label** > **Add key**.
1. Add the separate user account (Linda for me) as a collaborator with **Write** access to your repositories (project & Apple certificates).


## Lecture `04` Fastlane Installation

**DO NOT INSTALL FASTLANE GLOBALLY**

It is recommended that you use a `Gemfile` to define your dependency on **Fastlane**. This will clearly define the used **Fastlane** version, and its dependencies, and will also speed up using **Fastlane**.

Do the following steps in both `./ios` and `./android` directories.

1. Install [bundler](https://bundler.io) using `sudo gem install bundler`
2. Create a `./Gemfile` in the root directory of your iOS / Android project with the following content
   ```ruby
   source "https://rubygems.org"

   gem "fastlane"
   ```
3. Run `[sudo] bundle update` and add both the `./Gemfile` and the `./Gemfile.lock` to version control.
4. Every time you run **Fastlane**, use `bundle exec fastlane [lane]`
5. On your CI (we will cover it later using **Bitrise**), add `[sudo] bundle install` as your build step before using **Fastlane**.
6. To update **Fastlane**, just run `[sudo] bundle update`
