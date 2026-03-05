# Installing Photoshop CS6 on Linux using Bottles

This tutorial will cover how to setup and run Photoshop CS6 on Linux using Bottles. This tutorial is designed for people who may be new to using Linux.

This tutorial is based on pomcomic's [How to install and use Clip Studio Paint on Linux (using Bottles)](https://github.com/pomcomic/CSP-on-Linux) tutorial.

## Expectation of Using Photoshop CS6 on Linux

Please note that this is not a flawless experience.

If you need basic photo manipulation with a comfortable UI, using Bottles to run CS6 on Linux should suffice.

If you're interested in using Photoshop CS6 as your primary drawing or art application, the experience is not ideal. See "3.3 Tablet Pen Draws Straight Lines" down below.

## 1. Prerequisites

Before we begin, we'll need to gather and install a few things first.

### 1.1 Flatpak

Flatpaks are a convenient way for developers to package their software in a way that can run on different Linux distributions. For this tutorial, we'll need to ensure that Flatpak is installed on the system. 

Most Linux distros come with it by default. If you would like to double-check, open up a terminal ("Command Prompt" in Windows terms) and run the following command:

`whereis flatpak`

If it returns something like this:

`flatpak: `

Then flatpak is not installed and will need to be in order to continue.

To install Flatpak, enter one of the following commands into a terminal window depending on your distro:

**Debian/Ubuntu based distros (e.g. Linux Mint, Ubuntu, POP!_OS)**

`sudo apt install flatpak`

**Fedora/Fedora based distros (e.g. Nobara)**

`sudo dnf install flatpak`

**Arch/Arch based distros (e.g. CachyOS, EndeavourOS, Manjaro)**

`sudo pacman -S flatpak`

### 1.2 Bottles

Now that you've confirmed Flatpak is installed, or installed it yourself, you'll need to install Bottles.

Bottles is a program that helps us setup, organize, and easily run Windows applications on Linux. Under the hood, Bottles uses a compatibility layer called Wine in order to translate Windows applications to something that Linux can understand.

The simplest way to install Bottles is to check your distro's app store, such as Software Manager in Linux Mint.

If you can't find it there, [you can click here to go to to their site and download the Flatpak directly.](https://usebottles.com/download/)

### 1.3 Photoshop CS6 Installer

You'll need a copy of the Photoshop CS6 installer from an installation CD or some other means of installing it.

### 1.4 Flatseal

Typically, Flatpaks run in their own little world blissfully unaware of the files and software on the computer. This is referred to as being run in a "sandbox."

In the case of Bottles, we'll want it to access certain files and folders, such as our Pictures or Documents folders. 

Flatseal is a convenient way of giving permission to a Flatpak to go outside its sandbox.

##### 1.4.1 Download and Install Flatseal

To download Flatseal, you can either check your distro's app store, or [you can click here to go to their site and download the Flatpak directly.](https://flathub.org/en/apps/com.github.tchx84.Flatseal)

##### 1.4.2 Configure Bottles in Flatseal

Run Flatseal

Click on **Bottles** on the left-hand sidebar

Scroll down to the **"Filesystem"** section

What you do next depends on what category you fall under

**A. "I'm not concerned with security, just get me Photoshop with as little hassle as possible"**

If this is you, then you can simply enable the **"All system files"** checkbox. This will allow Bottles to access all of the files and folders on your computer.

**B. "I do care about security and want to sandbox Bottles**

If this is you, then you'll need to add each folder you want Bottles to have access to individually by going to **"Other files"** and clicking the folder icon with a "+" sign. 

**This should include both folders that you may want to access files from, and the folder you have your Photoshop installation files in.**

(If you're using a Photoshop installation CD, this may be under `/media/`)

## 2. Setting Up Photoshop in Bottles

Open up Bottles. If this is your first time using it, skip through the tour.

### 2.1 Installing the Caffe Runner

"Runners" are different versions of the Wine compatibility layer that we can use to translate Windows applications for Linux to run. Each runner has different purposes. 

For our purposes, we want to install Caffe.

1. Click on the hamburger (≡) icon in the upper-right
2. Click "Preferences"
3. Click on the "Runners" tab
4. Click on "Caffe"
5. Click on the download button next to `Caffe-9.2`
6. Once that's installed, click on the "X" in the upper-right to go back to the home screen.

### 2.2 Creating the Bottle

1. At the home screen, click the "+" button in the upper-left
2. Name it whatever you would like. For this tutorial we'll call it `Photoshop CS6`
3. Select "Custom"
4. Change the "Runner" to `Caffe-9.2`
5. Click "Create" in the upper-right

### 2.3 Configuring the Bottle

Once the bottle is created, we'll need to configure it

##### 2.3.1 Setting the Compatibility Mode

1. Click the name of the Bottle you just created
2. Scroll down to "Settings"
3. Scroll down to the "Compatibility" section
4. Change "Windows Version" to `Windows XP`

##### 2.3.2 (OPTIONAL) Managing Drives

You can assign a folder on your computer to appear as a specific drive letter in Photoshop. For example, you can assign your Pictures folder to appear as the D: drive when selecting files in Photoshop. 

This may be helpful when trying to quickly access certain folders from within Photoshop.

1. If you're not there already, scroll down to the "Compatibility" section
2. Scroll down to and click on "Manage Drives"
3. Next to "Letter", select which drive letter you want to use (e.g. D) and click the checkmark
4. Click the folder icon next to your new drive letter
5. Select the folder you want this drive letter to open up to (e.g. Pictures)

### 2.4 Downloading Dependencies

If you're still in the Settings menu, click the "<" button in the upper-left to go back to the Bottle's configuration page.

From there, click on "Dependencies"

Download the following dependencies:
* allfonts
* atmlib
* msxml3

### 2.5 Installation

If you're still at the Dependencies menu, click the "<" button in the upper-left to go back to the Bottle's configuation page.

1. At the top of the Bottle's configuration page, click **"Run Executable..."**
2. Go to your Photoshop Installation folder
3. Select **"Set-up.exe"** (this may be in the "Adobe CS6" folder)
4. If you don't have a serial number, choose "Try"
5. Proceed with the installation process

You can install either the 64-bit or 32-bit versions. I haven't noticed any particular difference between them.

After the installation process is complete, return to the Bottle's configuration page. 

You should now see an option called "Photoshop" with a play button next to it. To launch Photoshop, click the play button.

### 2.6 (Optional) 32-Bit Shortcut

If you'd like to use the 32-bit version of Photoshop CS6, you'll need to add a shortcut.

1. In the Bottle's configuration page, click **"+ Add Shortcuts..."**
2. Navigate to drive_c > Program Files (x86) > Adobe > Adobe Photoshop CS6
3. Select "Photoshop.exe" and click "Add" in the bottom-right

Rename the new shortcut if necessary 
1. Click the 3 vertical dots next to the play button
2. Click "Rename..."

You can now use this option to launch the 32-bit version of Photoshop CS6

## 3. Troubleshooting and Known Issues

### 3.1 The Photoshop Installer Crashes While Initializing

If the Photoshop installer is crashing before you get to the screen where you can choose to install/try the software ensure the following:

1. Make sure Bottles has access to *all* of the Photoshop installer files using Flatseal (You can temporarily give it system access if you're struggling with this)
2. Make sure you have all of the dependencies installed, especially `msxml3`

### 3.2 Photoshop Freezes at Splash Screen ("Measuring Memory")

Sometimes Photoshop will get stuck at certain points in the splash screen. The most common seems to be "Measuring Memory." 

I recommend waiting a few minutes to see if it starts up on its own, but if it doesn't, you may need to kill the process and re-launch.

Doing this will vary depending on your distro. For Ubuntu and Linux Mint, you can open the System Monitor application, find `Photoshop.exe` in "Processes" and click "End Process."

### 3.3 Tablet Pen Draws Straight Lines

I'm not sure if there's a direct fix for this, however I have noticed that if I launch Photoshop _first_ and _then_ plug in/turn on my tablet I get better results.

If anyone knows a better solution please let me know!

### 3.4 Photoshop Crashes When Moving UI Panel Elements

Photoshop will crash if you try and move around UI panel elements (e.g. brushes panel) No solution yet.

### 3.5 Photoshop Crashes When Using "Open With"

Photoshop will crash if you try to open a file using "Open With". No solution yet.
