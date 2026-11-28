# Zach

Electrician who can't leave well enough alone. If I can build it instead of buying it, I'm building it, from the PCB up to the software.

C++, Python, CircuitPython, Arduino · RP2040, Teensy 4.1, ESP32, Raspberry Pi · KiCad, Fusion 360, 3D printing · CANopen, Modbus, MQTT, Home Assistant, Linux · 4–20 mA and 24 V industrial I/O

## Projects

### Railhead

An open controller platform: small I/O nodes you snap onto DIN rail (analog in, digital in/out, temperature, pH, EC), a Raspberry Pi gateway with a web console, and a browser-based programming environment. Works with Home Assistant out of the box. CAN bus is the first bus it speaks, with boards for other protocols like Modbus and Ethernet on the way. Private for now, public once the hardware is proven.

First job is hydroponic peppers:

<p align="center">
  <img src="assets/peppers.svg" alt="Hydroponic peppers running on a Railhead CAN bus" width="100%">
</p>

### Hardware

Part of the Railhead ecosystem, but each board stands on its own. The transmitters put out a standard 4–20 mA signal, so they'll work with any PLC or controller, not just mine.

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/hw/e1.png" alt="Rev E1 I/O carrier on DIN rail" width="100%"><br>
<b>Rev E1 industrial I/O carrier</b><br>
24 V DIN-rail I/O: four analog inputs, four digital inputs and four protected outputs, on the CAN bus. Built and running.
</td>
<td width="50%" valign="top">
<img src="assets/hw/t1.png" alt="T1 temperature transmitter in a sensor head" width="100%"><br>
<b>T1 temperature transmitter</b><br>
Pt100 RTD to 2-wire, loop-powered 4–20 mA. Small enough to fit inside a standard sensor head. First batch being hand-built.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/hw/c1.png" alt="C1 EC transmitter board" width="100%"><br>
<b>C1 conductivity transmitter</b><br>
EC and water temperature, 4–20 mA out. Coming soon.
</td>
<td width="50%" valign="top">
<img src="assets/hw/p1.png" alt="P1 pH transmitter in its enclosure" width="100%"><br>
<b>P1 pH transmitter</b><br>
pH with temperature compensation, local display and buttons for calibration, 4–20 mA out. Coming soon.
</td>
</tr>
</table>
