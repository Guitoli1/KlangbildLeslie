# Klangbild Leslie

Rotierender Lautsprecher im Klangbild-Vintage-Look – AU, VST3 und Standalone für macOS (Logic Pro).

Eine Frequenzweiche (800 Hz) teilt das Signal in Hochtonhorn und Basstrommel. Beide drehen sich getrennt,
mit eigener Trägheit: Das Horn ist nach etwa einer Sekunde auf Tempo, die schwere Trommel braucht mehrere
Sekunden – genau das typische „Hochlaufen“ beim Umschalten. Jeder Rotor erzeugt Doppler (Tonhöhe),
Lautstärke- und Klangfarbenschwankung je nach Ausrichtung; zwei Mikrofone links und rechts nehmen auf.
Davor sitzt ein Röhrenverstärker. Im Fenster sieht man Horn und Trommel von oben rotieren.

## Regler

| Regler | Aufgabe |
|---|---|
| **Geschwindigkeit** | Stopp · Langsam (Chorale) · Schnell (Tremolo) – per Automation umschalten |
| **Röhre** | Verstärker-Sättigung, vom sauberen Ton bis zum Orgel-Knurren |
| **Hochlaufen** | Wie träge die Rotoren beschleunigen und abbremsen |
| **Horn / Trommel** | Balance zwischen Höhen- und Tiefenrotor |
| **Mikrofon-Breite** | Abstand der beiden Mikrofone – von mono bis weit |
| **Langsam / Schnell** | Drehzahl der beiden Stufen (0,3–1,5 Hz bzw. 4–8 Hz) |
| **Mischung** | Anteil des Leslie-Klangs (100 % = nur Kabinett) |

## Presets

Standard · Orgel – Gospel · Orgel – Ballade langsam · Orgel – Rock-Knurren · Gitarre – Vibe-Kabinett ·
Gitarre – schnell wirbelnd · E-Piano – Soul · Gesang – Effekt · Stopp – stehender Rotor

Alle Presets sind auf etwa gleiche Lautstärke eingepegelt.

## Installation

Über den [Klangbild Installer](https://github.com/Guitoli1/KlangbildInstaller):

```
curl -fsSL https://raw.githubusercontent.com/Guitoli1/KlangbildInstaller/main/install.sh | bash
```

## Build

JUCE 8 / CMake. GitHub Actions baut auf macOS 15 ein Universal Binary (arm64 + x86_64), signiert ad-hoc und prüft mit `auval`.
