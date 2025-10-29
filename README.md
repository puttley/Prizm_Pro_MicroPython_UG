# Prizm Pro MicroPython User Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Your First Program](#your-first-program)
4. [Working with Motors](#working-with-motors)
5. [Reading Sensors](#reading-sensors)
6. [Using Servos](#using-servos)
7. [Lights and Sounds](#lights-and-sounds)
8. [Building Your Robot](#building-your-robot)
9. [Advanced Projects](#advanced-projects)
10. [Function Reference](#function-reference)

---

## Introduction

Welcome to programming with MicroPython on the Prizm Pro controller! MicroPython is a version of the Python programming language designed for microcontrollers. It's easier to learn than many other programming languages while still being powerful enough for complex robotics projects.

### What is MicroPython?

MicroPython brings the simplicity and readability of Python to embedded systems. If you've never programmed before, don't worry—Python is known for being beginner-friendly with clear, readable syntax that looks almost like plain English.

### Why Arduino Lab for MicroPython?

Arduino Lab for MicroPython is a free, easy-to-use development environment that makes it simple to write, upload, and test your MicroPython code. It provides helpful features like code completion, error highlighting, and a built-in file manager.

### Learning Resources

Before diving in, you may want to explore these resources:

**Arduino MicroPython Resources:**
- [Arduino Lab for MicroPython Documentation](https://labs.arduino.cc/en/labs/micropython)
- [Arduino MicroPython Course](https://courses.arduino.cc/) - Check for available MicroPython tutorials

**General MicroPython Learning:**
- [MicroPython Official Tutorial](https://docs.micropython.org/en/latest/tutorial/index.html)
- Search YouTube for "MicroPython basics tutorial" for video instruction

---

## Getting Started

### What You'll Need

- TETRIX Prizm Pro Controller
- 12V DC 3000mAh battery pack
- USB cable (for connecting to your computer)
- Computer running Windows, macOS, or Linux
- TETRIX building components (motors, sensors, structural parts)

### Installing MicroPython Firmware on Prizm Pro

**IMPORTANT:** The Prizm Pro does not ship with MicroPython firmware pre-installed. You must flash the custom Prizm Pro MicroPython firmware before you can use it with Arduino Lab for MicroPython. This custom firmware has all the Prizm Pro libraries built-in, so no additional libraries need to be installed.

**What You'll Need:**

- Prizm Pro controller
- USB cable
- Computer (Windows, macOS, or Linux)
- Arduino MicroPython Firmware Installer (free download)
- Prizm Pro MicroPython firmware file (from Pitsco website)

**Step 1: Download the Prizm Pro MicroPython Firmware**

1. Visit the **Pitsco Education website**: https://www.pitsco.com
2. Navigate to the Prizm Pro product page or support/downloads section
3. Download the **Prizm Pro MicroPython firmware file** (usually a `.bin` file)
4. Save the file to a location you can easily find (e.g., your Desktop or Downloads folder)

**Step 2: Download Arduino MicroPython Firmware Installer**

1. Visit the **Arduino Labs** page: https://labs.arduino.cc/
2. Look for **Arduino MicroPython Firmware Installer** (separate from the code editor)
3. Download the installer for your operating system (Windows, macOS, or Linux)
4. Install the application following the on-screen instructions

**Step 3: Flash the Firmware to Your Prizm Pro**

1. **Connect your Prizm Pro:**
   - Connect the Prizm Pro to your computer using a USB cable
   - Turn on the Prizm Pro using the power switch
   - Wait for your computer to recognize the device

2. **Launch the Arduino MicroPython Firmware Installer:**
   - Open the MicroPython Firmware Installer application
   - The application should detect your connected Prizm Pro

3. **Select your device:**
   - Choose your Prizm Pro from the list of connected devices
   - Select the correct COM port if prompted

4. **Load the firmware file:**
   - Click "Browse" or "Select Firmware"
   - Navigate to where you saved the Prizm Pro firmware file
   - Select the `.bin` file you downloaded from Pitsco

5. **Flash the firmware:**
   - Click "Install" or "Flash Firmware"
   - Wait for the upload to complete (this typically takes 1-2 minutes)
   - **Do not disconnect** the Prizm Pro during this process
   - You'll see a progress bar and confirmation when complete

6. **Restart the Prizm Pro:**
   - The controller will automatically restart when flashing is complete
   - You may see the LEDs flash during the restart

**Step 4: Verify the Installation**

1. The Prizm Pro should restart with MicroPython firmware installed
2. You can verify installation by connecting with the Arduino Lab for MicroPython (see next section)
3. If the connection is successful, your firmware is properly installed

**Note:** You only need to flash the firmware **once**. After flashing, the MicroPython firmware will remain on the Prizm Pro permanently (unless you flash different firmware). You can now use Arduino Lab for MicroPython for all your programming.

### Installing Arduino Lab for MicroPython

Now that your Prizm Pro has the MicroPython firmware installed, you can set up your programming environment. Arduino offers two options for writing and uploading code:

**Option 1: Desktop Application (Recommended)**

The desktop application works offline and is the most reliable option.

1. **Download Arduino Lab for MicroPython:**
   - Visit: https://labs.arduino.cc/en/labs/micropython
   - Click the download button for your operating system
   - Run the installer and follow the on-screen instructions

2. **Launch the application:**
   - Open Arduino Lab for MicroPython from your applications folder

**Option 2: Cloud-Based Editor**

Arduino also offers a cloud-based code editor that works in your web browser.

1. **Access the cloud editor:**
   - Visit: https://lab-micropython.arduino.cc/
   - Sign in with your Arduino account (create one if needed)
   - No installation required - works directly in your browser

2. **Benefits of the cloud editor:**
   - Access your code from any computer
   - No installation needed
   - Automatic code saving to your Arduino cloud account
   - Works on Chromebooks and tablets

3. **Note:** You'll still need to connect your Prizm Pro via USB to upload code

**Connecting Your Prizm Pro to the Editor**

Whether using the desktop or cloud version:

1. **Connect your Prizm Pro:**
   - Connect the Prizm Pro to your computer via USB cable
   - Turn on the Prizm Pro using the power switch

2. **Connect in the editor:**
   - Click the connection/device button in the editor
   - Select your Prizm Pro from the list of available devices
   - Select the correct COM/serial port if prompted
   - You should see a connection confirmation message

3. **Ready to program:**
   - The editor is now ready to write and upload programs
   - You can create a new file or open existing examples
   - Save your programs as `main.py` for automatic execution on startup

### Understanding the Prizm Pro Hardware

**[IMAGE PLACEHOLDER: Labeled diagram of Prizm Pro showing all ports and buttons]**

Let's familiarize ourselves with the Prizm Pro's features:

**Power System:**
- 12V DC 3000mAh battery pack
- Built-in power switch
- Power input and output ports for connecting additional devices

**Control Buttons:**
- **Black Button (A):** Programmable button you can read in your code
- **Red Button (B):** Hard reset button (restarts the controller)
- **Green Button (C):** Starts your program, also readable in code

**Motor Connections:**
- Four DC motor control ports (Motor 1-4)
- Four motor encoder ports for precise movement control

**Sensor Connections:**
- Six Grove-style sensor ports (Analog, Digital, or I2C capable)
- One expansion port for legacy peripherals

**Feedback:**
- One speaker for sound output
- Three NeoPixel LEDs (Pixels 1, 2, and 3)
- USB port for programming

### Understanding the Required Code Setup

Every Prizm Pro program needs these lines at the beginning:

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()  # Create an instance of the class
prizm.Begin()       # Initialize prizm controller - wait for start button
```

**What these lines do:**
- `from prizm_pro import PrizmPro` - Imports the Prizm Pro library
- `import time` - Imports time functions for delays
- `prizm = PrizmPro()` - Creates a Prizm Pro object we'll use throughout the program
- `prizm.Begin()` - Initializes the controller and waits for the green button press

**Important:** All Prizm Pro functions are called using `prizm.` before the function name (e.g., `prizm.setMotorPower()`)

---

## Understanding Python Syntax: Indentation vs. Brackets

If you've programmed with Arduino C/C++ before, you'll notice that Python looks quite different. One of the biggest differences is how Python uses **indentation** (spaces) instead of **curly brackets** and **semicolons** to organize code.

### The Key Difference

**Arduino C/C++ Style:**
```cpp
void loop() {
    if (button == HIGH) {
        digitalWrite(LED, HIGH);
        delay(1000);
        digitalWrite(LED, LOW);
    }
}
```

**MicroPython Style:**
```python
while True:
    if button == True:
        prizm.setRedLED(True, 100)
        time.sleep(1)
        prizm.setRedLED(False, 0)
```

### What Python Does Differently

| Arduino C/C++ | MicroPython | Notes |
|---------------|-------------|-------|
| `{ }` curly brackets | Indentation (spaces) | Python uses indents to show code blocks |
| `;` semicolons at end | No semicolons needed | Python lines end automatically |
| `void loop() { }` | `while True:` | Python uses colon to start blocks |
| `//` comments | `#` comments | Different comment symbols |

### Understanding Python Indentation

**The Golden Rule:** All code at the same level must line up exactly.

#### Example 1: Basic Indentation

```python
# No indentation - main level code
prizm.Begin()

# Start a loop - ends with colon (:)
while True:
    # Indented 4 spaces - inside the loop
    prizm.setRedLED(True, 100)
    time.sleep(0.5)
    prizm.setRedLED(False, 0)
    time.sleep(0.5)
```

**Key Points:**
- The colon `:` tells Python "the next lines are part of this block"
- Everything inside the loop must be indented the same amount
- Standard is 4 spaces (not tabs!)

#### Example 2: Nested Indentation (If Inside While)

```python
# Main level
prizm.Begin()

# First level indent - while loop
while True:
    # Still first level - reading button
    button_pressed = prizm.getButton("A")
    
    # Still first level - if statement starts
    if button_pressed:
        # Second level indent - inside the if
        prizm.setRedLED(True, 100)
        print("Button pressed!")
    
    # Back to first level - outside the if
    time.sleep(0.1)
```

**Important:** The `if` block is indented 4 spaces, and the code inside the `if` is indented another 4 spaces (total 8 spaces from the start).

#### Example 3: Multiple Conditions

```python
distance = prizm.getSonicSensor(3, "cm")

# First level
if distance < 10:
    # Second level - inside first if
    print("Too close!")
    prizm.setRedLED(True, 100)
    
elif distance < 30:
    # Second level - elif at same level as if
    print("Good distance")
    prizm.setGreenLED(True, 100)
    
else:
    # Second level - else at same level as if
    print("Too far")
    prizm.setBlueLED(True, 100)

# Back to first level - outside all conditions
print("Distance check complete")
```

**Notice:** `elif` and `else` line up with the `if` - they're all at the same indent level.

### Common Indentation Mistakes

#### ❌ Wrong - Mixed Indentation

```python
# This will cause an error!
while True:
    prizm.setRedLED(True, 100)
      time.sleep(0.5)  # Too many spaces!
   prizm.setRedLED(False, 0)  # Too few spaces!
```

#### ✓ Correct - Consistent Indentation

```python
# This works!
while True:
    prizm.setRedLED(True, 100)
    time.sleep(0.5)
    prizm.setRedLED(False, 0)
```

### Functions and Indentation

When you create your own functions, they follow the same rules:

```python
# Function definition - no indent
def blink_red():
    # Function body - indented
    prizm.setRedLED(True, 100)
    time.sleep(0.5)
    prizm.setRedLED(False, 0)
    time.sleep(0.5)

# Main code - back to no indent
prizm.Begin()

# Loop - one indent level
while True:
    # Inside loop - call function
    blink_red()
    time.sleep(1)
```

### Quick Reference: When to Indent

**Always indent after these (they end with `:`):**
- `if condition:`
- `elif condition:`
- `else:`
- `while condition:`
- `for item in list:`
- `def function_name():`

**Example showing all of them:**

```python
# Define a function
def check_and_move():
    # Inside function - indent once
    distance = prizm.getSonicSensor(3, "cm")
    
    # If statement - still one indent
    if distance < 20:
        # Inside if - indent twice
        print("Obstacle detected")
        
        # For loop - still two indents
        for i in range(3):
            # Inside for - indent three times
            prizm.setRedLED(True, 100)
            time.sleep(0.2)
            prizm.setRedLED(False, 0)
            time.sleep(0.2)
    
    # Back to one indent - outside if
    else:
        # Inside else - two indents
        prizm.setMotorPowers(50, 50, 50, 50)

# Main program - no indent
prizm.Begin()

# While loop - one indent
while True:
    # Inside while - one indent
    check_and_move()
    time.sleep(0.1)
```

### Tips for Success

1. **Use 4 spaces for each indent level** (most editors do this automatically when you press Tab)

2. **Keep indent levels consistent** - all code at the same level should line up perfectly

3. **Watch the colons** - if you see `:` at the end of a line, the next line must be indented

4. **Arduino Lab for MicroPython helps** - it will auto-indent for you in most cases

5. **Error messages help** - if Python says "IndentationError", check your spaces!

6. **Copy carefully** - when copying code, make sure indentation is preserved

### Practice Exercise

Try converting this Arduino C code to Python:

**Arduino C:**
```cpp
void loop() {
    int distance = readSensor();
    
    if (distance < 20) {
        setMotor(0);
        delay(500);
        setMotor(-50);
    } else {
        setMotor(50);
    }
}
```

**Python equivalent:**
```python
while True:
    distance = prizm.getSonicSensor(3, "cm")
    
    if distance < 20:
        prizm.setMotorPowers(0, 0, 0, 0)
        time.sleep(0.5)
        prizm.setMotorPowers(-50, -50, -50, -50)
    else:
        prizm.setMotorPowers(50, 50, 50, 50)
```

**See the differences?**
- No `{ }` brackets - just indentation
- No `;` semicolons
- Colon `:` after `while`, `if`, and `else`
- Consistent 4-space indentation

Once you get used to Python's indentation style, many programmers find it cleaner and easier to read than brackets!

---

## Your First Program

### The Classic Blink Example

Every programmer starts somewhere, and in robotics, that somewhere is usually blinking an LED. The Prizm Pro has three built-in NeoPixel LEDs that we can control.

**[IMAGE PLACEHOLDER: Close-up of the three NeoPixel LEDs on Prizm Pro]**

#### Program 1: Blink the Red LED

Type the following code into Arduino Lab for MicroPython:

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

# Main program loop
while True:
    # Turn on the red LED (Pixel 1)
    prizm.setRedLED(True, 50)
    time.sleep(0.5)  # Wait half a second
    
    # Turn off the red LED
    prizm.setRedLED(False, 0)
    time.sleep(0.5)  # Wait half a second
```

**How to Run Your Program:**

1. Save your file as `main.py`
2. Click the "Upload" button to transfer the code to your Prizm Pro
3. Press the **Green Button (C)** on your Prizm Pro to start the program
4. Watch the red LED blink on and off!

**What's Happening:**

- `while True:` - Creates a loop that runs forever
- `prizm.setRedLED(True, 50)` - Turns on the red LED at 50% brightness
- `time.sleep(0.5)` - Pauses for 0.5 seconds
- `prizm.setRedLED(False, 0)` - Turns off the red LED

#### Challenge 1: Modify the Blink Rate

Try changing the `time.sleep(0.5)` values to make the LED blink faster or slower. What happens if you use `time.sleep(0.1)`? What about `time.sleep(2.0)`?

#### Challenge 2: Blink All Three LEDs

Modify your code to blink all three LEDs (red, green, and blue) together:

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

while True:
    # Turn on all LEDs
    prizm.setRedLED(True, 50)
    prizm.setGreenLED(True, 50)
    prizm.setBlueLED(True, 50)
    time.sleep(0.5)
    
    # Turn off all LEDs
    prizm.setRedLED(False, 0)
    prizm.setGreenLED(False, 0)
    prizm.setBlueLED(False, 0)
    time.sleep(0.5)
```

### Program 2: Rainbow Light Show

Now let's create something more colorful using the color wheel and pixel patterns:

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

# Run a rainbow animation on all three pixels
prizm.setPixelPattern("rainbow", 5000)  # Runs for 5 seconds

time.sleep(6)  # Wait for animation to finish

# Now cycle through individual colors on Pixel 1
colors = ["red", "orange", "yellow", "green", "blue", "purple"]

while True:
    for color in colors:
        prizm.setPixelColor(1, color, 75)
        time.sleep(0.5)
```

**What's New:**

- `prizm.setPixelPattern()` - Runs a built-in animation pattern
- The `for` loop cycles through a list of colors
- We can set any pixel to any color

#### Challenge 3: Create Your Own Pattern

Try using different pixel patterns: `comet`, `chase`, `fade`, `sparkle`. Which one is your favorite?

### Program 3: Reading Buttons

Let's make our program interactive by reading the button states:

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Press Button A or Button C!")

while True:
    # Check if Button A (black) is pressed
    if prizm.getButton("A"):
        prizm.setRedLED(True, 100)
        print("Button A pressed!")
        time.sleep(0.2)  # Small delay to prevent multiple readings
    else:
        prizm.setRedLED(False, 0)
    
    # Check if Button C (green) is pressed
    if prizm.getButton("C"):
        prizm.setGreenLED(True, 100)
        print("Button C pressed!")
        time.sleep(0.2)
    else:
        prizm.setGreenLED(False, 0)
    
    time.sleep(0.01)  # Small delay to prevent excessive checking
```

**What's New:**

- `prizm.getButton("A")` - Returns `True` if button is pressed, `False` otherwise
- `print()` - Sends messages to the console (visible in the IDE)
- `if/else` statements - Make decisions based on conditions

#### Challenge 4: Button-Controlled Colors

Modify the program so pressing Button A cycles through different colors on the red LED, and Button C plays different sound effects.

---

## Working with Motors

Motors are the heart of any robot. The Prizm Pro can control up to four DC motors with precise speed and position control using encoders.

**[IMAGE PLACEHOLDER: DC motor connected to Motor Port 1 with encoder cable]**

### Understanding Motor Control

The Prizm Pro offers three ways to control motors:

1. **Power Control** - Set raw power (-100 to 100)
2. **Speed Control** - Set precise speed in degrees per second
3. **Position Control** - Move to specific encoder targets

### Program 4: Basic Motor Power

Connect a motor to Motor Port 1 and try this:

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Motor will run forward, then backward")

# Run motor forward at 50% power for 2 seconds
prizm.setMotorPower(1, 50)
time.sleep(2)

# Stop the motor
prizm.setMotorPower(1, 0)
time.sleep(1)

# Run motor backward at 50% power for 2 seconds
prizm.setMotorPower(1, -50)
time.sleep(2)

# Stop the motor
prizm.setMotorPower(1, 0)

print("Motor test complete!")
```

**Key Points:**

- Motor channels are numbered 1-4
- Power ranges from -100 (full reverse) to 100 (full forward)
- 0 means stop
- Negative values reverse direction

#### Challenge 5: Speed Ramping

Write a program that gradually increases motor power from 0 to 100, then decreases back to 0. Hint: Use a `for` loop with `range()`.

### Program 5: Controlling Multiple Motors

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Running all four motors")

# Run all motors forward at different speeds
prizm.setMotorPowers(40, 60, 80, 100)
time.sleep(3)

# Stop all motors
prizm.setMotorPowers(0, 0, 0, 0)
time.sleep(1)

# Run all motors backward
prizm.setMotorPowers(-50, -50, -50, -50)
time.sleep(3)

# Stop all motors
prizm.setMotorPowers(0, 0, 0, 0)

print("All motors stopped")
```

**[IMAGE PLACEHOLDER: Four motors connected to Prizm Pro motor ports]**

### Program 6: Using Encoders for Precise Movement

Encoders count motor rotations, allowing precise position control:

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

# Reset encoder to start from zero
prizm.resetEncoder(1)

print("Motor will rotate exactly 360 degrees")

# Move motor at speed 360 degrees/sec to position 360 degrees
prizm.setMotorDegree(1, 360, 360)

# Wait until motor reaches target
while prizm.getMotorBusy(1):
    current_position = prizm.getEncoderDegrees(1)
    print(f"Current position: {current_position} degrees")
    time.sleep(0.1)

print("Target reached!")

# Wait a moment
time.sleep(1)

# Return to starting position
print("Returning to start")
prizm.setMotorDegree(1, 360, 0)

while prizm.getMotorBusy(1):
    current_position = prizm.getEncoderDegrees(1)
    print(f"Current position: {current_position} degrees")
    time.sleep(0.1)

print("Back at starting position!")
```

**What's New:**

- `prizm.resetEncoder()` - Sets encoder count to zero
- `prizm.setMotorDegree()` - Moves motor to a specific angle
- `prizm.getMotorBusy()` - Returns `True` while motor is moving to target
- `prizm.getEncoderDegrees()` - Reads current encoder position in degrees

#### Challenge 6: Square Pattern

Write a program that makes a motor rotate in a square pattern: 90 degrees, pause, 90 degrees, pause, etc., until it completes 360 degrees.

### Program 7: Speed Control

For more consistent motion, use speed control instead of power:

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

prizm.resetEncoder(1)

print("Running at constant speed")

# Run at 180 degrees per second for 5 seconds
prizm.setMotorSpeed(1, 180)
time.sleep(5)

# Run at 360 degrees per second for 5 seconds
prizm.setMotorSpeed(1, 360)
time.sleep(5)

# Stop
prizm.setMotorSpeed(1, 0)

total_rotation = prizm.getEncoderDegrees(1)
print(f"Total rotation: {total_rotation} degrees")
```

**Understanding Speed vs Power:**

- **Power control** provides raw voltage (affected by battery level, load)
- **Speed control** maintains consistent degrees per second (better for autonomous robots)
- Speed ranges from -720 to 720 degrees per second

#### Challenge 7: Synchronized Movement

Connect motors to ports 1 and 2. Write a program that makes them rotate the exact same distance at the same speed. Use encoders to verify they stay synchronized.

### Program 8: Motor Braking and Inversion

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Testing brake modes")

# Set motor to brake mode (default)
prizm.setMotorBrake(1, True)

prizm.setMotorPower(1, 100)
time.sleep(1)
prizm.setMotorPower(1, 0)  # Motor stops quickly with brake
print("Brake mode - motor stops quickly")
time.sleep(2)

# Set motor to coast mode
prizm.setMotorBrake(1, False)

prizm.setMotorPower(1, 100)
time.sleep(1)
prizm.setMotorPower(1, 0)  # Motor coasts to a stop
print("Coast mode - motor coasts to stop")
time.sleep(2)

# Demonstrate motor inversion
print("Testing motor inversion")
prizm.setMotorInvert(1, True)  # Invert motor direction

prizm.setMotorPower(1, 50)  # This now runs in reverse!
time.sleep(2)
prizm.setMotorPower(1, 0)
```

**When to Use Each Mode:**

- **Brake mode** (`True`) - Motor stops quickly (better for precise positioning)
- **Coast mode** (`False`) - Motor gradually stops (gentler on gears)
- **Inversion** - Useful when motors are mounted in opposite directions

---

## Reading Sensors

Sensors let your robot perceive and respond to its environment. The Prizm Pro supports a wide variety of sensors through its six Grove-style ports.

**[IMAGE PLACEHOLDER: Diagram showing the six sensor ports on Prizm Pro]**

### Understanding Sensor Ports

Each sensor port has multiple pins that can be configured as:
- **Analog inputs** - Read values from 0 to 4095
- **Digital inputs/outputs** - Read or write HIGH (1) or LOW (0)
- **I2C communication** - For advanced digital sensors

### Program 9: Reading Analog Sensors (Rotary Angle)

The rotary angle sensor (potentiometer) provides analog values as you turn the knob.

**[IMAGE PLACEHOLDER: Rotary angle sensor connected to Sensor Port 1]**

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Reading rotary sensor - turn the knob!")

while True:
    # Read the rotary sensor value (0-4095)
    sensor_value = prizm.getRotarySensor(1)
    
    # Convert to percentage (0-100)
    percentage = (sensor_value / 4095) * 100
    
    print(f"Sensor Value: {sensor_value}, Percentage: {percentage:.1f}%")
    
    # Control LED brightness based on sensor
    brightness = int(percentage)
    prizm.setRedLED(True, brightness)
    
    time.sleep(0.1)
```

**What's Happening:**

- `prizm.getRotarySensor()` reads analog value (0-4095)
- We calculate percentage for easier understanding
- LED brightness changes with sensor value
- `:.1f` formats number to 1 decimal place

#### Challenge 8: Motor Speed Control with Rotary Sensor

Use the rotary sensor to control motor speed. Turn the knob to increase or decrease motor power from -100 to 100.

### Program 10: Digital Line Sensor

The line sensor detects dark lines on light surfaces (or vice versa), perfect for line-following robots.

**[IMAGE PLACEHOLDER: Line sensor connected to Sensor Port 2 pointing at surface]**

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Line sensor test - place over light and dark surfaces")

while True:
    # Read line sensor (returns 0 or 1)
    line_detected = prizm.getLineSensor(2)
    
    if line_detected:
        print("DARK surface detected!")
        prizm.setRedLED(True, 100)
        prizm.setGreenLED(False, 0)
    else:
        print("LIGHT surface detected")
        prizm.setRedLED(False, 0)
        prizm.setGreenLED(True, 100)
    
    time.sleep(0.2)
```

**Understanding Digital Sensors:**

- Returns `1` (True) or `0` (False)
- Line sensor typically returns `1` when detecting dark surface
- Use for line following, edge detection, position markers

### Program 11: Ultrasonic Distance Sensor

The ultrasonic sensor measures distance using sound waves, like bat echolocation.

**[IMAGE PLACEHOLDER: Ultrasonic sensor connected to Sensor Port 3]**

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Ultrasonic distance measurement")

while True:
    # Read distance in centimeters
    distance_cm = prizm.getSonicSensor(3, "cm")
    
    # Read distance in inches
    distance_in = prizm.getSonicSensor(3, "in")
    
    print(f"Distance: {distance_cm:.1f} cm ({distance_in:.1f} inches)")
    
    # Visual feedback based on distance
    if distance_cm < 10:
        prizm.setRedLED(True, 100)  # Very close - red
        prizm.setGreenLED(False, 0)
        prizm.setBlueLED(False, 0)
    elif distance_cm < 30:
        prizm.setRedLED(False, 0)
        prizm.setGreenLED(True, 100)  # Medium distance - green
        prizm.setBlueLED(False, 0)
    else:
        prizm.setRedLED(False, 0)
        prizm.setGreenLED(False, 0)
        prizm.setBlueLED(True, 100)  # Far away - blue
    
    time.sleep(0.2)
```

**Sensor Specifications:**

- Measures distances from ~2cm to 400cm
- Can return values in centimeters (`"cm"`) or inches (`"in"`)
- Returns 0 if object is too close or nothing detected

#### Challenge 9: Distance-Based Warning System

Create an alert system that plays different sounds as objects get closer. Use `prizm.setSoundTone()` with different frequencies.

### Program 12: Time of Flight (ToF) Sensor

The ToF sensor uses laser light for very precise distance measurement.

**[IMAGE PLACEHOLDER: ToF sensor connected to Sensor Port 4]**

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Time of Flight precise distance measurement")

while True:
    # Read distance in millimeters
    distance_mm = prizm.getTOFSensor(4)
    
    # Convert to centimeters
    distance_cm = distance_mm / 10
    
    print(f"Precise distance: {distance_mm} mm ({distance_cm:.2f} cm)")
    
    # Map distance to LED color using color wheel
    # Closer = red (0), farther = blue (160)
    if distance_mm > 0:  # Valid reading
        color_value = min(int(distance_mm / 5), 255)
        color = prizm.getWheelColor(color_value)
        prizm.setPixelRGB(1, color, 50)
    
    time.sleep(0.1)
```

**ToF vs Ultrasonic:**

- **ToF**: More precise, faster, works well indoors, shorter range (~2m)
- **Ultrasonic**: Longer range (~4m), works outdoors, slightly slower

### Program 13: Color Sensor

The color sensor can detect and identify colors in its environment.

**[IMAGE PLACEHOLDER: Color sensor connected to Sensor Port 5]**

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Color sensor test - place colored objects in front")

while True:
    # Read RGB values
    red, green, blue = prizm.getColorSensor(5, "RGB")
    
    # Read as single RGB combined value
    rgb_value = prizm.getColorSensor(5, "rgb")
    
    # Read as hex color code
    hex_color = prizm.getColorSensor(5, "hex")
    
    # Read ambient light level
    ambient = prizm.getColorSensor(5, "ambient")
    
    print(f"R:{red} G:{green} B:{blue} | RGB:{rgb_value} | Hex:{hex_color}")
    print(f"Ambient light: {ambient}")
    
    # Display detected color on NeoPixels
    prizm.setPixelRGB(1, (red, green, blue), 100)
    
    # Identify dominant color
    if red > green and red > blue:
        print("Dominant color: RED")
    elif green > red and green > blue:
        print("Dominant color: GREEN")
    elif blue > red and blue > green:
        print("Dominant color: BLUE")
    
    print("---")
    time.sleep(0.5)
```

**Color Sensor Options:**

- `"red"`, `"green"`, `"blue"` - Individual color components
- `"RGB"` - Returns tuple (red, green, blue)
- `"rgb"` - Returns combined RGB integer value
- `"hex"` - Returns hexadecimal color code
- `"ambient"` - Returns ambient light level

#### Challenge 10: Color Sorting

Create a program that uses the color sensor to identify objects and controls motors differently based on the color detected.

### Program 14: Temperature and Humidity Sensor

Perfect for environmental monitoring or weather station projects.

**[IMAGE PLACEHOLDER: Temperature/Humidity sensor connected to Sensor Port 6]**

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Temperature and Humidity Monitor")

while True:
    # Read temperature in Celsius
    temp_c = prizm.getTHSensor(6, "temp", "c")
    
    # Read temperature in Fahrenheit
    temp_f = prizm.getTHSensor(6, "temp", "f")
    
    # Read humidity percentage
    humidity = prizm.getTHSensor(6, "humid", "c")  # Unit doesn't matter for humidity
    
    print(f"Temperature: {temp_c:.1f}°C ({temp_f:.1f}°F)")
    print(f"Humidity: {humidity:.1f}%")
    
    # Visual feedback for temperature
    if temp_f < 70:
        prizm.setPixelColor(1, "blue", 50)  # Cool
    elif temp_f < 80:
        prizm.setPixelColor(1, "green", 50)  # Comfortable
    else:
        prizm.setPixelColor(1, "red", 50)  # Warm
    
    print("---")
    time.sleep(2)
```

#### Challenge 11: Comfort Monitor

Create a comfort index that considers both temperature and humidity. If it's too hot AND too humid, play a warning sound.

### Program 15: Battery Voltage Monitoring

Keep track of your battery level to prevent unexpected shutdowns.

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Battery Monitor")

while True:
    # Read battery voltage
    voltage = prizm.getBatteryVoltage()
    
    print(f"Battery Voltage: {voltage:.2f}V")
    
    # Battery status indicator
    if voltage > 12.0:
        print("Battery: FULL")
        prizm.setGreenLED(True, 100)
        prizm.setRedLED(False, 0)
    elif voltage > 11.0:
        print("Battery: GOOD")
        prizm.setGreenLED(True, 50)
        prizm.setRedLED(False, 0)
    elif voltage > 10.5:
        print("Battery: LOW")
        prizm.setGreenLED(True, 25)
        prizm.setRedLED(True, 75)
    else:
        print("Battery: CRITICAL - RECHARGE NOW!")
        prizm.setGreenLED(False, 0)
        prizm.setRedLED(True, 100)
        prizm.setSoundEffect("red_alert")
    
    time.sleep(5)  # Check every 5 seconds
```

---

## Using Servos

Servos provide precise angular positioning, perfect for robot arms, grippers, camera mounts, and steering mechanisms.

**[IMAGE PLACEHOLDER: Standard servo connected to servo port]**

### Understanding Servos

The Prizm Pro supports two types of servos:

1. **Standard Servos** - Rotate to specific angles (0-180 degrees)
2. **Continuous Rotation (CR) Servos** - Rotate continuously like motors

### Program 16: Basic Servo Control

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

# Enable servo power
prizm.enableServos(True)

print("Moving servo through positions")

# Move servo to 0 degrees
prizm.setServoPosition(1, 0)
print("Position: 0 degrees")
time.sleep(1)

# Move to 90 degrees (center)
prizm.setServoPosition(1, 90)
print("Position: 90 degrees")
time.sleep(1)

# Move to 180 degrees
prizm.setServoPosition(1, 180)
print("Position: 180 degrees")
time.sleep(1)

# Back to center
prizm.setServoPosition(1, 90)
print("Position: 90 degrees")
time.sleep(1)

print("Servo test complete")
```

**Important Notes:**

- Always call `prizm.enableServos(True)` before using servos
- Positions range from 0 to 180 degrees
- Servo channel numbers 1-6 correspond to sensor ports 1-6

#### Challenge 12: Smooth Servo Sweep

Write a program that smoothly moves a servo back and forth across its full range. Use a `for` loop to increment the position by small amounts.

### Program 17: Controlling Servo Speed

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

prizm.enableServos(True)

print("Demonstrating servo speed control")

# Slow speed (25%)
prizm.setServoSpeed(1, 25)
prizm.setServoPosition(1, 0)
time.sleep(2)
prizm.setServoPosition(1, 180)
print("Moving at 25% speed")
time.sleep(4)  # Takes longer

# Fast speed (100%)
prizm.setServoSpeed(1, 100)
prizm.setServoPosition(1, 0)
print("Moving at 100% speed")
time.sleep(2)  # Faster movement

# Medium speed (50%)
prizm.setServoSpeed(1, 50)
prizm.setServoPosition(1, 90)
print("Moving at 50% speed")
time.sleep(2)
```

**Speed Control:**

- Speed range: 0-100%
- Lower values = slower, smoother movement
- Higher values = faster movement
- Default is typically 100%

### Program 18: Button-Controlled Servo

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

prizm.enableServos(True)

position = 90  # Start at center
prizm.setServoPosition(1, position)

print("Use Button A to move servo")
print("Press and hold to move continuously")

while True:
    if prizm.getButton("A"):
        # Increment position
        position += 2
        if position > 180:
            position = 180
        
        prizm.setServoPosition(1, position)
        print(f"Position: {position}")
        time.sleep(0.05)
    
    if prizm.getButton("C"):
        # Decrement position
        position -= 2
        if position < 0:
            position = 0
        
        prizm.setServoPosition(1, position)
        print(f"Position: {position}")
        time.sleep(0.05)
    
    time.sleep(0.01)
```

### Program 19: Sensor-Controlled Servo

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

prizm.enableServos(True)

print("Rotary sensor controls servo position")

while True:
    # Read rotary sensor (0-4095)
    sensor_value = prizm.getRotarySensor(1)
    
    # Map sensor value to servo position (0-180)
    servo_position = int((sensor_value / 4095) * 180)
    
    # Update servo
    prizm.setServoPosition(1, servo_position)
    
    print(f"Sensor: {sensor_value} -> Servo: {servo_position}°")
    
    time.sleep(0.02)
```

#### Challenge 13: Distance-Tracking Servo

Mount an ultrasonic sensor on a servo. Make the servo point toward objects: turn left when object is on left, right when on right, center when straight ahead.

### Program 20: Multiple Servos

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

prizm.enableServos(True)

print("Controlling multiple servos")

# Set all servos to center position
prizm.setServoPositions(90, 90, 90, 90, 90, 90)
time.sleep(1)

# Create a wave pattern
for angle in range(0, 181, 10):
    prizm.setServoPositions(
        angle,                    # Servo 1
        180 - angle,              # Servo 2 (opposite)
        angle,                    # Servo 3
        180 - angle,              # Servo 4 (opposite)
        90,                       # Servo 5 (stationary)
        90                        # Servo 6 (stationary)
    )
    time.sleep(0.1)

# Return all to center
prizm.setServoPositions(90, 90, 90, 90, 90, 90)
```

### Program 21: Continuous Rotation Servos

CR servos work like simple motors but connect to servo ports.

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

prizm.enableServos(True)

print("Continuous rotation servo test")

# Full speed forward
print("Forward full speed")
prizm.setCRServoState(1, 100)
time.sleep(2)

# Half speed forward
print("Forward half speed")
prizm.setCRServoState(1, 50)
time.sleep(2)

# Stop
print("Stop")
prizm.setCRServoState(1, 0)
time.sleep(1)

# Reverse
print("Reverse")
prizm.setCRServoState(1, -50)
time.sleep(2)

# Stop
prizm.setCRServoState(1, 0)
print("Test complete")
```

**CR Servo Control:**

- Range: -100 (full reverse) to 100 (full forward)
- 0 = stop
- Works like motor power control but for servos

---

## Lights and Sounds

Make your robot come alive with visual and audio feedback! The Prizm Pro has three NeoPixel LEDs and a speaker.

### Working with NeoPixels

**[IMAGE PLACEHOLDER: Close-up of the three NeoPixels on Prizm Pro]**

### Program 22: Individual Pixel Control

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Individual pixel control demonstration")

# Set each pixel to a different color
prizm.setPixelColor(1, "red", 100)
prizm.setPixelColor(2, "green", 100)
prizm.setPixelColor(3, "blue", 100)
time.sleep(2)

# Change colors
prizm.setPixelColor(1, "purple", 75)
prizm.setPixelColor(2, "orange", 75)
prizm.setPixelColor(3, "cyan", 75)
time.sleep(2)

# Turn off all pixels
prizm.clearPixels()
time.sleep(1)

# Cycle through color wheel on Pixel 1
print("Color wheel demonstration")
for i in range(0, 256, 5):
    color = prizm.getWheelColor(i)
    prizm.setPixelRGB(1, color, 50)
    time.sleep(0.05)

prizm.clearPixels()
```

**Color Options:**

You can set colors using:
- Color names: `"red"`, `"green"`, `"blue"`, `"yellow"`, `"purple"`, `"cyan"`, `"orange"`, `"white"`
- RGB tuples: `(255, 0, 0)` for red
- Hex values: `0xFF0000` for red
- Color wheel values: 0-255 (using `prizm.getWheelColor()`)

### Program 23: Dynamic LED Patterns

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Running LED patterns")

# Rainbow animation
print("Pattern: Rainbow")
prizm.setPixelPattern("rainbow", 3000)
time.sleep(3.5)

# Comet animation
print("Pattern: Comet")
prizm.setPixelPattern("comet", 3000)
time.sleep(3.5)

# Chase animation
print("Pattern: Chase")
prizm.setPixelPattern("chase", 3000)
time.sleep(3.5)

# Sparkle animation
print("Pattern: Sparkle")
prizm.setPixelPattern("sparkle", 3000)
time.sleep(3.5)

prizm.clearPixels()
print("Pattern demonstration complete")
```

**Available Patterns:**

- `rainbow` - Smooth rainbow cycle
- `comet` - Moving comet tail effect
- `chase` - Chasing light effect
- `fade` - Fade in and out
- `sparkle` - Random sparkle effect
- `colorcycle` - Cycle through colors
- `sparkle_fade` - Sparkle with fade
- `rainbow_comet` - Rainbow-colored comet
- `rainbow_chase` - Rainbow chase effect
- `rainbow_sparkle` - Rainbow sparkle

#### Challenge 14: Pattern Selector

Create a program where Button A cycles through different LED patterns, and Button C starts/stops the current pattern.

### Program 24: Status Indicator LEDs

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Robot status indicator system")

def show_status(status):
    """Display robot status using LEDs"""
    prizm.clearPixels()
    
    if status == "ready":
        prizm.setGreenLED(True, 100)
        print("Status: READY")
    
    elif status == "running":
        prizm.setPixelPattern("chase", 1000)
        print("Status: RUNNING")
    
    elif status == "warning":
        prizm.setPixelColor(1, "yellow", 100)
        prizm.setPixelColor(2, "yellow", 100)
        print("Status: WARNING")
    
    elif status == "error":
        prizm.setRedLED(True, 100)
        prizm.setSoundEffect("buzz_buzz_buzz")
        print("Status: ERROR")
    
    elif status == "success":
        prizm.setGreenLED(True, 100)
        prizm.setSoundEffect("correct")
        print("Status: SUCCESS")

# Test the status system
statuses = ["ready", "running", "warning", "error", "success"]

for status in statuses:
    show_status(status)
    time.sleep(3)

prizm.clearPixels()
```

### Working with Sound

The Prizm Pro's speaker can play tones, musical notes, and built-in sound effects.

### Program 25: Playing Tones

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Playing tones")

# Play different frequency tones
frequencies = [262, 330, 392, 523, 659]  # C, E, G, C, E notes

for freq in frequencies:
    print(f"Playing {freq} Hz")
    prizm.setSoundTone(freq, 500)  # 500ms duration
    time.sleep(0.6)

time.sleep(1)

# Play a rising tone
print("Rising tone")
for freq in range(200, 2000, 50):
    prizm.setSoundTone(freq, 50)
    time.sleep(0.05)

prizm.setSoundOff()
```

### Program 26: Musical Notes

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Playing musical scale")

# Play C major scale
notes = ["C4", "D4", "E4", "F4", "G4", "A4", "B4", "C5"]

for note in notes:
    print(f"Playing {note}")
    prizm.setSoundNote(note, 500)
    time.sleep(0.6)

time.sleep(1)

# Play a simple melody
print("Playing melody")
melody = [
    ("E4", 400), ("E4", 400), ("E4", 400),
    ("E4", 400), ("E4", 400), ("E4", 400),
    ("E4", 400), ("G4", 400), ("C4", 400), ("D4", 400), ("E4", 800)
]

for note, duration in melody:
    prizm.setSoundNote(note, duration)
    time.sleep(duration / 1000 + 0.1)

prizm.setSoundOff()
```

**Note Format:**

- Format: `"NOTE + OCTAVE"`
- Example: `"C4"` = Middle C
- Available notes: C, CS (C#), D, DS (D#), E, F, FS (F#), G, GS (G#), A, AS (A#), B
- Octaves: 0-8

### Program 27: Sound Effects

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Playing built-in sound effects")

effects = [
    "correct",
    "incorrect", 
    "siren",
    "whistle_up",
    "whistle_down",
    "phaser",
    "whoops"
]

for effect in effects:
    print(f"Playing: {effect}")
    prizm.setSoundEffect(effect)
    time.sleep(2)

print("Sound effects complete")
```

**Available Sound Effects:**

- `siren` - Emergency siren
- `whistle_down` - Descending whistle
- `whistle_up` - Ascending whistle
- `correct` - Success chime
- `incorrect` - Error buzz
- `phaser` - Sci-fi phaser
- `happy_birthday` - Birthday song
- `close_encounters` - Famous movie theme
- `super_mario` - Mario theme
- `up_and_down` - Ascending/descending tones
- `random_sounds` - Random sound effects
- `red_alert` - Alert klaxon
- `whoops` - Descending "whoops"
- `buzz_buzz_buzz` - Triple buzz

#### Challenge 15: Musical Robot

Create a program that lets you play notes using buttons and sensors. For example, Button A plays one note, Button C plays another, and the rotary sensor controls pitch.

### Program 28: Coordinated Lights and Sound

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Coordinated lights and sound show")

def light_sound_effect(color, sound, duration):
    """Play coordinated light and sound effect"""
    prizm.setPixelColor(1, color, 100)
    prizm.setPixelColor(2, color, 100)
    prizm.setPixelColor(3, color, 100)
    prizm.setSoundEffect(sound)
    time.sleep(duration)
    prizm.clearPixels()

# Success celebration
light_sound_effect("green", "correct", 2)
time.sleep(0.5)

# Error alert
light_sound_effect("red", "incorrect", 2)
time.sleep(0.5)

# Siren warning
for i in range(3):
    prizm.setRedLED(True, 100)
    prizm.setSoundTone(800, 200)
    time.sleep(0.2)
    prizm.setRedLED(False, 0)
    prizm.setSoundTone(400, 200)
    time.sleep(0.2)

prizm.clearPixels()
prizm.setSoundOff()
```

#### Challenge 16: Alarm System

Create an alarm system that uses the ultrasonic sensor. When an object gets too close, flash red LEDs and play an alarm sound. The closer the object, the faster the flashing and sound.

---

## Building Your Robot

Now that you've learned the basics, it's time to build a robot and create your own programs!

### Simple Four-Wheel Mobile Robot

We'll build a basic four-wheel drive robot that can move in all directions and respond to its environment.

**[IMAGE PLACEHOLDER: Overview of completed four-wheel robot]**

### Building Instructions

**[IMAGE PLACEHOLDER: Step-by-step assembly of robot chassis]**

**[IMAGE PLACEHOLDER: Motor mounting and connection diagram]**

**[IMAGE PLACEHOLDER: Wheel and encoder installation]**

**[IMAGE PLACEHOLDER: Prizm Pro mounting on robot]**

**[IMAGE PLACEHOLDER: Sensor mounting positions]**

### Robot Configuration

For our examples, we'll use this standard configuration:

- **Motor 1** - Front Left wheel
- **Motor 2** - Front Right wheel
- **Motor 3** - Rear Left wheel
- **Motor 4** - Rear Right wheel
- **Sensor Port 1** - Rotary sensor (optional)
- **Sensor Port 2** - Line sensor (front center)
- **Sensor Port 3** - Ultrasonic sensor (front center)

### Program 29: Basic Robot Movement

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Basic robot movement test")

def move_forward(power, duration):
    """Move robot forward"""
    print("Moving forward")
    prizm.setMotorPowers(power, power, power, power)
    time.sleep(duration)
    prizm.setMotorPowers(0, 0, 0, 0)

def move_backward(power, duration):
    """Move robot backward"""
    print("Moving backward")
    prizm.setMotorPowers(-power, -power, -power, -power)
    time.sleep(duration)
    prizm.setMotorPowers(0, 0, 0, 0)

def turn_left(power, duration):
    """Turn robot left"""
    print("Turning left")
    prizm.setMotorPowers(-power, power, -power, power)
    time.sleep(duration)
    prizm.setMotorPowers(0, 0, 0, 0)

def turn_right(power, duration):
    """Turn robot right"""
    print("Turning right")
    prizm.setMotorPowers(power, -power, power, -power)
    time.sleep(duration)
    prizm.setMotorPowers(0, 0, 0, 0)

def stop_robot():
    """Stop all motors"""
    print("Stopping")
    prizm.setMotorPowers(0, 0, 0, 0)

# Test all movements
move_forward(50, 2)
time.sleep(0.5)

move_backward(50, 2)
time.sleep(0.5)

turn_left(50, 1)
time.sleep(0.5)

turn_right(50, 1)
time.sleep(0.5)

stop_robot()
print("Movement test complete")
```

**Understanding the Code:**

- We define functions for each type of movement
- Positive power moves motors forward
- Negative power reverses motors
- Opposite motor directions create turns
- All motors at same power = straight movement

#### Challenge 17: Square Path

Make your robot drive in a perfect square pattern. Use encoder control for precise movements.

### Program 30: Remote Control Robot

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Remote control mode - Use buttons")
print("Button A = Forward, Button C = Backward")

speed = 60  # Adjustable speed

while True:
    if prizm.getButton("A"):
        # Move forward while button held
        prizm.setMotorPowers(speed, speed, speed, speed)
        prizm.setGreenLED(True, 100)
    elif prizm.getButton("C"):
        # Move backward while button held
        prizm.setMotorPowers(-speed, -speed, -speed, -speed)
        prizm.setRedLED(True, 100)
    else:
        # Stop when no buttons pressed
        prizm.setMotorPowers(0, 0, 0, 0)
        prizm.clearPixels()
    
    time.sleep(0.01)
```

#### Challenge 18: Full Remote Control

Expand this program to add turning. Use a connected rotary sensor to control speed, and buttons for direction.

### Program 31: Obstacle Avoidance Robot

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Obstacle avoidance robot")
print("Press Button A to start")

# Wait for button press
while not prizm.getButton("A"):
    time.sleep(0.1)

prizm.setGreenLED(True, 50)

while True:
    # Check for obstacles
    distance = prizm.getSonicSensor(3, "cm")
    
    if distance < 20 and distance > 0:
        # Obstacle detected!
        print(f"Obstacle at {distance} cm - Avoiding")
        prizm.setRedLED(True, 100)
        prizm.setGreenLED(False, 0)
        
        # Stop
        prizm.setMotorPowers(0, 0, 0, 0)
        time.sleep(0.3)
        
        # Back up
        prizm.setMotorPowers(-40, -40, -40, -40)
        time.sleep(1)
        
        # Turn right
        prizm.setMotorPowers(50, -50, 50, -50)
        time.sleep(0.8)
        
        # Continue forward
        prizm.setRedLED(False, 0)
        prizm.setGreenLED(True, 50)
    
    else:
        # Path clear - move forward
        prizm.setMotorPowers(50, 50, 50, 50)
    
    # Check for stop button
    if prizm.getButton("C"):
        prizm.setMotorPowers(0, 0, 0, 0)
        prizm.clearPixels()
        print("Robot stopped")
        break
    
    time.sleep(0.05)
```

**How It Works:**

1. Robot moves forward continuously
2. Ultrasonic sensor checks for obstacles
3. If obstacle detected within 20cm:
   - Stop
   - Back up
   - Turn right
   - Continue forward
4. Button C stops the robot

#### Challenge 19: Smarter Avoidance

Modify the program to randomly choose left or right turns. Add more complex behaviors like checking multiple times before turning.

### Program 32: Line Following Robot

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Line following robot")
print("Place robot on line, press Button A to start")

# Wait for start button
while not prizm.getButton("A"):
    time.sleep(0.1)

prizm.setGreenLED(True, 50)

# Line following parameters
base_speed = 40
turn_speed = 30

while True:
    # Read line sensor
    on_line = prizm.getLineSensor(2)
    
    if on_line:
        # On dark line - go straight
        prizm.setMotorPowers(base_speed, base_speed, base_speed, base_speed)
        prizm.setGreenLED(True, 50)
        prizm.setRedLED(False, 0)
    else:
        # Off line - turn to find it
        # This simple version turns right
        prizm.setMotorPowers(turn_speed, -turn_speed, turn_speed, -turn_speed)
        prizm.setGreenLED(False, 0)
        prizm.setRedLED(True, 50)
    
    # Check for stop button
    if prizm.getButton("C"):
        prizm.setMotorPowers(0, 0, 0, 0)
        prizm.clearPixels()
        print("Line following stopped")
        break
    
    time.sleep(0.01)
```

**Line Following Basics:**

- Line sensor returns 1 (True) when over dark line
- Robot goes straight when on line
- Robot turns when off line to search for it
- This simple version always turns right

#### Challenge 20: Improved Line Following

Add a second line sensor to the left side. If left sensor finds the line, turn left. If right sensor finds it, turn right. This creates better line following.

### Program 33: Distance-Keeping Robot

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Distance-keeping robot")
print("Robot will maintain 30cm from objects")
print("Press Button A to start")

while not prizm.getButton("A"):
    time.sleep(0.1)

target_distance = 30  # Target distance in cm
tolerance = 5  # Acceptable range

while True:
    distance = prizm.getSonicSensor(3, "cm")
    
    if distance > 0:  # Valid reading
        error = distance - target_distance
        
        # Calculate motor speed based on error
        speed = int(error * 2)  # Simple proportional control
        
        # Limit speed
        if speed > 60:
            speed = 60
        elif speed < -60:
            speed = -60
        
        # Apply speed
        prizm.setMotorPowers(speed, speed, speed, speed)
        
        # Visual feedback
        if abs(error) < tolerance:
            prizm.setGreenLED(True, 100)  # At target distance
            prizm.setRedLED(False, 0)
        else:
            prizm.setGreenLED(False, 0)
            prizm.setRedLED(True, 100)  # Too close or too far
        
        print(f"Distance: {distance} cm, Error: {error}, Speed: {speed}")
    
    # Check for stop
    if prizm.getButton("C"):
        prizm.setMotorPowers(0, 0, 0, 0)
        prizm.clearPixels()
        break
    
    time.sleep(0.05)
```

**Understanding Proportional Control:**

- Calculate error = current distance - target distance
- Speed is proportional to error
- Large error = fast correction
- Small error = gentle correction
- This is a basic PID controller concept

---

## Advanced Projects

Ready to combine everything you've learned? Here are some complete project ideas.

### Project 1: Autonomous Navigation Robot

Create a robot that explores an area while avoiding obstacles and marking its path with LED colors.

```python
from prizm_pro import PrizmPro
import time
import random
prizm = PrizmPro()
prizm.Begin()

print("Autonomous navigation robot")
print("Press Button A to start exploration")

while not prizm.getButton("A"):
    time.sleep(0.1)

# Exploration parameters
forward_speed = 50
turn_time = 0.6
backup_time = 0.8

# Start green LED to show active
prizm.setGreenLED(True, 50)

while True:
    # Check distance ahead
    distance = prizm.getSonicSensor(3, "cm")
    
    if distance < 25 and distance > 0:
        # Obstacle detected
        print(f"Obstacle at {distance} cm")
        
        # Flash red
        prizm.setRedLED(True, 100)
        prizm.setSoundTone(800, 100)
        
        # Stop
        prizm.setMotorPowers(0, 0, 0, 0)
        time.sleep(0.2)
        
        # Back up
        prizm.setMotorPowers(-forward_speed, -forward_speed, -forward_speed, -forward_speed)
        time.sleep(backup_time)
        
        # Random turn direction
        if random.random() > 0.5:
            # Turn left
            prizm.setMotorPowers(-forward_speed, forward_speed, -forward_speed, forward_speed)
            prizm.setPixelColor(1, "blue", 75)
        else:
            # Turn right
            prizm.setMotorPowers(forward_speed, -forward_speed, forward_speed, -forward_speed)
            prizm.setPixelColor(3, "blue", 75)
        
        time.sleep(turn_time)
        prizm.clearPixels()
        prizm.setRedLED(False, 0)
        prizm.setGreenLED(True, 50)
    
    else:
        # Path clear - move forward
        prizm.setMotorPowers(forward_speed, forward_speed, forward_speed, forward_speed)
    
    # Emergency stop
    if prizm.getButton("C"):
        prizm.setMotorPowers(0, 0, 0, 0)
        prizm.clearPixels()
        print("Exploration stopped")
        break
    
    time.sleep(0.05)
```

### Project 2: Color-Responsive Robot

Robot changes behavior based on detected colors.

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Color-responsive robot")
print("Show colors to change behavior")
print("Press Button A to start")

while not prizm.getButton("A"):
    time.sleep(0.1)

while True:
    # Read color sensor
    red, green, blue = prizm.getColorSensor(5, "RGB")
    
    # Display detected color on LEDs
    prizm.setPixelRGB(1, (red, green, blue), 50)
    
    # Determine dominant color and respond
    if red > green and red > blue and red > 100:
        # RED detected - Move forward fast
        print("RED: Fast forward")
        prizm.setMotorPowers(70, 70, 70, 70)
        prizm.setSoundNote("C5", 100)
    
    elif green > red and green > blue and green > 100:
        # GREEN detected - Move forward slow
        print("GREEN: Slow forward")
        prizm.setMotorPowers(30, 30, 30, 30)
        prizm.setSoundNote("E5", 100)
    
    elif blue > red and blue > green and blue > 100:
        # BLUE detected - Turn in place
        print("BLUE: Spinning")
        prizm.setMotorPowers(50, -50, 50, -50)
        prizm.setSoundNote("G5", 100)
    
    else:
        # No strong color - stop
        print("Waiting for color...")
        prizm.setMotorPowers(0, 0, 0, 0)
    
    # Stop button
    if prizm.getButton("C"):
        prizm.setMotorPowers(0, 0, 0, 0)
        prizm.clearPixels()
        break
    
    time.sleep(0.1)
```

### Project 3: Environmental Monitor

Stationary robot that monitors temperature, humidity, and ambient light.

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Environmental Monitoring Station")

# Data logging variables
sample_interval = 10  # seconds
samples_taken = 0

while True:
    # Read all environmental sensors
    temp_c = prizm.getTHSensor(6, "temp", "c")
    temp_f = prizm.getTHSensor(6, "temp", "f")
    humidity = prizm.getTHSensor(6, "humid", "c")
    ambient_light = prizm.getColorSensor(5, "ambient")
    voltage = prizm.getBatteryVoltage()
    
    samples_taken += 1
    
    # Display readings
    print(f"\n=== Sample #{samples_taken} ===")
    print(f"Temperature: {temp_c:.1f}°C ({temp_f:.1f}°F)")
    print(f"Humidity: {humidity:.1f}%")
    print(f"Ambient Light: {ambient_light}")
    print(f"Battery: {voltage:.2f}V")
    
    # Visual feedback based on conditions
    
    # Temperature indicator
    if temp_f < 68:
        temp_color = "blue"
    elif temp_f < 76:
        temp_color = "green"
    elif temp_f < 82:
        temp_color = "yellow"
    else:
        temp_color = "red"
    
    prizm.setPixelColor(1, temp_color, 50)
    
    # Humidity indicator
    if humidity < 30:
        humid_color = "red"  # Too dry
    elif humidity < 60:
        humid_color = "green"  # Comfortable
    else:
        humid_color = "blue"  # Too humid
    
    prizm.setPixelColor(2, humid_color, 50)
    
    # Light level indicator
    if ambient_light < 20:
        prizm.setPixelColor(3, "white", 10)  # Dark
    elif ambient_light < 100:
        prizm.setPixelColor(3, "white", 50)  # Dim
    else:
        prizm.setPixelColor(3, "white", 100)  # Bright
    
    # Alert conditions
    if temp_f > 85:
        prizm.setSoundEffect("red_alert")
        print("⚠️ HIGH TEMPERATURE ALERT!")
    
    if humidity > 70:
        prizm.setSoundEffect("whoops")
        print("⚠️ HIGH HUMIDITY ALERT!")
    
    # Wait for next sample
    for i in range(sample_interval):
        if prizm.getButton("C"):
            prizm.clearPixels()
            print("\nMonitoring stopped")
            exit()
        time.sleep(1)
```

### Project 4: Interactive Light and Sound Show

Create a robot that performs coordinated light and sound shows.

```python
from prizm_pro import PrizmPro
import time
import random
prizm = PrizmPro()
prizm.Begin()

print("Interactive Light and Sound Show")
print("Button A = Next show | Button C = Exit")

def show_1():
    """Rainbow chase with ascending tones"""
    print("Show 1: Rainbow Symphony")
    for i in range(20):
        prizm.setPixelPattern("rainbow_chase", 500)
        prizm.setSoundNote("C4", 200)
        time.sleep(0.25)
        prizm.setSoundNote("E4", 200)
        time.sleep(0.25)
        prizm.setSoundNote("G4", 200)
        time.sleep(0.5)
    prizm.clearPixels()

def show_2():
    """Sparkle with random tones"""
    print("Show 2: Sparkle Dance")
    notes = ["C4", "D4", "E4", "F4", "G4", "A4", "B4", "C5"]
    
    for i in range(30):
        prizm.setPixelPattern("sparkle", 500)
        note = random.choice(notes)
        prizm.setSoundNote(note, 100)
        time.sleep(0.5)
    prizm.clearPixels()

def show_3():
    """Color wheel with sound effects"""
    print("Show 3: Cosmic Journey")
    prizm.setSoundEffect("close_encounters")
    time.sleep(1)
    
    for i in range(256):
        color = prizm.getWheelColor(i)
        prizm.setPixelRGB(1, color, 100)
        color2 = prizm.getWheelColor((i + 85) % 256)
        prizm.setPixelRGB(2, color2, 100)
        color3 = prizm.getWheelColor((i + 170) % 256)
        prizm.setPixelRGB(3, color3, 100)
        
        if i % 20 == 0:
            prizm.setSoundTone(200 + i * 10, 50)
        
        time.sleep(0.02)
    prizm.clearPixels()

def show_4():
    """Synchronized patterns"""
    print("Show 4: Synchronized Symphony")
    patterns = ["chase", "comet", "fade", "rainbow_comet"]
    
    for pattern in patterns:
        prizm.setPixelPattern(pattern, 2000)
        prizm.setSoundEffect("super_mario")
        time.sleep(2.5)
    prizm.clearPixels()

# Show sequence
shows = [show_1, show_2, show_3, show_4]
current_show = 0

while True:
    print(f"\nReady for Show {current_show + 1}")
    prizm.setGreenLED(True, 50)
    
    # Wait for button press
    while True:
        if prizm.getButton("A"):
            prizm.setGreenLED(False, 0)
            time.sleep(0.3)  # Debounce
            break
        if prizm.getButton("C"):
            print("Exiting show")
            prizm.clearPixels()
            exit()
        time.sleep(0.01)
    
    # Run the show
    shows[current_show]()
    
    # Move to next show
    current_show = (current_show + 1) % len(shows)
    
    time.sleep(1)
```

### Project 5: Precision Encoder Challenge

Test your encoder control skills with precise movements.

```python
from prizm_pro import PrizmPro
import time
prizm = PrizmPro()
prizm.Begin()

print("Precision Movement Challenge")
print("Robot will execute precise movements")

# Reset all encoders
prizm.resetEncoders()

def move_precise(speed, degrees):
    """Move all motors precisely by specified degrees"""
    print(f"Moving {degrees} degrees at {speed} deg/s")
    prizm.setMotorDegrees(speed, degrees, speed, degrees, speed, degrees, speed, degrees)
    
    # Wait for all motors to reach target
    while (prizm.getMotorBusy(1) or prizm.getMotorBusy(2) or 
           prizm.getMotorBusy(3) or prizm.getMotorBusy(4)):
        time.sleep(0.01)
    
    print("Movement complete")

def report_positions():
    """Report all motor positions"""
    pos1 = prizm.getEncoderDegrees(1)
    pos2 = prizm.getEncoderDegrees(2)
    pos3 = prizm.getEncoderDegrees(3)
    pos4 = prizm.getEncoderDegrees(4)
    print(f"Positions - M1:{pos1}° M2:{pos2}° M3:{pos3}° M4:{pos4}°")

# Challenge sequence
print("\nChallenge 1: Move forward 360 degrees")
move_precise(360, 360)
report_positions()
prizm.setGreenLED(True, 100)
time.sleep(1)
prizm.setGreenLED(False, 0)

print("\nChallenge 2: Turn 90 degrees right")
# Right motors forward, left motors back
prizm.setMotorDegrees(360, 180, 360, -180, 360, 180, 360, -180)
while (prizm.getMotorBusy(1) or prizm.getMotorBusy(2) or 
       prizm.getMotorBusy(3) or prizm.getMotorBusy(4)):
    time.sleep(0.01)
report_positions()
prizm.setGreenLED(True, 100)
time.sleep(1)
prizm.setGreenLED(False, 0)

print("\nChallenge 3: Return to start")
prizm.resetEncoders()
move_precise(360, -360)
report_positions()

print("\nChallenge 4: Dance pattern")
moves = [
    (360, 180),
    (360, -180),
    (360, 90),
    (360, -90)
]

for speed, degrees in moves:
    move_precise(speed, degrees)
    prizm.setPixelPattern("chase", 500)
    time.sleep(0.6)

prizm.clearPixels()
print("\nChallenge complete!")
prizm.setSoundEffect("correct")
```

---

## Function Reference

### Initialization Functions

**prizm.Begin()**
- Initializes the Prizm Pro controller
- Waits for green button press to start program
- Must be called at the start of every program

**prizm.End()**
- Soft restart of the main.py program
- Useful for restarting without power cycling

### Motor Control Functions

**prizm.setMotorPower(channel, power)**
- Sets raw motor power
- channel: 1-4
- power: -100 to 100 (negative = reverse)

**prizm.setMotorPowers(p1, p2, p3, p4)**
- Set power for all four motors at once
- Each parameter: -100 to 100

**prizm.setMotorSpeed(channel, speed)**
- Sets motor speed in degrees per second
- channel: 1-4
- speed: -720 to 720

**prizm.setMotorSpeeds(s1, s2, s3, s4)**
- Set speeds for all motors
- Each parameter: -720 to 720 degrees/sec

**prizm.setMotorTarget(channel, speed, target)**
- Move motor to encoder target position
- channel: 1-4
- speed: degrees per second
- target: encoder count to reach

**prizm.setMotorTargets(s1, t1, s2, t2, s3, t3, s4, t4)**
- Set speed and target for all four motors
- s1-s4: speeds in degrees/sec
- t1-t4: target encoder counts

**prizm.setMotorDegree(channel, speed, degree)**
- Move motor to specific degree position
- channel: 1-4
- speed: degrees per second
- degree: target position in degrees

**prizm.setMotorDegrees(s1, d1, s2, d2, s3, d3, s4, d4)**
- Set speed and degree targets for all motors
- s1-s4: speeds
- d1-d4: target degrees

**prizm.setMotorBrake(channel, mode)**
- Set brake or coast mode
- channel: 1-4
- mode: True (brake), False (coast)

**prizm.setMotorInvert(channel, state)**
- Invert motor direction
- channel: 1-4
- state: True (inverted), False (normal)

### Encoder Functions

**prizm.getEncoderCount(channel)**
- Read raw encoder count
- channel: 1-4
- Returns: integer count value

**prizm.getEncoderDegrees(channel)**
- Read encoder position in degrees
- channel: 1-4
- Returns: degrees rotated

**prizm.resetEncoder(channel)**
- Reset single encoder to zero
- channel: 1-4

**prizm.resetEncoders()**
- Reset all four encoders to zero

**prizm.getMotorBusy(channel)**
- Check if motor is moving to target
- channel: 1-4
- Returns: True (moving), False (stopped)

### Servo Functions

**prizm.enableServos(state)**
- Enable or disable servo power
- state: True (enable), False (disable)
- Must call with True before using servos

**prizm.setServoPosition(channel, position)**
- Set servo angle position
- channel: 1-6 (corresponds to sensor ports)
- position: 0-180 degrees

**prizm.setServoPositions(p1, p2, p3, p4, p5, p6)**
- Set positions for all six servos
- Each parameter: 0-180 degrees

**prizm.getServoPosition(channel)**
- Read current servo position
- channel: 1-6
- Returns: current angle (0-180)

**prizm.setServoSpeed(channel, speed)**
- Set servo movement speed
- channel: 1-6
- speed: 0-100 percent

**prizm.setServoSpeeds(s1, s2, s3, s4, s5, s6)**
- Set speeds for all servos
- Each parameter: 0-100 percent

**prizm.setCRServoState(channel, state)**
- Control continuous rotation servo
- channel: 1-6
- state: -100 to 100 (like motor power)

### Button Functions

**prizm.getButton(button)**
- Read button state
- button: "A" (black) or "C" (green)
- Returns: True (pressed), False (not pressed)
- Note: Red button "B" is hardware reset only

### Sensor Functions - Basic

**prizm.getSensorAnalog(port, pin)**
- Read analog sensor value
- port: 1-6
- pin: specific pin on port
- Returns: 0-4095

**prizm.getSensorDigital(port, pin)**
- Read digital sensor value
- port: 1-6
- pin: specific pin on port
- Returns: 0 or 1

**prizm.setSensorDigital(port, pin, value)**
- Set digital output on sensor port
- port: 1-6
- pin: specific pin
- value: 0 or 1

### Sensor Functions - Grove Sensors

**prizm.getRotarySensor(port)**
- Read rotary angle sensor
- port: 1-6
- Returns: 0-4095

**prizm.getLineSensor(port)**
- Read digital line sensor
- port: 1-6
- Returns: 0 (light) or 1 (dark)

**prizm.getSonicSensor(port, units)**
- Read ultrasonic distance
- port: 1-6
- units: "cm" or "in"
- Returns: distance in specified units
- Range: ~2-400 cm

**prizm.getTOFSensor(port)**
- Read Time-of-Flight distance sensor
- port: 1-6
- Returns: distance in millimeters
- More precise than ultrasonic

**prizm.getColorSensor(port, level)**
- Read color sensor
- port: 1-6
- level options:
  - "red", "green", "blue" - individual components
  - "RGB" - returns tuple (r, g, b)
  - "rgb" - returns combined integer
  - "hex" - returns hexadecimal color code
  - "ambient" - returns ambient light level

**prizm.getTHSensor(port, measure, unit)**
- Read Temperature/Humidity sensor
- port: 1-6
- measure: "temp" or "humid"
- unit: "c" (Celsius) or "f" (Fahrenheit)
- Returns: temperature or humidity value

### Power Function

**prizm.getBatteryVoltage()**
- Read battery voltage
- Returns: voltage as float (e.g., 12.3)
- Typical range: 10.5V (low) to 12.6V (full)

### NeoPixel Functions

**prizm.setPixelColor(pixel, color, brightness)**
- Set pixel to color by name
- pixel: 1, 2, 3, or 0 (all pixels)
- color: "red", "green", "blue", "yellow", "orange", "purple", "cyan", "white"
- brightness: 0-100

**prizm.setPixelRGB(pixel, color, brightness)**
- Set pixel using RGB tuple
- pixel: 1, 2, 3, or 0
- color: (red, green, blue) tuple, values 0-255
- brightness: 0-100
- Example: `prizm.setPixelRGB(1, (255, 128, 0), 75)`

**prizm.setPixelHex(pixel, color, brightness)**
- Set pixel using hex color value
- pixel: 1, 2, 3, or 0
- color: hex value (e.g., 0xFF0000 for red)
- brightness: 0-100

**prizm.clearPixel(pixel)**
- Turn off one pixel
- pixel: 1, 2, 3, or 0 (all)

**prizm.clearPixels()**
- Turn off all three pixels

**prizm.setRedLED(state, brightness)**
- Control red LED (Pixel 1)
- state: True (on) or False (off)
- brightness: 0-100

**prizm.setGreenLED(state, brightness)**
- Control green LED (Pixel 2)
- state: True (on) or False (off)
- brightness: 0-100

**prizm.setBlueLED(state, brightness)**
- Control blue LED (Pixel 3)
- state: True (on) or False (off)
- brightness: 0-100

**prizm.setPixelPattern(name, duration)**
- Run animated LED pattern
- name: pattern name (see list below)
- duration: milliseconds to run
- Available patterns:
  - "rainbow" - Smooth rainbow cycle
  - "comet" - Moving comet tail
  - "chase" - Chasing light
  - "fade" - Fade in and out
  - "sparkle" - Random sparkle
  - "colorcycle" - Cycle through colors
  - "sparkle_fade" - Sparkle with fade
  - "rainbow_comet" - Rainbow-colored comet
  - "rainbow_chase" - Rainbow chase
  - "rainbow_sparkle" - Rainbow sparkle

**prizm.getWheelColor(value)**
- Get color from color wheel
- value: 0-255
- Returns: RGB tuple for use with setPixelRGB()
- Creates smooth color transitions

### Sound Functions

**prizm.setSoundTone(freq, duration)**
- Play tone at specific frequency
- freq: frequency in Hz (e.g., 440 for A4)
- duration: milliseconds

**prizm.setSoundNote(note, duration)**
- Play musical note
- note: note name + octave (e.g., "C4", "A5")
- duration: milliseconds
- Available notes: C, CS, D, DS, E, F, FS, G, GS, A, AS, B
- Available octaves: 0-8

**prizm.setSoundEffect(name)**
- Play built-in sound effect
- name: effect name (see list below)
- Available effects:
  - "siren" - Emergency siren
  - "whistle_down" - Descending whistle
  - "whistle_up" - Ascending whistle
  - "correct" - Success chime
  - "incorrect" - Error buzz
  - "phaser" - Sci-fi phaser
  - "happy_birthday" - Birthday song
  - "close_encounters" - Movie theme
  - "super_mario" - Mario theme
  - "up_and_down" - Ascending/descending
  - "random_sounds" - Random effects
  - "red_alert" - Alert klaxon
  - "whoops" - Descending whoops
  - "buzz_buzz_buzz" - Triple buzz

**prizm.setSoundOff()**
- Stop all sound playback immediately

---

## Quick Reference Tables

### Motor Channels
| Channel | Typical Use |
|---------|-------------|
| 1 | Front Left |
| 2 | Front Right |
| 3 | Rear Left |
| 4 | Rear Right |

### Sensor/Servo Ports
| Port | Type | Uses |
|------|------|------|
| 1-6 | Grove-style | Sensors or Servos |
| Each | Analog/Digital/I2C | Flexible configuration |

### Power Ranges
| Function | Range | Notes |
|----------|-------|-------|
| Motor Power | -100 to 100 | Percentage |
| Motor Speed | -720 to 720 | Degrees/second |
| Servo Position | 0 to 180 | Degrees |
| Servo Speed | 0 to 100 | Percentage |
| CR Servo | -100 to 100 | Like motor power |
| LED Brightness | 0 to 100 | Percentage |

### Common Color Names
- red, green, blue
- yellow, orange, purple
- cyan, white, pink
- lime, teal, magenta

### Musical Note Examples
- Middle C: "C4" (262 Hz)
- A above middle C: "A4" (440 Hz)
- High C: "C5" (523 Hz)
- Scale: C4, D4, E4, F4, G4, A4, B4, C5

---

## Tips and Best Practices

### Programming Tips

1. **Always include the required setup lines**
   ```python
   from prizm_pro import PrizmPro
   import time
   prizm = PrizmPro()
   prizm.Begin()
   ```

2. **Use meaningful variable names**
   ```python
   # Good
   forward_speed = 50
   turn_duration = 1.5
   
   # Less clear
   x = 50
   y = 1.5
   ```

3. **Add comments to your code**
   ```python
   # Check for obstacles ahead
   distance = prizm.getSonicSensor(3, "cm")
   ```

4. **Test incrementally**
   - Test each function separately before combining
   - Start with simple movements before complex behaviors

5. **Use functions for repeated code**
   ```python
   def stop_all():
       prizm.setMotorPowers(0, 0, 0, 0)
       prizm.clearPixels()
       prizm.setSoundOff()
   ```

### Robot Building Tips

1. **Secure all connections**
   - Ensure motor and sensor cables are firmly connected
   - Use cable ties to prevent disconnections during movement

2. **Balance your robot**
   - Mount Prizm Pro near center of robot
   - Distribute weight evenly

3. **Protect sensors**
   - Mount sensors where they won't get damaged
   - Keep ultrasonic and ToF sensors clear of obstructions

4. **Test before programming**
   - Verify all motors spin in expected directions
   - Check sensor readings before writing complex code

### Troubleshooting

**Motors not moving:**
- Check battery charge with `prizm.getBatteryVoltage()`
- Verify motor cables are fully connected
- Ensure encoder cables are also connected
- Check if motors are inverted: try `prizm.setMotorInvert()`

**Sensors not reading correctly:**
- Verify sensor is connected to correct port
- Check that you're using the right function for your sensor
- Some sensors need proper lighting or positioning

**Program not starting:**
- Make sure you pressed the green button after upload
- Verify `prizm.Begin()` is in your program
- Check for syntax errors in the IDE

**Robot moving unexpectedly:**
- Check motor inversion settings
- Verify wheel directions match your code
- Test motors individually before combined movements

**LEDs not working:**
- Check brightness value (must be > 0)
- Clear any running patterns with `prizm.clearPixels()` first
- Try setting one LED at a time to identify issues

### Safety Reminders

1. **Always have a stop button**
   - Include Button C as emergency stop in autonomous programs
   
2. **Start with low speeds**
   - Test at 30-40% power before increasing
   
3. **Monitor battery voltage**
   - Recharge when voltage drops below 11V
   
4. **Clear work area**
   - Test robots in open space away from obstacles
   - Remove tripping hazards

5. **Handle with care**
   - Don't force motors or servos past their limits
   - Power off when making hardware changes

---

## Example Project Challenges

Try these challenges to test your skills:

### Beginner Challenges

1. **Traffic Light Simulator**
   - Use LEDs to simulate traffic light
   - Red (2 sec) → Yellow (1 sec) → Green (3 sec) → repeat

2. **Simon Says**
   - Robot flashes LED colors in sequence
   - User must press button A when specific color shows

3. **Distance Alarm**
   - Play different tones based on distance
   - Closer = higher pitch

4. **Temperature Monitor**
   - Display temperature with color-coded LED
   - Blue = cold, Green = comfortable, Red = hot

### Intermediate Challenges

5. **Maze Navigator**
   - Use ultrasonic sensor to navigate simple maze
   - Turn away from walls

6. **Line Course Timer**
   - Follow line track and measure completion time
   - Display time with LED patterns

7. **Object Sorter**
   - Use color sensor to identify objects
   - Different motor response for each color

8. **Dance Routine**
   - Choreograph robot movements to music
   - Coordinate motors, LEDs, and sound

### Advanced Challenges

9. **Sumo Robot**
   - Stay in ring (line sensors detect edge)
   - Push opponent out (ultrasonic detects opponent)
   - Strategic movements

10. **Autonomous Delivery**
    - Navigate to colored markers
    - Pick up/drop items using servos
    - Return to start

11. **Light Seeker**
    - Use color sensor ambient mode
    - Move toward brightest area
    - Stop at light source

12. **PID Line Following**
    - Implement proportional-integral-derivative control
    - Smooth, fast line following
    - Handle curves and intersections

---

## Additional Resources

### Online Resources

**Prizm Pro Information:**
- Product page: https://www.pitsco.com/products/tetrix-prizm-pro-controller
- Arduino guide: https://asset.pitsco.com/sharedimages/resources/prizm-pro-guide-section-2-build-guide.pdf

**MicroPython Learning:**
- MicroPython official docs: https://docs.micropython.org
- Arduino Lab for MicroPython: https://labs.arduino.cc/en/labs/micropython
- Python tutorial: https://www.python.org/about/gettingstarted/

**Robotics Concepts:**
- Search "PID control tutorial" for advanced movement
- Search "sensor fusion robotics" for multi-sensor projects
- Search "state machine programming" for complex behaviors

### Community and Support

**Getting Help:**
- Check Pitsco Education support resources
- Join robotics forums and communities
- Share your projects and learn from others

**Expanding Your Knowledge:**
- Try different sensor combinations
- Experiment with advanced algorithms
- Build more complex mechanical systems
- Learn about computer vision and AI for robotics

---

## Appendix: Complete Code Template

Here's a complete template for your Prizm Pro programs:

```python
"""
Project Name: [Your Project Name]
Description: [What your robot does]
Author: [Your Name]
Date: [Date]
"""

from prizm_pro import PrizmPro
import time
prizm = PrizmPro()

# ============================================
# CONFIGURATION
# ============================================

# Motor assignments
MOTOR_FL = 1  # Front Left
MOTOR_FR = 2  # Front Right
MOTOR_RL = 3  # Rear Left
MOTOR_RR = 4  # Rear Right

# Sensor port assignments
SENSOR_ROTARY = 1
SENSOR_LINE = 2
SENSOR_ULTRASONIC = 3
SENSOR_TOF = 4
SENSOR_COLOR = 5
SENSOR_TEMP_HUMID = 6

# Servo port assignments
SERVO_1 = 1
SERVO_2 = 2
SERVO_3 = 3
SERVO_4 = 4
SERVO_5 = 5
SERVO_6 = 6

# Movement constants
FORWARD_SPEED = 50
TURN_SPEED = 40
SAFE_DISTANCE = 20  # cm

# LED brightness levels
BRIGHT = 100
MEDIUM = 50
DIM = 25


# ============================================
# MOTOR HELPER FUNCTIONS
# ============================================

def move_forward(speed, duration):
    """Move robot forward at specified speed for duration"""
    prizm.setMotorPowers(speed, speed, speed, speed)
    time.sleep(duration)
    stop_motors()

def move_backward(speed, duration):
    """Move robot backward at specified speed for duration"""
    prizm.setMotorPowers(-speed, -speed, -speed, -speed)
    time.sleep(duration)
    stop_motors()

def turn_left(speed, duration):
    """Turn robot left in place"""
    prizm.setMotorPowers(-speed, speed, -speed, speed)
    time.sleep(duration)
    stop_motors()

def turn_right(speed, duration):
    """Turn robot right in place"""
    prizm.setMotorPowers(speed, -speed, speed, -speed)
    time.sleep(duration)
    stop_motors()

def stop_motors():
    """Stop all motors immediately"""
    prizm.setMotorPowers(0, 0, 0, 0)

def move_forward_precise(speed, degrees):
    """Move forward precise distance using encoders"""
    prizm.resetEncoders()
    prizm.setMotorDegrees(speed, degrees, speed, degrees, speed, degrees, speed, degrees)
    wait_for_motors()

def turn_right_precise(speed, degrees):
    """Turn right precise amount using encoders"""
    prizm.setMotorDegrees(speed, degrees, speed, -degrees, speed, degrees, speed, -degrees)
    wait_for_motors()

def wait_for_motors():
    """Wait until all motors reach their targets"""
    while (prizm.getMotorBusy(1) or prizm.getMotorBusy(2) or 
           prizm.getMotorBusy(3) or prizm.getMotorBusy(4)):
        time.sleep(0.01)


# ============================================
# SERVO HELPER FUNCTIONS
# ============================================

def init_servos():
    """Initialize and enable all servos"""
    prizm.enableServos(True)
    time.sleep(0.1)

def move_servo_smooth(channel, target_position, speed=50):
    """Move servo to position at specified speed"""
    prizm.setServoSpeed(channel, speed)
    prizm.setServoPosition(channel, target_position)
    time.sleep(0.5)  # Allow time for movement

def center_all_servos():
    """Move all servos to center position (90 degrees)"""
    prizm.setServoPositions(90, 90, 90, 90, 90, 90)
    time.sleep(1)

def sweep_servo(channel, start, end, step=5, delay=0.05):
    """Sweep servo back and forth between two positions"""
    # Sweep one direction
    for pos in range(start, end + 1, step):
        prizm.setServoPosition(channel, pos)
        time.sleep(delay)
    # Sweep back
    for pos in range(end, start - 1, -step):
        prizm.setServoPosition(channel, pos)
        time.sleep(delay)


# ============================================
# SENSOR HELPER FUNCTIONS
# ============================================

def read_rotary_percent():
    """Read rotary sensor as percentage (0-100)"""
    value = prizm.getRotarySensor(SENSOR_ROTARY)
    return (value / 4095) * 100

def is_on_line():
    """Check if line sensor detects dark line. Returns True/False"""
    return prizm.getLineSensor(SENSOR_LINE) == 1

def get_distance_cm():
    """Read ultrasonic sensor distance in centimeters"""
    distance = prizm.getSonicSensor(SENSOR_ULTRASONIC, "cm")
    return distance if distance > 0 else 999  # Return large number if no reading

def get_distance_mm():
    """Read ToF sensor distance in millimeters"""
    distance = prizm.getTOFSensor(SENSOR_TOF)
    return distance if distance > 0 else 9999

def obstacle_detected(threshold=20):
    """Check if obstacle within threshold distance. Returns True/False"""
    return get_distance_cm() < threshold

def get_dominant_color():
    """Return dominant color as string: 'red', 'green', 'blue', or 'none'"""
    r, g, b = prizm.getColorSensor(SENSOR_COLOR, "RGB")
    
    if r < 50 and g < 50 and b < 50:
        return "none"
    
    if r > g and r > b:
        return "red"
    elif g > r and g > b:
        return "green"
    elif b > r and b > g:
        return "blue"
    else:
        return "none"

def read_temperature_f():
    """Read temperature in Fahrenheit"""
    return prizm.getTHSensor(SENSOR_TEMP_HUMID, "temp", "f")

def read_humidity():
    """Read humidity percentage"""
    return prizm.getTHSensor(SENSOR_TEMP_HUMID, "humid", "c")

def is_battery_low(threshold=11.0):
    """Check if battery voltage below threshold. Returns True/False"""
    voltage = prizm.getBatteryVoltage()
    return voltage < threshold


# ============================================
# LED/NEOPIXEL HELPER FUNCTIONS
# ============================================

def status_ready():
    """Show ready status - green LED"""
    prizm.clearPixels()
    prizm.setGreenLED(True, BRIGHT)

def status_running():
    """Show running status - chase pattern"""
    prizm.setPixelPattern("chase", 1000)

def status_warning():
    """Show warning status - yellow pixels"""
    prizm.clearPixels()
    prizm.setPixelColor(1, "yellow", BRIGHT)
    prizm.setPixelColor(2, "yellow", BRIGHT)

def status_error():
    """Show error status - red LED and sound"""
    prizm.clearPixels()
    prizm.setRedLED(True, BRIGHT)
    prizm.setSoundEffect("buzz_buzz_buzz")

def status_success():
    """Show success status - green LED and sound"""
    prizm.clearPixels()
    prizm.setGreenLED(True, BRIGHT)
    prizm.setSoundEffect("correct")

def rainbow_cycle(duration=5):
    """Display rainbow pattern for specified duration"""
    prizm.setPixelPattern("rainbow", duration * 1000)
    time.sleep(duration)

def flash_red(times=3, duration=0.2):
    """Flash red LED specified number of times"""
    for i in range(times):
        prizm.setRedLED(True, BRIGHT)
        time.sleep(duration)
        prizm.setRedLED(False, 0)
        time.sleep(duration)

def show_distance_color(distance):
    """Display color based on distance - red=close, yellow=medium, green=far"""
    if distance < 10:
        prizm.setPixelColor(1, "red", BRIGHT)
    elif distance < 30:
        prizm.setPixelColor(1, "yellow", BRIGHT)
    else:
        prizm.setPixelColor(1, "green", BRIGHT)


# ============================================
# SOUND HELPER FUNCTIONS
# ============================================

def play_startup_sound():
    """Play startup melody"""
    notes = [("C4", 200), ("E4", 200), ("G4", 200), ("C5", 400)]
    for note, duration in notes:
        prizm.setSoundNote(note, duration)
        time.sleep(duration / 1000 + 0.05)

def play_shutdown_sound():
    """Play shutdown melody"""
    notes = [("C5", 200), ("G4", 200), ("E4", 200), ("C4", 400)]
    for note, duration in notes:
        prizm.setSoundNote(note, duration)
        time.sleep(duration / 1000 + 0.05)

def beep(frequency=1000, duration=100):
    """Simple beep sound"""
    prizm.setSoundTone(frequency, duration)
    time.sleep(duration / 1000)

def alarm_sound(times=3):
    """Play alarm sound specified number of times"""
    for i in range(times):
        prizm.setSoundTone(800, 200)
        time.sleep(0.2)
        prizm.setSoundTone(400, 200)
        time.sleep(0.2)

def play_scale():
    """Play C major scale"""
    notes = ["C4", "D4", "E4", "F4", "G4", "A4", "B4", "C5"]
    for note in notes:
        prizm.setSoundNote(note, 300)
        time.sleep(0.35)


# ============================================
# BUTTON HELPER FUNCTIONS
# ============================================

def wait_for_button_a():
    """Wait until button A is pressed"""
    print("Press Button A to continue...")
    while not prizm.getButton("A"):
        time.sleep(0.01)
    time.sleep(0.2)  # Debounce

def wait_for_button_c():
    """Wait until button C is pressed"""
    print("Press Button C (green) to continue...")
    while not prizm.getButton("C"):
        time.sleep(0.01)
    time.sleep(0.2)  # Debounce

def check_stop_button():
    """Check if button C pressed for emergency stop. Returns True if pressed"""
    if prizm.getButton("C"):
        emergency_stop()
        return True
    return False


# ============================================
# SYSTEM HELPER FUNCTIONS
# ============================================

def emergency_stop():
    """Emergency stop - all systems off"""
    prizm.setMotorPowers(0, 0, 0, 0)
    prizm.clearPixels()
    prizm.setSoundOff()
    prizm.setRedLED(True, BRIGHT)
    print("EMERGENCY STOP")

def system_check():
    """Perform basic system check and display results"""
    print("\n=== System Check ===")
    
    # Check battery
    voltage = prizm.getBatteryVoltage()
    print(f"Battery: {voltage:.2f}V", end="")
    if voltage > 11.5:
        print(" - Good")
    elif voltage > 11.0:
        print(" - OK")
    else:
        print(" - LOW!")
    
    # Visual battery indicator
    if voltage > 11.5:
        prizm.setGreenLED(True, BRIGHT)
    elif voltage > 11.0:
        prizm.setPixelColor(1, "yellow", BRIGHT)
    else:
        prizm.setRedLED(True, BRIGHT)
    
    time.sleep(1)
    prizm.clearPixels()
    
    # Test LEDs
    print("Testing LEDs...")
    prizm.setRedLED(True, BRIGHT)
    time.sleep(0.3)
    prizm.setRedLED(False, 0)
    prizm.setGreenLED(True, BRIGHT)
    time.sleep(0.3)
    prizm.setGreenLED(False, 0)
    prizm.setBlueLED(True, BRIGHT)
    time.sleep(0.3)
    prizm.clearPixels()
    
    # Test sound
    print("Testing sound...")
    beep(1000, 100)
    
    print("System check complete!\n")

def print_sensor_status():
    """Print current status of all sensors"""
    print("\n=== Sensor Status ===")
    print(f"Rotary: {read_rotary_percent():.1f}%")
    print(f"Line: {'ON LINE' if is_on_line() else 'OFF LINE'}")
    print(f"Distance: {get_distance_cm():.1f} cm")
    print(f"Color: {get_dominant_color()}")
    print(f"Battery: {prizm.getBatteryVoltage():.2f}V")
    print("====================\n")


# ============================================
# MAIN PROGRAM
# ============================================

def main():
    """Main program logic - customize this for your project"""
    
    # Initialization
    print("Program starting...")
    system_check()
    status_ready()
    play_startup_sound()
    
    # Wait for start button
    wait_for_button_a()
    
    # Your main program code here
    # Example: Simple movement sequence
    status_running()
    
    move_forward(FORWARD_SPEED, 2)
    time.sleep(0.5)
    
    turn_right(TURN_SPEED, 1)
    time.sleep(0.5)
    
    move_backward(FORWARD_SPEED, 1)
    time.sleep(0.5)
    
    # Program complete
    stop_motors()
    status_success()
    play_shutdown_sound()
    print("Program complete!")


# ============================================
# EXAMPLE USAGE PATTERNS
# ============================================

def example_sensor_based_control():
    """Example: Use sensors to control robot behavior"""
    
    while True:
        # Check for obstacles and avoid
        if obstacle_detected(30):
            status_warning()
            stop_motors()
            alarm_sound(2)
            move_backward(40, 1)
            turn_right(50, 0.8)
        else:
            # Path clear - move forward
            move_forward(FORWARD_SPEED, 0.1)
        
        # Check stop button
        if check_stop_button():
            break
        
        time.sleep(0.05)

def example_line_following():
    """Example: Follow a line using line sensor"""
    
    status_running()
    
    while True:
        if is_on_line():
            # On line - go straight
            move_forward(40, 0.1)
            status_ready()
        else:
            # Off line - turn to find it
            turn_right(30, 0.1)
            status_warning()
        
        # Check stop button
        if check_stop_button():
            break

def example_color_response():
    """Example: Respond to different colors"""
    
    while True:
        color = get_dominant_color()
        
        if color == "red":
            flash_red(2)
            beep(1000, 200)
            move_forward(70, 0.5)
        elif color == "green":
            status_ready()
            beep(1500, 200)
            move_forward(30, 0.5)
        elif color == "blue":
            status_running()
            beep(2000, 200)
            turn_right(50, 0.5)
        else:
            stop_motors()
        
        # Check stop button
        if check_stop_button():
            break
        
        time.sleep(0.2)

def example_servo_control():
    """Example: Control servo with rotary sensor"""
    
    init_servos()
    center_all_servos()
    
    while True:
        # Map rotary sensor to servo position
        percent = read_rotary_percent()
        servo_pos = int((percent / 100) * 180)
        
        prizm.setServoPosition(SERVO_1, servo_pos)
        print(f"Rotary: {percent:.1f}% -> Servo: {servo_pos}°")
        
        # Check stop button
        if check_stop_button():
            break
        
        time.sleep(0.02)


# ============================================
# START PROGRAM
# ============================================

if __name__ == "__main__":
    prizm.Begin()  # Initialize and wait for green button
    
    try:
        # Run your main program
        main()
        
        # Or uncomment one of these examples:
        # example_sensor_based_control()
        # example_line_following()
        # example_color_response()
        # example_servo_control()
        
    except KeyboardInterrupt:
        # Handle Ctrl+C gracefully
        print("\nProgram interrupted by user")
        emergency_stop()
        
    except Exception as e:
        # Handle any errors
        print(f"Error occurred: {e}")
        emergency_stop()
        
    finally:
        # Cleanup
        print("Shutting down...")
        play_shutdown_sound()
        prizm.clearPixels()
```

---

## Conclusion

Congratulations on completing the Prizm Pro MicroPython User Guide! You now have the knowledge to:

✓ Program in MicroPython using Arduino Lab  
✓ Control motors with precision using encoders  
✓ Read various sensors for environmental awareness  
✓ Use servos for precise positioning  
✓ Create interactive light and sound effects  
✓ Build and program complete robotic systems  

**Next Steps:**

1. **Practice** - Try all the example programs
2. **Experiment** - Modify examples to learn how things work
3. **Create** - Build your own unique robot projects
4. **Share** - Show others what you've built
5. **Learn More** - Explore advanced topics like PID control, state machines, and AI

Remember: Every expert programmer started as a beginner. Don't be afraid to make mistakes—that's how you learn! Keep experimenting, stay curious, and most importantly, have fun building amazing robots with your Prizm Pro!

**Happy Programming!**

---

*This guide covers MicroPython firmware version as of May 2025. Check the Pitsco Education website for firmware updates and additional resources.*

---

## Appendix A: Complete Function Reference with Examples

This appendix provides a comprehensive table of all Prizm Pro MicroPython functions with descriptions and code examples.

### Initialization Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.Begin()` | Initialize controller and wait for green button press. Must be called at program start. | `from prizm_pro import PrizmPro`<br>`import time`<br>`prizm = PrizmPro()`<br>`prizm.Begin()` |
| `prizm.End()` | Soft restart the main.py program without power cycling. | `prizm.End()  # Restarts program` |

### Motor Power Control Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.setMotorPower(channel, power)` | Set motor power for single motor. Channel: 1-4, Power: -100 to 100. | `prizm.setMotorPower(1, 50)`<br>`# Motor 1 forward at 50%` |
| `prizm.setMotorPowers(p1, p2, p3, p4)` | Set power for all four motors simultaneously. | `prizm.setMotorPowers(50, 50, 50, 50)`<br>`# All motors forward at 50%` |

### Motor Speed Control Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.setMotorSpeed(channel, speed)` | Set motor speed in degrees/second. Channel: 1-4, Speed: -720 to 720. | `prizm.setMotorSpeed(1, 360)`<br>`# Motor 1 at 360 deg/sec` |
| `prizm.setMotorSpeeds(s1, s2, s3, s4)` | Set speed for all four motors in degrees/second. | `prizm.setMotorSpeeds(180, 180, 180, 180)`<br>`# All motors at 180 deg/sec` |

### Motor Position Control Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.setMotorTarget(channel, speed, target)` | Move motor to encoder count target at specified speed. | `prizm.setMotorTarget(1, 360, 1000)`<br>`# Move to count 1000 at 360 deg/sec` |
| `prizm.setMotorTargets(s1, t1, s2, t2, s3, t3, s4, t4)` | Set speed and target for all motors using encoder counts. | `prizm.setMotorTargets(360, 500, 360, 500, 360, 500, 360, 500)`<br>`# All to count 500` |
| `prizm.setMotorDegree(channel, speed, degree)` | Move motor to specific degree position at specified speed. | `prizm.setMotorDegree(1, 360, 180)`<br>`# Rotate 180 degrees` |
| `prizm.setMotorDegrees(s1, d1, s2, d2, s3, d3, s4, d4)` | Set speed and degree position for all motors. | `prizm.setMotorDegrees(360, 90, 360, 90, 360, 90, 360, 90)`<br>`# All rotate 90 degrees` |

### Motor Configuration Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.setMotorBrake(channel, mode)` | Set brake mode (True) or coast mode (False). Brake stops quickly. | `prizm.setMotorBrake(1, True)`<br>`# Motor 1 in brake mode` |
| `prizm.setMotorInvert(channel, state)` | Invert motor direction. Useful when motors mounted oppositely. | `prizm.setMotorInvert(2, True)`<br>`# Invert motor 2 direction` |

### Encoder Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.getEncoderCount(channel)` | Read raw encoder count value. Returns integer. | `count = prizm.getEncoderCount(1)`<br>`print(f"Count: {count}")` |
| `prizm.getEncoderDegrees(channel)` | Read encoder position in degrees. Returns float. | `degrees = prizm.getEncoderDegrees(1)`<br>`print(f"Position: {degrees}°")` |
| `prizm.resetEncoder(channel)` | Reset single encoder to zero. | `prizm.resetEncoder(1)`<br>`# Reset motor 1 encoder` |
| `prizm.resetEncoders()` | Reset all four encoders to zero. | `prizm.resetEncoders()`<br>`# Reset all encoders` |
| `prizm.getMotorBusy(channel)` | Check if motor is moving to target. Returns True/False. | `while prizm.getMotorBusy(1):`<br>`    time.sleep(0.1)`<br>`print("Target reached")` |

### Servo Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.enableServos(state)` | Enable (True) or disable (False) servo power. Must enable before use. | `prizm.enableServos(True)`<br>`# Enable all servos` |
| `prizm.setServoPosition(channel, position)` | Set servo angle. Channel: 1-6, Position: 0-180 degrees. | `prizm.setServoPosition(1, 90)`<br>`# Servo 1 to center position` |
| `prizm.setServoPositions(p1, p2, p3, p4, p5, p6)` | Set positions for all six servos at once. | `prizm.setServoPositions(0, 90, 180, 90, 45, 135)`<br>`# Set all servo positions` |
| `prizm.getServoPosition(channel)` | Read current servo position. Returns 0-180. | `pos = prizm.getServoPosition(1)`<br>`print(f"Servo at {pos}°")` |
| `prizm.setServoSpeed(channel, speed)` | Set servo movement speed. Channel: 1-6, Speed: 0-100%. | `prizm.setServoSpeed(1, 25)`<br>`# Servo 1 moves slowly at 25%` |
| `prizm.setServoSpeeds(s1, s2, s3, s4, s5, s6)` | Set speeds for all six servos. | `prizm.setServoSpeeds(50, 50, 50, 50, 50, 50)`<br>`# All servos at 50% speed` |
| `prizm.setCRServoState(channel, state)` | Control continuous rotation servo. State: -100 to 100. | `prizm.setCRServoState(1, 75)`<br>`# CR servo forward at 75%` |

### Button Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.getButton(button)` | Read button state. Button: "A" or "C". Returns True/False. | `if prizm.getButton("A"):`<br>`    print("Button A pressed!")` |

### Basic Sensor Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.getSensorAnalog(port, pin)` | Read analog sensor value. Port: 1-6, Returns: 0-4095. | `value = prizm.getSensorAnalog(1, 0)`<br>`print(f"Analog: {value}")` |
| `prizm.getSensorDigital(port, pin)` | Read digital sensor value. Returns: 0 or 1. | `value = prizm.getSensorDigital(1, 0)`<br>`print(f"Digital: {value}")` |
| `prizm.setSensorDigital(port, pin, value)` | Set digital output on sensor port. Value: 0 or 1. | `prizm.setSensorDigital(1, 0, 1)`<br>`# Set pin HIGH` |

### Grove Sensor Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.getRotarySensor(port)` | Read rotary angle sensor (potentiometer). Returns: 0-4095. | `value = prizm.getRotarySensor(1)`<br>`percent = (value / 4095) * 100`<br>`print(f"{percent:.1f}%")` |
| `prizm.getLineSensor(port)` | Read line sensor. Returns: 1 (dark line) or 0 (light surface). | `if prizm.getLineSensor(2):`<br>`    print("On line!")` |
| `prizm.getSonicSensor(port, units)` | Read ultrasonic distance. Units: "cm" or "in". Range: ~2-400cm. | `distance = prizm.getSonicSensor(3, "cm")`<br>`print(f"Distance: {distance} cm")` |
| `prizm.getTOFSensor(port)` | Read Time-of-Flight distance in millimeters. More precise than ultrasonic. | `dist_mm = prizm.getTOFSensor(4)`<br>`print(f"Distance: {dist_mm} mm")` |
| `prizm.getColorSensor(port, level)` | Read color sensor. Level: "red", "green", "blue", "RGB", "rgb", "hex", "ambient". | `r, g, b = prizm.getColorSensor(5, "RGB")`<br>`print(f"R:{r} G:{g} B:{b}")` |
| `prizm.getTHSensor(port, measure, unit)` | Read temperature/humidity. Measure: "temp" or "humid". Unit: "c" or "f". | `temp = prizm.getTHSensor(6, "temp", "f")`<br>`humid = prizm.getTHSensor(6, "humid", "c")`<br>`print(f"{temp}°F, {humid}%")` |

### Power Function

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.getBatteryVoltage()` | Read battery voltage. Returns float. Range: ~10.5V-12.6V. | `voltage = prizm.getBatteryVoltage()`<br>`if voltage < 11.0:`<br>`    print("Battery low!")` |

### NeoPixel Color Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.setPixelColor(pixel, color, brightness)` | Set pixel using color name. Pixel: 1-3 or 0 (all). Brightness: 0-100. | `prizm.setPixelColor(1, "red", 75)`<br>`# Pixel 1 red at 75%` |
| `prizm.setPixelRGB(pixel, color, brightness)` | Set pixel using RGB tuple (0-255, 0-255, 0-255). | `prizm.setPixelRGB(1, (255, 128, 0), 100)`<br>`# Orange color` |
| `prizm.setPixelHex(pixel, color, brightness)` | Set pixel using hex color value. | `prizm.setPixelHex(1, 0xFF0000, 50)`<br>`# Red at 50%` |
| `prizm.clearPixel(pixel)` | Turn off one pixel. Pixel: 1-3 or 0 (all). | `prizm.clearPixel(1)`<br>`# Turn off pixel 1` |
| `prizm.clearPixels()` | Turn off all three pixels. | `prizm.clearPixels()`<br>`# All pixels off` |

### NeoPixel Convenience Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.setRedLED(state, brightness)` | Control red LED (Pixel 1). State: True/False, Brightness: 0-100. | `prizm.setRedLED(True, 100)`<br>`# Red LED on at full brightness` |
| `prizm.setGreenLED(state, brightness)` | Control green LED (Pixel 2). State: True/False, Brightness: 0-100. | `prizm.setGreenLED(True, 50)`<br>`# Green LED on at 50%` |
| `prizm.setBlueLED(state, brightness)` | Control blue LED (Pixel 3). State: True/False, Brightness: 0-100. | `prizm.setBlueLED(True, 75)`<br>`# Blue LED on at 75%` |

### NeoPixel Pattern and Utility Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.setPixelPattern(name, duration)` | Run animated LED pattern. Duration in milliseconds. | `prizm.setPixelPattern("rainbow", 3000)`<br>`# Rainbow for 3 seconds` |
| `prizm.getWheelColor(value)` | Get RGB color from color wheel. Value: 0-255. Returns RGB tuple. | `color = prizm.getWheelColor(128)`<br>`prizm.setPixelRGB(1, color, 100)` |

### Sound Functions

| Function | Description | Example Code |
|----------|-------------|--------------|
| `prizm.setSoundTone(freq, duration)` | Play tone at frequency (Hz) for duration (ms). | `prizm.setSoundTone(440, 1000)`<br>`# Play A4 note for 1 second` |
| `prizm.setSoundNote(note, duration)` | Play musical note. Note: "C4", "D4", etc. Duration in ms. | `prizm.setSoundNote("C4", 500)`<br>`# Play middle C for 0.5 sec` |
| `prizm.setSoundEffect(name)` | Play built-in sound effect by name. | `prizm.setSoundEffect("siren")`<br>`# Play siren sound` |
| `prizm.setSoundOff()` | Stop all sound playback immediately. | `prizm.setSoundOff()`<br>`# Silence all sounds` |

### Available LED Patterns

The following pattern names can be used with `prizm.setPixelPattern()`:

| Pattern Name | Description |
|--------------|-------------|
| `"rainbow"` | Smooth rainbow color cycle |
| `"comet"` | Moving comet tail effect |
| `"chase"` | Chasing light effect |
| `"fade"` | Fade in and out |
| `"sparkle"` | Random sparkle effect |
| `"colorcycle"` | Cycle through solid colors |
| `"sparkle_fade"` | Sparkle with fade effect |
| `"rainbow_comet"` | Rainbow-colored comet |
| `"rainbow_chase"` | Rainbow chase effect |
| `"rainbow_sparkle"` | Rainbow sparkle effect |

### Available Sound Effects

The following effect names can be used with `prizm.setSoundEffect()`:

| Effect Name | Description |
|-------------|-------------|
| `"siren"` | Emergency siren sound |
| `"whistle_down"` | Descending whistle |
| `"whistle_up"` | Ascending whistle |
| `"correct"` | Success chime |
| `"incorrect"` | Error buzz |
| `"phaser"` | Sci-fi phaser sound |
| `"happy_birthday"` | Happy Birthday song |
| `"close_encounters"` | Close Encounters theme |
| `"super_mario"` | Super Mario theme |
| `"up_and_down"` | Ascending/descending tones |
| `"random_sounds"` | Random sound effects |
| `"red_alert"` | Alert klaxon |
| `"whoops"` | Descending "whoops" sound |
| `"buzz_buzz_buzz"` | Triple buzz |

### Common Color Names

The following color names can be used with `prizm.setPixelColor()`:

| Color Name | RGB Value | Visual |
|------------|-----------|--------|
| `"red"` | (255, 0, 0) | Red |
| `"green"` | (0, 255, 0) | Green |
| `"blue"` | (0, 0, 255) | Blue |
| `"yellow"` | (255, 255, 0) | Yellow |
| `"orange"` | (255, 165, 0) | Orange |
| `"purple"` | (128, 0, 128) | Purple |
| `"cyan"` | (0, 255, 255) | Cyan |
| `"white"` | (255, 255, 255) | White |
| `"pink"` | (255, 192, 203) | Pink |
| `"lime"` | (0, 255, 0) | Lime |
| `"teal"` | (0, 128, 128) | Teal |
| `"magenta"` | (255, 0, 255) | Magenta |

### Musical Notes Reference

Common musical notes that can be used with `prizm.setSoundNote()`:

| Note | Frequency (Hz) | Description |
|------|----------------|-------------|
| `"C4"` | 262 | Middle C |
| `"D4"` | 294 | D above middle C |
| `"E4"` | 330 | E above middle C |
| `"F4"` | 349 | F above middle C |
| `"G4"` | 392 | G above middle C |
| `"A4"` | 440 | A above middle C (concert pitch) |
| `"B4"` | 494 | B above middle C |
| `"C5"` | 523 | High C |

**Note Format:** Combine note letter (C, D, E, F, G, A, B) with optional sharp (CS, DS, FS, GS, AS) and octave number (0-8).

Examples: `"C4"`, `"CS4"` (C#4), `"D4"`, `"DS4"` (D#4), etc.