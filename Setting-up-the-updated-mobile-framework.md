Setting up the updated mobile framework



Prerequisites:

Node 16.18.1 (NVM is recommended but not required) 

Appium 2 

Android Studio (Electric eel)

Xcode 14^ or later 

 

Codebase:

The codebase can be found here -

 https://bitbucket.spotlightsportsgroup.com/projects/JP-Q/repos/rp-frontend-mobile-test-v2/browse 

Simply SSH clone the project. 

 

Set-ups:

Node - [Download | Node.js](https://nodejs.org/en/download/)  (16.18.1)

Nvm - nvm is setup via brew on mac  (nvm is only required if your work-load will require you to swap node versions between projects) 


brew install nvm
 

Appium 2 - Currently the easiest way to get appium 2 is to run this CLI command in your project  


npm install -g appium@next
To install the drivers:


appium driver install xcuitest
appium driver install uiautomator2
Full spec for driver install 


appium driver install --source=<sourceType> --package=<packageName> <installSpec>
Source - [Appium Pro: Installing Appium 2.0 and the Driver and Plugins CLI](https://appiumpro.com/editions/122-installing-appium-20-and-the-driver-and-plugins-cli) 

 

Android Studio - Easiest way to get Android studio is to head over to the link below and download

[Download Android Studio & App Tools - Android Developers](https://developer.android.com/studio)  - (Electric Eel min)

 

Xcode 14^ - Easiest way to get this is to download from xcodereleases (Link below)

[Xcode Releases](https://xcodereleases.com/)  (14.1 is the min version you should look to install)
ONLY INSTALL RELEASE VERSIONS

 

The version 2 clone was fundamentally a versioning change. Which means the approach towards executing tests is the same please see the following:

[Running mobile application tests](https://racingpost.atlassian.net/wiki/spaces/QA/pages/2641690660) 

 

IF YOUR SETTING A MACHINE UP FROM SCRATCH PLEASE COMPLETE THE FOLLOWING SETUP PAGES:

[Setting up local bash profiles](https://racingpost.atlassian.net/wiki/spaces/QA/pages/2950430771) 

[Setting up a local machine](https://racingpost.atlassian.net/wiki/spaces/QA/pages/2949972035) 

[Setting up a local Android emulator](https://racingpost.atlassian.net/wiki/spaces/QA/pages/2950496288)  (When you have Android studio installed)

[Setting up Local Machine (iOS)](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3002368054)  (When you have xcode 14^ installed)

[Setting up local Appium link to browserStack](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3024158736)  (When the framework is compiling)

[Setting up React Native Standalone Debugger](https://racingpost.atlassian.net/wiki/spaces/QA/pages/3334144003) (When the framework is compiling)