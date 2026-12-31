# The Unfinished Swan VR

Kostenlose, inoffizielle OpenXR-Mod für [The Unfinished Swan auf Steam](https://store.steampowered.com/app/1206430/The_Unfinished_Swan/) · **v0.2.9** · [English](README.md)

**[SwanVR-0.2.9.zip herunterladen](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.9/SwanVR-0.2.9.zip)** · [Versionshinweise](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/tag/v0.2.9) · [Touch-Steuerung](#touch-steuerung) · [Problem melden](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/issues)

Ich habe alle vier Kapitel in VR durchgespielt.

## Features

- **Die Welt in Stereo-3D erkunden.** Schau dich im Turm um oder beuge dich über den Kanal. Die Ansicht folgt deinen Kopfbewegungen. Die Auflösung pro Auge lässt sich unabhängig vom Monitor einstellen.
- **Farbe mit der rechten Hand werfen.** Ziele unabhängig von deiner Blickrichtung. Wirf pro Druck auf den Abzug einen Farbball oder wähle **Beim Loslassen** für einen Wurf mit Handbewegung. Der Zielpunkt lässt sich ausblenden.
- **Den Schlauch in Kapitel 2 bedienen.** Mit **X** die Düse aufnehmen, mit der rechten Hand zielen und den **rechten Abzug** halten, um die Ranken zu bewässern.
- **Dein eigenes Tempo wählen.** Stelle Gehtempo und Schnellgehen getrennt ein, tausche die Griffe für Schnellgehen und Pause und wähle den Drehschritt zwischen 10° und 90°.
- **Das Buch in VR lesen.** Die Leinwand für Buch und Filme lässt sich in der Breite anpassen. Sie folgt deinem Blick oder bleibt fest im Raum. Ballonhinweise erscheinen für beide Augen auf einer gemeinsamen Fläche.
- **Direkt in der Brille einstellen.** Mit **Y** erreichst du alle neun Optionen. Mit **A** speicherst du sie auch für den nächsten Start.

## Updates

- **v0.2.9** · Beim Bauen ist die erste Ecke auch ohne Zielpunkt schon vor dem Schuss sichtbar.
- **v0.2.8** · Teleskope zoomen automatisch, der Plattformbau folgt der Hand und Spiegel berücksichtigen die Kopfneigung.

- **v0.2.7** · Ranken bleiben beim Kopfdrehen in beiden Augen sichtbar. Die Sprungweite ist unabhängig vom Gehtempo.
- **v0.2.6** · Der Schlauch in Kapitel 2 folgt der rechten Hand und spritzt, solange du den Abzug hältst.
- **v0.2.5** · Bei deutscher Spielsprache erscheint das VR-Menü auf Deutsch, sonst auf Englisch.
- **v0.2.4** · Längeres Halten des Sticks beschleunigt die Figur nicht mehr automatisch. Ein Griff schaltet auf Schnellgehen. Auf Leitern bleibt die Kletterrichtung beim Umsehen stabil. An erkannten Wänden begrenzt die Kamera die seitliche Bewegung.
- **v0.2.3** · „Fortfahren“ reagiert wieder und die Kopfbewegung bleibt gleichmäßiger, wenn das PC-Fenster den Fokus verliert und die VR-Eingabe aktiv bleibt.
- **v0.2.2** · Der Absturz durch Farbkleckse am Tor des Wachturms wurde behoben. Die Korrektur greift überall, wo das Spiel denselben Farbrenderer verwendet.
- **v0.2.1** · Text und Hintergrund der Ballonhinweise sind für beide Augen aufeinander abgestimmt und dadurch besser lesbar.
- **v0.2.0** · Das VR-Menü, die einstellbare Auflösung pro Auge und zwei Leinwandmodi für Buch und Filme kamen hinzu.

| Farbe am Wachturm | Am Kanal | VR-Einstellungen |
|:---:|:---:|:---:|
| [![Schwarze Farbe macht Kronleuchter und Geländer sichtbar](tower.png)](tower.png) | [![Kanal und Weg zum Tor](canals.png)](canals.png) | [![Gehtempo und Griffbelegung](settings.de.png)](settings.de.png) |

## Installation

Du brauchst die Windows-Version auf Steam (x64), eine aktive OpenXR-Laufzeit am PC und zwei Controller mit dem Oculus-Touch-Eingabeprofil. Die Mod ist für **Steam-Build 5622411**, `TUS.exe` 1.0.0.1 und Direct3D 11 ausgelegt.

1. Spiel schließen. In Steam mit der rechten Maustaste auf **The Unfinished Swan → Verwalten → Lokale Dateien durchsuchen** klicken.
2. Unter **Assets** die Datei **[SwanVR-0.2.9.zip](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.9/SwanVR-0.2.9.zip)** herunterladen. Die automatischen Quellcodearchive von GitHub enthalten nur die Anleitungen und Bilder.
3. Das ZIP so entpacken, dass `dinput8.dll` und der Ordner `SwanVR` direkt neben `TUS.exe` liegen. Der OpenXR-Loader ist enthalten. Falls eine andere Mod bereits eine `dinput8.dll` verwendet, vor dem Überschreiben abbrechen. Beim Aktualisieren von SwanVR die eigene `SwanVR/SwanVR.ini` behalten.
4. Headset und Controller verbinden, dann in Steam auf **Spielen** klicken. Startoptionen sind nicht nötig. Falls die Brille erst später verbunden wird, das Spielfenster aktivieren und **F9** drücken.
5. Geradeaus schauen und beide Sticktasten gleichzeitig drücken. Im Buch mit **A** bestätigen. Der erste Raum ist fast ganz weiß. Auf eine Wand zielen und den rechten Abzug drücken.

## Touch-Steuerung

| Touch-Controller | Funktion |
|---|---|
| Linker Stick | In Blickrichtung gehen oder im Menü navigieren |
| Rechter Stick nach links / rechts | Schrittweise drehen, anfangs um 30°. Zwischen Drehungen loslassen |
| Rechter Abzug | Pro Druck einmal werfen. Beim Schlauch zum Spritzen halten, zum Stoppen loslassen |
| X links | Schlauch aufnehmen oder zurücklegen, Teleskop benutzen oder verlassen |
| Rechter Stick nach oben / unten | Automatischen Zoom im Teleskop übernehmen. Loslassen hält die Vergrößerung |
| Linken Griff halten | Schnellgehen. Loslassen wechselt zum Gehtempo zurück |
| Rechter Griff | Pause oder weiterspielen |
| A / B | Springen oder bestätigen / zurück |
| Y links | VR-Einstellungen öffnen. Im aktiven Spielfenster geht auch F8 |
| Beide Sticktasten gleichzeitig | Ansicht neu zentrieren |

**Plattformen in Kapitel 3** · Ziele mit der rechten Hand auf eine blaue Baufläche. Die grüne **1** folgt deiner Hand. Drücke den rechten Abzug, um sie zu setzen. Bewege die **2** zur gegenüberliegenden Ecke auf derselben Fläche und drücke erneut. Ziele seitlich auf die rosa Vorschau und lege mit dem dritten Druck die Tiefe fest. Das gilt auch im Modus **Beim Loslassen**.

## VR-Einstellungen

**Y** öffnet das Menü. Die Spielzeit läuft weiter. Am linken Stick wählst du mit ↑ ↓ die Zeile und änderst mit ← → den Wert. **A** speichert, **B** verwirft die Änderungen.

**Gehtempo** und **Schnellgehen** sind auf 1,6 und 3,2 m/s voreingestellt. **Griffe** tauscht die Belegung für Schnellgehen und Pause. Für einen Handwurf wähle unter **Werfen** die Option **Beim Loslassen** und löse den Abzug während der Wurfbewegung. Halte den Controller fest.

## Zurück zum Monitor

Bei geschlossenem Spiel in `SwanVR/SwanVR.ini` unter `[VR]` den Wert `Enabled=0` setzen. Zum Entfernen nur die mitgelieferte `dinput8.dll` und den Ordner `SwanVR` aus dem Spielverzeichnis nehmen. Die eigene INI bei Bedarf behalten.

Das Projekt ist unabhängig von Entwickler und Publisher. Das Spiel wird vorausgesetzt und ist nicht enthalten. Das Paket enthält den Khronos OpenXR-Loader 1.0.10.2 und die zugehörige Lizenz in `SwanVR/LICENSE-OpenXR.txt`.
