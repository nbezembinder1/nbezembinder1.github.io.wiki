The following example applications are built using the Evothings Studio. You can find the source code for these apps [here](/nbezembinder1/nbezembinder1.github.io/tree/master/dialog/apps).

You can run the examples on your smartphone using the source code on this GitHub repository.
* Install the Evothings Viewer mobile application on your smartphone (download from [App Store](https://itunes.apple.com/en/app/evothings-viewer/id1029452707?mt=8) or [Google Play](https://play.google.com/store/apps/details?id=com.evothings.evothingsviewer&hl=en))
* Open the [index website](https://nbezembinder1.github.io/dialog/dialog-evothings/index.html) in the browser on your smartphone and select one of the available applications.

The URLs in the application open the Evothings Viewer using the `evo:` URL scheme. The Viewer application then runs the application using the `html:` scheme.

In order to run the application your smartphone must run either Android 4.3 (or higher) or iOS 7+.

## Example overview
<table>
    <tr valign="top">
        <td width="33%">Blinky<br><a href="#blinky"><img width="133" src="https://nbezembinder1.github.io/dialog/apps/screenshots/blinky.png"></a></td>
        <td width="33%">Beacons<br><a href="#beacons"><img width="133" src="https://nbezembinder1.github.io/dialog/apps/screenshots/beacons.png"></a></td>
        <td width="33%">IoT Sensor<br><a href="#iotsensor"><img width="133" src="https://nbezembinder1.github.io/dialog/apps/screenshots/iotsensor.png"></a></td>
    </tr>
    <tr valign="top">
        <td width="33%">1KB Demo<br><a href="#1kb"><img width="133" src="https://nbezembinder1.github.io/dialog/apps/screenshots/1kb.png"></a></td>
        <td width="33%">BLE Scan<br><a href="#blescan"><img width="133" src="https://nbezembinder1.github.io/dialog/apps/screenshots/blescan.png"></a></td>
        <td width="33%">IoT Compass<br><a href="#compass"><img width="133" src="https://nbezembinder1.github.io/dialog/apps/screenshots/compass.png"></a></td>
    </tr>
    <tr valign="top">
        <td colspan="3" align="middle">IoT Weather Station<br><a href="#weatherstation"><img width = "193" src="https://nbezembinder1.github.io/dialog/apps/screenshots/weatherstation.png"></a></td>
    </tr>
</table>

***

### <a name="blinky">Blinky App</a>
<img src="https://nbezembinder1.github.io/dialog/apps/screenshots/blinky.png" align="left" width="133" />

This application demonstrates the functionality of the DA1458x Development Kit. It is a simple
application which demonstrates basic initialization of DA1458x and LED blinking. A user can control
the LED on the Development Kit via the application on his smartphone.

A Bluetooth Low Energy connection is set up between the Development Kit (DK) and the
smartphone. The user interface on the smartphone consists of multiple buttons to turn the LED on or
off and a slider to control the blinking speed of the LED. A button is added to the DK as an extra
component. Pressing the button has effect on the mobile device to demonstrate the connection is
bidirectional.

TODO: Add information about loading the correct firmware on the device.

***

### <a name="beacons">Beacon Demo</a>

<img src="https://nbezembinder1.github.io/dialog/apps/screenshots/beacons.png" style="float:left" align="left" width="133" />

This application provides a quick demonstration of the DA1458x. The Bluetooth device is able to broadcast multiple beacon formats such as Eddystone, iBeacon and AltBeacon. The app detects both Eddystone and iBeacon format. Once the mobile device gets close to the beacon the app will display some information.  

Using the overflow button in the upper-right corner it is possible to change the RSSI threshold and offset. These values are used to determine the required signal strength of the beacon before the data is displayed on the screen.

To use the application with your own iBeacon or Eddystone beacons, change the `var beaconRegions` object in `app-ibeacon.js` or `var beaconData` object in `app-eddystone.js` to match your own data.

TODO: Add information about loading the correct firmware on the device. 


***
  
###   <a name="iotsensor">IoT Sensor App</a>  

<img src="https://nbezembinder1.github.io/dialog/apps/screenshots/iotsensor.png" style="float:left" align="left" width="133" />

This application demonstrates the functionality of the [DA14583 IoT Sensor](http://www.dialog-semiconductor.com/iotsensor). The IoT Sensor provides the means to gather and process sensor data among six different sensors.

```
BMI160 – 3 axis inertial sensor (accelerometer and gyroscope)
BMM150 – 3 axis geomagnetic sensor (magnetometer)
BME280 – pressure, humidity and temperature sensor
```

The data is gathered by the DA14583, processed and transferred over Bluetooth Low Energy to the
application running on the smartphone. The app displays the data from the IoT sensor graphically.

In order to use the application, the correct firmware must be loaded on the IoT Sensor. See the user manual on the [Dialog customer support site](http://support.dialog-semiconductor.com) for more information.

This example uses a [high-level JavaScript library](/nbezembinder1/nbezembinder1.github.io/wiki/Libraries#iotsensor) for communicating with the IoT Sensor.
