# Marco Guereca

I study engineering. I design circuit boards, write firmware and build robots for mini sumo competitions with DELTA Robotics.

## Selected work

<a href="https://github.com/marcoguereca/GEMAS-Handheld-Console"><img align="right" width="32%" alt="G.E.M.A.S. prototype running on its custom PCB" src="https://raw.githubusercontent.com/marcoguereca/GEMAS-Handheld-Console/main/wiki/imagenes/Consola_encendida.png"></a>

### [G.E.M.A.S.](https://github.com/marcoguereca/GEMAS-Handheld-Console) · Handheld electronics

I designed a handheld console around the ESP32-S3, from the schematic and PCB layout to the enclosure and firmware. The [bring-up notes](https://github.com/marcoguereca/GEMAS-Handheld-Console/blob/main/wiki/Pruebas_y_solucion_de_problemas.md) cover a blank display, a wiring fix and the response of the eight controls.

[PCB design](https://github.com/marcoguereca/GEMAS-Handheld-Console/tree/main/hardware/altium) · [Firmware](https://github.com/marcoguereca/GEMAS-Handheld-Console/tree/main/firmware) · [Mechanical design](https://github.com/marcoguereca/GEMAS-Handheld-Console/tree/main/mecanica)

<br clear="right">

### [TITAN](https://github.com/marcoguereca/TITAN-MiniSumo) · Mark 8.5 mini sumo

I designed two side blades that can open independently or together. The ESP32-C3 firmware maps a Bluetooth controller to the drive motors and both servos, and sets both motor speeds to zero if the connection drops.

<p align="center">
  <a href="https://github.com/marcoguereca/TITAN-MiniSumo"><img width="59%" alt="TITAN Mark 8.5 CAD visualization in the real orange and white color scheme" src="https://raw.githubusercontent.com/marcoguereca/TITAN-MiniSumo/main/wiki/images/titan-8-5-cad-color.png"></a>
  <a href="https://github.com/marcoguereca/TITAN-MiniSumo"><img width="27%" alt="Physical TITAN Mark 8.5 prototype with the background removed" src="https://raw.githubusercontent.com/marcoguereca/TITAN-MiniSumo/main/wiki/images/titan-8-5-prototype.png"></a>
</p>

<p align="center"><sub>CAD visualization · Physical prototype</sub></p>

[Exploded view](https://github.com/marcoguereca/TITAN-MiniSumo/blob/main/wiki/Mecanica.md) · [8.4 reference PCB](https://github.com/marcoguereca/TITAN-MiniSumo/blob/main/wiki/Electronica.md) · [Control logic](https://github.com/marcoguereca/TITAN-MiniSumo/blob/main/wiki/Control.md)

<br clear="right">

**[Mark series](https://github.com/marcoguereca/TITAN-MiniSumo/blob/main/wiki/Serie-Mark.md)** · [2 Ashura](https://github.com/marcoguereca/Ashura-MiniSumo) → [3 Black Spartan](https://github.com/marcoguereca/Black-Spartan-MiniSumo) → [4 Tankman](https://github.com/marcoguereca/Tankman-MegaSumo) → [8 TITAN](https://github.com/marcoguereca/TITAN-MiniSumo) → [10 Artemis](https://github.com/marcoguereca/Artemis-Modular-Robot) → [11 Hércules](https://github.com/marcoguereca/Hercules-MiniSumo)

### [MiniSumo Simulator](https://github.com/marcoguereca/MiniSumo-Simulator) · Competition robotics

How does changing wheel radius or track width affect a robot's turning response? I built a Python simulator to explore those trade-offs and practice driving against a bot or another player.

[Play a round in your browser](https://marcoguereca.github.io/MiniSumo-Simulator/) · [Explore the motion model](https://github.com/marcoguereca/MiniSumo-Simulator/blob/main/sumo_model.py) · [See the tests](https://github.com/marcoguereca/MiniSumo-Simulator/blob/main/test_model.py)

## Other projects

- [North America emissions globe](https://github.com/marcoguereca/North-America-Emissions-Visualization) — an interactive Plotly visualization using synthetic data. [Rotate the globe](https://marcoguereca.github.io/North-America-Emissions-Visualization/).
- [BlockKids](https://github.com/marcoguereca/BlockKids) — an educational web application from a 2024 hackathon.

**Tools I use** · Altium Designer, KiCad, SolidWorks, ESP32, C/C++, Python and VHDL.
