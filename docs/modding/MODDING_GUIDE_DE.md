# Mods für YubNub benutzen und selbst machen

*Stand: Beta 0.0.1 · [English guide](MODDING_GUIDE_EN.md)*

YubNub lädt Mods direkt aus ihrer `.zip`-Datei. Die Spieldaten in `DATA/` oder `YubNub/game/` bleiben dabei unverändert: Schaltest du eine Mod aus, ist das Spiel wieder wie vorher. Ohne Mods verhält sich YubNub genau so, als gäbe es das System nicht.

**Inhalt**

1. [Mods einspielen](#1-mods-einspielen)
2. [Was eine Mod ändern kann](#2-was-eine-mod-ändern-kann)
3. [Speicher und Leistung](#3-speicher-und-leistung)
4. [Eigene Texturen machen](#4-eigene-texturen-machen)
5. [Töne, Videos und Oberfläche ersetzen](#5-töne-videos-und-oberfläche-ersetzen)
6. [Als ZIP packen](#6-als-zip-packen)
7. [Fehlersuche](#7-fehlersuche)
8. [Recht und Weitergabe](#8-recht-und-weitergabe)

## 1. Mods einspielen

**Am Handy:** In der App **Mods › Mod-ZIP importieren** wählen, oder die Datei nach `YubNub/mods/` kopieren.

**Am PC:** Die `.zip`-Datei in den Ordner `mods` neben `swbf3_runner.exe` legen. Ein entpackter Ordner geht auch.

Jede `.zip`-Datei und jeder Ordner direkt in `mods` ist **eine** Mod. Sie darf alles auf einmal enthalten: Texturen, Töne und Oberfläche.

Die Reihenfolge steht in `mods/mods.toml`. Die App schreibt die Datei selbst, am PC kannst du sie von Hand bearbeiten:

```toml
[[mod]]
name = "Meine Texturen.zip"
enabled = true

[[mod]]
name = "Andere Musik"
enabled = false
```

**Wer weiter oben steht, gewinnt**, wenn zwei Mods dieselbe Datei ändern. Neue Mods kommen ans Ende und sind eingeschaltet. Änderungen gelten ab dem nächsten Start des Spiels.

## 2. Was eine Mod ändern kann

| Art | Dateien | Hinweis |
|---|---|---|
| **Texturen** | `tex1_….png`, `.dds`, `.tga` | In jedem Ordner innerhalb der Mod; nur der Dateiname zählt |
| **Töne** | `.dsp` | Format der Konsole: ein Kanal, ADPCM |
| **Videos** | `.thp` | Format der Konsole |
| **Oberfläche und Modelle** | `.war` und andere fertige Dateien der Disc | Müssen für das Spiel übersetzt sein |

**Ohne Wirkung bleiben:**

- `.res`-Dateien. Das sind Quelldateien der Entwickler. Das Spiel liest nur die daraus übersetzte Form. Die App zeigt bei solchen Mods „Nur Quelldateien“.
- Veränderte Programme (`.dol`). YubNub führt nur den Code aus, aus dem es gebaut wurde.
- Archive in der Archivdatei. Entpacke sie vorher.

## 3. Speicher und Leistung

HD- und 4K-Texturen sind immer freiwillig. Sie liegen zusätzlich zu den Texturen des Spiels im Grafikspeicher:

| Speicher für HD-Texturen | Größte Bildkante | Gedacht für |
|---|---|---|
| bis 128 MB | 512 Pixel | schwächere Handys |
| bis 384 MB | 1024 Pixel | aktuelle Handys (Standard: 256 MB) |
| bis 1024 MB | 2048 Pixel | starke Handys, PCs (Standard am PC) |
| darüber | 4096 Pixel | PCs mit viel Grafikspeicher |

Größere Bilder verkleinert YubNub beim Laden, der Speicher wird also nie überschritten. Wird er knapp, verlässt ihn zuerst, was am längsten nicht zu sehen war. Die Bilder werden nebenher gelesen: Bis eines fertig ist, siehst du kurz die Textur des Spiels.

In `config.toml`:

```toml
[mods]
enabled = true                    # false: ohne jede Mod spielen

[display]
custom_textures = true            # false: nur Töne, Videos und Oberfläche aus Mods
custom_texture_budget_mb = 256
```

## 4. Eigene Texturen machen

### Vorlagen aus deinem eigenen Spiel holen

1. Schalte **Einstellungen › Texturen exportieren** ein. Am PC: `dump_textures = true` unter `[display]`.
2. Spiele die Stelle, deren Texturen du ändern möchtest. Jede Textur wird einmal als `.png` nach `YubNub/texture_dump/` geschrieben (am PC: `texture_dump`).
3. Schalte den Export wieder aus. Er kostet Leistung und Platz.

### Was der Dateiname bedeutet

```text
tex1_128x128_m_0123456789abcdef_fedcba9876543210_9.png
     │       │ │                │                └ Format der Textur auf der Konsole
     │       │ │                └ Prüfsumme der Farbpalette (nur bei Formaten mit Palette)
     │       │ └ Prüfsumme der Bilddaten
     │       └ „_m“: Die Textur hat kleinere Stufen (Mipmaps)
     └ Größe im Spiel, nicht die deines Bildes
```

**Ändere den Namen nicht.** An ihm erkennt YubNub, welche Textur gemeint ist. Statt einer Prüfsumme darf ein `$` stehen, dann passt jede. Das hilft bei Schriften und Anzeigen, deren Palette wechselt.

### Das Bild bearbeiten

- Verdopple oder vervierfache Breite und Höhe. Das Seitenverhältnis muss bleiben, sonst wirkt das Bild verzerrt.
- Lass durchsichtige Stellen durchsichtig. Bei Masken und Leuchteffekten steckt die eigentliche Form oft im Alphakanal.
- Nimm Bildkanten, die ein Vielfaches von 4 sind, am besten Zweierpotenzen.

### Welches Format?

| Format | Gut für | |
|---|---|---|
| **PNG** | den Anfang, kleine Mods | Verlustfrei, belegt im Grafikspeicher aber viermal so viel wie BC7 |
| **DDS mit BC7** | große Pakete | Wenig Speicher und schnell geladen. Bringe die kleineren Stufen (Mipmaps) gleich mit. |
| **DDS mit BC1 oder BC3** | große Pakete für ältere Geräte | BC1 für Bilder ohne Transparenz, BC3 für solche mit |
| **TGA** | Austausch mit älteren Programmen | 24 oder 32 Bit |

Kann ein Handy BC-Texturen nicht direkt anzeigen, wandelt YubNub sie beim Laden um. Das funktioniert, braucht aber mehr Speicher. Fehlen Mipmaps bei PNG und TGA, rechnet YubNub sie selbst aus.

## 5. Töne, Videos und Oberfläche ersetzen

YubNub legt deine Dateien über die der Disc. Damit es weiß, welche gemeint ist, bilde die Ordner der Disc nach, beginnend bei `files`:

```text
Meine Mod/
└── files/
    └── <Ordner wie in DATA/files>/
        └── <Dateiname wie im Original>
```

Dann darf die Mod auch Dateien enthalten, die es auf der Disc noch nicht gibt. Groß- und Kleinschreibung spielt keine Rolle, und neue Dateien dürfen größer oder kleiner sein als die alten.

**Ohne `files`** sucht YubNub nach dem Dateinamen:

- Töne und Videos ersetzen **jede** Datei mit demselben Namen.
- Andere Dateien werden nur ersetzt, wenn eindeutig ist, welche gemeint ist. Hilfreich ist, wenigstens die letzten Ordner anzugeben.

Mods mit einer Riivolution-Beschreibung (`.xml`) funktionieren für einfache Einträge der Art `file` und `folder`.

**Für eigene Töne** brauchst du ein Programm, das `.dsp`-Dateien der Konsole schreibt: ein Kanal, am besten 32.000 Hz. Achte auf die gleiche Länge wie beim Original, wenn der Ton zu einem Ablauf passt.

## 6. Als ZIP packen

```text
Meine Mod.zip
├── Texturen/
│   ├── tex1_….dds
│   └── tex1_….dds
├── files/
│   └── …
└── LIESMICH.txt
```

- Packe mit der normalen ZIP-Funktion deines Systems. Verschlüsselte Archive und `.7z` oder `.rar` kann YubNub nicht lesen.
- PNG- und DDS-Dateien darfst du ohne Kompression ablegen („Speichern“). Das lädt etwas schneller.
- Der Name der `.zip`-Datei ist der Name der Mod in der Liste.
- Texte und Vorschaubilder stören nicht. Alles, was YubNub nicht kennt, bleibt unbeachtet.

## 7. Fehlersuche

| Problem | Ursache und Lösung |
|---|---|
| Die Mod fehlt in der Liste. | Sie muss direkt in `mods` liegen, nicht in einem weiteren Ordner. |
| „Nicht lesbar“ | Das Archiv ist beschädigt, verschlüsselt oder keine echte ZIP-Datei. Packe es neu. |
| Eine Textur ändert sich nicht. | Vergleiche den Namen mit dem Export aus deinem Spiel. Liegt eine andere Mod weiter oben und ändert dieselbe? |
| Texturen erscheinen erst nach einem Moment. | Das ist normal, sie werden nebenher geladen. DDS geht schneller als PNG. |
| Texturen sind unscharf. | Der Speicher begrenzt ihre Größe, siehe [Speicher und Leistung](#3-speicher-und-leistung). |
| Das Spiel ruckelt oder stürzt ab. | Gib den HD-Texturen weniger Speicher oder schalte sie aus. Schalte Mods einzeln ab, um die Ursache zu finden. |

Das Protokoll in `logs/latest.log` nennt beim Start jede gefundene Mod, die Zahl ihrer Texturen und ersetzten Dateien und jede Datei, die sich nicht lesen ließ.

## 8. Recht und Weitergabe

- Dieses Projekt enthält keine Mods und keine Spieldateien und verweist auch nicht auf solche. Bitte frage danach nicht in den Fehlerberichten.
- Exportierte Texturen gehören den Rechteinhabern des Spiels. Benutze sie als Vorlage auf deinem eigenen Gerät und gib sie nicht weiter.
- Verbreite nur Bilder und Töne, die du selbst gemacht hast oder für die du eine Erlaubnis hast. Beachte die Bedingungen der Mods anderer.
