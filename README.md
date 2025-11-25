# Fire-Fighting-Robot
This Fire-Fighting Robot is an autonomous Arduino-based system designed to detect fire using flame sensors, locate its direction, move toward it, and extinguish it using a water pump. It also monitors gas leaks using an MQ-2 sensor and sends alerts via a SIM800L GSM module.

The robot uses:

3 flame sensors (Left, Right, Forward)

MQ2 Gas sensor

Water pump & relay

Servo motor (for spraying water)

Motor driver + DC motors

SIM800L GSM module

📌 Features

🔥 Fire detection & directional navigation

💨 Gas leak detection using MQ-2

📞 Automatic phone call alert (SIM800L)

💬 SMS alert when gas is detected

🚓 Autonomous movement using flame sensors

💧 Automatic water pump activation

🎚️ Servo-based water spray mechanism

🛠️ Components Used
Component	Quantity
Arduino UNO	1
Flame Sensor Modules	3
MQ-2 Gas Sensor	1
SIM800L GSM Module	1
L293D / Motor Driver	1
Servo Motor (SG90)	1
Submersible Water Pump	1
1-Channel Relay Module	1
DC Motors + Wheels	2
18650 Batteries + Holder	1
LM2596 Buck Converter	1
Jumper Wires	—
⚡ Circuit Diagram

Add the image you uploaded:
![Fire Fighting Bot Connection (1)](https://github.com/user-attachments/assets/f4b97acf-f43f-4c74-b382-9614ed1533dd)


🔧 Pin Connections
Flame Sensors
Sensor	Arduino Pin
Forward	D6
Left	D4
Right	D5
Motor Driver
Motor	Arduino Pins
Left Motor	D8, D9
Right Motor	D10, D11
Other Components
Component	Arduino Pin
MQ2 Gas Sensor	D7
Relay (Water Pump)	D12
Servo Motor	D13
SIM800L RX	D2
SIM800L TX	D3
