To install the printer at SPLC, scroll down to the section that matches your computer's operating system.

- [Windows](https://github.com/StPaulThorndale/Support/wiki/Printer-Install#windows)
- [Mac OS X](https://github.com/StPaulThorndale/Support/wiki/Printer-Install#mac-os-x)
    - [Black & White Installation](https://github.com/StPaulThorndale/Support/wiki/Printer-Install#black--white-installation)
    - [Color Installation](https://github.com/StPaulThorndale/Support/wiki/Printer-Install#color-installation)

# Windows

1. To install either the **Black & White** or **Color** printers, you will need to download the driver from the internet. Each printer has its own driver. The file you will download is an `*.exe` file. After it is downloaded, you need to run the file and (when prompted) extract the contents onto the computer's **Desktop**. The extracted files will appear in a folder named `z743####`. Links to download the driver files for each printer can be found in the table below:

    Type|Manufacturer|Printer|Driver (Disk)
    ----|------------|-------|-------------
    **Black & White**|Ricoh|Aficio MP 6002<br>PCL 6|<ul><li><a href="http://support.ricoh.com/bb/pub_e/dr_ut_e/0001276/0001276959/V1700/z74378L13.exe" target="_blank">Windows 10 (64-bit)</a></li><li><a href="http://support.ricoh.com/bb/pub_e/dr_ut_e/0001276/0001276959/V1700/z74378L13.exe">Windows 8.1 (64-bit)</a></li><li><a href="http://support.ricoh.com/bb/pub_e/dr_ut_e/0001276/0001276959/V1700/z74378L13.exe">Windows 7 (64-bit)</a></li><li><a href="http://support.ricoh.com/bb/pub_e/dr_ut_e/0001276/0001276960/V1700/z74377L13.exe">Windows 7 (32-bit)</a></li></ul>
    **Color**|Ricoh|Aficio MP C4502<br>PCL 6|<ul><li><a href="http://support.ricoh.com/bb/pub_e/dr_ut_e/0001290/0001290904/V1900/z74335L13.exe" target="_blank">Windows 10 (64-bit)</a></li><li><a href="http://support.ricoh.com/bb/pub_e/dr_ut_e/0001290/0001290904/V1900/z74335L13.exe">Windows 8.1 (64-bit)</a></li><li><a href="http://support.ricoh.com/bb/pub_e/dr_ut_e/0001290/0001290904/V1900/z74335L13.exe">Windows 7 (64-bit)</a></li><li><a href="http://support.ricoh.com/bb/pub_e/dr_ut_e/0001290/0001290905/V1900/z74336L13.exe">Windows 7 (32-bit)</a></li></ul>

1. Type **WindowsKey + R** and type `control printers`. Press **Enter**.
1. Click **Add printer**.
1. Click **The printer that I want isn't listed**.
1. Select **Add a printer using a TCP/IP address or hostname** and click **Next**.
1. In the window titled **Type a printer hostname or IP Address** use the following table for setup:

    Parameter|Value
    ---------|-----
    **Device type**|Autodetect
    **Hostname or IP address**|- Black & White: `192.168.75.243`<br>- Color: `192.168.75.244`
    **Port name**|_Use the same IP Address_
    **Query the printer and automatically select the driver to use**|Uncheck

    Click **Next**.

1. In the **Install the printer driver** window, click **Have Disk...**
1. In the **Install From Disk** window, click **Browse**.
1. On this step, select the files you extracted from **Step 1** above and click **OK**.
1. In the **Type a printer name** window, type a name that indicates this is either the **B&W** or **Color** printer and then click **Next**.
1. The printer will now install. If you are asked, click **Yes/OK** to proceed with the install. 
1. If you are prompted, select **Do not share this printer**.
11. Click **Finish** to exit.

***

# Mac OS X

Mac OS X computers send printer information via [Postscript](https://www.howtogeek.com/100016/printing-what-is-postscript/) and the [Ricoh Aficio MP 6002](http://support.ricoh.com/bb/html/dr_ut_e/ra/model/mp6002_7502_9002/mp6002_7502_9002en.htm) and [Ricoh Aficio MP C4502](http://support.ricoh.com/bb/html/dr_ut_e/ra/model/mpc450/mpc450en.htm) printers currently running at SPLC do not support Postscript out of the box, even though they have drivers listed on their website.

To print from Mac OS X natively, a Postscript card/module would need to be installed on the printers, [as hinted here](https://discussions.apple.com/message/13221220). There is possibly a way to get around this requirement by using the instructions below. Otherwise, a more involved method (like [this one](https://discussions.apple.com/message/26678375#26678375)) would need to be crafted.

Try using the instructions in the sections below to add the SPLC printers to your Mac OS X.

## Black & White Installation

1. In the top-left corner, click the **Apple Logo -> System Preferences**.
2. Select **Printers & Scanners**.
3. If the printer you are trying to add already exists in the list, select it and click the minus **(-)** symbol to remove it.
4. Click the **(+)** symbol to open the **Add** dialog.
5. At the top of the **Add** dialog, select **IP** and enter the following information:

    Parameter|Value
    ---------|-----
    **Address**|192.168.75.243
    **Protocol**|Line Printer Daemon - LPD
    **Queue**|_blank_
    **Name**|Ricoh Aficio MP 6002 (B&W)
    **Location**|_blank_
    **Use**|Generic PCL Printer
    **Click the Add button**| 

6. If prompted, select the **Duplexer** option and click **OK**.
7. Try printing a test page to the printer.

## Color Installation

:warning: **We can use the steps above in the [Black & White Installation](#black--white-installation) section to install the **Color** printer, however if you use those steps, it will not print in color.**

:warning: **At this time, these instructions will print in color, but only for one page. Right now, if you try to print a document with more than one page, it will result in an error. We are trying to fix this.**

1. **Open Terminal.** In your Mac OS X **Applications** directory, open the **Terminal** app.
2. **Install Homebrew.** Copy and paste the following command into **Terminal** and press **ENTER**.

    ```
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```

    1. When you see the message `Press RETURN to continue or any other key to abort`, press **ENTER**.
    2. When prompted for your `Password:`, type your computer password and press **ENTER**.
    3. You will see a lot of output in the terminal window. When you see the following message, this step is completed:

        ```
        ==> Next steps:
        - Run `brew help` to get started
        - Further documentation:
            http://docs.brew.sh
        ```

3. **Install Ghostscript.** Copy and paste the following command into **Terminal** and press **ENTER**.

    ```
    brew install ghostscript
    ```

4. **Install foomatic-rip.** Download the following file and install its contents.

    - [foomatic-rip-4.0.6.230.dmg](https://github.com/StPaulThorndale/Support/releases/download/0.1/foomatic-rip-4.0.6.230.dmg)
    - Inside the disk image, install **Foomatic-RIP.pkg**
        - _If you get a message that you cannot install because it is from an unidentified developer, click **OK** and then go to **Apple Logo -> System Preferences -> Security & Privacy** and click **Open Anyway** and continue with the installation._

5. **Enable CUPS Web Interface.** Copy and paste the following command into **Terminal** and press **ENTER**.

    ```
    cupsctl WebInterface=yes
    ```

    - _There will not be any output from this command._

6. **Install color printer.** Follow the below steps to install the color printer using the CUPS web interface.

    1. Open a web browser and access http://localhost:631/printers/.
    2. At the top of the page, click **Administration -> Add printer** and log in with your computer username/password.
    3. Next to **Other Network Printers**, select `LPD/LPR Host or Printer` and click **Continue**.
    4. For **Connection**, enter `lpd://192.168.75.244/lp` and click **Continue**.
    5. For **Name**, enter `RicohColor`, leave all other fields empty and click **Continue**.
    6. In the **Make** selection box, choose `Generic` and click **Continue**.
    7. In the **Model** selection box, choose `Generic PCL Laster Printer (en)`. Then for **Provide a PPD File**, download and choose the file [Generic-PCL_6_PCL_XL_Printer-pxlcolor.ppd](https://github.com/StPaulThorndale/Support/releases/download/0.1/Generic-PCL_6_PCL_XL_Printer-pxlcolor.ppd). Next, click **Add Printer**.
    8. ...

7. **Under Construction**. Under "General", choose "Normal" for "Print Quality". Then select your choice for "Double-sided Printing" -> Click Set Default Options -> Close Browser

8. Copy and paste the following command into **Terminal** and press **ENTER**.

    ```
    sudo sh -c 'echo "Sandboxing Relaxed" >> /etc/cups/cups-files.conf'
    ```

    - Type your computer password and press **ENTER** if prompted._

9. Copy and paste the following command into **Terminal** and press **ENTER**.

    ```
    sudo launchctl stop org.cups.cupsd
    ```

10. Try to print in color.

**References**
- [Describes how to set up OS X to print in color to a PCL printer](https://gist.github.com/mrmanc/0182c6b86d68361c6e35)
- [Print window reads "Stopped 'Filter' failed, 1 Page"](https://discussions.apple.com/message/27384624#27384624)
- [pxlcolor-Ricoh](http://www.openprinting.org/driver/pxlcolor-Ricoh/)