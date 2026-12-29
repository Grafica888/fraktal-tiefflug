# Fraktal-Tiefflug

Ein düsteres Tauchspiel in ein endloses 3D-Fraktal. Läuft direkt im Browser, ohne Installation.

![Glutkern](bilder/glutkern.jpg)

| Wespennest | Kristallschacht |
|---|---|
| ![Wespennest](bilder/wespennest.jpg) | ![Kristallschacht](bilder/kristallschacht.jpg) |
| **Beinhaus** | **Dornenwald** |
| ![Beinhaus](bilder/beinhaus.jpg) | ![Dornenwald](bilder/dornenwald.jpg) |

## Starten

**[Direkt im Browser spielen](https://grafica888.github.io/fraktal-tiefflug/)**

Oder `index.html` herunterladen und im Browser öffnen. Nötig ist WebGL 2 mit eingeschalteter Hardwarebeschleunigung.

## Ziel

Tauche so tief wie möglich. Unten wird es dunkel, und die Taschenlampe verliert Strom. Nur leuchtende Kerne laden sie wieder auf. Im freien Flug gibt es kein Akku-Limit, dafür einen Autopiloten.

## Steuerung

| Eingabe | Wirkung |
|---|---|
| Maus, Pfeiltasten, Gamepad, Wischen | umsehen und lenken |
| W oder Leertaste | schneller (kostet Strom) |
| S oder X | rückwärts |
| A / D | seitwärts |
| Q / E | rollen |
| L | Lampe |
| G | Grafik: Schnell, Raytracing, Ultra |
| I, Plus, Minus | Maus umkehren, Empfindlichkeit |
| M | Ton |
| P oder Esc | Pause |
| H | Anzeige ausblenden |
| F, R | Autopilot, neue Welt (nur freier Flug) |

Der Sog kann Schwindel auslösen. Mit P hält das Bild sofort an.

## Wie es funktioniert

- **Die Welten sind Formeln, keine 3D-Modelle.** Jede Ebene faltet, dreht und vergrößert den Raum. Fünf Regelsätze lösen sich mit der Tiefe ab.
- **Endlose Tiefe.** Die Kamera rechnet immer in den Koordinaten ihrer aktuellen Ebene. So bleiben die Zahlen klein, egal wie tief man ist.
- **Raytracing.** Das Bild entsteht per Raymarching im Shader, mit indirektem Licht, Spiegelungen und weichen Schatten. Mehrere Bilder werden zusammengerechnet, um das Rauschen zu senken.

Alles steckt in einer einzigen Datei ohne Abhängigkeiten.

Code mit Claude (Anthropic) entwickelt.

## Lizenz

[MIT](LICENSE), © 2026 Nils Russau
