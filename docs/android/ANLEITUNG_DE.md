# YubNub auf dem Android-Handy: Anleitung

*Stand: Beta 0.0.2 · [English guide](GUIDE_EN.md)*

YubNub bringt einen klassischen Wii-Shooter als eigene App aufs Handy. Diese Anleitung führt dich vom ersten Klick bis ins Spiel. Vorwissen brauchst du nicht.

**Inhalt**

1. [Warum gibt es keine fertige App?](#1-warum-gibt-es-keine-fertige-app)
2. [Was du brauchst](#2-was-du-brauchst)
3. [Weg A: nur mit dem Handy bauen](#3-weg-a-nur-mit-dem-handy-bauen)
4. [Weg B: am Windows-PC bauen](#4-weg-b-am-windows-pc-bauen)
5. [Weg C: unter Linux oder macOS bauen](#5-weg-c-unter-linux-oder-macos-bauen)
6. [App installieren](#6-app-installieren)
7. [Spieldaten importieren und starten](#7-spieldaten-importieren-und-starten)
8. [Die Kommandobrücke](#8-die-kommandobrücke)
9. [Steuerung](#9-steuerung)
10. [Grafik, Ton und Leistung](#10-grafik-ton-und-leistung)
11. [Mods](#11-mods)
12. [Neue Versionen](#12-neue-versionen)
13. [Wenn etwas nicht klappt](#13-wenn-etwas-nicht-klappt)

## 1. Warum gibt es keine fertige App?

Eine fertige App würde den übersetzten Programmcode des Spiels enthalten, und der gehört nicht uns. Deshalb veröffentlichen wir nur unseren eigenen Quelltext. Die App baust du dir selbst, aus deinen eigenen Spieldaten.

Das klingt schwerer, als es ist: Du startest den Bau, wartest und bekommst eine Datei namens `app-release.apk`. Bitte gib sie nicht weiter.

## 2. Was du brauchst

| | |
|---|---|
| **Handy** | Android 8.0 oder neuer mit 64-Bit-ARM-Prozessor. Das trifft auf fast alle Geräte seit 2018 zu. |
| **Speicher** | etwa 6 GB frei |
| **Spieldaten** | dein eigenes, entpacktes Spiel in der Version **r2.91120a**: ein Ordner `DATA` mit `sys/main.dol` und `files/` |

Die Spieldaten sind hier nicht enthalten, und wir können dir auch nicht bei der Suche helfen. Ein Disc-Abbild (`.iso`, `.wbfs`, `.rvz`) reicht nicht aus, es muss entpackt sein.

**Welcher Weg passt zu dir?**

| | Weg A: Handy | Weg B: Windows | Weg C: Linux/macOS |
|---|---|---|---|
| Du brauchst | Browser und Google-Konto | PC mit etwa 25 GB freiem Platz | Rechner mit etwa 25 GB freiem Platz |
| Installieren musst du | nichts | mehrere Entwicklerprogramme | mehrere Entwicklerprogramme |
| Der Bau dauert | schätzungsweise 30 bis 60 Minuten | je nach PC etwa 5 bis 30 Minuten | je nach Rechner etwa 5 bis 30 Minuten |
| Du bekommst | die App | die App, das Spiel für Windows oder beides | die App |

## 3. Weg A: nur mit dem Handy bauen

Ein Google-Rechner übernimmt die Arbeit („Google Colab“, kostenlos). Von deinen Spieldaten wird nur die kleine Datei `main.dol` hochgeladen, und zwar in deine eigene Sitzung. Google löscht sie zusammen mit der Sitzung. Ein GitHub-Konto brauchst du nicht.

1. Öffne das [Notebook in Google Colab](https://colab.research.google.com/github/DerFeineOtter/YubNub-Releases/blob/main/build_android_colab.ipynb) und melde dich mit deinem Google-Konto an.
2. Tippe bei **Zelle 1** auf ▶. Google warnt, dass das Notebook nicht von Google stammt. Tippe auf **Trotzdem ausführen**.
3. Warte auf das ✅ und starte dann **Zelle 2**.
4. Starte **Zelle 3**, tippe auf **Dateien auswählen** und wähle die `main.dol` aus deinem Ordner `DATA/sys`. Das Notebook prüft, ob die Version passt.
5. Starte **Zelle 4** und danach **Zelle 5**. Die letzte dauert am längsten. Lass den Bildschirm an und den Tab im Vordergrund, sonst beendet Google die Sitzung.
6. Am Ende lädt der Browser zwei Dateien herunter. Fragt er, ob mehrere Downloads erlaubt sind, stimme zu:
   - `app-release.apk` ist die App.
   - `yubnub-signatur.keystore` ist deine Signatur. **Hebe sie auf.** Beim nächsten Bau wählst du sie in Zelle 3 zusammen mit der `main.dol` aus, dann lässt sich die neue App über die alte installieren.

> **Tipp:** Lege die `main.dol` in deinem Google Drive in einen Ordner `YubNub` und stelle in Zelle 3 „Google Drive“ ein. Dann musst du nichts hochladen, und App und Signatur landen ebenfalls dort.

Weiter mit [App installieren](#6-app-installieren).

## 4. Weg B: am Windows-PC bauen

### Programme installieren (nur einmal)

Drücke die Windows-Taste, tippe `powershell` und öffne **Windows PowerShell**. Kopiere diese Zeilen nacheinander hinein:

```powershell
winget install Kitware.CMake
winget install Ninja-build.Ninja
winget install LLVM.LLVM
winget install Microsoft.VisualStudio.2022.BuildTools --override "--passive --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
winget install EclipseAdoptium.Temurin.17.JDK
winget install Google.AndroidStudio
```

Für die reine Windows-Version kannst du die letzten beiden weglassen.

Starte danach **Android Studio** einmal und folge dem Assistenten. Öffne dann **More Actions › SDK Manager**, setze unten rechts den Haken bei **Show Package Details** und wähle genau diese Versionen aus:

| Reiter | Eintrag |
|---|---|
| SDK Platforms | Android SDK Platform 37.0 |
| SDK Tools | Android SDK Build-Tools **36.0.0** |
| SDK Tools | NDK **30.0.16248370** |
| SDK Tools | CMake **4.4.5** |

### Bauen

1. Lade von der [Release-Seite](https://github.com/DerFeineOtter/YubNub-Releases/releases) die Datei `YubNub-Builder-…-windows.zip`. Entpacke sie an einen kurzen Ort, zum Beispiel `C:\YubNub`.
2. Öffne darin den Ordner `tools\pc_builder`.
3. Ziehe deine `main.dol` auf die Datei **`build_yubnub.bat`**. Der Ordner `DATA` geht auch.
4. Gib `1` für die Android-App ein, `2` für Windows oder `3` für beides.

Das Skript prüft zuerst, ob alles da ist. Fehlt etwas, sagt es dir, was du installieren musst. Öffne nach dem Installieren ein neues Fenster und starte noch einmal.

Das Ergebnis liegt im Ordner `out`:

- **`out\android\app-release.apk`**: Kopiere die Datei aufs Handy, zum Beispiel per USB-Kabel in den Ordner `Download`.
- **`out\windows`**: Lege deinen Ordner `DATA` hinein und starte `setup_and_run.bat`.

<details>
<summary>Für Fortgeschrittene: Aufruf mit Optionen</summary>

```powershell
# Nur prüfen und anzeigen, was passieren würde
powershell -ExecutionPolicy Bypass -File tools\pc_builder\build_yubnub.ps1 -DryRun

# Ohne Rückfragen, mit höchstens vier gleichzeitigen Aufgaben (für PCs mit wenig Arbeitsspeicher)
powershell -ExecutionPolicy Bypass -File tools\pc_builder\build_yubnub.ps1 -DolPath "D:\Spiel\DATA\sys\main.dol" -Target android -Jobs 4
```

</details>

## 5. Weg C: unter Linux oder macOS bauen

Lade von der [Release-Seite](https://github.com/DerFeineOtter/YubNub-Releases/releases) die Datei `YubNub-Builder-…-linux-macos.tar.gz` und entpacke sie. Prüfe dann, was noch fehlt:

```bash
tools/pc_builder/build_yubnub.sh --dry-run
```

Zu jedem fehlenden Programm steht der passende Befehl dabei. Gebraucht werden CMake, Ninja, Clang, ein JDK ab Version 17 und das Android SDK mit denselben Versionen wie in [Weg B](#4-weg-b-am-windows-pc-bauen). Danach baust du:

```bash
tools/pc_builder/build_yubnub.sh --dol /pfad/zu/DATA/sys/main.dol
```

Die App liegt anschließend in `out/android/app-release.apk`. Mit `--jobs 4` begrenzt du, wie viele Dateien gleichzeitig übersetzt werden. `--target desktop` baut außerdem ein Programm für den Rechner selbst. Es hat unter Linux und macOS noch **kein Fenster** und dient nur Entwicklern zum Prüfen; spielbar sind die App und die Windows-Version.

## 6. App installieren

1. Tippe auf dem Handy auf `app-release.apk`, entweder in der Download-Meldung oder in deiner Datei-App.
2. Android meldet, dass aus dieser Quelle keine Apps installiert werden dürfen. Tippe auf **Einstellungen**, schalte **Aus dieser Quelle installieren** ein und gehe zurück.
3. Tippe auf **Installieren**.
4. Meldet sich **Google Play Protect**, kennt Google die App noch nicht. Das ist normal, denn du hast sie gerade erst gebaut. Mit **App scannen** wird sie zur Prüfung an Google geschickt. Ohne Prüfung geht es über **Weitere Details › Ohne Scan installieren**.

**War YubNub schon installiert?** Lehnt Android die neue App ab, stammt die alte von einer anderen Signatur. Deinstalliere sie einmal und installiere die neue. Der Ordner `YubNub` mit Spieldaten, Spielständen, Mods und Einstellungen bleibt dabei erhalten.

## 7. Spieldaten importieren und starten

1. Öffne **YubNub** und tippe auf **Zugriff erlauben**. Schalte YubNub in der Liste ein und gehe zurück. Die App legt jetzt den Ordner `YubNub` im internen Speicher an.
2. Tippe unter **Spieldaten importieren** auf **Ordner wählen** und wähle deinen Ordner `DATA`. Liegt das Spiel als `.zip` auf dem Handy, nimm **ZIP wählen**. Es sind gut 60.000 kleine Dateien, das dauert einige Minuten. Lass die App so lange offen.
3. Steht oben **Spieldaten bereit**, tippe auf **SPIELEN**. Auf dem Titelbild genügt ein Tipper.

Du kannst den Inhalt von `DATA` auch selbst kopieren, etwa per USB-Kabel. So muss es danach aussehen:

```text
Interner Speicher/
└── YubNub/
    └── game/
        ├── sys/      (main.dol, fst.bin und weitere)
        └── files/
```

> **Wichtig:** Kopiere immer den ganzen Ordner `sys` mit. Mit der Datei `fst.bin` darin erkennt die App, ob beim Kopieren Dateien verloren gegangen sind. Fehlende Dateien waren bisher die häufigste Ursache für Abstürze.

## 8. Die Kommandobrücke

Die App öffnet sich mit vier Bereichen:

| Bereich | Was du dort findest |
|---|---|
| **Brücke** | Status, **SPIELEN**, Grafikprofil, Import der Spieldaten, Spielstände sichern und wiederherstellen, Update-Prüfung |
| **Mods** | Mod-Dateien importieren, ein- und ausschalten, Reihenfolge ändern |
| **Einstellungen** | Grafik, Ton, Mods, Schlachten gegen Bots und die Korrekturen am Spiel |
| **Steuerung** | Bilder der Touch-Anordnungen, Fliegen, Gyro, Zoom, Vibration und Gamepad-Belegung |

Die Musik kommt aus deinen eigenen Spieldaten. Mit **♪** oben rechts schaltest du sie stumm.

**Spielstände sichern:** **Sichern** schreibt alle Spielstände in eine `.zip`-Datei deiner Wahl. **Wiederherstellen** ersetzt die jetzigen durch die aus der Datei; die bisherigen bleiben im Ordner `YubNub/saves_before_restore/` liegen.

## 9. Steuerung

Es gibt zwei Modi. Der Knopf oben am Rand zeigt den aktuellen an und wechselt zwischen ihnen:

- **MENU** für die Menüs: Tippen wählt aus, Ziehen bewegt den Zeiger.
- **AIM** zum Spielen: links laufen, rechts zielen.

| Im Modus AIM | |
|---|---|
| Linke Bildschirmhälfte | Laufen. Der Stick erscheint dort, wo dein Daumen aufsetzt. |
| Rechte Bildschirmhälfte | Zielen durch Ziehen. Die Figur dreht sich direkt mit, wie in aktuellen Shootern. |
| **FIRE** | Schießen. Lass den Daumen liegen und ziehe, um dabei weiterzuzielen. |
| **ADS** | Heranzoomen, solange du drückst |
| **HERO** | Heldenangebot öffnen, noch einmal drücken nimmt an |
| **SEAT** | Sitzplatz im Fahrzeug wechseln |
| **ITEM** | Granate, Gerät oder Machtfähigkeit wechseln |
| **SHOT** / **LOG** | Bildschirmfoto machen / Fehlerbericht teilen |

Drei Anordnungen stehen zur Wahl. Der Bereich **Steuerung** zeigt sie als Bild:

- **SHOOTER**: Standard, für zwei Daumen
- **CLAW**: für vier Finger, mit FIRE oben links
- **CLASSIC**: die Knöpfe der Wii-Fernbedienung

### Fliegen

Sobald du in einem Raumschiff sitzt, wechseln die Knöpfe von selbst:

| Im Raumschiff | |
|---|---|
| Linker Stick | hoch und runter: Tempo, links und rechts: rollen |
| Rechter Stick | Schiff drehen |
| **FIRE** (links und rechts) | Schießen |
| **LOCK** / **MISSILE** | Ziel erfassen / Rakete abfeuern |
| **EVADE** | Ausweichmanöver |
| **LAND** / **EJECT** | Landen / Aussteigen im Flug |

Unter **Steuerung › Fliegen** stellst du ein, ob die beiden Sticks für alle Fahrzeuge gelten oder gar nicht, wie empfindlich der rechte ist und ob Ziehen nach unten die Nase hebt.

### Anpassen mit CFG

Tippe im Spiel auf **CFG**. Auf der ersten Seite stellst du die Steuerung ein: Anordnung (`PRESET`), Empfindlichkeit (`SENS`), Größe und Deckkraft der Knöpfe und den Abstand zum Rand. Änderungen siehst du sofort. **SAVE** speichert sie, sonst sind sie nach dem Beenden weg. Oben rechts geht es weiter zu den Seiten `GRAPHICS` und `FLYING`.

**Ego-Perspektive:** Auf der Seite `GRAPHICS` wechselt `VIEW` zwischen `3RD PERSON` und `1ST PERSON`.

**Zielen durch Neigen (Gyro):** Stelle `GYRO` auf `ADS`, dann zielst du durch Neigen des Handys, solange du heranzoomst. `ALWAYS` gilt immer, `OFF` schaltet es ab.

### Gamepad

Bluetooth- und USB-Gamepads funktionieren sofort. Die Belegung entspricht aktuellen Shootern, und zwischen Menü und Kampf wechselt sie von selbst:

| Gamepad | Im Kampf |
|---|---|
| Linker / rechter Stick | Laufen / Zielen |
| RT / LT | Schießen / Zoomen und Ziel erfassen |
| A | Springen |
| B | Ducken; halten für die Ausweichrolle |
| X | Nachladen, benutzen, einsteigen |
| Y | Waffe wechseln |
| LB / RB | Granate oder zweite Fähigkeit / zweite Ausrüstung wechseln |
| L3 / R3 | Sprinten / Nahkampf |
| L3 halten, im Fahrzeug | Blick zurück |
| Steuerkreuz hoch | Befehl an Kämpfer in der Nähe: folgen, halten, frei |
| Back | Heldenangebot öffnen, noch einmal drücken nimmt an; halten wechselt den Sitzplatz |
| Start | Pause |

Wer lieber die alte Belegung nach den Wii-Knöpfen möchte, schaltet **Gamepad wie in aktuellen Shootern** in den Einstellungen aus. Dort wechselt **L3 + R3** zwischen MENU und AIM.

Bei Treffern und Explosionen vibriert das Gamepad, ohne Gamepad das Handy. Wie stark, stellst du unter **Steuerung › Vibration** ein.

## 10. Grafik, Ton und Leistung

### Mit einem Grafikprofil anfangen

| Profil | Für wen | Was es tut |
|---|---|---|
| **Leistung** | ältere und schwächere Handys, etwa ein Redmi Note 9 Pro | Auflösung des Originals, wenig Grafikspeicher |
| **Ausgewogen** | die meisten aktuellen Handys | doppelte Auflösung, die bei Bedarf von selbst sinkt |
| **Qualität** | starke Geräte | dreifache Auflösung, mehr Platz für HD-Texturen |

Bei weniger als etwa 7 GB Arbeitsspeicher wählt die App beim ersten Start von selbst **Leistung**.

### Einzelne Werte

| Einstellung | Im Spiel | Bedeutung |
|---|---|---|
| Interne Auflösung | `RESOLUTION` | `1x` ist das Original, höhere Werte sind schärfer und fordern den Grafikchip. |
| Dynamische Auflösung | – | Senkt die Auflösung, solange die Grafik nicht nachkommt, und hebt sie danach wieder an. |
| Bildrate begrenzen | – | `30` hält das Handy kühler und schont den Akku. Das Spiel läuft gleich schnell. Für Menüs, Karte und Pause gibt es eine eigene Grenze. |
| Bilder pro Sekunde anzeigen | `SHOW FPS` | Kleiner Zähler in einer Ecke. 60 ist perfekt, ab 30 spielt es sich gut. |
| Bildformat | `ASPECT *` | `4:3` wie im Original, `16:9` und `21:9` als echtes Breitbild, `Voll` für genau deinen Bildschirm oder automatisch |
| Sichtfeld | – | Wie viel du von der Umgebung siehst |
| Filmisches Licht | `LIGHTING` | Kräftigere Farben und tiefere Schatten. „Kino“ lässt zusätzlich helle Lichter leuchten und fordert den Grafikchip mehr. |
| Böden und Wände bei flachem Blick | – | Höhere Werte sind schärfer und kosten etwas Leistung. |
| Lautstärke | `VOLUME` | In der App auch einzeln für Effekte, Sprache und Musik |
| Tonpuffer | `LATENCY *` | Erhöhe den Wert, falls der Ton knackt. |
| VSync, Vertex-Upload, Threads | `VSYNC *`, `VERTEX *` | Lass alles so, außer jemand bittet dich um einen Test. |

Was du in der App änderst, gilt ab dem nächsten Start des Spiels. Im Spiel unter **CFG › GRAPHICS** wirkt alles ohne `*` sofort; **SAVE** speichert es.

### Schlachten

Unter **Einstellungen › Schlachten** bestimmst du, wie schwer die Bots es dir machen (**Leicht**, **Normal** oder **Schwer**), wie viele je Team kämpfen, wie lange eine Schlacht höchstens dauert und wie viele Punkte zum Sieg reichen. Weniger Bots sind auf schwachen Handys der einfachste Weg zu mehr Bildern pro Sekunde.

### Korrekturen am Spiel

Der Prototyp hat eigene Fehler, zum Beispiel ein Radar mit bunten Quadraten oder stumme Zwischensequenzen. YubNub behebt die bekannten. Unter **Einstellungen › Korrekturen am Spiel** schaltest du jede einzeln ab und siehst dann das Original.

Alle Einstellungen stehen auch in der Datei `YubNub/config.toml`. Löschst du sie, gelten wieder die Standardwerte.

## 11. Mods

Mods sind freiwillig, das Spiel läuft ohne sie. YubNub liest sie direkt aus ihrer `.zip`-Datei und lässt deine Spieldaten unverändert.

1. Öffne **Mods** und tippe auf **Mod-ZIP importieren**. Oder kopiere die Datei selbst nach `YubNub/mods/`.
2. Schalte die Mod ein. Kleine Schilder zeigen, was sie ändert: Texturen, Audio und Video, UI und Modelle.
3. Ändern zwei Mods dieselbe Datei, gewinnt die weiter oben. Mit ▲ und ▼ änderst du die Reihenfolge.
4. Starte das Spiel neu.

**HD-Texturen brauchen Speicher.** 4K-Pakete sind für starke Geräte gedacht und nie nötig. YubNub verkleinert die Bilder passend zum eingestellten Speicher, trotzdem kosten sie Ladezeit. Wird das Spiel instabil oder ruckelt es, schalte **HD-Texturen** aus oder stelle den Speicher dafür kleiner.

Wie Mods aufgebaut sind und wie du eigene machst, steht im [Modding-Guide](../modding/MODDING_GUIDE_DE.md).

## 12. Neue Versionen

Beim Öffnen fragt die App höchstens alle sechs Stunden nach, ob es eine neue Version gibt. Dann erscheint **Update verfügbar** mit allen Änderungen:

- **Release & Builder öffnen** zeigt die Projektseite im Browser. Dort startest du deinen Weg noch einmal.
- **Später** fragt beim nächsten Mal wieder.
- **Überspringen** meldet sich erst bei der übernächsten Version.

Die App lädt nichts herunter und installiert nichts. Mit **Nach Updates suchen** auf der Brücke kannst du auch selbst nachsehen.

## 13. Wenn etwas nicht klappt

| Problem | Lösung |
|---|---|
| Die App sagt, die `main.dol` passe nicht. | Die App läuft nur mit der Version, aus der sie gebaut wurde (r2.91120a). Nimm dieselbe `main.dol` wie beim Bauen. |
| Die App meldet fehlende Dateien oder einen abgebrochenen Import. | Importiere die Spieldaten noch einmal vollständig, mit dem ganzen Ordner `sys`. |
| Colab bricht mitten im Bau ab. | Starte Zelle 5 noch einmal, Fertiges bleibt erhalten. Ist die Sitzung ganz weg („Verbindung getrennt“), beginne wieder bei Zelle 1. |
| Colab kann das Builder-Paket nicht laden. | Prüfe, ob die [Release-Seite](https://github.com/DerFeineOtter/YubNub-Releases/releases) in deinem Browser erreichbar ist. |
| Das Bild ruckelt. | Wähle das Profil **Leistung**, schalte HD-Texturen aus und schließe andere Apps. Stelle weniger Bots je Team ein. Hilft das nicht, begrenze die Bildrate auf 30: Das wirkt ruhiger als ein ständiger Wechsel. |
| Das Handy wird heiß. | Begrenze die Bildrate auf 30. |
| Der Ton knackt. | Erhöhe den Tonpuffer auf 80 oder 120 ms. |
| Die Bots sind zu stark. | Stelle sie unter **Einstellungen › Schlachten** auf **Leicht**. |
| Eine Mod hat keine Wirkung. | Starte das Spiel neu und sieh dir ihre Schilder an. Steht dort „Nur Quelldateien“, kann das Spiel sie nicht lesen. |
| Das Spiel pausiert von selbst. | Nach fünf Minuten ohne Eingabe schaltet sich die virtuelle Fernbedienung ab. Drücke einen beliebigen Knopf. |
| Wie beende ich das Spiel? | Wische die App aus der Übersicht der zuletzt benutzten Apps. |
| Das Spiel stürzt ab oder zeigt Fehler. | Mache im Spiel mit **SHOT** ein Foto und tippe auf **LOG**. Nach einem Absturz bietet die App beim nächsten Start **Letzten Crash-Report teilen** an. Ein Foto der Fehlermeldung allein reicht meist nicht, bitte schicke die ZIP-Datei. |

Ein Bericht enthält Protokoll, Bildschirmfotos und Angaben zum Gerät, aber keine Spieldaten und keine Spielstände.

---

YubNub ist ein inoffizielles, nichtkommerzielles Fanprojekt ohne Verbindung zu den Rechteinhabern des Spiels. Es enthält keine Spieldaten und keine Mods und verweist auch nicht auf solche.
