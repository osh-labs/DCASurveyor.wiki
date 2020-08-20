# Getting Started with DCA Surveyor
This guide is intended to get you off the ground quickly and begin collecting basic data.
## What is DCA Surveyor Really?
DCA Surveyor is an application developed for FileMaker, a relational database package. In brief, the DCA Surveyor application acts as a front end for a relational database working behind the scenes to store all of the site data. All data, including samples, photos, and notes, relate back to individual units and buildings to allow for sorting and report generation.

DCA Surveyor is distributed in a FileMaker package that contains both the software and any data that is collected. This package can then be backed up to cloud storage, transferred between devices, or loaded in to the FileMaker desktop app. At this time, DCA Surveyor only supports the collection of data for a single site. This means that a new DCA Surveyor package will be required for each site. This process is discussed below.

## Hardware/Software Requirements
DCA Surveyor, as part of the FileMaker ecosystem, must run inside either FileMaker Pro, the desktop app, or FileMaker Go, the iOS mobile app. DCA Surveyor is optimized for iPads, but can also be run on iPhones. Unfortunately, FileMaker Go is not supported on Android or Windows devices.
>Required software:
> * iOS Version 12.1 or later
> * Requires FileMaker Go 18
> * Requires a valid Apple ID to download FileMaker Go
> * Requires cloud storage (iCloud, Dropbox, etc.) or an email account to export data and reports

## iPad Basics
Using DCA Surveyor involves using native iPad applications, such as _Safari, Mail, Files, and Dropbox_ to navigate the iPad file system, download the current version of DCA surveyor, and manage exported data. A good working knowledge of the basics of iPad OS is important to use DCA Surveyor quickly and efficiently. For guidance in learning and using iPad OS, please view the [iPad User Guide](https://support.apple.com/en-gb/guide/ipad/welcome/ipados) published by Apple.

## Installing FileMaker Go
FileMaker Go can be installed by searching the App Store fore FileMaker Go 18, or by clicking the below link:
[App Store Link](https://apps.apple.com/us/app/filemaker-go-18/id1438460792)

Download the FileMaker Go 18 app:

<img src="https://raw.githubusercontent.com/cleeUC/DCASurveyor/master/docs/img/Get%20FileMaker%20go.png" width="300">

## Downloading and Saving the DCA Surveyor Package
To download the latest release of DCA Surveyor, navigate to the _Releases_ page in mobile Safari on the iPad:
[https://github.com/cleeUC/DCASurveyor/releases](https://github.com/cleeUC/DCASurveyor/releases)

Select the most current release, and click on the appropriate _.fmp12_ package to download it.

<img src="https://raw.githubusercontent.com/cleeUC/DCASurveyor/master/docs/img/Releases.png" width="300">
<br>
<img src="https://raw.githubusercontent.com/cleeUC/DCASurveyor/master/docs/img/Download.png" width="300">

After the download is complete, it can be viewed under the _Downloads_ menu of mobile Safari. Click on the magnifying glass icon to open the _Downloads_ folder in Files.

<img src="https://raw.githubusercontent.com/cleeUC/DCASurveyor/master/docs/img/Downloads.png" width="300">

## Opening DCA Surveyor in FileMaker Go
Once it is downloaded, the DCA Surveyor package can be opened in FileMaker Go by a long press (press and hold) on the DCA Surveyor package to open the context menu. Then, select _Share_. Then, scroll through the list of available apps, and select _Copy to FileMaker Go_. (Note- this behavior is common to all files within the Files app. This is the main way that files are moved between apps in iOS.)

<img src="https://raw.githubusercontent.com/cleeUC/DCASurveyor/master/docs/img/Share.png" width="200">
<img src="https://raw.githubusercontent.com/cleeUC/DCASurveyor/master/docs/img/Copytofilemaker.png" width="300">

## Starting A New Unit
At this point, the DCA Surveyor app will open in FileMaker. If this is your first time running this instance of DCA Surveyor, you may be greeted with a splash screen containing app information, a link to the help tab, and release notes. Dismiss this dialog to begin.

Before you can enter any data, you must set up the personnel who will be using the app, and define a new site. This can be done in the _Administration_ tab.

<img src="https://raw.githubusercontent.com/cleeUC/DCASurveyor/master/docs/img/Administration.png" width="400">

Follow the appropriate dialogs to define personnel and sites for the project.

_**Note:** DCA Surveyor does NOT support multiple sites within a single instance. Changing the name or attributes associated with the site will affect all records in the database. Additionally, a single employee must be selected as the "employee of record" for the entire site. The name and signature of this "employee of record" will be used on chain-of-custodies and will be contained in the output Excel files._

<img src="https://raw.githubusercontent.com/cleeUC/DCASurveyor/master/docs/img/Createpersandsite.png" width="200">

After setting up a site and the appropriate personnel, begin the data collection process by selecting the _Start a New Unit_ button. This will create the first record, allowing the entry of data.

<img src="https://raw.githubusercontent.com/cleeUC/DCASurveyor/master/docs/img/readytouse.png" width="400">

**That's it!**

You're up and running!. I promise that this step will be easier for the next site now that the app is installed and you know what do do.









