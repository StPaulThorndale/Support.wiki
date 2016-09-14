Typically, when a new computer is purchased, the following actions need to be taken:

- Take Inventory
    - Purpose
    - Primary Network Adapter MAC Address
- Upgrade Operating System to Windows 10 (if applicable)
- Join to Network Domain
- Install **Printers**
    - To get the links to the Printer Drivers, use the command `rafiki important links`
- Install Anti-Virus
- Install Microsoft Office
- Install Google Chrome
- Add **Domain Admins** to the local **Administrators** group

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
