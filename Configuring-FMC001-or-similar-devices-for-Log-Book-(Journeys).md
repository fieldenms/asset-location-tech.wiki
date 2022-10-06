### System
   * in `GNSS Source` enable `Galileo` (_this adds additional satellites and improves connectivity_ https://en.wikipedia.org/wiki/Galileo_(satellite_navigation))
### GPRS
   * `APN` to something (i.e. `internet` for Kyivstar)
   * `Domain` to `x1.xx5.x3.xx2`
   * `Port` to `4xxx`
### Trip \ Odometer
   * `Scenario Settings` -> `Low Priority`
   * `Eventual Records` -> `Enable`
   * `Mode` -> `Continuous`
   * `Odometer Value` -> `123456` (odometer value in kilometers at the moment of GPS tracker insertion into OBD II interface)
### I/O
   (change `Priority` from `None` to `Low`)
   * `Ignition`
   * `Trip Odometer`
   * `Total Odometer`
   * `GNSS Status` (for testing only)
   * `External Voltage` (for testing only)    
   * `Battery Voltage` (for testing only)