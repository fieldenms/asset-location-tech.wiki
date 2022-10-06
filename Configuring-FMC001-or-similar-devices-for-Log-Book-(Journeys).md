### System
   * in `GNSS Source` enable `Galileo` (_this adds additional satellites and improves connectivity_ https://en.wikipedia.org/wiki/Galileo_(satellite_navigation))
   * in `Ignition Source` enable `Engine RPM` (this adds to stability of Ignition when its actually turned ON; i.e. it does not show Ignition OFF during trip)
     - sms (no brackets, **two** spaces in prefix): [` ` ` ` `setparam 101:12`] (see https://wiki.teltonika-gps.com/view/Template:FMB_Device_Family_Parameter_list#System_parameters Ignition settings)
### GPRS
   * `APN` to something (i.e. `internet` for Kyivstar)
   * `Domain` to `x1.xx5.x3.xx2`
   * `Port` to `4xxx`
### Trip \ Odometer
   * `Scenario Settings` -> `Low Priority`
   * `Eventual Records` -> `Enable`
   * `Mode` -> `Continuous`
   * `Odometer Value` -> `123456` (odometer value in kilometers at the moment of GPS tracker insertion into OBD II interface)
     - sms (no brackets, **two** spaces in prefix): [` ` ` ` `setparam 11807:123456`] (see https://wiki.teltonika-gps.com/view/Template:FMB_Device_Family_Parameter_list#Trip.2FOdometer Odometer Value)
### I/O
   (change `Priority` from `None` to `Low`)
   * `Ignition`
   * `Trip Odometer`
   * `Total Odometer`
   * `GNSS Status` (for testing only)
   * `External Voltage` (for testing only)    
   * `Battery Voltage` (for testing only)