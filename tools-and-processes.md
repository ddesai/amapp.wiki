# Tools & Processes

## Code Version control and reviews 
* Use github for version control 
* Download and use SourceTree for git management - https://www.atlassian.com/software/sourcetree/overview
* **git references** - https://github.com/ddesai/amapp/wiki/references#git-references

## Commit process
* We follow the FORK/PULL-REQUEST model. 
* Each developer will fork from this repo and after the updates, will do a PR to ddesai/amapp - "master" branch 
* How to do PR: https://help.github.com/articles/using-pull-requests/ 
* e.g. john/amapp is forked from ddesai/amapp. John may work on a feature - e.g. feature/notification branch. He would push his branch in john/amapp/branch/feature/notification and then do a PR from john/amapp/branch/feature/notification into ddesai/amapp/branch/master. 
* Currently we dont have "develop" branch different from "master", since we dont yet have an app in the app-store (released). Once we have the release, we will create and use "develop" branch for regular development, while "master" branch will always stay in sync with LIVE/Released code.

***

## Dev tools
### Eclipse
* http://developer.android.com/sdk/installing/installing-adt.html

### Android Studio
* http://developer.android.com/sdk/index.html
* moving our dev infra from Eclipse to Android Studio soon

***

## Communication
### Whatsapp
* Download and use it on Mobile (iOS/Android)
* Set it up in Chrome Browser - using the plug-in
https://chrome.google.com/webstore/detail/whatschrome/bgkodfmeijboinjdegggmkbkjfiagaan

### Team Viewer
* Download it on the laptop and use it for screen sharing
http://www.teamviewer.com/en/index.aspx 

***

## Reporting Issues 
* Use github issues to file and report issues - https://github.com/ddesai/amapp/issues
* attach/include the device logs when possible

***

## How to get the device logs
### Android SDK
* If you dont have Android dev env, get the SDK from here - http://developer.android.com/sdk/index.html#Other
* http://developer.android.com/tools/help/adb.html#Enabling
* use adb tool to get the device logs
* Sample steps are here: https://gist.github.com/ddesai/66ccf9a62147e2d59043
* This Youtube video shows the process -- https://www.youtube.com/watch?v=wv1x24CZrvY

### Using Android adb-fastboot
* https://code.google.com/p/adb-fastboot-install/
* Once you download and install, you should get the adb tools and then you could follow the same steps as mentioned above in the "Android SDK" section to get the logs. 