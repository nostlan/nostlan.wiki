## In-Game Keyboard Controls

Nostlan can play some retro games right within the app. Here's the default keyboard control layout:

<img width="1188" height="1008" alt="kb_layout" src="https://github.com/user-attachments/assets/56b70b55-7c3e-44db-a8b2-5c9c02456143" />

## What is Context Adaptive Button Mapping?

Although some may find this confusing at first, adaptive context mapping maps the button layout of your controller to match the physical button layout of controllers made for the system being emulated. In the NTSC region, Xbox and Playstation use the bottom button of the face button diamond as the "yes" or "make selection" button. Starting with the SNES, the B button has been at the bottom of the layout diamond on Nintendo controllers. The B button on most Nintendo systems means "no" or "back".

For example, here's how an Xbox One controller would be mapped according to the system in Nostlan:

Playstation [not remapped]
 Y B  ->  △ ○
X A  ->  □ X

Nintendo [remapped]
 Y B  ->  X A                             
X A  ->  Y B                              

Hence by using an adaptive context mapping profile you will always be using the physically correct button layout for the system library you're browsing, regardless of what controller you use! I recommend using adaptive mapping in your controller settings for each emulator too. This way you can play games using the button layout that game developers intended, even if you're using a controller made for a different system.

To disable this feature change the mapping profile from "adaptive" to "none" in controller settings, quit Nostlan to save your changes, and then restart Nostlan.
