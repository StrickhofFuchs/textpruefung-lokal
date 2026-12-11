# Drittkomponenten

| Bestandteil | Lizenz und Quelle |
| --- | --- |
| PDF.js und eingebetteter Worker | Apache-2.0. [PDF.js 5.6.205](https://github.com/mozilla/pdf.js/releases/tag/v5.6.205), [Lizenz](arbeit/vendor/LICENSE-pdfjs) |
| JSZip | MIT. [JSZip 3.10.1](https://github.com/Stuk/jszip/tree/v3.10.1), [Lizenz](arbeit/vendor/LICENSE-jszip) |
| CMaps und Standardfonts | Lizenztexte in [cmaps](arbeit/vendor/cmaps) und [standard_fonts](arbeit/vendor/standard_fonts) |
| WebView2 SDK-Bestandteile im Windows-Setup | [Microsoft WebView2 1.0.4022.49](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.4022.49), [Lizenz](licenses/WebView2-LICENSE.txt), [Hinweise](licenses/WebView2-NOTICE.txt) |
| WiX Burn im Windows-Setup | MS-RL. [Vollständiger WiX-Quellcode zum verwendeten Tag wix3141rtm](https://github.com/wixtoolset/wix3/archive/refs/tags/wix3141rtm.zip), [Lizenz](licenses/WiX-MS-RL.txt) |

PDF.js wird beim Bau für den lokalen Import eingebettet. Die App bezieht [Corretto 21](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/downloads-list.html) und die [freie LanguageTool-Engine](https://dev.languagetool.org/http-server) beim ersten Start vom Anbieter. Die Lizenzdateien dieser beiden Komponenten bleiben in den vom Anbieter gelieferten Archiven und in den entpackten Komponenten erhalten.
