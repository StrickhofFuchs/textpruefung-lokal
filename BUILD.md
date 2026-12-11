# Aus dem Quellcode bauen

## macOS auf einem Apple-Chip

Voraussetzungen sind Xcode mit eingerichteten Kommandozeilenwerkzeugen und Python 3.11 oder neuer. Der Ausgabeordner darf noch keine App mit demselben Namen enthalten.

```sh
python3 arbeit/desktop/build-public.py --dest build/macos
ditto -c -k --keepParent 'build/macos/Textprüfung Lokal.app' Textpruefung-Lokal-1.1.0-macOS-arm64-Lokaltest.zip
```

Der Befehl erstellt einen Ad-hoc-signierten Build. Für eine Apple-notarisierte Ausgabe unterstützter Software nimmt der Build das Argument `--developer-id` an. [Apple-Anleitung für Signierung und Notarisierung](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)

## Windows x64

Voraussetzungen sind Windows x64, .NET Framework 4.8, Windows PowerShell 5.1 und Python 3.11 oder neuer. Lade die folgenden Originalpakete von NuGet herunter.

- [Microsoft.Web.WebView2 1.0.4022.49](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.4022.49)
- [WiX 3.14.1](https://www.nuget.org/packages/WiX/3.14.1)

Lege die beiden `.nupkg`-Dateien im Arbeitsverzeichnis ab. Die Vorbereitung verifiziert die SHA-256-Prüfsummen und erzeugt einen temporären Buildordner.

```powershell
py -3 arbeit/desktop/windows-public/prepare.py build/windows --webview2 microsoft.web.webview2.1.0.4022.49.nupkg --wix wix.3.14.1.nupkg
./build/windows/Build.ps1
```

Die Setup-EXE und `SHA256-Windows.txt` liegen in `build/windows`. Die Microsoft Edge WebView2 Runtime wird zur Ausführung der App benötigt. [WebView2-Dokumentation von Microsoft](https://learn.microsoft.com/microsoft-edge/webview2/concepts/distribution)
