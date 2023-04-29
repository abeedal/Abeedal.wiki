Setting up Local Machine (iOS)


Machine with a Mac OS

xcode 13.1 (Release version) - [Xcode Releases](https://xcodereleases.com/) 

Latest codebase of “janus-frontend-mobile” - https://bitbucket.spotlightsportsgroup.com/projects/JP-F/repos/janus-frontend-mobile/browse

 

Removing any existing xcode files from machine from older installation:

Go to your Applications folder.

Drag the xcode icon to your trash.

Clean up your Trash bin.

 

It is very unlikely every command will delete something, but it’s important to run through them all as any existing xcode traces can lead to knock on effects when building on xcode 13.1

 

This removes the main application, next is to remove the associated files:

Launch Finder on your Mac.

From the menu, go ahead and click Go.

After that, go ahead and go to Folder.

Go to ~/Library/Developer/.

After that, look for the Developer folder.

Once you find that folder, delete it.

 

Remove the things xcode leaves behind:

Launch Terminal on your Mac.

Run this access sudo /Developer/Library/uninstall-devtools --mode=all.

Enter and confirm your admin password.

At this point, the script will run on your Mac. Wait for it to finish.

Once the script is done running, go ahead and quit the Terminal.

 

 Removing the build tools:

Find the tool in this directory "/Library/Developer/CommandLineTools" and delete it.

Launch the Terminal, enter this command "sudo rm -rf /Library/Developer/CommandLineTools" and hit enter to remove it.

You also need to reset the default command-line tools by entering this command "sudo xcode-select -r"

 

Finally check that all traces of xcode are gone from the system:

Search ~/Library/Caches/com.apple.dt.Xcode file on Mac.

If you found out that there are some files left, you can go ahead and simply clean up the folder

 

Setting up xCode 13.1 
First things first you will have to make a dummy project 

Create a new project > app > Enter any product name & bundle ID > Next > Select a directory > Next

From here we want to enter “preferences” Which can be navigated to by clicking the xCode icon in the top left when the window is in focus


Next you will want to select the “components” tab


From here simply download “iOS 14.4 Simulator”

 

Building iOS locally
The next step in the process is to clone/update and open the repo “janus-mobile-test”

Now the repo is cloned simply navigate to your IDE’s terminal to execute some commands from the project root

(Please note: If you do not have the file iOS_Build_Prep.sh) Please contact one of the SDET team and this can be provided

First thing we run is:


./iOS_Build_prep.sh
Run this command if you see a permission denied error and then retry the above:
chmod 777 ./iOS_Build_prep.sh

When this has resolved and finished running the next thing to run is 


   react-native start --reset-cache
It is important to note this needs to exist on it’s own thread from here on. So a new Terminal window will be required to finish the process.

The final command to run is:


react-native run-ios --scheme "dev" --configuration "Dev.Debug" --simulator="iPhone 12 (14.4)"
Once this is complete the app should be built onto a simulator running OS version 14.4 (Appium friendly)