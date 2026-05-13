# ESP32 IoT-Station mit ESP-NOW, Helligkeit & Neigung

**SYT ITP Projekt – ESP32 IoT Station mit Webserver, WiFi-Manager und Sleep-Mode**

---

## Fach
Systemtechnik (SYT)

## Gruppe
Lena Zangerl
Damjan Panevski

---

## Projektziel

Ziel dieses Projekts war es, zwei ESP32-Mikrocontroller zu einer IoT-Station zu verbinden.

Ein ESP32 (Sender) misst die Umgebungshelligkeit sowie die Neigung und sendet diese Daten über ESP-NOW an einen zweiten ESP32 (Receiver).  
Der Receiver stellt die Messwerte über ein Webinterface dar.

Umgesetzt wurden die Varianten:

- Wi-Fi Manager (automatische WLAN-Konfiguration)
- Sleep-Mode (Energieeinsparung zwischen Messungen)

---

## Systemarchitektur

LDR + Tilt B15 → ESP32 Sender → ESP-NOW → ESP32 Receiver → Webserver

---

## Verwendete Komponenten

| Komponente | Anzahl | Beschreibung |
|-----------|:------:|--------------|
| ESP32 Dev Board | 2 | Sender & Receiver |
| LDR (Helligkeitssensor) | 1 | Lichtmessung (analog) |
| Tilt B15 | 1 | Neigungssensor (digital) |
| Breadboard | 1 | Steckbrett |
| Jumper Kabel | mehrere | Verbindungen |
| USB Kabel | 2 | Stromversorgung |

---

## Sensoren

### Helligkeitssensor (LDR)

Der LDR misst die Umgebungshelligkeit über einen analogen Eingang des ESP32.

### Tilt B15 Neigungssensor

Der Tilt-Sensor liefert ein digitales Signal, je nachdem ob der Sensor geneigt ist oder nicht.

---

## Messintervall

Alle **10 Sekunden** wird eine Messung durchgeführt.  
Zwischen den Messungen befindet sich der Sender im **Deep-Sleep Modus**.

---

## Schaltplan

### Sender – ESP32

| Sensor | ESP32 Pin |
|--------|-----------|
| LDR OUT | GPIO 34 |
| LDR VCC | 3.3V |
| LDR GND | GND |
| Tilt OUT | GPIO 27 |
| Tilt VCC | 3.3V |
| Tilt GND | GND |

### Receiver – ESP32

Keine Sensoren angeschlossen. Nur ESP-NOW Empfang und Webserver.

---

## Datenstruktur

```cpp
typedef struct __attribute__((packed)) {
  uint32_t seq;
  float lightValue;
  bool tilted;
} SensorPacket;
