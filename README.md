# ESP32 sensor til Home Assistant

Dette projekt indeholder en ESP32-baseret miljøsensor, styret via ESPHome, og et Lovelace-dashboard til Home Assistant.

## Funktioner

- Temperatur, luftfugtighed og lufttryk fra en BME280-sensor
- Wi-Fi og sikker API-forbindelse til Home Assistant
- Over-the-air (OTA) opdatering af ESP32'en
- Dashboard med aktuelle værdier og historik
- Git-versionering fra projektets første commit

## Hardware

| Del | Forbindelse til ESP32 |
| --- | --- |
| BME280 VIN | 3V3 |
| BME280 GND | GND |
| BME280 SDA | GPIO 21 |
| BME280 SCL | GPIO 22 |

> Sensoren skal stå i I²C-tilstand. Standardadressen `0x76` passer til de fleste moduler; prøv `0x77`, hvis ESPHome ikke finder den.

## Kom i gang

1. Opret filen `firmware/secrets.yaml` fra `firmware/secrets.example.yaml` og indsæt Wi-Fi-oplysninger samt sikre nøgler.
2. I Home Assistant: Åbn **Indstillinger → Tilføjelser → ESPHome**, opret/importér en enhed og vælg `firmware/esp32-miljosensor.yaml`.
3. Tilslut ESP32'en via USB første gang og installér firmwaren. Godkend derefter den fundne ESPHome-enhed i Home Assistant.
4. Gå til **Indstillinger → Dashboards → Tilføj dashboard → YAML-tilstand**, og indsæt indholdet fra `home-assistant/dashboard.yaml`.

## Tilpasning

- Skift `friendly_name` i firmwarefilen, hvis enheden skal hedde noget andet.
- Tilføj flere sensorer under samme I²C-bus efter behov.
- Dashboardet forventer entity-id'er med præfikset `sensor.esp32_miljosensor_`.

## Git og GitHub

Projektet er initialiseret som et lokalt Git-repository. For at lægge det på GitHub efter oprettelse af et tomt repository:

```powershell
git remote add origin https://github.com/<brugernavn>/esp32-homeassistant.git
git branch -M main
git push -u origin main
```

Sikkerhedsoplysninger i `firmware/secrets.yaml` er udelukket via `.gitignore` og må aldrig committes.
