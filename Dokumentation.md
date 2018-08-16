# GradeCalc
Das Dateiinformations-Plugin für moziloCMS

## Funktionalität
Das GradeCalc Plugin berechnet eine Note, basierend auf der erreichten Punktzahl und gegebenen Prozentsätzen der einzelnen Noten. Die Auswertung umfasst die erreichte Prozentzahl, die daraus resultierende Note und den Notenmaßstab für die aktuelle Konstellation.

GradeCalc wurde als Web-App von devmount entwickelt und befindet sich unter folgender URL:  
http://gradecalc.devmount.de

## Vorraussetzungen
Folgende Vorraussetzungen sind für das GradeCalc Plugin notwendig:
- moziloCMS ab Version 2.0
- Aktiviertes Javascript im Browser

## Download
[GradeCalc-master.zip](https://github.com/devmount-mozilo/GradeCalc/archive/master.zip) [~31 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte GradeCalc Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner GradeCalc in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte GradeCalc Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {GradeCalc}

Zeigt das Konfigurations-Formular und die berechneten Ergebnisse des GradeCalc Plugins an.

## Administratoreinstellungen
Folgende Administratoreinstellungen sind für dieses Plugin möglich (Defaultwerte sind im Backend grau in eckigen Klammern dargestellt):

#### Voreinstellung
- Voreinstellungen sind vorgegebene Prozentsätze, die im Konfigurations-Formular einfacher geladen werden können. Pro Zeile kann eine Voreinstellung notiert werden. Diese besteht aus 5 durch Komma getrennten Zahlen, welche die Prozentsätze der Noten 1 - 5 darstellen (Note 6 gibt es immer ab 0% und muss daher nicht berücksichtigt werden) und einem Label, mit welchem das Preset benannt werden kann. Label und Zahlen sind durch eine Pipe getrennt, z.B.: `96, 80, 60, 45, 16 | Allgemein`

## Beispiel

    {GradeCalc}

Ausgabe:

![gradecalc](https://cloud.githubusercontent.com/assets/5441654/24460467/a8716814-149e-11e7-835e-c771679df54e.gif)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>