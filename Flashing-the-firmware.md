# Download prebuilt firmware

Images can be downloaded from [CameraBrick releases](https://github.com/pink0D/CameraBrick/releases)

Choose the image that matches your camera model.

# Flashing the image

The image can be flashed to the controller using just a web-based [ESPWebTool](https://esptool.spacehuhn.com/).

1. Connect the ESP32 directly to the computer's USB port. Avoid USB hubs since they might cause uploading issues
1. For M5Stack Atom Camera, click and hold the reset button  for 2 seconds until the LED flashes green.
1. Click the settings icon under the Connect button and make sure the baud rate is set to 921600 (for ESP32CAM and M5Stack Atom Camera) or 115200 (for M5Stack Timer Camera) 
1. Click Connect and select the port which the board is connected to
1. Leave just one row in the partition table so the configuration matches the screenshot (the offset must be set to 0)
1. Select the downloaded image file and start flashing by clicking Program
1. Disconnect the board from the computer and connect it to a [power supply](https://github.com/pink0D/CameraBrick/wiki/Powering-options)
1. Connecto to the CameraBrick using a smartphone ([wiki](https://github.com/pink0D/CameraBrick/wiki/Using-the-CameraBrick))

If you cannot see a COM-port after connecting ESP32 to computer's USB port, make sure device drivers are installed. Some systems may require manual installation: [ESP32CAM drivers](https://github.com/pink0D/GeekShield/wiki/Uploading-sketches) and [TimerCam drivers](https://docs.m5stack.com/en/unit/timercam_f)

M5Stack Atom Camera needs to be reset in download mode

<img width="324" height="299" alt="download mode" src="https://github.com/user-attachments/assets/4ad07de3-bfa3-4067-8154-0052b285286d" />

<img width="1204" height="967" alt="image" src="https://github.com/user-attachments/assets/368c857e-096e-460d-8f95-7090d5a58f36" />

<img width="1204" height="968" alt="image" src="https://github.com/user-attachments/assets/217db0e9-5129-4c52-be59-1f33daaef20d" />

<img width="1204" height="968" alt="image" src="https://github.com/user-attachments/assets/7a047047-ecdc-4164-9e23-4b9c71c43412" />


