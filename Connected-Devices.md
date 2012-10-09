### Getting a list of connected devices

devices will return a list of the connected device names

	ADB.devices

This operation also accept a timeout (seconds) argument which will throw an ADBError if the devices command does not execute successfully within the allotted timeout period.  The default timeout is 30 seconds.

### Using the devices list

items from the devices list may be passed to other commands to specify which device to execute the command on

	ADB.wait_for_device({:serial => ADB.devices[0]}, 60)

The command above will pause execution for up to 60 seconds while waiting for the first connected device to pass back a ready or online status.

