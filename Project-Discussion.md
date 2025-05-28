## Challenges
- Light sensor on Thingy52 (BH1745) had no driver.          
- ESP32-S3-EYE received on Thursday 22 May, leaving just one week to set up the camera and collect sufficient training data on this device.         
- Seemingly running out of storage on the ESP32-S3-EYE.        
- Unable to configure PWM signal on ESP32C3 DK (Zephyr samples not working, PWM pin constantly low).               
## Solutions
- Configure BH1745 directly with I2C communication.           
- Use a multi-threaded approach for collecting image data and sending it via a TCP socket. Once this was set up, save the image data on the PC side to use as training data.               
- Saving large variables for storing image frames in PSRAM.    
- Use direct-GPIO communication between the ESP32C3 DK and the Disco L475 IOT01, treating the ESP32C3 DK as the fan (servo) controller and the Disco L475 IOT01 as the fan (servo) actuator.     
## Improvements
- Choose boards that are all WiFi enabled.    
- Reduce latency in displays.          
- Improve image quality (consistently high quality image data).         