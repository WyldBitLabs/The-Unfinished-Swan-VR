# The Unfinished Swan VR

Kostenlose, inoffizielle OpenXR-Mod für [The Unfinished Swan auf Steam](https://store.steampowered.com/app/1206430/The_Unfinished_Swan/) · **Öffentliche Beta v0.2.4** · [English](README.md)

**[SwanVR-0.2.4.zip herunterladen](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.4/SwanVR-0.2.4.zip)** · [Versionshinweise](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/tag/v0.2.4) · [Steuerung](#steuerung) · [Problem melden](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/issues)

Wirf mit der rechten Hand Farbe an die Wand und schau dich dabei frei im Raum um. Die Mod berechnet für jedes Auge ein eigenes Bild und erfasst Kopfdrehungen und Bewegungen im Raum. Buch und Filme erscheinen auf einer virtuellen Leinwand, Ballonhinweise knapp unter der Blickmitte.

| Farbe am Wachturm | Am Kanal | VR-Einstellungen |
|:---:|:---:|:---:|
| [![Schwarze Farbe macht Kronleuchter und Geländer sichtbar](tower.png)](tower.png) | [![Kanal und Weg zum Tor](canals.png)](canals.png) | [![Gehtempo und Griffbelegung](settings.png)](settings.png) |

*Aufnahmen aus dem Spiel mit simuliertem Tracking. Die ersten beiden Bilder zeigen jeweils ein Auge aus den Entwicklungsständen 0.2.2 und 0.2.3. Das Menü stammt aus 0.2.4.*

## Installation

Du brauchst die Windows-Version auf Steam (x64), eine aktive OpenXR-Laufzeit am PC und zwei Controller mit dem Oculus-Touch-Eingabeprofil. Die Mod ist für **Steam-Build 5622411**, `TUS.exe` 1.0.0.1 und Direct3D 11 ausgelegt.

1. Spiel schließen. In Steam mit der rechten Maustaste auf **The Unfinished Swan → Verwalten → Lokale Dateien durchsuchen** klicken.
2. Unter **Assets** die Datei **[SwanVR-0.2.4.zip](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.4/SwanVR-0.2.4.zip)** herunterladen. Die automatischen Quellcodearchive von GitHub enthalten nur die Anleitungen und Bilder.
3. Das ZIP so entpacken, dass `dinput8.dll` und der Ordner `SwanVR` direkt neben `TUS.exe` liegen. Der OpenXR-Loader ist enthalten. Falls eine andere Mod bereits eine `dinput8.dll` verwendet, vor dem Überschreiben abbrechen. Beim Aktualisieren von SwanVR die eigene `SwanVR/SwanVR.ini` behalten.
4. Headset und Controller verbinden, dann in Steam auf **Spielen** klicken. Startoptionen sind nicht nötig. Falls die Brille erst später verbunden wird, das Spielfenster aktivieren und **F9** drücken.
5. Geradeaus schauen und beide Sticktasten gleichzeitig drücken. Im Buch mit **A** bestätigen. Der erste Raum ist fast ganz weiß. Auf eine Wand zielen und den rechten Abzug drücken.

## Steuerung

| Touch-Controller | Funktion |
|---|---|
| Linker Stick | In Blickrichtung gehen oder im Menü navigieren |
| Rechter Stick nach links / rechts | Schrittweise drehen, anfangs um 30°. Zwischen Drehungen loslassen |
| Rechter Abzug | Mit rechts zielen und pro Druck einmal werfen |
| Linker Griff halten | Schnellgehen. Loslassen wechselt zum Gehtempo zurück |
| Rechter Griff | Pause oder weiterspielen |
| A / B | Springen oder bestätigen / zurück |
| Y links | VR-Einstellungen öffnen. Im aktiven Spielfenster geht auch F8 |
| Beide Sticktasten gleichzeitig | Ansicht neu zentrieren |

## VR-Einstellungen

**Y** öffnet das Menü. Die Spielzeit läuft weiter. Mit dem linken Stick hoch oder runter eine Zeile auswählen und links oder rechts den Wert ändern. **A** speichert, **B** verwirft die Änderung. Vor dem Weiterspielen die Eingaben kurz lösen.

- **Gehtempo und Schnellgehen** sind getrennt einstellbar. Vom ersten Eintrag dreimal nach oben zum Gehtempo gehen. Auf ebenem Boden sind bei vollem Stickausschlag 1,6 und 3,2 m/s voreingestellt. Längeres Halten des Sticks beschleunigt nicht mehr automatisch. Unter **Griffe** lassen sich Schnellgehen und Pause tauschen.
- **Spielwelt pro Auge** startet mit 2160 × 2160 Pixeln. Bei Ruckeln eine Stufe niedriger wählen. Unter **Buch und Filme** festlegen, ob die Leinwand dem Blick folgt oder im Raum bleibt. Ihre Breite ist separat einstellbar.
- **Drehschritt** ändert den Winkel. **Zielpunkt** schaltet die Zielhilfe um. Für einen Handwurf unter **Werfen** die Option **Beim Loslassen** wählen, den Abzug halten und während der Wurfbewegung lösen. Den Controller festhalten und die Handschlaufe verwenden.

## Spieltipps und Grenzen der Beta

- Mittig vor die Sprossen stellen und den linken Stick nach vorne halten. Falls ein Holm im Weg ist, kurz zurückgehen und neu ausrichten. Am Kanalausgang in Kapitel 2 hilft an der oberen Kante eine kleine Bewegung nach links.
- Wenn ein enger Gang seitlich versetzt wirkt, in der normalen Spielhaltung neu zentrieren. Die Mod begrenzt den waagerechten Abstand zwischen Kopf und Figur auf 38 cm und verkürzt ihn an erkannten Hindernissen. An sehr nahen Flächen kann die Sicht noch durch die Wand reichen.
- Die jüngsten Änderungen an Gehen und Klettern wurden im Steam-Spiel mit simulierten OpenXR-Posen und Eingaben geprüft. Ein kompletter Durchlauf in der Brille steht aus. Bei Problemen bitte Kapitel, Headset, Laufzeit und Schritte zum Nachstellen angeben. Persönliche Informationen vor dem Teilen aus Protokollauszügen entfernen.

## Zurück zum Monitor

Bei geschlossenem Spiel in `SwanVR/SwanVR.ini` unter `[VR]` den Wert `Enabled=0` setzen. Zum Entfernen nur die mitgelieferte `dinput8.dll` und den Ordner `SwanVR` aus dem Spielverzeichnis nehmen. Die eigene INI bei Bedarf behalten.

Das Projekt ist unabhängig von Entwickler und Publisher. Das Spiel wird vorausgesetzt und ist nicht enthalten. Das Paket enthält den Khronos OpenXR-Loader 1.0.10.2 und die zugehörige Lizenz in `SwanVR/LICENSE-OpenXR.txt`.
