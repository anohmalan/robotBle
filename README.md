# Robot BLE

Projet de robot connecté en Bluetooth Low Energy (BLE) avec un sketch Arduino et un outil Python de télémétrie.

- Contrôle BLE
- Télémétrie en temps réel
- Actions configurables

## Démarrer un projet

- Ouvrir `robotBle.ino` dans l’IDE Arduino
- Téléverser sur la carte
- Lancer `gui_ble_telemetry.py`

## Structure du projet

```bash
robotBle/
├── robotBle.ino
├── gui_ble_telemetry.py
└── actions.json
```

## Bien démarrer

- Installer les librairies Python nécessaires.
- Installer les librairies Arduino requises par le sketch.
- Mettre à jour `actions.json` selon le besoin.

## Installation des librairies

### Python

- `pygame`
- `bleak`

### Arduino

- `Adafruit seesaw`
- `MeAuriga` (Makeblock)
- `ArduinoJson`
- `Wire` (incluse avec l’IDE Arduino)
