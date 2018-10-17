This page is still under development

## Use with DMXC3
1. Download [DMXC DDF](https://raw.githubusercontent.com/ModellbahnFreak/LaserBeamer/master/S_L%20LaserBeamer%20Software.xml) and save as "S_L LaserBeamer Software.xml" in the folder `Path\to\DMXControl3\Kernel\Devices` where you replace Path\to with the Installation-directory of DMXC3. E.g.: `C:\Program Files (x86)\DMXControl3\Kernel\Devices\S_L LaserBeamer Software.xml`
2. Open DMXC3
3. Go to Settings->DMX Interfaces
4. Click "Add Interface"
5. Click the Plus sign next to "Artistic Licence", then select "Art-Net" and press ok
6. Click on the newly created Interface in the column "Model", then press "Advanced Interface settings"
7. Open the dropdown menu next to "Bind to" and select your network card (with the IP of your PC) and click OK
8. Go to Windows->Project Explorer
9. Click "Create Device", type "laser" into the textbox on the to left of the window
10. Select "LaserBeamer Software" in the list
11. Enter "300" under DMX Settings: DMX Start Address
12. Press "Add" and then "Close"
13. Go to Windows->Stage View->Stage View
14. Start the LaserBeamer Software
15. You're now able to control the Laser