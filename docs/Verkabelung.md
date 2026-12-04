# Verkabelung: Steckbrett-Plan / Wiring plan (breadboard)

![Steckbrett-Plan](Verkabelung-Steckbrett.png)

Vollständiger Plan als [PNG](Verkabelung-Steckbrett.png) (mit Kabelliste und Hinweisen) und [SVG](Verkabelung-Steckbrett.svg). Die Zahl im farbigen Kreis ist die Kabelnummer aus der Kabelliste im Bild, nicht die Pin-Nummer.

**Stand:** Der Plan ist am Steckbrett gezeichnet und gegen den NanoMig-Quellcode (`top.sv`, `nanomig.cst`) geprüft. Der Webradio-Teil (Pico, SPI zum Tang Nano 20K, SD-Karte) läuft so. Joystick-Ports und Laufwerk-Summer sind nur nach Plan abgeleitet und nicht ausführlich getestet; Port 1 (js0) ist nur aus dem Quellcode abgeleitet.

## Aufbau
- **Pico (links)** ↔ **Tang Nano 20K (rechts)** über SPI (MISO, MOSI, CSn, SCK, IRQn) plus Masse; Beschriftung im Plan: GPIO-Name mit Pin-Nummer am Pico, aufgedruckte Pin-Nummer am Nano.
- **5 V** kommen über eine Diode D1 (1N5819) an VSYS (Pin 39) des Pico, nicht direkt an VBUS.
- **USB-Hub** mit USB-A-Buchsen für Tastatur/Maus am Pico (USB-Host).
- **Joystick-Ports:** zwei DB9-Buchsen, jede Leitung über 1 kΩ (12 × 1 kΩ). Ohne 5 V auf Pin 7 und ohne Pegelwandler (74HC4050): ein normaler Joystick schaltet nur nach GND, die Pull-ups sitzen im FPGA (3,3 V). DB9 Pin 5 und 7 bleiben frei.
- **Laufwerk-Summer (optional):** passiver Summer über NPN (BC337), 1 kΩ Basiswiderstand, 47 Ω Vorwiderstand, Diode 1N4148 parallel zum Summer, Signal von Nano-Pin 53. Aktivieren im F12-Menü: Settings → Drive Sounds = on, dann Save settings. Ein aktiver Summer (mit eigenem Oszillator) ist ungeeignet.

| DB9-Pin | Funktion | Port 1 (js0) Nano-Pin | Port 2 (js1) Nano-Pin |
|---|---|---|---|
| 1 | hoch | 25 | 77 |
| 2 | runter | 28 | 74 |
| 3 | links | 29 | 49 |
| 4 | rechts | 26 | 31 |
| 6 | Feuer | 27 | 73 |
| 9 | Feuer 2 | 30 | 52 |
| 8 | GND | GND | GND |

Die Zuordnung der Richtungen wurde mit dem Lötplan von FrankyByte (franky-net.de) verglichen; Port 2 stimmt damit überein. Abweichungen bewusst: 5 V über D1 an VSYS, GND vom Pico an Pin 3, 1 kΩ in jeder Joystick-Leitung, zweiter DB9-Port.

**Einschränkung:** Joysticks mit eigener Dauerfeuer-Elektronik und Amiga-Mäuse am DB9 brauchen 5 V und funktionieren hier nicht (Maus läuft über USB).

**Sicherheit:** Der FTP-Zugang des Pico und der Status-Port (7777) sind unverschlüsselt und ohne Passwortschutz gedacht; nur im Heimnetz betreiben, nicht aus dem Internet erreichbar machen.

## English
The image above is the complete breadboard plan: Pico (left), Tang Nano 20K (right), SPI link plus ground, 5 V to VSYS via diode D1, USB hub for keyboard/mouse, two DB9 joystick ports with 1 kΩ in every line (no 74HC4050 and no 5 V on pin 7, normal switch-to-ground joysticks only), and an optional drive-click buzzer (passive buzzer, BC337, 1 kΩ, 47 Ω, 1N4148; enable in the F12 menu under Settings → Drive Sounds). The webradio part (Pico, SPI, SD card) is what runs here; joystick ports and buzzer are derived from the plan and the NanoMig source and not extensively tested. Autofire joysticks and Amiga mice on DB9 need 5 V and will not work. Keep the Pico's open FTP and status port (7777) in your home network only.
