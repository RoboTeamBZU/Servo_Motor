🔹 Introduction

This repository documents the use of servo motors in our WRO Future Engineers robot.
Servo motors provide precise angular motion, making them ideal for tasks like arm movement, gate control, or object manipulation during the competition.

🔹 Features

Precise position control (typically 0°–180°).

PWM-based interface compatible with Raspberry Pi or Arduino.

Lightweight and compact, ideal for small mechanisms.

Can hold position under load.

🔹 Usage in WRO Robot

Manipulator Arm: Picking and placing objects.

Gate/Flap Mechanism: Opening/closing compartments or zones.

Sensor Adjustment: Rotating sensors to scan areas.

🔹 Example Usage

Control a servo via Raspberry Pi using GPIO PWM:

import RPi.GPIO as GPIO
import time

servo_pin = 17
GPIO.setmode(GPIO.BCM)
GPIO.setup(servo_pin, GPIO.OUT)

pwm = GPIO.PWM(servo_pin, 50)  # 50Hz frequency
pwm.start(0)

# Move servo to 90 degrees
pwm.ChangeDutyCycle(7.5)
time.sleep(1)

# Move servo to 0 degrees
pwm.ChangeDutyCycle(2.5)
time.sleep(1)

# Move servo to 180 degrees
pwm.ChangeDutyCycle(12.5)
time.sleep(1)

pwm.stop()
GPIO.cleanup()


🔹 Future Work

Combine multiple servos for steering movement.

Add feedback using potentiometers for closed-loop control.

Optimize movement sequences for faster task execution.
