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

## Perform the Join

1. Log in to the computer with the local **admin** account.
2. Press the **Windows Key** on your keyboard. Type `sysdm.cpl` and press **Enter**. 
3. In the **System Properties** window, click the **Change** button next to _To rename this computer or change its domain or workgroup..._
4. In the **Computer Name/Domain Changes** window, enter a **Computer Name**. Then, click the **Domain** radio button and enter the **name of the domain**. When prompted, use your domain account to complete joining the domain. _(Ask an administrator for the **Computer Name** and the **name of the domain**.)_

Click **OK** and restart the computer to save the changes.

## Grant Permissions

1. Log in to the computer with the account **COMPUTERNAME\admin**.
2. Press the **Windows Key** on your keyboard and type `lusrmgr.msc`. Press **Enter**.
3. In the **lusrmgr** window, double-click **Groups**, then double-click **Administrators**.
4. In the **Administrators Properties** window, click the **Add** button.
5. In the **Select Users** button, type `Domain Admins` and press **Enter**.
6. Restart the computer.
7. Once it boots back up, attempt to log in using your personal domain account.