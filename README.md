# ESI---EXP-09

# EXP 09 – IMPLEMENTATION OF GPIO INTERFACING WITH RASPBERRY PI USING PYTHON – LED, PUSH BUTTON AND SENSOR

**Name:** SIVACHARAN S
**Register Number:** 212225060267

## AIM
To implement GPIO interfacing with a Raspberry Pi using Python by controlling an LED and reading a push button and a sensor, simulated in Wokwi.

## APPARATUS REQUIRED
| S.No | Component        | Quantity    |
| ---- | ---------------- | ----------- |
| 1    | Raspberry Pi     | 1           |
| 2    | LED              | 1           |
| 3    | Push button      | 1           |
| 4    | Resistor – 220 Ω | 1           |
| 5    | Sensor           | 1           |
| 6    | Breadboard       | 1           |
| 7    | Jumper wires     | As required |
| 8    | Computer/laptop  | 1           |

### Software Required
- Wokwi online simulator
- Python 3
- `RPi.GPIO` library

## THEORY
GPIO (General Purpose Input/Output) pins on the Raspberry Pi can be set as inputs or outputs from a program.

- **Output** pins drive devices such as LEDs.
- **Input** pins read devices such as push buttons and sensors.

In this experiment the LED is on an output pin, and the push button and sensor are on input pins. The Python program reads both inputs and turns the LED on when the button is pressed or the sensor is triggered.

## GPIO PIN CONNECTIONS
| Component                  | Raspberry Pi GPIO   | Function |
| -------------------------- | ------------------- | -------- |
| LED anode                  | GPIO 17             | Output   |
| LED cathode                | GND through 220 Ω   | Ground   |
| Push button                | GPIO 27             | Input    |
| Push button other terminal | GND                 | Ground   |
| Sensor VCC                 | 5V / 3.3V           | Power    |
| Sensor GND                 | GND                 | Ground   |
| Sensor OUT                 | GPIO 22             | Input    |

## BLOCK DIAGRAM
```text
              ┌──────────────────────┐
              │     Raspberry Pi     │
              │                      │
              │   GPIO 17 ───────────┼────> LED
              │                      │
              │   GPIO 27 <──────────┼──── Push Button
              │                      │
              │   GPIO 22 <──────────┼──── Sensor
              │                      │
              └──────────────────────┘
                         │
                         ▼
                        GND
```

<img width="1200" height="630" alt="Circuit" src="https://github.com/user-attachments/assets/a7c38f56-e7d5-459e-8b07-e117ae760f29" />

## ALGORITHM
1. Start.
2. Import the `RPi.GPIO` and `time` libraries.
3. Set BCM pin numbering.
4. Set the LED pin as output, and the button and sensor pins as inputs.
5. Read the button and the sensor continuously.
6. If the button is pressed or the sensor is HIGH, turn the LED ON; otherwise turn it OFF.
7. Repeat until stopped, then clean up the GPIO pins.

## PROGRAM
```python
import RPi.GPIO as GPIO
import time

# GPIO pin numbers
LED = 17
BUTTON = 27
SENSOR = 22

# GPIO setup
GPIO.setmode(GPIO.BCM)
GPIO.setup(LED, GPIO.OUT)
GPIO.setup(BUTTON, GPIO.IN, pull_up_down=GPIO.PUD_UP)
GPIO.setup(SENSOR, GPIO.IN)

try:
    while True:
        button_state = GPIO.input(BUTTON)
        sensor_state = GPIO.input(SENSOR)

        # LED ON when button is pressed or sensor is triggered
        if button_state == GPIO.LOW or sensor_state == GPIO.HIGH:
            GPIO.output(LED, GPIO.HIGH)
            print("LED ON")
        else:
            GPIO.output(LED, GPIO.LOW)
            print("LED OFF")

        time.sleep(0.2)

except KeyboardInterrupt:
    print("Program stopped")

finally:
    GPIO.cleanup()
```

## PROCEDURE
1. Open the Wokwi simulator and create a Raspberry Pi project.
2. Add the LED, resistor, push button, sensor and wires.
3. Connect the LED to GPIO 17 through a 220 Ω resistor.
4. Connect the push button to GPIO 27 and the sensor output to GPIO 22.
5. Make the VCC and GND connections.
6. Enter the Python program and run the simulation.
7. Press the button and trigger the sensor, and observe the LED.

## OUTPUT
```text
LED OFF
LED OFF
LED ON
LED ON
LED OFF
```
The LED glows when the push button is pressed or the sensor is triggered, and stays OFF otherwise.

## RESULT
GPIO interfacing of an LED, a push button and a sensor with the Raspberry Pi using Python was implemented and simulated successfully in Wokwi.
