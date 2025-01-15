# Usage Guide

## Grasshopper-to-Arduino Workflow

### 1. Open Grasshopper Script
1. Open Rhino and start Grasshopper.
2. Load `GrasshopperFiles/MainControl.gh`.

### 2. Connect to Arduino
- Set the serial port in the Grasshopper script to match your Arduino connection:
  - Example: COM3 (Windows) or /dev/ttyUSB0 (Linux/Mac).

### 3. Run the Workflow
- Start the workflow in Grasshopper:
  - Use the `SensorDataProcessing` module to read sensor data.
  - Use the `ActuatorControl` module to send commands to actuators.

## Installation
1. Download the library from the repository.
2. Place the downloaded files into your Grasshopper libraries folder.
   - On Windows: `C:\Users\[YourUsername]\AppData\Roaming\Grasshopper\Libraries`
3. Restart Rhino and Grasshopper.
4. Download and install the Firefly plugin from [Food4Rhino](https://www.food4rhino.com/en/app/firefly). Ensure you are using Rhino 6 or 7, as Firefly is not supported in Rhino 8.

## Getting Started
1. Open the Arduino IDE.
2. Load or write the desired Arduino sketch.
3. Upload the sketch to your Arduino board (UNO, NANO, or Mega).
4. In Grasshopper, use the Firefly plugin components to establish communication with the Arduino board.

### 4. Visualize Data
- The `Visualization.gh` module displays real-time sensor data in Grasshopper.