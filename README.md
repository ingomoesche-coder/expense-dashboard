# Ausgaben-Dashboard

Ein schlankes Dashboard, das eine Frage auf einen Blick beantwortet:
**Wohin fließt unser Geld, und bewegt sich irgendetwas in die falsche Richtung?**

> **Hinweis zu den Daten:** Die angezeigten Zahlen sind **frei erfundene Beispieldaten**. Sie enthalten keine echten Unternehmenszahlen.

## Was das Dashboard zeigt

1. **Übersicht:** die Gesamtausgaben im Zeitraum, die Veränderung zum Vormonat (klar als *gut* oder *schlecht* markiert) und die Kategorie mit dem stärksten Wachstum
2. **Wie belastbar sind diese Zahlen?** Hier steht offen, was an den Daten unsicher ist: mögliche Doppelbuchungen, fehlende Beträge, lückenhafte Monate. Dazu kommt die Angabe, ob die Kernaussagen auch ohne die fraglichen Einträge gelten.
3. **Monatstrend:** die Gesamtausgaben als ruhige Fläche, die am stärksten wachsende Kategorie als kräftige Linie
4. **Kategorien:** horizontale Balken, die größte oben. Ungewöhnlich schnell wachsende Kategorien sind rot hervorgehoben.
5. **Alle Ausgaben:** eine Tabelle, die du nach Kategorie, Monat, Anbieter, Anmerkung, Datum und Betrag filtern und nach Betrag sortieren kannst

**Rot** ist ausschließlich für Signale in die „falsche Richtung“ reserviert.
Als **ungewöhnlich** gilt eine Kategorie, wenn sie im letzten Monat mindestens **50 % und 200 $** über dem Durchschnitt der drei Vormonate liegt.

## Eigene Daten ausprobieren

Klicke auf **„Neue CSV-Datei laden“** oder zieh eine CSV-Datei auf die Seite. Die Datei wird **nur in deinem Browser** ausgewertet. Sie wird nicht hochgeladen, nicht gespeichert und ist für niemanden sonst sichtbar.

Die CSV-Datei braucht diese Spalten (englische oder deutsche Namen):

| Spalte | Beispiel |
|---|---|
| Date / Datum | 2026-06-15, 15.06.2026 oder Jun 15, 2026 |
| Vendor / Anbieter | Hotel Seeblick |
| Category / Kategorie | Travel |
| Amount / Betrag | 214.00, $ 214 oder 214,00 |
| Notes / Anmerkungen | optional |

Unsaubere Zeilen werden nicht stillschweigend mitgerechnet. Sie werden entweder sicher behandelt und markiert oder mit einer verständlichen Begründung ausgelassen.

## Die veröffentlichten Daten aktualisieren

Die Daten stecken direkt in der Datei `index.html`. Es gibt keine Datenbank und keinen Server. Zum Aktualisieren brauchst du nur einen Browser und dein GitHub-Konto:

1. **Öffne `index.html` auf deinem Rechner** per Doppelklick.
2. **Lade die neue CSV-Datei:** über „Neue CSV-Datei laden“ oder per Hineinziehen. Oben zeigt die Zeile „Daten bis …“ den neuen Stand.
3. **Klicke auf „Als neue Dashboard-Datei speichern“.** Die Datei `Ausgaben-Dashboard.html` landet in deinem Download-Ordner.
4. **Benenne sie in `index.html` um.**
5. **Lade sie bei GitHub hoch:** Öffne das Repository, klicke auf **Add file → Upload files**, zieh `index.html` hinein und klicke auf **Commit changes**.
6. **Vercel veröffentlicht die neue Version automatisch**, meist innerhalb einer Minute.

> ⚠️ **Wichtig:** Alles, was in `index.html` eingebettet ist, ist danach **öffentlich im Internet sichtbar**, auch die Anmerkungen. Lade nur Daten hoch, die wirklich öffentlich sein dürfen. CSV-Dateien selbst werden nicht veröffentlicht (siehe `.gitignore`).

## Technik

- **Eine einzige HTML-Datei:** Es gibt keinen Build-Schritt, keine Abhängigkeiten und keine externen Skripte, Schriften oder Tracker. Die Datei funktioniert auch offline.
- Die Diagramme sind von Hand als SVG gezeichnet.
- Auf Vercel wird sie als statische Seite ausgeliefert, ohne weitere Einstellungen.

## Entstehung

Dieses Dashboard wurde mit **[Claude Code](https://claude.com/claude-code)** von Anthropic erstellt: im Gespräch geplant, gebaut, gegen die Ausgangsdaten nachgerechnet und auf unsaubere Exporte getestet.

