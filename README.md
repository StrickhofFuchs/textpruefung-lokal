# Textprüfung Lokal

Textprüfung Lokal prüft Texte auf dem eigenen Rechner und erstellt Korrekturberichte mit farbigen Fundstellen. Die App nutzt die freie LanguageTool-Engine. Ein LanguageTool-Konto ist für die lokale Prüfung nicht erforderlich.

## Download und Einrichtung

Die Installationsdateien und die SHA-256-Prüfsummen findest du unter [Releases](../../releases).

| System | Download | Start |
| --- | --- | --- |
| Windows x64 | `Textpruefung-Lokal-1.1.0-Windows-x64-Setup.exe` | Setup ausführen und **Textprüfung Lokal** im Startmenü öffnen. Die App verwendet .NET Framework 4.8 und Microsoft Edge WebView2. |
| macOS 12 oder neuer, Apple-Chip | `Textpruefung-Lokal-1.1.0-macOS-arm64-Lokaltest.zip` | ZIP entpacken und **Textprüfung Lokal.app** öffnen. |

Klicke beim ersten Start auf **Jetzt einrichten**. Dafür brauchst du eine Internetverbindung und ungefähr 2 GB freien Speicher. Die App lädt Java 21 und die freie LanguageTool-Engine direkt von ihren Anbietern. Danach ist die Sprachprüfung offline nutzbar.

Version 1.1.0 ist eine Vorabversion. Die Windows-EXE ist unsigniert. Die macOS-App ist Ad-hoc-signiert und ohne Apple-Notarisierung. macOS kann das Öffnen eines Downloads verhindern. [Informationen von Apple zu Gatekeeper](https://support.apple.com/de-ch/102445)

## Texte prüfen

- Texte eingeben oder PDF, DOCX, ODT, TXT und Markdown importieren. Gescannte PDF-Seiten benötigen bereits eine Textschicht.
- Deutsch (Schweiz, Deutschland, Österreich), Französisch (Schweiz, Frankreich), Italienisch oder Englisch (Grossbritannien, USA) je Text wählen.
- Einen Text oder mehrere Texte nacheinander prüfen. Hinweise lassen sich für den Bericht einzeln auswählen. Einzelfälle und Sammlungen können als PDF gespeichert werden.

Texte und Prüfergebnisse bleiben während der Sitzung im App-Fenster. Gespeicherte PDF-Berichte liegen am gewählten Speicherort. Wenn du einen Fehler meldest, verwende bitte einen fiktiven Beispieltext.

## Quellcode und Lizenzen

[Bauanleitung](BUILD.md) · [MIT-Lizenz des eigenen Codes](LICENSE) · [Lizenzen und Quellen der Drittkomponenten](Drittanbieter.md)

Textprüfung Lokal ist ein unabhängiges Projekt, das die freie LanguageTool-Engine verwendet.
