## Devices of our interest

Our solution for asset location technology (hardware part) consists of two types of devices. These devices provide either GPS location of an asset (e.g. ambulance) or relative position of an asset (e.g. defibrillator in ambulance) to its GPS-enabled "neighbour". We use Teltonika GPS trackers `FMC001` and bluetooth `BTSID1` Eye Beacons for these purposes.

## Beacons configuration (BTSID1)

Even though beacon configuration is simple, it is worth explaining for better understanding. Firstly, download and install Teltonika's EYE APP for your Android / iOs device and enable bluetooth. Beacon should be placed not far from the mobile device. It will be soon recognised -- tap on it and enter 123456 PIN.

<img src="https://user-images.githubusercontent.com/2635290/183943777-79272e4f-a4c5-4fdd-9d77-ffa892735d2b.jpg" width="360">

It is recommended to update firmware for the beacon if there is an update available (the latest version as of time of writing is 1.2.8). Then tap `CONFIGURE`.

<img src="https://user-images.githubusercontent.com/2635290/183944605-fda6e05c-b56e-4fac-be1f-ef5d2b3f5e11.jpg" width="360">

Change `Advertising interval settings` to `Interval 3 (s)` -- this is to extend the beacon's battery lifetime but still preserve good connectivity. Leave `Eddystone` protocol as is -- it is better than iBeacon (more modern and better supported around). Also change neither `Device name settings` nor `iBeacon / Eddystone settings` in `Advanced settings`. We will not be using them for beacon identification -- MAC address is sufficient enough for that purpose. Also leave `Power signal settings` unchanged. This is supposed to greatly influence connectivity. Tap `SAVE` button and then `Leave` button at the top right corner.

<img src="https://user-images.githubusercontent.com/2635290/183946241-a0485e1a-b26d-41e2-a6fd-bc0971b7f72b.jpg" width="360">

Continue with other beacons. They can be matched by MAC addresses if many: i.e. compare the last couple of symbols (`...:7E:7D`) in `Devices near me` list with `MAC` symbols, printed on a device (or use QR code to read `MAC`). Please note that MAC addresses are only visible on Android version of EYE APP. Also Android EYE APP supports devices with iBeacon protocol, unlike iOs one.

It is sometimes challenging to find beacons in EYE APP. However, if paired using PIN, the connection is rather stable. Larger `Advertising interval` causes worse finding capabilities. Please be patient and pair as quickly as possible once the beacon is found.

## Teltonika configurator (FMC001)

Download zip file from https://wiki.teltonika-gps.com/view/Teltonika_Configurator_versions#For_FMC001 official site and unzip it into Windows environment. The minimal version is `Teltonika.Configurator_1.7.22_B.3.27_R.21`. Then follow https://wiki.teltonika-gps.com/view/FMC001_First_Start#How_to_install_USB_drivers_.28Windows.29 installation guide i.e. install `TeltonikaCOMDriver.exe` and `MS .NET Framework 4.6.2`. On different systems running may fail with different errors. Please ensure 4.6.2 or similar version of .NET is used (e.g. 4.8). Also, sometimes it is not required to install `TeltonikaCOMDriver.exe` manually, but to do that when opening the configurator. Also, FMC001 can be connected through bluetooth.

![Selection_606](https://user-images.githubusercontent.com/2635290/183965712-a6f46c19-5f8a-4879-a197-c3f1c5187db9.png)

Power-up FMC001 and connect to Windows through USB cable. Open the configurator and observe connected device. If there is a message `Unable to find driver installation...` press `NO`. Tap on the device.

![Selection_608](https://user-images.githubusercontent.com/2635290/183971438-b09c44c5-8b8f-4d48-be26-869a63a57c0e.png)

### System

Go to System tab and change:

* `Data Protocol` to `Codec 8 Extended`
* `Records Saving/Sending Without TS` to `Always` (for testing)
* `Sleep Settings` to `Disable` (for testing)

![Selection_621](https://user-images.githubusercontent.com/2635290/183980698-2cb30c74-abb8-4be2-b91d-a506503fe411.png)

Press `Save to device` button and then `OK`.

### GPRS

* `APN` to `internet`
* `Domain` to `77.123.137.99` (for testing in http://gps.teltonika.ua/)
* `Port` to `21965` (for testing in http://gps.teltonika.ua/)

![Selection_622](https://user-images.githubusercontent.com/2635290/183982185-b83cbc16-dd25-44b5-97dd-9e18f8396c1a.png)

Press `Save to device` button and then `OK`.

### Data Acquisition

* `On Stop` + `Min Period` + `Home` to `60`
* `On Stop` + `Send Period` + `Home` to `5`
* `Moving` + `Min Period` + `Home` to `60`
* `Moving` + `Send Period` + `Home` to `5`

![Selection_623](https://user-images.githubusercontent.com/2635290/183984297-5a83c68a-2331-4480-ab02-770dbf0c5aa7.png)

Press `Save to device` button and then `OK`.

### Bluetooth

* `BT Radio` to `Enable (hidden)` (for security)

![Selection_624](https://user-images.githubusercontent.com/2635290/183985560-1b05298b-f52f-4b88-ac14-742fe146484c.png)

Press `Save to device` button and then `OK`.

### Beacon List

* `Beacon Detection` to `All`
* `Beacon Record` to `Periodic` (to enable records with different rssi, not only appear / dissappear ones)
* `Becon Mode` to `Advanced`

![Selection_625](https://user-images.githubusercontent.com/2635290/183988268-3a9b4f8a-df2c-4973-948b-4bc6d0ee7fa5.png)

* `Beacons Capturing Configuration` in the first line enter following values: `EddyStone`, `AAFE0000`, `9`, `3`, `0`, `0`, `48`, `2`, `MAC Address`

![Selection_626](https://user-images.githubusercontent.com/2635290/183988322-90f55b9f-dad0-4e88-b7e2-fd70214ea104.png)

Press `Save to device` button and then `OK`.

### I/O

* all params change to `None`, except `External Voltage` (for testing)

![Selection_627](https://user-images.githubusercontent.com/2635290/183989720-3af8fb18-d7c8-4e8c-bf80-cce0f03089ee.png)

Press `Save to device` button and then `OK`.

### Observe packets

Check with Arsen to register FMC001 device in http://gps.teltonika.ua/, go to this site and its `Messages` tab. Choose `From / To` for today and observe recently sent packets.

![Selection_628](https://user-images.githubusercontent.com/2635290/183991356-fc45ad73-389f-4cd8-9e61-00851cda1b08.png)