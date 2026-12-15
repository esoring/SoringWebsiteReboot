# Familie Soring – Website

Neuaufbau der Familien-Website für www.familie-soring.de.
Reines HTML und CSS, ohne Frameworks, ohne Build-Schritt und ohne externe Dienste.

## Aufbau

```
index.html        Startseite mit Begrüßung und Neuigkeiten
familie.html      Familienmitglieder und Familiengeschichte
fotos.html        Fotogalerie
termine.html      Geburtstage und Familienfeste
kontakt.html      Kontaktmöglichkeiten
impressum.html    Impressum (Vorlage, muss ausgefüllt werden)
datenschutz.html  Datenschutzerklärung (Vorlage, muss angepasst werden)
css/style.css     Gemeinsames Stylesheet für alle Seiten
bilder/           Ablage für Fotos
```

## Ansehen

`index.html` einfach im Browser öffnen. Ein Server ist nicht nötig.

## Anpassen

- **Farben und Schriften:** oben in `css/style.css` im Block `:root`.
- **Fotos:** Dateien in `bilder/` ablegen und in `fotos.html` bzw. `familie.html`
  die Platzhalter ersetzen (die Kommentare in den Dateien zeigen, wie).
- **Menü:** Kopf- und Fußbereich stehen auf jeder Seite. Bei Änderungen am Menü
  alle Seiten anpassen.

## Veröffentlichen

Die Website läuft über GitHub Pages, die Domain bleibt bei GMX.
Schritt für Schritt: siehe [ANLEITUNG-LIVE-SCHALTEN.md](ANLEITUNG-LIVE-SCHALTEN.md).

- `CNAME` enthält die eigene Domain für GitHub Pages.
- `.nojekyll` sorgt dafür, dass GitHub die Dateien unverändert ausliefert.
