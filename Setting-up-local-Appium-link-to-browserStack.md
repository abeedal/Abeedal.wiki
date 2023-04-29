Setting up local Appium link to browserStack


Setup & Usage instructions 
Follow the steps below to use BrowserStack with Appium Desktop:

Step 1: Upload your app

Upload your Android app (.apk file) or iOS app (.ipa file) to the BrowserStack servers using the REST API. Here is an example cURL request to upload your app using our REST API :


curl -u "<BrowserStack Username>:<Connection Key>" \
-X POST "https://api-cloud.browserstack.com/app-automate/upload" \
-F "file=@/path/to/app/file/app-dev-release.apk/ipa" \
Here is an 

example REST API response :


{
    "app_url":"bs://f7c874f21852ba57957a3fdc33f47514288c4ba4",
}
Please note the value of app_url in the REST API response (bs://f7c874f21852b.... in the above example). This value will be used later to set the app capability.

 

Step 2: Start new inspection session window on Appium Desktop

To open the inspection session Window Start Appium desktop server


Then click on the magnifying glass icon in the server terminal window


Once the inspector window session is open select “cloud Providers”  and then Select BrowserStack and select Done.

 

Step 3: Configure BrowserStack credentials on Appium Desktop

On the new session window, enter your BrowserStack username and access key. Obtain these credentials from BrowserStack’s [Account Settings](https://www.browserstack.com/accounts/settings) page.


Step 4: Configure desired capabilities and start session

Configure BrowserStack capabilities in the Desired Capabilities tab on Appium Desktop. Use the app_url value obtained in step 1 to set the app capability value. You also need to set the device value. Refer to [Capabilities reference](https://www.browserstack.com/app-automate/capabilities) page for a list of all supported capabilities.

For app-URl enter the value returned from the app upload in Step 1

EXAMPLE ANDROID:  


{
  "platformName": "Android",
  "platformVersion": "11.0",
  "deviceName": "Google Pixel 4",
  "app_url": "bs://<code goes here>", <e.g. bs://f7c874f21852ba57957a3fdc33f47514288c4ba4>  
  "browserstack.local": true
}

EXAMPLE iOS:


{
  "platformName": "iOS",
  "platformVersion": "14.4",
  "deviceName": "iPhone 12",
  "app_url": "bs://<code goes here>", <e.g. bs://f7c874f21852ba57957a3fdc33f47514288c4ba4> 
  "browserstack.local": true
}
Once the relevant capabilities are set up and saved then you need to ensure browserstack local is configured and running

Step 5: Install and connect browserstack.local (manual Set up)

First, you will need to download the Local binary. Choose one based on the operating system of your machine - [MAC OS Version Here](https://www.browserstack.com/browserstack-local/BrowserStackLocal-darwin-x64.zip), unzip the file that you downloaded and place the file where you can access it

Note: once downloaded you will need to open your system settings and add browserstack to your Deev tools or Mac OS will block its execution, with an error saying it cannot be analysed for malicious software:


 Once Browser stack has been given the appropriate permissions you will need to establish the Local Testing connection using the following command in terminal/command prompt:

 


/PATH/TO/Downloaded/Binary/BrowserStackLocal --key <USER_ACCESS_KEY>
 

Step 6: Start the Appium inspection session

Once the connection is up and running Select the relevant browserstack related capability set and click Start session. This will start the inspection session just as if it is running against a local emulator / device.

 

NOTE: you must use the Appium control/ interaction buttons to interact with the app as you do not have direct access to the device it is running on, this makes using this method of inspection a touch slower to use.

Examples of interactions; 


 tap/click the current element in the inspector (will be greyed out if a tap action is not valid for the selected element)

 


 Enter text to the selected field  (will be greyed out if a enter text action is not valid for the selected element)


Scroll
Allows user to select two points on the screen to invoke a scroll action of that size

 

 

NOTE: 
When set up correctly and running, this will use one of our parallel threads, which are limited to 2 Max, be sure you always disconnect from BrowserStack if you are not using it as you will block other tests / inspections sessions from running

Add label

Be the first to add a reaction



Write a comment…