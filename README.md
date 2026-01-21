This project focuses on developing an adaptive headlight system for electric vehicles to improve night-time driving safety. The system uses LDR sensors to detect the intensity of oncoming vehicle lights. When high glare is detected, a microcontroller (Arduino Uno) automatically reduces the headlight brightness and changes its angle using a servo motor. Once the oncoming vehicle passes, the system restores the headlight to its original brightness and direction. This reduces glare for other drivers while maintaining good visibility for the user, making night driving safer, smarter, and more comfortable 


.

🔹 Short Technical Working Summary

LDR sensors sense incoming light intensity.

Arduino compares sensor value with a preset threshold.

If light is too strong:

Servo tilts headlight away.

LED brightness is reduced using PWM.

When glare reduces:

Headlight returns to normal angle.

Full brightness is restored.

This system is low-cost, automatic, eco-friendly, and suitable for modern electric vehicles.
