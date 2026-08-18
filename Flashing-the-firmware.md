# Download firmware

Images can be downloaded from [CameraBrick releases](https://github.com/pink0D/CameraBrick/releases)

Choose the image that matches your camera model.

# Flashing the image

The image can be flashed to the controller using just a web-based [ESPWebTool](https://esptool.spacehuhn.com/).

1. Connect the ESP32 directly to the computer's USB port. Avoid USB hubs since they might cause uploading issues
1. For M5Stack Cameras, click and hold the reset button for 2 seconds
1. Click the settings icon under the Connect button and make sure the baud rate is set to 115200 (for ESP32CAM or M5Stack Timer Camera) or 921600 (for M5Stack Atom Camera)
1. Click Connect and select the port which the board is connected to
1. Leave just one row in the partition table so the configuration matches the screenshot (the offset must be set to 0)
1. Select the downloaded image file and start flashing by clicking Program
1. Wait until the upload is finished
1. Disconnect the board from the computer and connect it to a [power supply](https://github.com/pink0D/CameraBrick/wiki/Powering-options)
1. Connecto to the CameraBrick using a smartphone ([wiki](https://github.com/pink0D/CameraBrick/wiki/Using-the-CameraBrick))

If you cannot see a COM-port after connecting ESP32 to computer's USB port, make sure device drivers are installed. Some systems may require manual installation: [ESP32CAM drivers](https://github.com/pink0D/GeekShield/wiki/Uploading-sketches) and [TimerCam drivers](https://docs.m5stack.com/en/unit/timercam_f)

M5Stack Cameras need to be reset in download mode


<img alt="download mode" src="https://github.com/user-attachments/assets/4ad07de3-bfa3-4067-8154-0052b285286d" />
<img width="1000" height="670" alt="image" src="https://github.com/user-attachments/assets/ef0ce159-2643-4391-980b-e2db3b5eb2fc" />



<img alt="image" src="https://github.com/user-attachments/assets/368c857e-096e-460d-8f95-7090d5a58f36" />


<img alt="image" src="https://github.com/user-attachments/assets/217db0e9-5129-4c52-be59-1f33daaef20d" />


<img alt="image" src="https://github.com/user-attachments/assets/34348e3b-a6f7-40e9-a88f-ce439fde3167" />




