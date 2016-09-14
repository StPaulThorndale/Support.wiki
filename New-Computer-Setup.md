Typically, when a new computer is purchased, the following actions need to be taken:

- Verify Operating System Version
- Join Network Domain
- Record MAC Address
- Install **Printers**
    - To get the links to the Printer Drivers, use the command `rafiki important links`
- Install Anti-Virus
- Install Microsoft Office
- Install Google Chrome
- Add **Domain Admins** to the local **Administrators** group

***

# Verify Operating System Version

Typically any new computer purchased should either come with **Windows 10** preinstalled, or come with a DVD that will allow you to install **Windows 10**.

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

*** Record MAC Address

To inventory the new computer, the **Administrator** needs to record the physical network card address of the primary network connection, to help in future troubleshooting if needed. Follow the steps below to get the **Physical Address** to send to the **Administrator**:

1. Ensure you are connected to the network either via an **Ethernet** or **Wi-Fi** connection (whichever connection will primarily be used). 
2. After you are connected, use the animation below to get the **Physical Address**.

    [[images/mac_addr.gif]]

3. Send this value to the **Administrator**.

***

# Install Google Chrome

1. Press the **Windows Key** on your keyboard. Type `www.google.com/Chrome` and press **Enter**.
2. Click **Download now** and then **Accept and install** to start the installation.
3. When the `ChromeSetup.exe` file is downloaded, click **Run**.

    [[images/chrome_a.png]]

4. Chrome will install automatically and will load when it is done.