## Articles
[1. The UI](http://embedded101.com/Blogs/David-Jones/entryid/797/SurfPad-Your-old-Surface-as-a-Remote-App-Touchpad)

[2. Json Configuration](http://embedded101.com/Blogs/David-Jones/entryid/798/SurfPad-Your-old-Surface-as-a-Remote-App-Touchpad-Json-Configuration)

[3. Text Output](http://embedded101.com/Blogs/David-Jones/entryid/799/SurfPad-Your-old-Surface-as-a-Remote-App-Touchpad-Text-Output)

4. Bluetooth Connectivity-Connectivity

[   (i)   Bluetooth Connectivity-Connectivity](http://embedded101.com/Blogs/David-Jones/entryid/801/SurfPad-Your-old-Surface-as-a-Remote-App-Touchpad-Bluetooth-Connectivity-Under-construction-)
 
[   (ii)  Bluetooth Connectivity-Arduino Software](http://embedded101.com/Blogs/David-Jones/entryid/802/SurfPad-Your-old-Surface-as-a-Remote-App-Touchpad-Bluetooth-Connectivity-2-2)
 
[   (iii) Bluetooth Connectivity-UWP Software](http://embedded101.com/Blogs/David-Jones/entryid/803/SurfPad-Your-old-Surface-as-a-Remote-App-Touchpad-Bluetooth-Connectivity-3-4)

[   (iv)  Connectivity-Win 10 IoT-Core Remote App](http://embedded101.com/Blogs/David-Jones/entryid/804/SurfPad-Your-old-Surface-as-a-Remote-App-Touchpad-Bluetooth-Connectivity-4-4)
 
[5. USB Serial Connectivity](http://embedded101.com/Blogs/David-Jones/entryid/805/SurfPad-Your-old-Surface-as-a-Remote-App-Touchpad-USB-Serial-Connectivity)

[6. TCPIP Socket Connectivity](http://embedded101.com/Blogs/David-Jones/entryid/806/SurfPad-Your-old-Surface-as-a-Remote-App-Touchpad-Socket-Connectivity)

[7. State Machine Specification](http://embedded101.com/Blogs/David-Jones/entryid/807/SurfPad-Your-old-Surface-as-a-Remote-App-Touchpad-SurfPad-States)

_**To set the mode (BT or USB Serial or Sockets) you need to:**_

Arduino mode is now set by jumper: Ground one of A0, A1, A2 to get BT, USB or Socket mode.
Similarly RPI has jumpers at pins 3, 5 and 7  set one hi and ground other two.

Set in the UWP app in the Data/menus.json file:

*    { "Comment_sUseSerial": "Either BT for Bluetooth, or USB for USB Serial" },
*    { "sUseSerial": "USB" } <-- Set to BT or USB

When you run the UWP app press the relevant button (BT or USB Serial or Socket) Setup.

When connected and handshake completed go back to main page and press [Load App Menu]

More details later.

