![DataLogger](https://raw.githubusercontent.com/wiki/AR-Eye-Tracking-Toolkit/ARETT/img/DataLogger.png)

The data logger logs newly processed gaze data from the data provider to disk.

# Configuration

## Framework Components

Reference to the data provider which is subscribed to to get new processed gaze data.

## Configuration

Setting if the documents folder should be used to store data when running on the HoloLens 2. If not set and on all other platforms the data is saved to the [Unity persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html). On Windows this path is the AppData folder of the application.

The benefit of saving to the documents folder on HoloLens 2 is that this folder is accessible via USB for easy data transfer. The app data folder on the HoloLens 2 primarily is only accessible using the file explorer over the [device portal](https://docs.microsoft.com/de-de/windows/uwp/debug-test-perf/device-portal). While this access has the benefit of being wireless the documents folder can also be accessed the same way.