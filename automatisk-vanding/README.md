# Automatisk vanding

ESP32-styret vanding med kapacitiv jordfugtighedssensor, relæ og pumpe. Firmwaren bruger ESPHome og integrerer direkte med Home Assistant.

## Hardware og tilslutning

| Del | ESP32 |
| --- | --- |
| Kapacitiv jordfugtighedssensor, analog udgang | GPIO34 |
| Relæ, signal/IN | GPIO26 |
| Sensor og relæ, fælles stel | GND |

Pumpen skal have sin egen passende strømforsyning gennem relæets belastningsside. Forsyn aldrig pumpen fra ESP32'ens 3,3 V-pin. Fælles stel mellem ESP32 og relæets styreside er nødvendigt.

## Installation

1. Brug `firmware/secrets.yaml` fra hovedprojektet, eller opret den fra `firmware/secrets.example.yaml`.
2. Importér `firmware/automatisk-vanding.yaml` i ESPHome og installér den via USB første gang.
3. Godkend enheden i Home Assistant.
4. Opret et YAML-dashboard og indsæt `home-assistant/automatisk-vanding-dashboard.yaml`.

## Før automatisk drift

1. Slå først **Automatisk vanding** fra.
2. Brug **Vand nu** og kontrollér, at relæet kun kører pumpen i cirka 8 sekunder. Vend `inverted` i firmwarefilen, hvis relæet er omvendt.
3. Aflæs spændingen fra sensoren i helt tør og helt våd jord, og erstat de to værdier under `calibrate_linear`.
4. Vælg en vandingsgrænse. Udgangspunktet er 35 %.

Når automatik er slået til, kontrolleres fugten hvert 10. minut. Er værdien under grænsen, kører pumpen højst 8 sekunder.
