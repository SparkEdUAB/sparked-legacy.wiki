# Node.js and IIS Node

[More Info](https://admin-ahead.com/blog/node-js-installation-windows-2008-r2-server/)

## Install Node.js

1.  Download Node.js from [NodeJS Download](https://nodejs.org/en/download/)
2.  Follow the instructions
3.  Navigate to `C:\Program Files\` and copy the folder called `nodejs` and paste it into `C:\Program Files (x86)`
    <br />This will avoid the 32-bit/64-bit confusion.


## Install IIS and Enable .NET Framework

Make sure .NET 3.5 and 4.x are installed and started.

1.  Open `Server Manager`
    * Go to `Start`, `All Programs`, `Administrative Tools`
    * Select `Server Manager`
2.  [Install IIS](https://technet.microsoft.com/en-us/library/cc771209.aspx) if not already installed.
3.  Enable .NET 3.5.1 in the `Add Features Wizard`
    * In the `Server Manager`, right click on `Features` and select `Add Features`
    * Check .NET Framework 3.5.1
    * Click `Add Required Features` in the `Add Features Wizard` dialog, if it appears
    * Click `Next`
    * Click `Install`
    * When the installation is complete, click `Close`

*Note:* You can disable IE Enhanced Security Configuration by doing the following:

1.  Open `Server Manager`
2.  Under Security Information, on the right, click on `Configure IE ESC`
3.  Set the settings for Administrators to `Off`
4.  Click `OK`

## Install IISNode

1.  Go to [IISNode Installation](https://github.com/tjanczuk/iisnode)
2.  Scroll down until you see `Installing for IIS 7.x/8.x` and click on `x64` to download the msi
3.  Accept and follow instructions

### Verify whether IISNode is installed correctly or not.

1.  Make sure you have `Default Web Site` in your IIS
    * If not, create it from IIS by right clicking on the `Site>Create a new site` and follow this [instructions](https://support.microsoft.com/en-us/help/323972/how-to-set-up-your-first-iis-web-site)
2.  From the administrative command prompt run:

```
    c:\>cd "Program Files\iisnode"
    c:\Program Files\iisnode>setupsamples.bat
```

3.  Upon running that and pressing `Enter` where asked, the following similar output should be seen:

```
    Press ENTER to continue or Ctrl-C to terminate.
    Press any key to continue . . .
    Ensuring IIS_IUSRS group has full permissions for “C:\Program Files\iisnode\www”
    …
    processed file: C:\Program Files\iisnode\www
    Successfully processed 1 files; Failed processing 0 files
    …success
    Ensuring the “Default Web Site/node” is removed if it exists…
    ERROR ( message:Must use exact identifier for APP object with verb DELETE. )
    …success
    Creating IIS site “Default Web Site/node” with node.js samples…
    APP object “Default Web Site/node” added
    VDIR object “Default Web Site/node” added
    …success
    INSTALLATION SUCCESSFUL. Check out the samples at http://localhost/node.
    Press any key to continue . . .
    C:\Program Files\iisnode>
```

4.  Now go back to IIS, you should see that there is a new website called `node` which has been added.
5.  Go to your browser and type `http://localhost/node/`, you should see the following:

```
    hosting node.js applications in IIS since 2011
    samples demonstrating basic features of hosting node.js applicatons in IIS 7.x

    ...
```

## Install IIS URL Rewrite Extension

1.  Go to [download link](https://www.iis.net/downloads/microsoft/url-rewrite)
2.  Click on `Install this extension`
3.  Run the installer, click `Install`, then `I Accept`
4.  Click `Finish` then `Exit`

With IIS Node installed, now you can build a Windows runnable version of SparkEd with [Demeteorizer](server/windows/04_Demeteorizer).

