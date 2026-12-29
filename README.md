# Familienküche

Rezepte aus Kochbüchern, Wochenplan, grober Vorrat und eine Einkaufsliste, die nur kauft, was fehlt.
Die App läuft im Browser (Handy und Computer) und speichert alles im OneDrive der Familie.

Adresse: https://mmikulik1969.github.io/Familienkueche/

## Aufbau

| Datei | Aufgabe |
|---|---|
| `index.html`, `style.css` | Seite und Gestaltung |
| `app.js` | Rezepte, Plan, Vorrat, Einkauf, Abgleich der Änderungen |
| `sync.js` | Microsoft-Anmeldung und Zugriff auf OneDrive (Microsoft Graph) |
| `ai.js` | Claude: Fotos auslesen, Rezepte im Netz suchen, Ausgewogenheits-Vorschläge |
| `vendor/msal-browser.min.js` | Microsoft-Anmeldebibliothek (MSAL 3.28.1, MIT-Lizenz), mitgeliefert statt von einem Fremdserver geladen |
| `sw.js`, `manifest.webmanifest` | Installierbar auf dem Startbildschirm, offline mit zuletzt geladenem Stand |

Im Plan melden sich Familienmitglieder für den Abend an oder ab; daraus ergibt sich die Personenzahl der geplanten Gerichte (von Hand überschreibbar).
Im Plan schlägt „Wochenplan vorschlagen" die freien Abende der Woche vor (Vorrat, Abstand zum letzten Kochen, Abwechslung; rechnet lokal, ohne Claude).
Im Rezept startet „Kochen" den Kochmodus: große Schritte, Zutaten für die gewählte Personenzahl, Timer aus den Zeitangaben, Bildschirm bleibt an (Wake Lock, wo der Browser es erlaubt).
Sicherung: Einmal pro Woche legt die App automatisch eine Kopie der Daten als `sicherung-JJJJ-MM-TT.json` im OneDrive-Ordner ab (die letzten 14),
unter ⋮ → „Sicherungen" lassen sich Kopien ansehen, speichern und wiederherstellen (vorher wird der jetzige Stand gesichert). Fotos sind nicht in der JSON-Datei, sie liegen als eigene Dateien im Ordner.
Teilen und Drucken: Ein Rezept lässt sich als Text senden oder drucken/als PDF speichern. Das „Rezeptbuch" (Rezepte-Reiter) erzeugt aus einer Auswahl ein Druckdokument mit Deckblatt und Inhaltsverzeichnis, eine eigenständige HTML-Datei oder einen Text.
Der Reiter „Verlauf" zeigt vergangene Mahlzeiten aus dem Plan (mit Suche, Zeitraum, Häufigkeit und „Länger nicht gekocht").
Es gibt keinen eigenen Server. Die Daten liegen in OneDrive im Ordner `Familienkueche`
(`daten.json` und `foto-*.jpg`).

## Für neue Familien

Jede Familie nutzt dieselbe Adresse mit **eigenem** OneDrive-Ordner. Voraussetzung ist ein kostenloses privates Microsoft-Konto.
- `merkblatt.html` und `Merkblatt-Familienkueche.pdf`: einseitiges Merkblatt zum Ausdrucken (mit QR-Code und Feld für die Ansprechperson).
  Das PDF entsteht aus `merkblatt.html` (Chromium, A4); bei Änderungen am Text beide Dateien neu erzeugen.
- In der App: Willkommensseite vor der Anmeldung, „Erste Schritte" im Plan (abhakbar, ausblendbar) und ⋮ → „Hilfe".

## Einrichtung

1. **GitHub Pages:** Settings → Pages → Branch `main`, Ordner `/ (root)`.
2. **Azure-App:** Die Registrierung liegt in einem eigenen Verzeichnis (nicht bei einer Firma). Die Client-ID steht in `sync.js` (`CLIENT_ID`). In der App-Registrierung müssen stehen:
   - Plattform „Single-Page-Anwendung" mit der Umleitungs-URI `https://mmikulik1969.github.io/Familienkueche/`
   - Kontotypen: nur persönliche Microsoft-Konten (die App meldet sich über den Endpunkt `consumers` an)
   - API-Berechtigungen (delegiert, Microsoft Graph): `User.Read`, `Files.ReadWrite.All`
3. **Erste Person:** Öffnet die Adresse, meldet sich an, tippt „Ordner anlegen". Dann ⋮ → „Link erzeugen" und den Link an die Familie schicken.
4. **Alle anderen:** Öffnen die Adresse, melden sich mit ihrem Microsoft-Konto an, fügen den Link ein. Danach „Zum Startbildschirm hinzufügen".

## Claude-Funktionen (optional)

Foto-Auslesen, Rezepte per Link, Rezeptsuche im Netz und Vorschläge für ausgewogenes Essen laufen über die Claude-Schnittstelle (Modell `claude-opus-5-5`).
Dafür braucht jedes Gerät einmal einen Schlüssel von console.anthropic.com (⋮ → Claude-Zugang). Der Schlüssel liegt nur im
`localStorage` des Geräts, nicht im Repository und nicht in OneDrive. Die Kosten laufen über das Anthropic-Konto; dort ein Monatslimit setzen.
Die Websuche muss in der Anthropic Console unter den Datenschutz-Einstellungen der Organisation erlaubt sein.
Ohne Schlüssel funktioniert die App wie bisher.

## Wo einkaufen? (Einkauf → „Wo einkaufen?")

- **Geschäfte in der Nähe:** Standort per Gerät oder PLZ/Ort. Die Filialen von Spar, Billa, Hofer, Lidl, Penny, MPreis und Unimarkt kommen aus OpenStreetMap
  (Overpass-API, `overpass-api.de` mit Ausweichserver, und Nominatim für die Ortssuche). Dorthin gehen Koordinaten beziehungsweise der eingegebene Ort.
  Der Standort wird nur im `localStorage` des Geräts gespeichert, nicht in OneDrive.
- **Wochenangebote:** Claude sucht mit der Websuche Aktionen zu den offenen Artikeln der Einkaufsliste. Nur Aktionspreise, ohne Gewähr; mit Quelle und Gültigkeit.
  Es gibt keine öffentliche Preisdatenbank für Normalpreise.

## Wie Änderungen zusammengeführt werden

Jedes Gerät merkt sich den zuletzt abgeglichenen Stand. Beim Speichern werden nur die eigenen Änderungen
auf den aktuellen Stand in OneDrive gelegt. Wer gleichzeitig verschiedene Dinge ändert, verliert nichts.
Ändern zwei Personen genau dasselbe Rezept oder denselben Artikel, gewinnt die später gespeicherte Änderung.
Alle 20 Sekunden und beim Öffnen prüft die App auf Neuigkeiten.

## Grenzen

- Der Familien-Link erlaubt jedem, der ihn kennt, den Ordner zu ändern. Nicht öffentlich weitergeben, bei Bedarf in OneDrive widerrufen.
- Ausgelesene und aus dem Netz gesuchte Rezepte können Fehler enthalten. Sie werden vor dem Speichern immer zur Prüfung angezeigt.
- Der Stand nach der Anmeldung hält etwa einen Tag. Danach fragt Microsoft einmal neu an.
