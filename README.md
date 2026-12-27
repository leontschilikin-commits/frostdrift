<img src="icon.svg" width="120" alt="Frostdrift-Icon">

# Frostdrift

**[Jetzt im Browser spielen](https://leontschilikin-commits.github.io/frostdrift/)**

Eine 3D-Rallye für den Browser, gebaut mit [three.js](https://threejs.org). Du fährst zwei Runden gegen fünf Gegner, deren Können jede Runde wechselt.

## Strecken

- **Winterwald:** goldene Sonne, schnelle Bögen
- **Polarnacht:** Nordlichter, enge Kehren
- **Wüste:** Kakteen, Tafelberge, weite Schwünge

## Starten

Es gibt keinen Build-Schritt. Im Projektordner einen kleinen Webserver starten:

```bash
python3 -m http.server 8765
```

Dann http://localhost:8765 öffnen. Three.js und die Schrift werden aus dem Internet geladen.

## Steuerung

| Taste | Funktion |
|---|---|
| WASD oder Pfeile | fahren |
| Leertaste | driften |
| C | Kamera |
| R | zurück auf die Strecke |
| P | Pause |
| N | Neustart |

Auf Touch-Geräten gibt das Auto von selbst Gas, gelenkt wird mit Knöpfen auf dem Bildschirm.
