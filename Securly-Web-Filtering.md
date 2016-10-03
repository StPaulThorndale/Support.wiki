The SPLC network uses [Securly Web Filtering](http://www.securly.com/) to filter public internet website access.

In order for your machine to have working internet access, you must have the Securly certificate installed on your machine to allow the connection. There are two ways you can ensure you get connected properly. The first way is to join the machine to the Active Directory (the [GPO](https://support.securly.com/hc/en-us/articles/206688537-Push-Securly-SSL-Certificate-with-Active-Directory-GPO) is already created), or to manually install on the individual machine. 

See below for details:

1. Join your Windows-based machine to the SPLC domain (ask an administrator), or if you cannot do this,
2. Install the **Securly** certificate using one of the following methods (depending on the device you are using):
    1. Windows [Internet Explorer](https://support.securly.com/hc/en-us/articles/206082128-Securly-SSL-certificate-manual-install-in-Internet-Explorer) or [Chrome](https://support.securly.com/hc/en-us/articles/206081828-Securly-SSL-certificate-manual-install-in-Chrome)
    2. [Firefox Browser](https://support.securly.com/hc/en-us/articles/206081608-Securly-SSL-certificate-manual-install-and-verification-in-Firefox) (all Operating Systems)
    3. [Android](https://support.securly.com/hc/en-us/articles/212869927-Android-Certificate-Manual-Install)
    4. Apple [MacOS](https://support.securly.com/hc/en-us/articles/206058318-Securly-SSL-certificate-manual-install-in-Mac-OS-X) or [iOS](https://support.securly.com/hc/en-us/articles/206978437-Deploying-Securly-SSL-certificates-manually-to-iOS)
    5. Here are the instructions for [Chromebook](https://support.securly.com/hc/en-us/articles/207017547-Securly-for-Chromebooks-Setup), however these steps don't seem to work. Rather, open the Chrome browser, go to **chrome://settings-frame/certificates**, then click **Authorities** and import the `*.crt` certificate downloadable from the [Internet Explorer](https://support.securly.com/hc/en-us/articles/206082128-Securly-SSL-certificate-manual-install-in-Internet-Explorer) steps. ([Reference](https://support.google.com/chrome/a/answer/3505249?hl=en&ref_topic=3504941))
