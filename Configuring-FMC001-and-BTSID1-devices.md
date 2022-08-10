### Devices of our interest

Our solution for asset location technology (hardware part) consists of two types of devices. These devices provide either GPS location of an asset (e.g. ambulance) or relative position of an asset (e.g. defibrillator in ambulance) to its GPS-enabled "neighbour". We use Teltonika GPS trackers `FMC001` and bluetooth `BTSID1` Eye Beacons for these purposes.

### Beacons configuration

Even though beacon configuration is simple, it is worth explaining for better understanding. Firstly, download and install Teltonika's EYE APP for your Android / iOs device and enable bluetooth. Beacon should be placed not far from the mobile device. It will be soon recognised -- tap on it and enter 123456 PIN.

![01-eye-app-found-devices](https://user-images.githubusercontent.com/2635290/183943777-79272e4f-a4c5-4fdd-9d77-ffa892735d2b.jpg)

It is recommended to update firmware for the beacon if there is an update available (the latest version as of time of writing is 1.2.8). Then tap `Configure`.

<img width="437" alt="image" src="https://user-images.githubusercontent.com/5511940/2635290/183944605-fda6e05c-b56e-4fac-be1f-ef5d2b3f5e11.jpg">

![02-eye-app-configure-device](https://user-images.githubusercontent.com/2635290/183944605-fda6e05c-b56e-4fac-be1f-ef5d2b3f5e11.jpg)

Change `Advertising interval settings` to `Interval 3 (s)` -- this is to extend the beacon's battery lifetime but still preserve good connectivity. Leave `Eddystone` protocol as is -- it is better than iBeacon (more modern and better supported around). Also change neither `Device name settings` nor `iBeacon / Eddystone settings` in `Advanced settings`. We will not be using them for beacon identification -- MAC address is sufficient enough for that purpose. Also leave `Power signal settings` unchanged. This is supposed to greatly influence connectivity. Tap the `SAVE` button and then `Leave` button at the top right corner.

![03-eye-app-configure-device-next-steps](https://user-images.githubusercontent.com/2635290/183946241-a0485e1a-b26d-41e2-a6fd-bc0971b7f72b.jpg)

Continue with other beacons. They can be matched by MAC addresses if many: i.e. compare the last couple of symbols (`...:7E:7D`) in `Devices near me` list with `MAC` symbols, printed on a device (or use QR code to read `MAC`). Please note that MAC addresses are only visible on Android version of EYE APP. Also Android EYE APP supports devices with iBeacon protocol, unlike iOs one.

It is sometimes challenging to find beacons in EYE APP. However, if paired using PIN, the connection is rather stable. Larger `Advertising interval` causes worse finding capabilities. Please be patient and pair as quickly as possible once the beacon is found.