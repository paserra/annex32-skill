<!-- Annex32 manuale 2.99.29, sezione "BLUETOOTH Low Energy (BLE)" (testo verbatim, immagini omesse) -->

BLUETOOTH Low Energy (BLE)
Overview

The ESP32 supports Bluetooth Low Energy (BLE), operating alongside WiFi, allowing mobile devices such as smartphones, tablets, and computers to connect. Both free (open) and secure (password-
protected) connections are supported.

Operating Modes

    - Server Mode:
      In this mode, other devices can connect to the ESP32. This is a primary mode for BLE on the ESP32.
    - Client Mode:
      In client mode, the ESP32 can connect to other BLE server devices, such as BLE keyboards, sensors, or other peripherals, enabling versatile two-way communication.
    - Scan:
      The ESP32 can scan for all nearby BLE devices, identifying those within range for potential connections.

Server Mode

UUIDs and Characteristics

The ESP32 is recognized as a Nordic UART device with the following UUIDs:

   - Service UUID: 6E400001-B5A3-F393-E0A9-E50E24DCCA9E
     Identifies the BLE service on the ESP32 as a Nordic UART service.
   - Characteristic UUIDs:
          - RX Characteristic UUID: 6E400002-B5A3-F393-E0A9-E50E24DCCA9E
              Purpose: Used to receive messages from the connected BLE client. Messages can be up to 512 characters long.
              Note: When defined as part of the BLE service, this UUID allows message reception through the ONBLUETOOTH event.
          - TX Characteristic UUID: 6E400003-B5A3-F393-E0A9-E50E24DCCA9E
              Purpose: Used to send notifications (messages) from the ESP32 to the connected BLE client. The maximum message length is 20 characters. This is the faster and preferred method of
              communication.

Communication Details

   - Service UUID:
     Used to identify the ESP32 as a Nordic UART device. Devices can discover this service and interact with the associated characteristics.
   - RX Characteristic:
     Used to receive data from the connected BLE client. The maximum message length is 512 characters.
   - TX Characteristic:
     Used for sending notifications from the ESP32 to the connected BLE client, with a maximum message length of 20 characters. This method is fast and efficient for real-time communication.

BLE Commands / Functions

The following commands are available for setting up and managing the BLE functionality:

BLUETOOTH.SETUP "devicename" [, code]
Sets the name of the BLE device as visible to other devices. An optional pin code can be set for secure connections. The pin must be a 6-digit number; if a shorter number (e.g., 1) is set, it will be interpreted
as 000001.
Example Usage:

'Sets the BLE device name to "ESP32_Device" with no pin code.
BLUETOOTH.SETUP "ESP32_Device"
' Sets the BLE device name to "ESP32_Device" with the pin code 123456.
BLUETOOTH.SETUP "ESP32_Device", 123456

BLUETOOTH.CLEAR
Clears the BLE configuration, freeing up approximately 20KB of RAM. An error message might appear in the console, but this is normal and can be ignored.

BLUETOOTH.DELETE
Deletes the BLE configuration, freeing up approximately 40KB of RAM. After executing this command, the BLE cannot be used again without restarting the ESP32 module. This is applicable only to the
“classic ESP32.”

BLUETOOTH.POWER pow
Sets the output power level from 0 to 7, corresponding to -12dBm to +9dBm.

BLUETOOTH.WRITE "text"
Writes a text message to the connected device using the notification channel.

BLUETOOTH.READ$
Returns a text message from the connected device.

BLUETOOTH.LEN
Returns the length of the message received from the connected device.

BLUETOOTH.CONNECTED
Returns 1 if a device is connected, or 0 if not.

BLUETOOTH.STATUS
Returns the status of the BLE connection, useful in event handling.
Possible return values:

       0: None
       1: Device connected
       2: Device disconnected
       3: Message received in server mode
       4: Scan terminated
       5: Message received in client mode
BLUETOOTH.WRITE_IOBUFF(buff_num [, start [, size]])
Writes data from an IO BUFFER to the connected device using the notification channel.

BLUETOOTH.READ_IOBUFF(buff_num)
Reads data into an IO BUFFER from the connected device.

BLUETOOTH.SCAN time
Initiates a BLE scan for time seconds.

BLUETOOTH.SCANRESULT$
Returns the list of devices found during the scan in JSON format.

Client Mode Functions

The following commands support BLE client mode functionality, enabling the ESP32 to connect to external BLE server devices:

BLUETOOTH.CLIENT mac, service_UUID, characteristic_UUID
Connects the ESP32 to a BLE server device with the specified MAC address, service UUID, and characteristic UUID. This command is essential for establishing direct communication with specific BLE
peripherals, such as sensors or keyboards.
Note: The mac address for this command can be obtained by performing a BLUETOOTH.SCAN, which lists nearby BLE devices along with their MAC addresses. Additionally, when the characteristic UUID is
defined in BLUETOOTH.CLIENT, it enables message reception via the ONBLUETOOTH event, similar to the RX Characteristic UUID.

BLUETOOTH.CLWRITE characteristic_UUID, "text"
Writes a text string to the specified characteristic UUID on the connected BLE server.

BLUETOOTH.CLWRITE_IOBUFF characteristic_UUID, (buff_num [, start [, size]])
Writes data from an IO BUFFER to a characteristic on the connected BLE server, useful for managing binary data transfers.

Event Handling

The ESP32 provides an event mechanism to handle BLE-related events asynchronously:

ONBLUETOOTH label
Defines the event routine for Bluetooth (BLE) operations. The BLUETOOTH.STATUS function is useful within this event handler to determine the specific type of event that occurred.
Examples for the Server Mode:
print ramfree(1) 'ramfree before

onbluetooth ble_receive
bluetooth.setup "bleServer", 1
print ramfree(1) 'ramfree after

IOBUFF.DIM(1, 10) = 65, 66, 67, 68, 69, 70, 71, 72, 73, 74

timer0 500, send_msg
wait

Send_msg:
  'bluetooth.write_iobuff(1, 5, 2)
  bluetooth.write "_" + str$(rnd(1000)) + chr$(10)
return

ble_receive:
  print bluetooth.len, bluetooth.status
  if bluetooth.status = 3 then
    bluetooth.read_iobuff(0)
    for z = 1 to iobuff.len(0)
      print iobuff.read(0, z-1),
    next z
    print
  end if
return

Receiving parameters from Xiaomi Mijia “Hacked” temperature sensors where the information are included into the Advertising message
wlog ramfree(1)
onbluetooth ble_receive
bluetooth.scan 10

z = 1
while 1
  while (bluetooth.status <> 4)
    print z
    pause 100
     z = z + 1
  wend
  gosub ble_receive
  bluetooth.scan 10
wend
wait

ble_receive:
  'print bluetooth.len, bluetooth.status
  select case bluetooth.status
  case 1: print "BLE Device Connected"
  case 2: print "BLE Device Disconnected"
  case 3:
       bluetooth.read_iobuff(0)
      for z = 1 to iobuff.len(0)
         print iobuff.read(0, z-1),
      next z
      print
  case 4:
      print "scan terminated"
       a$ = bluetooth.scanresult$
     ' wlog a$
       sens1$ = json$(a$, "ATC_941E4C.Data")
       extract_params sens1$, "Bedroom"
       sens2$ = json$(a$, "ATC_C5C5B9.Data")
       extract_params sens2$, "Kitchen"
      bluetooth.scan 10 ' restart the scan
end select
return

sub extract_params (sens$, id$)
  if (sens$ <> "not found") then
    a = iobuff.fromhex(0, sens$)
    temp = iobuff.read(0, 6) * 256 + iobuff.read(0, 7)
    if (temp > 32767) then temp = temp - 65536
    hum = iobuff.read(0, 8)
    batt = iobuff.read(0, 9)
    cnt = iobuff.read(0, 12)
    wlog "sensor: "; id$, "humidity "; hum, "Temperature "; temp/10,
"Battery "; batt, "counter ";cnt
  endif
end sub

Example for the client mode
bluetooth.clear
onbluetooth ble_receive
bluetooth.scan 5
pause 6000
' this is the mac address of an HLK LD2450
bluetooth.client "13:BC:0F:4E:67:E8", "FFF0", "FFF1"
wait

ble_receive:
print bluetooth.len, bluetooth.status, ramfree(1)
select case bluetooth.status
  case 1
    print "------>Device Connected"
  case 2
    print "======<Device Disconnected"
  case 4
    a$ = bluetooth.scanresult$

       wlog a$

   case 5
     bluetooth.READ_IOBUFF(0)
     print iobuff.tohex$(0)

end select

return

Example with the extraction of parameters using IoBuffers
bluetooth.clear
onbluetooth ble_receive
bluetooth.scan 5
pause 6000
' this is the mac address of an HLK LD2450
bluetooth.client "13:BC:0F:4E:67:E8", "FFF0", "FFF1"
wait

ble_receive:
print bluetooth.len, bluetooth.status, ramfree(1)
select case bluetooth.status
  case 1
    print "------>Device Connected"
  case 2
    print "======<Device Disconnected"
  case 4
    a$ = bluetooth.scanresult$
    wlog a$

  case 5
    bluetooth.READ_IOBUFF(0)
    print iobuff.tohex$(0)
    if iobuff.len(0) = 30 then
       buff$ = iobuff.tohex$(0)
       k = iobuff.read(0,4) + iobuff.read(0,5) * 256
      if (k > 32767) k = -k+32768
       x = k
       k = iobuff.read(0,6) + iobuff.read(0,7) * 256
      if (k > 32767) k = -k+32768
       y = k
       k = iobuff.read(0,8) + iobuff.read(0,9) * 256
      if (k > 32767) k = -k+32768
       speed = k
       dist = sqr(x^2 + y^2)
       k = iobuff.read(0,10) + iobuff.read(0,11) * 256
      if (k > 32767) k = -k+32768
       r = k
      print x, y, speed, dist, r
    end if
end select
return
