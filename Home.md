# VRFree Unreal Plugin

## Documentation

This package provides a sample integration of the VRFree system with the Unreal Engine.

### Project Setup
Copy the Plugin into your project (Plugins/VRFreePlugin), enable it in Edit > Plugins and you should be good to go.

If you wish to use our reference integration, copy Content/Pawn into your project as well.

The HandModel is licensed for use within Unreal Engine 4 only.

### Initialization
The plugin initializes automatically when loaded. To check if VRFree is working you can call `FVRFreeInput::isWorking` or read the `isVrFreeWorking` BP node.

`isGloveConnected` is also provided to check if the gloves are working. However, the VRFree datastream doesn’t provide such information, so it is estimated by reading the glove movement. This is about 99% accurate, but keep in mind there is margin for error.

### Hand Location
The plugin uses Unreal Motion Component system, similar to what other VR controllers use to track the hand.

!!!
_For this to work properly, controllers from a native VR system cannot be tracked at the same time. Please remove the batteries from the Oculus Touch controllers and make sure Vive controllers or nuckles are switched off when using VRFree!_
!!!

### Finger Tracking
The `FVRFreeHandData` struct was set up to mirror the VRFree `HandData` struct with Unreal types.

The location and all the rotators are in ‘calibrated space’ corresponding to the XRTrackingSystem used by the application.

The `GetLocalAdjustedData` function is provided to get local rotators.

### Calibration
The VRFree system needs to be calibrated using the VRFree Setup tool before using it in the Unreal Engine. To correct drifts, the plugin supports partial calibration to be available in the application.

The calibration is started by calling the `StartCalibration` blueprint node or `VRFreeInput::StartCalibration()`.

The plugin will then report the calibration pose and position instead of livedata from the VRfree system. When the user holds his hands still for a certain period of time, then the gloves will be calibrated. The progress can be read by calling `GetCalibrationProgress` BP node or `FVRFreeInput::calibrationCounter`, in ranges 0.0f to 1.0f.

To cancel the calibration in progress, call the `CancelCalibration` BP call or `FVRFreeInput::CancelCalibration()`.
In the sample integration, the calibration is called by pressing the _C_ key and cancelled by pressing the _M_ key.

### Support
Please use [Github issues](https://github.com/sensoryx/vrfree_unreal_sdk/issues) for issues or specific questions. For general questions you may reach to us directly.
The plugin was developed by iNFINITE Production, for any questions related to the Unreal integration itself, reach out to support@infinite.cz and please mention VRFree in the subject.
Regarding any other questions about the VRFree system, please contact Sensoryx at dev@sensoryx.com .



