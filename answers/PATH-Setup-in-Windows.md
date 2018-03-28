# How to set the application PATH environment variable - Windows
* Also - `python` not found/recognized
* Also - `<application>` not found/recognized

## Change PATH using GUI/Graphical Tools (Easiest)
* Click on the Windows Button to open the Start Menu
    * ![Windows 7 Start Button](img/win7-start-button.png)
* Right-click on Computer and select Properties
    * ![Windows 7, Computer Icon, Properties](img/win7-comp-props.png)
* Click on Advanced system settings
* Click on Environment Variables
* Under System variables, scroll down to find "Path" and select it
* Click Edit...
* Click on the `end` key or make sure your cursor is all the way to the right in the `Variable value:` box
    * If you accidentally mess something up, just click Cancel, and then click Edit... to get back here
* Add a semicolon to the end of the current path variable value:
    * For example, if current value is:  C:\Program Files\Wireshark;C:\Program Files\PuTTY
    * Change this to:  C:\Program Files\Wireshark;C:\Program Files\PuTTY;
* Add the Application Path
    * For example, if you installed Python in C:\Program Files (x86)\Python36:  C:\Program Files\Wireshark;C:\Program Files\PuTTY;C:\Program Files (x86)\Python36
* Click OK
* Again, cick OK
* Again, click OK
<hr>

* Test the PATH Change:
    * Open a new PowerShell or Cmd prompt
    * Enter `python`
    * If your prompt changes to `>>>` you're in business
    * If not, try going through the steps again and double checking your work.  If this doesn't work, please open an [issue](../issues).


Note:  Tested on Windows 7

