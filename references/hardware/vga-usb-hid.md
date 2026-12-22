<!-- Annex32 manuale 2.99.29, sezione "VGA DISPLAY INTERFACE" (testo verbatim, immagini omesse) -->

VGA DISPLAY INTERFACE
The VGA output allows the use of an external VGA monitor as a graphics display for the module.

Requirements and Compatibility
The VGA interface is supported only under the following conditions:

   1. The module must be an ESP32-S3 with PSRAM or an ESP32-P4 with PSRAM.

   2. Both the Flash memory and PSRAM should ideally use the octal interface (OPI/OPI).

   3. QIO Flash + OPI PSRAM (QIO/OPI) modules are also supported, but with limitations:

          a. Maximum resolution: 800 × 600
          b. Performance remains stable and this configuration is common.

   4. QIO Flash + QIO PSRAM (QIO/QIO) modules will work as well, but with stricter limitations:
         a. Maximum resolution: 320 × 240

Resuming:
   1. Best performance is achieved with OPI/OPI modules or with an ESP32-P4.

   2. QIO/OPI modules work very well up to 800 × 600.

   3. QIO/QIO modules can run at a reduced resolution of 320 × 240, with lower performance.

Color Depth
   -    Defined at 8-bit color, allowing a maximum of 256 colors.
   -    The encoding scheme is 3-3-2:
            - 3 bits for Red
            - 3 bits for Green
            - 2 bits for Blue

Recommended Wiring

This is the recommended wiring for achieve 256 colors

This is the minimalist wiring enabling 8 colors

Pinout Configuration

A specific command has been introduced to configure the VGA pinout:

OPTION.VGAPINOUT R0, R1, R2, G0, G1, G2, B0, B1, HSYNC, VSYNC

Where

Each parameter (R0, R1, R2, G0, G1, G2, B0, B1, HSYNC, VSYNC) defines the GPIO pin used for the corresponding VGA signal line.

Usage Notes
   -    This command must be executed once to set the pinout.
   -    After execution, the configuration is stored internally.
   -    The setup is automatically recalled at the next module reset ; no need to reconfigure each time.

Example
Following the recommended schematic, the pinout configuration should be defined as:

OPTION.VGAPINOUT 17,18,8,12,13,14,47,21,1,2

This means:

   -    Red (R0, R1, R2) → GPIO 17, 18, 8
   -    Green (G0, G1, G2) → GPIO 12, 13, 14
   -    Blue (B0, B1) → GPIO 47, 21
   -    HSYNC → GPIO 1
   -    VSYNC → GPIO 2

Usage with Graphics Libraries
The VGA output works in the same way as other TFT / RGB displays.
This means:

   -   You can use the TFT.xxx commands described in the LovyanGFX chapter for direct graphics rendering (lines, fills, images, etc.).
   -   You can also use the LVGL.xxx commands described in the LVGL chapter to build GUIs and complex interfaces.

In other words, the VGA interface is fully compatible with both low-level TFT drawing functions and high-level LVGL widget rendering, just like a standard TFT or RGB display.

P.S.
If not previously defined, the default pinout is:
OPTION.VGAPINOUT 4, 5, 6, 7, 15, 16, 17, 18, 8, 3

Custom resolution
It is also possible to define a custom resolution using the command
OPTION.VGAMODE hFrontPorch, hSyncPulse, hBackPorch, hRes, vFrontPorch, vSyncPulse, vBackPorch, vRes, pixelClock [,clones=1] [,hPol=1] [,vPol=1]

To enable it, the custom mode must be enabled also in the config page.

Example
OPTION.VGAMODE 24, 72, 128, 800, 10, 2, 10, 600, 36000000
Enables the 800x600 resolution

OPTION.VGAMODE 36, 72, 108, 720, 4, 10, 26, 480, 28660000
Enables the 720x480 resolution

Note:
These are some settings that have been found to work on the ESP32‑P4.
Since this is highly dependent on the type of monitor used, they might or might not work with your specific configuration.
OPTION.VGAMODE 48, 32, 80, 1280, 3, 5, 13, 768, 64000000

OPTION.VGAMODE 64, 128, 192, 1280, 3, 6, 20, 800, 77000000
OPTION.VGAMODE 64, 128, 192, 1280, 3, 6, 20, 800, 74000000
OPTION.VGAMODE 10, 100, 182, 1280, 3, 6, 20, 800, 72000000
OPTION.VGAMODE 10, 20, 182, 1280, 3, 6, 20, 800, 68000000

OPTION.VGAMODE 64, 128, 192, 1280, 3, 5 , 20, 720, 74500000
OPTION.VGAMODE 64, 128, 192, 1280, 3, 5 , 20, 720, 70500000
OPTION.VGAMODE 56, 128, 184, 1280, 3, 5 , 18, 720, 68750000

OPTION.VGAMODE 44, 106, 120, 1368, 3, 10 , 15, 768, 72000000

OPTION.VGAMODE 56, 120, 176, 1152, 3, 4 , 24, 864, 75250000
OPTION.VGAMODE 56, 90, 166, 1152, 3, 4 , 24, 864, 71000000

These are some settings that have been found to work on the ESP32S3 with QIO PSRAM.
Since this is highly dependent on the type of monitor used, they might or might not work with your specific configuration.
OPTION.VGAMODE 16, 64, 80, 640, 1, 80, 40, 350, 20000000
OPTION.VGAMODE 16, 32, 40, 640, 1, 80, 40, 350, 18000000
OPTION.VGAMODE 16, 28, 30, 640, 1, 60, 40, 350, 17000000

USB HID INTERFACE (Mouse, Keyboard, Gamepad) - ESP32-S3 only

It is possible to connect USB devices, the ESP32-S3 acting as an HOST controller.
The USB device must be connected using the default USB pins (GPIO19 D- , GPIO20 D+).
Only one device can be connected on the port (the USB hubs don’t work) but is possible to use combined devices such as mixed mouse / keyboard remote controller using a wireless dongle, such as the
devices shown below:

It is possible to connect directly the USB device to the module, using an USB type C adapter and shorting the jumpers IN-OUT and USB-OTG on the ESP32-S3 modules like shown in the images below:

How use the USB devices

USB.SETUP Command
The primary command for using USB devices is USB.SETUP WIDTH, HEIGHT
This command defines the screen size, establishing the position limits for the mouse.
For instance, to set up for a VGA display with a resolution of 640x480, the command would be:

USB.SETUP 640, 480

This setup enables the use of various USB input devices such as a mouse, keyboard, or gamepad.

Mouse Input
When a mouse is connected, the system automatically generates and activates the following variables:
  - mouseX: Current X-coordinate of the mouse cursor.
  - mouseY: Current Y-coordinate of the mouse cursor.
  - mouseZ: Represents mouse buttons.
  - mouseW: Represents the mouse wheel.

Keyboard Input
For a connected keyboard, the following variable is automatically generated and active:
   - Kbdcode: Contains the code of the last key pressed.

Gamepad Input
When a gamepad is connected, the system generates and activates the following array of variables:
  - gamepadcodes(8): An array of 8 elements containing the codes of the gamepad.

Associated Events
There are four events associated with these USB devices:

   1. onMouseMove : Triggered when the mouse moves.
   2. onMouseClick: Triggered when a mouse button is clicked.
   3. onKeyboard: Triggered when a key is pressed on the keyboard.
   4. onGamePad: Triggered when there is a change in the gamepad state.

Handling Events
Inside these events, it is possible to access the content of the variables when changes occur.
The example below demonstrates all the events available:

USB.Setup 640, 480
onMouseMove Mouse_Move
onMouseClick Mouse_Click
onKeyboard Keyboard_Press
onGamePad Gamepad_Change
wait

Mouse_Move:
print "mouse move", mouseX, mouseY, mouseZ
return

Mouse_Click:
print "mouse click", mouseX, mouseY, mouseZ
return

Keyboard_Press:
print "keyboard", kbdcode
return

Gamepad_Change:
print "Gamepad", gamepadcodes(1), gamepadcodes(2), gamepadcodes(3),
gamepadcodes(4), gamepadcodes(5), gamepadcodes(6)
return

USB HID Mouse / Keyboard Emulation - ESP32-S3 only
Introduction
Annex implements support for commands to emulate a USB mouse or keyboard using an ESP32-S3.
This functionality allows controlling a PC by simulating a user interacting with the mouse and keyboard, either through scripts written in Annex or via WiFi.
The USB device must be connected using the default USB pins (GPIO19 D-, GPIO20 D+), which are generally accessible through the USB connector labeled 'USB'—not the 'COM' connector, as that is
typically linked to a USB-to-serial converter chip.

Commands

USB.START [keymap$]
   -   Description: Initializes the USB system and keyboard emulation. Optionally sets a custom key mapping.
   -   Arguments:
          - keymap$: A string containing hex values for custom key mappings.
             If omitted, the default EN_US keyboard mapping is used.
   -   Note:
          - This command must be executed before using other commands.
             It can be reused to change keyboard mappings.
          - By running this command, you should hear the classic sound in Windows when USB devices are recognized. This sound indicates that the system has successfully detected the connected
             devices.

USB.TYPETEXT text$
   -   Description: Simulates typing a string of text.
   -   Arguments:
          - text$: The string to be typed.
   -   Note:
          -    If the text “typed” is not correct, this likely means that you need to set up the keymap for your specific keyboard language. In this case, run the command USB.START with the keymap
corresponding to your local keyboard layout.

USB.KEYPRESS keycode
   -   Description: Simulates pressing and holding a specific key.
   -   Arguments:
          - keycode: The numerical value representing the key code.
   -   Note:
          -    Take care that you can easily lose control of the PC with this command as the key will remain pressed until the command USB.KEYRELEASE is executed. This can result in your screen being
filled with repeated characters from the key that is pressed.

USB.KEYRELEASE keycode
   -   Description: Simulates releasing a specific key.
   -   Arguments:
          - keycode: The numerical value representing the key code.

USB.KEYRELEASEALL
   -   Description: Simulates releasing all currently pressed keys.
   -   Arguments: None.

USB.MOUSEMOVE width, height, [wheel [, pan]]
   -   Description: Simulates moving the mouse cursor by specified distances with optional scrolling and panning.
   -   Arguments:
          - width: Horizontal movement (-127 to 127).
          - height: Vertical movement (-127 to 127).
          - wheel (optional): Wheel movement (scrolling). Defaults to zero if not provided.
          - pan (optional): Panning movement. Defaults to zero if not provided.

USB.MOUSECLICK button
   -   Description: Simulates clicking a mouse button.
   -   Arguments:
          - button: The numerical value representing the mouse button.

USB.MOUSEPRESS button
   -   Description: Simulates pressing and holding a mouse button.
   -   Arguments:
          - button: The numerical value representing the mouse button.

USB.MOUSERELEASE button
   -   Description: Simulates releasing a mouse button.
   -   Arguments:
          - button: The numerical value representing the mouse button.

Example of Mouse / Keyboard actions:

USB.START
pause 1000
px = 200 : py = 0
for z = 0 to 2*pi+0.001 step pi/360
  x = cos(z) * 200
  y = sin(z) * 200
  USB.MOUSEMOVE x-px, y-py
  px = x : py = y
  pause 1
next z

for z = 1 to 16
  USB.TYPETEXT chr$(&hB3) ' TAB
  pause 100
next z
pause 500

USB.TYPETEXT chr$(&hB0) ' ENTER

USB.TYPETEXT "This is a Text typed directly by Annex into another TAB " +
str$(rnd())

By default, the keyboard is set to EN-US. It can be changed by specifying the keymap in the USB.START function.
For example, to set the keyboard to Italian

IT_IT$ =
"00000000000000002A2B280000000000000000000000000000000000000000002C9E9F74A1A2A32DA5A6B030363837A4271E1F20212223242526B7B632A7B2AD738485868788898A8B8C8D8
USB.START IT_IT$

Mouse Button Definitions

             Button    Description    Value

MOUSE_LEFT    Left mouse button    1

MOUSE_RIGHT    Right mouse button    2

MOUSE_MIDDLE    Middle mouse button (scroll wheel)    4

MOUSE_BACKWARD    Backward navigation button    8

MOUSE_FORWARD    Forward navigation button    16

MOUSE_ALL    All mouse buttons pressed simultaneously    31

Keycode Definitions
Key    Description    Value

KEY_LEFT_CTRL    Left control key    &h80

KEY_LEFT_SHIFT    Left shift key    &h81

KEY_LEFT_ALT    Left alt key    &h82

KEY_LEFT_GUI    Left GUI key (Windows/Command)    &h83

KEY_RIGHT_CTRL    Right control key    &h84

KEY_RIGHT_SHIFT    Right shift key    &h85

KEY_RIGHT_ALT    Right alt key    &h86

KEY_RIGHT_GUI    Right GUI key (Windows/Command)    &h87

KEY_UP_ARROW    Up arrow key    &hDA

KEY_DOWN_ARROW    Down arrow key    &hD9

KEY_LEFT_ARROW    Left arrow key    &hD8

KEY_RIGHT_ARROW    Right arrow key    &hD7

KEY_BACKSPACE    Backspace key    &hB2

KEY_TAB    Tab key    &hB3

KEY_RETURN    Return key    &hB0

KEY_ESC    Escape key    &hB1

KEY_INSERT    Insert key    &hD1

KEY_DELETE    Delete key    &hD4

KEY_PAGE_UP    Page up key    &hD3

KEY_PAGE_DOWN    Page down key    &hD6

KEY_HOME    Home key    &hD2

KEY_END    End key    &hD5

KEY_CAPS_LOCK    Caps lock key    &hC1

KEY_F1    F1 key    &hC2

KEY_F2    F2 key    &hC3

KEY_F3    F3 key    &hC4

KEY_F4    F4 key    &hC5

KEY_F5    F5 key    &hC6

KEY_F6    F6 key    &hC7

KEY_F7    F7 key    &hC8

KEY_F8    F8 key    &hC9

KEY_F9    F9 key    &hCA

KEY_F10    F10 key    &hCB

KEY_F11    F11 key    &hCC

KEY_F12    F12 key    &hCD

Keymaps for regional keyboards

EN_US$ =
"00000000000000002A2B280000000000000000000000000000000000000000002C9EB4A0A1A2A434A6A7A5AE362D3738271E1F20212223242526B333B62EB7B89F8485868788898A8B8C8D8E8F9091929394959697989

FR_FR$ =
"00000000000000002A2B280000000000000000000000000000000000000000002C38206030B41E21222D31AE1023B6B7A79E9FA0A1A2A3A4A5A63736322EB290679485868788898A8B8C8D8E8FB391929384959697989

IT_IT$ =
"00000000000000002A2B280000000000000000000000000000000000000000002C9E9F74A1A2A32DA5A6B030363837A4271E1F20212223242526B7B632A7B2AD738485868788898A8B8C8D8E8F9091929394959697989

DE_DE$ =
"00000000000000002A2B280000000000000000000000000000000000000000002C9E9F31A1A2A3B1A5A6B030363837A4271E1F20212223242526B7B632A7B2AD548485868788898A8B8C8D8E8F9091929394959697989

ES_ES$ =
"00000000000000002A2B280000000000000000000000000000000000000000002C9E9F74A1A2A32DA5A6B030363837A4271E1F20212223242526B7B632A7B2AD738485868788898A8B8C8D8E8F9091929394959697989

PT_BR$ =
"00000000000000002A2B280000000000000000000000000000000000000000002C9E9F20A1A2A3B1A5A6B030363837A4271E1F20212223242526B7B632A7B2AD548485868788898A8B8C8D8E8F9091929394959697989

PT_PT$ =
"00000000000000002A2B280000000000000000000000000000000000000000002C9E9FA0A1A2A32DA5A6AF2F363837A4271E1F20212223242526B7B632A7B2AD5F8485868788898A8B8C8D8E8F9091929394959697989

SV_SE$ =
"00000000000000002A2B280000000000000000000000000000000000000000002C9E9FA061A2A331A5A6B12D363837A4271E1F20212223242526B7B632A7B2AD5F8485868788898A8B8C8D8E8F9091929394959697989

DA_DK$ =
"00000000000000002A2B280000000000000000000000000000000000000000002C9E9FA061A2A331A5A6B12D363837A4271E1F20212223242526B7B632A7B2AD5F8485868788898A8B8C8D8E8F9091929394959697989

HU_HU$ =
"00000000000000002A2B280000000000000000000000000000000000000000002CA19F5B73A2469EA5A678A0363837A3351E1F20212223242526B77672A45DB6598485868788898A8B8C8D8E8F9091929394959697989
