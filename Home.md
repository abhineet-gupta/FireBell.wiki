## Build 

- Use Android Studio
- run on an Android device - virtual or otherwise 
- minimum SDK: 19

## Test App

Enter the following address in app, to test:
```14 The Avenue, Windsor```


Multiple dots representing sensing devices should show up in the neighbourhood when clicked on `Map`. Each of them presents brief info when clicked upon.
Those in **red** are reporting danger due to either CO, temperature or smoke values being over the threshold.
Those in **green** report normal and safe environments.

More details, e.g. sensor values, can be read under `Dashboard->Status` for sensors within a 50-meter radius.

## Data Manipulation

### Adding Sensor Data

- Fake sensor data can be generated via [this](../tree/master/remote_sensor/FakeSensorData.py) script.
- Sensor data can be *manually* added via a POST request to `http://13.72.243.229/add.php` with the following form data:
 - `sensor_id` [Integer]
 - `temp` [Float, in deg C]
 - `co` [Integer, in PPM, preferably 0-30]
 - `smoke` [0 or 1 - represents detection of smoke as boolean]

### Retrieving Sensor Data

- Each sensor can provide its last sensor values + location via a GET call to `http://13.72.243.229/retrieve_loc.php` with no parameters.
- Individual sensors can be queried for N number of records via a GET request to `http://13.72.243.229/retrieve.php` with the following two parameters: `sid=X` and `limit=Y` where X is the *sensor_id* and Y is the number of records to retrieve.

PHP scripts to enable the above manipulation can be found in [remote_sensor/azure_api](../tree/master/remote_sensor/azure_api "Sensor Scripts").