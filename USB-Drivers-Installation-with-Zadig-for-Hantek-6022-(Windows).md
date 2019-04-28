**Requirements**
- Official Hantek drivers (especially DRIVER1 and DRIVER2 for Hantek6022 came with included CD)
  * [Mirror Drivers HantekDSO6022BE](http://www.hantek.com/down.aspx?url=http%3a%2f%2fwww.hantek.com%2fProduct%2fHantek6000%2fHT6022_Driver.zip) 
  * [Mirror Drivers HantekDSO6022BL](http://www.hantek.com/down.aspx?url=http%3a%2f%2fwww.hantek.com%2fProduct%2fHantek6000%2fHT6022BL_Driver.zip)
- Zadig v2.4 or above [Download Zadig](https://zadig.akeo.ie/)

**USB Drivers Installation**
1. Connect Hantek 6022 to computer.
2. Go to **Device Manager** and find **Unknown Device** associated with Hantek 6022
3. Right click on device and choose **Update Driver**
4. Select **Browse my computer for driver software** and select folder with Official Driver
5. Wait for installation completing successfully.
6. Open Zadig and select **List all Devices** from **Options** menu.
7. Select Hantek 6022 from list and choose a driver to install.
8. Compatible drivers are **WinUSB**, **libusb-win32** or **libusbK**