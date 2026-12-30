# GameHelper2 für Windows x64

## Updates für diesen Fork

Diese Ausgabe kombiniert GameHelper 3.1.1 für PoE 2 1.0.1 mit den Anpassungen
aus dem Stand vom 8. November 2026. Beim Download aus GitHub Actions findest
du die ersten sieben Zeichen der Commit-ID im ZIP-Dateinamen.

Der integrierte Updater lädt die offiziellen Pakete von Gordin. Wenn du die
Anpassungen dieses Forks behalten möchtest, lass den automatischen Download
ausgeschaltet. Verwende für ein Update einen neuen Build dieses Forks in einem
eigenen Ordner. Prüfe vor dem Wechsel die Profile und die Plugin-Schalter.

Die Fassung 3.1.1 behält die Eingabepriorität mit einstellbarer Wartezeit,
die Auswahl aktiver Fertigkeiten und die getrennten Listen für Buffs und
Debuffs. Gespeicherte Regeln mit alten Buff-Namen bleiben verwendbar, wenn
der neue Grundname vorhanden ist und die frühere Endung aus zwei
hexadezimalen Zeichen bestand.

## Voraussetzungen

- Windows x64 mit Direct3D 11 und ein installierter Path-of-Exile-2-Client.
- [.NET Desktop Runtime 10.0 für Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).
  Sie enthält die .NET Runtime. Mit `dotnet --list-runtimes` kannst du die
  Installation prüfen. Zum Starten genügt die Runtime.

Das ZIP enthält Launcher, Overlay, Fonts, Übersetzungen und die elf Plugins
aus der Solution. Die benötigten Bibliotheken sind enthalten, darunter
ImGui.NET, ClickableTransparentOverlay, Vortice, SkiaSharp, Newtonsoft.Json,
Dynamic LINQ und AsmResolver. NuGet-Pakete müssen für die Nutzung des ZIPs
nicht separat installiert werden.

Für PoBCompare sind der Worker und die Lua-Skripte enthalten. AutoPot und
persönliche Profile gehören ausschließlich zu deiner lokalen Installation.

## Installation

1. Entpacke den gesamten Ordner `GameHelper` an einen Ort, an dem du
   Dateien schreiben darfst.
2. Starte Path of Exile 2.
3. Starte `Launcher.exe` im entpackten Ordner. Läuft das Spiel erhöht,
   starte den Launcher ebenfalls als Administrator.
4. Aktiviere in den GameHelper-Einstellungen die benötigten Plugins.
   Für Atlas2 öffne anschließend den Endgame-Atlas im Spiel.

Deine Profile und Einstellungen werden lokal unter `configs` und
`Plugins/<Plugin>/config` gespeichert. Wenn du von einer früheren
Installation wechselst, sichere zuerst diese Ordner. Übernimm die Einstellungen
separat in die neue Installation. Zusatzplugins aus anderen Quellen gehören
nicht zum Paket.

Die Änderungen des Builds stehen in `CHANGELOG.md`. Welche PoE2-Version
unterstützt wird, hängt vom Stand der Offsets ab.
