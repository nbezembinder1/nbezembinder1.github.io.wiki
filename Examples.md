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

The directory `DA1458x` contains the binaries for the DA14580. Using [Dialog's SmartSnippets Bluetooth software platform](http://www.dialog-semiconductor.com/bluetooth-smart/development-tools) you can store the image file to flash memory of the device. The SmartSnippets can be found on [Dialog's customer support site](http://support.dialog-semiconductor.com/connectivity). (Registration required)

***

### <a name="beacons">Beacon Demo</a>

<img src="https://nbezembinder1.github.io/dialog/apps/screenshots/beacons.png" style="float:left" align="left" width="133" />

This application provides a quick demonstration of the DA1458x. The Bluetooth device is able to broadcast multiple beacon formats such as Eddystone, iBeacon and AltBeacon. The app detects both Eddystone and iBeacon format. Once the mobile device gets close to the beacon the app will display some information.  

Using the overflow button in the upper-right corner it is possible to change the RSSI threshold and offset. These values are used to determine the required signal strength of the beacon before the data is displayed on the screen.

To use the application with your own iBeacon or Eddystone beacons, change the `var beaconRegions` object in `app-ibeacon.js` or `var beaconData` object in `app-eddystone.js` to match your own data.

The directory `DA14580` contains the binaries for the DA14580. Using [Dialog's SmartSnippets Bluetooth software platform](http://www.dialog-semiconductor.com/bluetooth-smart/development-tools) you can store the image file to flash memory of the device. The SmartSnippets can be found on [Dialog's customer support site](http://support.dialog-semiconductor.com/connectivity). (Registration required)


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

***

###   <a name="1kb">1KB Demo</a>  

<img src="https://nbezembinder1.github.io/dialog/apps/screenshots/1kb.png" style="float:left" align="left" width="133" />

This application provides a quick demonstration of the DA14580. The firmware on the DA14580 contains two characteristics: one for writing and one for notifying. The application scans for Bluetooth enabled devices and displays a list of found devices in the area. Upon connection of the device, the application enables the notification and sets the data handler.

The app uses a write characteristic to write a counter value to the device. When the counter value is received, the DA14580 prepares a buffer of data (100 bytes) and sends out a notification with the data to the mobile device. 
Each time a new notification is received, the phone reads the buffer. The data is converted to a readable string and is displayed on the screen. Also, a new counter value is written to the device. This process is repeated ten times to read a total of 1KB of data from the peripheral device.

In the Bluetooth Core Specification the maximum transmission unit (MTU) size is set to 20 bytes (excluding header data). In the DA14580 it is possible to increase the maximum amount of data that can be transferred in one transmission.

***

###   <a name="blescan">BLE Scan</a>  

<img src="https://nbezembinder1.github.io/dialog/apps/screenshots/blescan.png" style="float:left" align="left" width="133" />

This application demonstrates how to scan for Bluetooth Low Energy (BLE) enabled devices and displays the signal strength (RSSI) of found devices in a list.

Bluetooth devices are filtered by MAC (device) addresses, set in `app.js`. A button is added so users can add extra MAC addresses to this list. This application only works on Android since iOS uses random UUIDs to distinguish devices instead of MAC addresses

This application is based on the [BLE Scan application](https://github.com/evothings/evothings-examples/tree/master/examples/ble-scan).

***

###   <a name="compass">IoT Compass </a>  

<img src="https://nbezembinder1.github.io/dialog/apps/screenshots/compass.png" style="float:left" align="left" width="133" />

This application demonstrates the functionality of the [DA14583 IoT Sensor](http://www.dialog-semiconductor.com/iotsensor). The IoT Sensor provides the means to gather and process sensor data among six different sensors.

```
BMI160 – 3 axis inertial sensor (accelerometer and gyroscope)
BMM150 – 3 axis geomagnetic sensor (magnetometer)
BME280 – pressure, humidity and temperature sensor
```

The data is gathered by the DA14583, process and transferred over Bluetooth Low Energy to the application running on the smartphone. The app uses the magnetometer data from the IoT Sensor to calculate the angle.

The directory `DA14583` contains the binary for the IoT Sensor. Using [Dialog's SmartSnippets Bluetooth software platform](http://www.dialog-semiconductor.com/bluetooth-smart/development-tools) you can store the image file to flash memory of the device. The SmartSnippets can be found on [Dialog's customer support site](http://support.dialog-semiconductor.com/connectivity). (Registration required)

*The application requires the use of the SFL firmware*

This example uses a [high-level JavaScript library](/nbezembinder1/nbezembinder1.github.io/wiki/Libraries#iotsensor) for communicating with the IoT Sensor.

***

###   <a name="weatherstation">IoT Weather Station</a>  

<img src="https://nbezembinder1.github.io/dialog/apps/screenshots/weatherstation.png" style="float:left" align="left" width="193" />

This application demonstrates the functionality of the [DA14583 IoT Sensor](http://www.dialog-semiconductor.com/iotsensor). The IoT Sensor provides the means to gather and process sensor data among six different sensors.

```
BMI160 – 3 axis inertial sensor (accelerometer and gyroscope)
BMM150 – 3 axis geomagnetic sensor (magnetometer)
BME280 – pressure, humidity and temperature sensor
```

The data is gathered by the DA14583, process and transferred over Bluetooth Low Energy to the application running on the smartphone. The app uses the environmental sensors from the IoT Sensor to create a weather station.

The directory `DA14583` contains the binary for the IoT Sensor. Using [Dialog's SmartSnippets Bluetooth software platform](http://www.dialog-semiconductor.com/bluetooth-smart/development-tools) you can store the image file to flash memory of the device. The SmartSnippets can be found on [Dialog's customer support site](http://support.dialog-semiconductor.com/connectivity). (Registration required)

*The application requires the use of the SFL firmware*

This example uses a [high-level JavaScript library](/nbezembinder1/nbezembinder1.github.io/wiki/Libraries#iotsensor) for communicating with the IoT Sensor.