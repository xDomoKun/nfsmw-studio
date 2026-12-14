# NFSMW Studio v0.1.0

Inoffizieller Browser-Savegame-Editor für Need for Speed: Most Wanted (2005), PC v1.3. Kein Server, keine Abhängigkeiten, keine Spielgrafiken, keine Uploads. Alle Daten werden im Browser bearbeitet.

## Start
- Lokal: `index.html` im Browser öffnen.
- GitHub Pages: Die Dateien dieses ZIP-Archivs in das Hauptverzeichnis eines GitHub-Repositories laden. Unter Settings → Pages → Build and deployment → Deploy from a branch den Branch `main` und `/ (root)` auswählen. Die von GitHub angezeigte Pages-Adresse öffnen.
- Spielstand: Unter Windows normalerweise `Dokumente/NFS Most Wanted/<Profil>/<Profil>` (Datei ohne Endung). Spiel vor dem Ersetzen schließen. Original sichern, Änderungen im Editor mit „Übernehmen“ vormerken und „Savegame exportieren“ wählen. Exportierte Kopie anstelle der Originaldatei einsetzen. Bei geändertem Profilnamen muss ggf. auch die Ordner-/Dateibenennung angepasst werden.

## Funktionen
- Profilname (ASCII, bis 7 Zeichen), Geld.
- Blacklist-Rangübersicht (nur lesend), erkannte Kopfgeldsumme.
- Karrieregarage und My Cars: Fahrzeugerkennung, aktives Karrierefahrzeug, Heat, Kopfgeld, Entkommen/Festnahmen, Performance-Stufen und Junkman-Teile bei bekannten Modellen mit eindeutig verknüpftem Teileblock.
- Junkman-/Belohnungsmarker: 21 Typen anzeigen, 19 bearbeiten; Pink Slip und Geldbonus sind gesperrt. Bereits benutzte oder unbekannte Einträge bleiben erhalten. Nur tatsächlich leere Slots werden für neue Marker verwendet.
- Original-Backup, Rücksetzen, Diagnose, Export mit MD5 und drei EA-CRC-Prüfsummen.

## Grenzen und Teststatus
Nur MC02-PC-Spielstände mit 0xF86C (63.596) Bytes und gültigem Payload-MD5 sowie allen drei CRCs sind freigegeben. Keine Konvertierung, keine Reparatur unbekannter oder beschädigter Dateien. Andere Plattformen, andere Größen, Most Wanted (2012) und abweichende Mod-Formate sind nicht freigegeben. Unbekannte Fahrzeuge werden per Signatur angezeigt, ihr Tuning ist gesperrt. Keine Fahrzeuge hinzufügen/löschen/tauschen, keine Story-Manipulation, keine visuellen Teile oder globale Unlocks in dieser Version. Kopfgeldsumme basiert auf erkannten verknüpften Fahrzeugen plus Verkaufshistorie, keine vollständige Rap-Sheet-Auswertung.

Technische Prüfungen mit synthetischen Testdaten: MD5 gegen Node Crypto, CRC-Prüfung/Export, Fahrzeugzuordnung, Markeränderung und Originalerhalt. Ein Test mit einem echten Spielstand und im Spiel steht noch aus. Bitte stets eine Sicherung behalten.

## Referenzen
Die unabhängige JavaScript-Implementierung verwendet dokumentierte Formatfakten (Offsets, MC02-Prüfsummenverfahren, Fahrzeugsignaturen, Tuning-Grenzen, Marker-IDs) aus dem GPL-3.0-Projekt [sprintstate/nfs-mw-save-editor](https://github.com/sprintstate/nfs-mw-save-editor), insbesondere `core/savefile.py`, `core/models.py`, `core/checksums.py`, `core/garage_records.py`, `core/junkman.py`, `core/cars.py`, `core/tuning_limits.py` und `token_catalog.json`. Dieses Projekt wird ebenfalls unter GPL-3.0 bereitgestellt; Quellcode ist in index.html enthalten. Need for Speed und Most Wanted sind Marken ihrer jeweiligen Rechteinhaber; keine Verbindung zu EA.
