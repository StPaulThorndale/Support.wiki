Typically, when a new computer is purchased, the following actions need to be taken:

# Table of Contents

- [Verify Operating System Version](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#verify-operating-system-version)
- [Typical Windows 10 Setup Questions and Answers](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#typical-windows-10-setup-questions-and-answers)
    - [Hi there](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#hi-there)
    - [Let's get connected](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#lets-get-connected)
    - [Get going fast/Customize settings](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#get-going-fastcustomize-settings)
        - [Personalization](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#personalization)
        - [Location](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#location)
        - [Connectivity and error reporting](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#connectivity-and-error-reporting)
        - [Browser, protection, and update](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#browser-protection-and-update)
    - [Who owns this PC?](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#who-owns-this-pc)
    - [Choose how you'll connect](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#choose-how-youll-connect)
    - [Create an account for this PC](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#create-an-account-for-this-pc)
    - [Welcome to Windows Hello!](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#welcome-to-windows-hello)
    - [Register and Protect](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#register-and-protect)
    - [Setup Complete](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#setup-complete)
- [Join Network Domain](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#join-network-domain)
- [Install Antivirus](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#install-antivirus)
- [Install Word Processing Software](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#install-word-processing-software)
- [Install Printers](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#install-printers)
- [Install Flowdock](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#install-flowdock)
- [Run Updates](https://github.com/StPaulThorndale/Support/wiki/New-Computer-Setup#run-updates)

***

# Verify Operating System Version

Typically any new computer purchased should either come with **Windows 10** preinstalled, or come with a DVD that will allow you to install **Windows 10**.

***

# Typical Windows 10 Setup Questions and Answers

When you receive a new computer with Windows 10 installed, typically it will ask you setup questions when it is first powered on. You should only need to answer these questions one time when it is first set up.

Use the table below as a guide when answering the questions. Below we attempted to split it up by section to make it easier to follow, but remember your setup may look a bit different:

## Hi there

Question|Answer
--------|------
**What's your home country/region?**|United States
**What's your preferred app language?**|English (United States)
**What keyboard layout would you like to use?**|US
**What time zone are you in?**|(UTC-06:00) Central Time (US & Canada)

## Let's get connected

Connect to the Wi-Fi network you will be using on a daily basis.

## Get going fast/Customize settings

Click **Customize settings**. Then for each section:

### Personalization

Question|Answer
--------|------
**Personalize your speech...**|Off
**Send typing and inking data...**|Off
**Let apps use your advertising ID...**|Off
**Let Skype (if installed) help you...**|Off

### Location

Question|Answer
--------|------
**Turn on Find My Device...**|Off

### Connectivity and error reporting

Question|Answer
--------|------
**Automatically connect to suggested...**|Off
**Automatically connect to networks...**|Off
**Automatically connect to hotspots...**|Off
**Send full error and diagnostic...**|Off

### Browser, protection, and update

Question|Answer
--------|------
**Use SmartScreen online services...**|On
**Use page prediction to improve reading...**|Off
**Get updates from and send...**|Off

## Who owns this PC?

Select **My work or school owns it** and click **Next**

## Choose how you'll connect

Select **Join a local Active Directory domain** and click **Next**

## Create an account for this PC

Question|Answer
--------|------
**Who's going to use this PC?**|admin
**Enter password**|_Ask domain administrator for password_

## Welcome to Windows Hello!

Click **No thanks, maybe later**

## Register and Protect

**Uncheck all boxes** and click **Next**

## Setup Complete

At this point, Windows 10 will continue setting itself up automatically. Please wait until this process is completed.

After the process is completed, the PC should boot into Windows. If you see a splash screen asking for further setup, just remember that you will not need to register.

***

# Join Network Domain

This section will describe the steps to join the network domain for the new computer.

1. Log in to the computer with the local **admin** account.
2. Press the **Windows Key** on your keyboard. Type `sysdm.cpl` and press **Enter**. 
3. In the **System Properties** window, click the **Change** button next to _To rename this computer or change its domain or workgroup..._

    [[images/domain_join_a.png]]

4. In the **Computer Name/Domain Changes** window, enter a **Computer Name**. Then, click the **Domain** radio button and enter the **name of the domain**. When prompted, use your domain account to complete joining the domain. _(Ask an administrator for the **Computer Name** and the **name of the domain**.)_

    [[images/domain_join_b.png]]

5. Click **OK**, close the dialog boxes and restart the computer to save the changes.
6. After the computer reboots, try logging in with your domain account. While logging in, you may need to click **Other user** and then enter your user name to successfully log in.

### Record MAC Address

To inventory the new computer, the **Administrator** needs to record the physical network card address of the primary network connection, to help in future troubleshooting if needed. Follow the steps below to get the **Physical Address** to send to the **Administrator**:

1. Ensure you are connected to the network either via an **Ethernet** or **Wi-Fi** connection (whichever connection will primarily be used). 
2. After you are connected, use the animation below to get the **Physical Address**.

    [[images/mac_addr.gif]]

3. Send this value to the **Administrator**.

# Install Antivirus

Ask an administrator how to install **Sophos**.

# Install Word Processing Software

Ask an administrator how to install **Microsoft Office**.

# Install Printers

If needed, install printers to your machine using [these instructions](https://github.com/StPaulThorndale/Support/wiki/Printer-Install).

# Install Flowdock

To install **Flowdock**, follow [these instructions](https://github.com/StPaulThorndale/Support/wiki/Flowdock#installing-flowdock).

# Run Updates

Check for updates and install them. To do this:

1. Press the **Windows Key** on your keyboard. Type `updates` and press Enter.
2. In the window that appears, click **Check for updates** and allow the computer to **check** and **install** them.