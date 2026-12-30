# The Unfinished Swan VR

Kostenlose, inoffizielle OpenXR-Mod für [The Unfinished Swan auf Steam](https://store.steampowered.com/app/1206430/The_Unfinished_Swan/) · **Beta v0.2.7** · [English](README.md)

**[SwanVR-0.2.7.zip herunterladen](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.7/SwanVR-0.2.7.zip)** · [Versionshinweise](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/tag/v0.2.7) · [Touch-Steuerung](#touch-steuerung) · [Problem melden](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/issues)

## Features

- **Die Welt in Stereo-3D erkunden.** Schau dich im Turm um oder beuge dich über den Kanal. Die Ansicht folgt deinen Kopfbewegungen. Die Auflösung pro Auge lässt sich unabhängig vom Monitor einstellen.
- **Farbe mit der rechten Hand werfen.** Ziele unabhängig von deiner Blickrichtung. Wirf pro Druck auf den Abzug einen Farbball oder wähle **Beim Loslassen** für einen Wurf mit Handbewegung. Der Zielpunkt lässt sich ausblenden.
- **Den Schlauch in Kapitel 2 bedienen.** Mit **X** die Düse aufnehmen, mit der rechten Hand zielen und den **rechten Abzug** halten, um die Ranken zu bewässern.
- **Dein eigenes Tempo wählen.** Stelle Gehtempo und Schnellgehen getrennt ein, tausche die Griffe für Schnellgehen und Pause und wähle den Drehschritt zwischen 10° und 90°.
- **Das Buch in VR lesen.** Die Leinwand für Buch und Filme lässt sich in der Breite anpassen. Sie folgt deinem Blick oder bleibt fest im Raum. Ballonhinweise erscheinen für beide Augen auf einer gemeinsamen Fläche.
- **Direkt in der Brille einstellen.** Mit **Y** erreichst du alle neun Optionen. Mit **A** speicherst du sie auch für den nächsten Start.

## Updates

**v0.2.7 · Ranken in beiden Augen und volle Sprungweite**

- Kahle Ranken und Blätter verwenden jetzt eine gemeinsame Sichtbarkeitsprüfung für beide Augen. Das behebt den Fehler, bei dem ganze Gruppen nur in einem Auge sichtbar waren oder beim Kopfdrehen verschwanden.
- Das Gehtempo begrenzt die Sprungweite nicht mehr. Schau von der Rankenwand zum Ziel, drücke **A** und halte den **linken Stick ganz nach vorne**. Nach der Landung gilt wieder das eingestellte Gehtempo. Der Schnellgehgriff ist für den Sprung optional.

**v0.2.6 · Schlauch in Kapitel 2 (in v0.2.7 enthalten)**

Die Düse folgt der rechten Hand und spritzt in die Richtung, in die du zielst. Halte den Abzug für einen durchgehenden Wasserstrahl, auch im Modus **Beim Loslassen**. Bei Trackingverlust stoppt das Wasser und die Düse verschwindet. Sobald die Hand wieder erkannt wird, den Abzug lösen und erneut drücken.

**v0.2.5 · Die VR-Einstellungen folgen der Spielsprache**

Bei deutscher Spielsprache erscheint das Menü auf Deutsch, bei allen anderen Sprachen auf Englisch. Bei automatischer Auswahl gilt die Steam-Sprache des Spiels. Die Umstellung umfasst alle Bezeichnungen, Werte, Tastenhinweise, Fehlermeldungen und Dezimaltrennzeichen.

**Bereits enthaltene Updates und Fehlerbehebungen**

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
2. Unter **Assets** die Datei **[SwanVR-0.2.7.zip](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.7/SwanVR-0.2.7.zip)** herunterladen. Die automatischen Quellcodearchive von GitHub enthalten nur die Anleitungen und Bilder.
3. Das ZIP so entpacken, dass `dinput8.dll` und der Ordner `SwanVR` direkt neben `TUS.exe` liegen. Der OpenXR-Loader ist enthalten. Falls eine andere Mod bereits eine `dinput8.dll` verwendet, vor dem Überschreiben abbrechen. Beim Aktualisieren von SwanVR die eigene `SwanVR/SwanVR.ini` behalten.
4. Headset und Controller verbinden, dann in Steam auf **Spielen** klicken. Startoptionen sind nicht nötig. Falls die Brille erst später verbunden wird, das Spielfenster aktivieren und **F9** drücken.
5. Geradeaus schauen und beide Sticktasten gleichzeitig drücken. Im Buch mit **A** bestätigen. Der erste Raum ist fast ganz weiß. Auf eine Wand zielen und den rechten Abzug drücken.

## Touch-Steuerung

| Touch-Controller | Funktion |
|---|---|
| Linker Stick | In Blickrichtung gehen oder im Menü navigieren |
| Rechter Stick nach links / rechts | Schrittweise drehen, anfangs um 30°. Zwischen Drehungen loslassen |
| Rechter Abzug | Pro Druck einmal werfen. Beim Schlauch zum Spritzen halten, zum Stoppen loslassen |
| X links | Düse an der Trommel aufnehmen oder zurücklegen |
| Linken Griff halten | Schnellgehen. Loslassen wechselt zum Gehtempo zurück |
| Rechter Griff | Pause oder weiterspielen |
| A / B | Springen oder bestätigen / zurück |
| Y links | VR-Einstellungen öffnen. Im aktiven Spielfenster geht auch F8 |
| Beide Sticktasten gleichzeitig | Ansicht neu zentrieren |

## VR-Einstellungen

**Y** öffnet das Menü. Die Spielzeit läuft weiter. Am linken Stick wählst du mit ↑ ↓ die Zeile und änderst mit ← → den Wert. **A** speichert, **B** verwirft die Änderungen.

**Gehtempo** und **Schnellgehen** sind auf 1,6 und 3,2 m/s voreingestellt. **Griffe** tauscht die Belegung für Schnellgehen und Pause. Für einen Handwurf wähle unter **Werfen** die Option **Beim Loslassen** und löse den Abzug während der Wurfbewegung. Halte den Controller fest.

## Zurück zum Monitor

Bei geschlossenem Spiel in `SwanVR/SwanVR.ini` unter `[VR]` den Wert `Enabled=0` setzen. Zum Entfernen nur die mitgelieferte `dinput8.dll` und den Ordner `SwanVR` aus dem Spielverzeichnis nehmen. Die eigene INI bei Bedarf behalten.

Das Projekt ist unabhängig von Entwickler und Publisher. Das Spiel wird vorausgesetzt und ist nicht enthalten. Das Paket enthält den Khronos OpenXR-Loader 1.0.10.2 und die zugehörige Lizenz in `SwanVR/LICENSE-OpenXR.txt`.
