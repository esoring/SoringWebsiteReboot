# Anleitung: familie-soring.de mit GitHub Pages live schalten

Die Website liegt kostenlos bzw. günstig bei **GitHub Pages**.
Die Domain **familie-soring.de** bleibt bei **GMX**. Dort wird nur eingestellt,
dass die Adresse auf GitHub zeigt. Die E-Mail-Adressen bei GMX laufen unverändert weiter.

```
Besucher ──► www.familie-soring.de ──(DNS bei GMX)──► GitHub Pages ──► Website-Dateien
```

---

## Welche Zugänge Sie brauchen

| Zugang | Wofür | Wer hat ihn? |
|---|---|---|
| **GitHub-Konto** `esoring` | Website-Dateien und Pages-Einstellungen | Inhaber des Repositorys |
| **GMX-Login** des Kontos, zu dem die Domain gehört | DNS-Einträge der Domain ändern | Wer das GMX-Paket bezahlt |

Kein FTP-Zugang nötig.

> **Wichtig:** Passwörter niemals in einen Chat (auch nicht an Claude), per E-Mail
> oder in eine Datei im Repository schreiben. Alle Schritte unten machen Sie selbst
> im Browser. Am besten die Passwörter in einem Passwort-Manager ablegen und bei
> beiden Konten die Zwei-Faktor-Anmeldung (2FA) einschalten.

---

## Vor dem Start: Impressum ausfüllen

Sobald die Seite live ist, ist sie für alle sichtbar. Vorher in `impressum.html`
Name und Anschrift eintragen und die Platzhalter in `datenschutz.html` anpassen
(Webhoster ist jetzt: **GitHub Inc.**, Server teilweise in den USA).
Platzhalter-Texte auf den anderen Seiten können später gefüllt werden.

---

## Schritt 1: Website-Dateien in den Haupt-Branch `main` bringen

GitHub Pages veröffentlicht den Branch `main`. Die Website liegt im Moment
noch auf dem Arbeits-Branch `claude/dreamy-keller-mnwmhd`.

1. Auf github.com anmelden und das Repository **SoringWebsiteReboot** öffnen.
2. Oben erscheint meist ein gelber Hinweis mit **„Compare & pull request“**.
   Falls nicht: Reiter **Pull requests** → **New pull request** →
   bei *compare* den Branch `claude/dreamy-keller-mnwmhd` wählen.
3. **Create pull request** → danach **Merge pull request** → **Confirm merge**.

(Claude kann den Pull Request auch für Sie anlegen. Das Zusammenführen machen Sie dann selbst.)

---

## Schritt 2: Sichtbarkeit des Repositorys klären

Das Repository ist im Moment **privat**. GitHub Pages ist für private
Repositorys nur mit einem bezahlten Konto (**GitHub Pro**, ca. 4 US-$ im Monat,
Preis bitte auf github.com/pricing prüfen) möglich. Zwei Möglichkeiten:

- **A: Repository öffentlich machen (kostenlos).**
  *Settings* → ganz unten *Danger Zone* → **Change visibility** → *Make public*.
  Dann kann jeder den Quelltext und den Verlauf sehen, auch die Namen und
  E-Mail-Adressen der Commit-Autoren. Passwörter oder Privates gehören
  ohnehin nicht hinein.
- **B: Privat lassen und GitHub Pro buchen.**
  Profilbild → *Settings* → *Billing and plans* → *Plans and usage* → Upgrade.

Die fertige Website selbst ist in beiden Fällen öffentlich.

---

## Schritt 3: GitHub Pages einschalten

1. Im Repository: **Settings** → links **Pages**.
2. Unter *Build and deployment*:
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` und Ordner `/ (root)` → **Save**
3. Nach 1–2 Minuten steht oben ein Link wie `https://esoring.github.io/SoringWebsiteReboot/`.
   Damit lässt sich die Seite schon testen. (Bis Schritt 5 kann dieser Link auf
   die Domain umleiten und kurz einen Fehler zeigen. Das ist normal.)

---

## Schritt 4 (empfohlen): Domain bei GitHub bestätigen

Das verhindert, dass jemand anderes Ihre Domain bei GitHub missbraucht.

1. Profilbild oben rechts → **Settings** → links **Pages** (Konto-Einstellungen,
   nicht die des Repositorys!).
2. **Add a domain** → `familie-soring.de` eingeben → **Add domain**.
3. GitHub zeigt einen **TXT-Eintrag** an, etwa:
   - Name: `_github-pages-challenge-esoring`
   - Wert: eine lange Zeichenfolge
4. Diesen TXT-Eintrag bei GMX anlegen (wie in Schritt 6 beschrieben), dann bei
   GitHub auf **Verify** klicken. Das kann einige Minuten bis Stunden dauern.

---

## Schritt 5: Eigene Domain bei GitHub eintragen

1. Repository → **Settings** → **Pages** → **Custom domain**.
2. `www.familie-soring.de` eintragen → **Save**.
   (Die Datei `CNAME` im Repository enthält diese Adresse bereits.)

Diesen Schritt **vor** dem Ändern der DNS-Einträge machen.

---

## Schritt 6: DNS-Einträge bei GMX ändern

1. Bei **gmx.net** mit dem Konto anmelden, zu dem die Domain gehört.
2. Den Bereich für die Domain suchen. Je nach Paket heißt er z. B.
   *Domain*, *Meine Domain*, *Domainverwaltung* oder *DNS-Einstellungen*.
3. Falls dort eine **Weiterleitung** für die Domain eingestellt ist:
   **ausschalten bzw. löschen**. (Die Domain zeigt im Moment auf einen
   Weiterleitungs-Server.)
4. Folgende Einträge setzen:

**Für `www.familie-soring.de`:**

| Typ | Name / Host | Wert / Ziel |
|---|---|---|
| CNAME | `www` | `esoring.github.io` |

**Für `familie-soring.de` ohne www** (leitet dann automatisch auf www weiter):

| Typ | Name / Host | Wert / Ziel |
|---|---|---|
| A | `@` bzw. leer | `185.199.108.153` |
| A | `@` bzw. leer | `185.199.109.153` |
| A | `@` bzw. leer | `185.199.110.153` |
| A | `@` bzw. leer | `185.199.111.153` |
| AAAA (optional) | `@` bzw. leer | `2606:50c0:8000::153` |
| AAAA (optional) | `@` bzw. leer | `2606:50c0:8001::153` |
| AAAA (optional) | `@` bzw. leer | `2606:50c0:8002::153` |
| AAAA (optional) | `@` bzw. leer | `2606:50c0:8003::153` |

Ein vorhandener alter A-Eintrag `62.116.130.8` wird dabei ersetzt.

> **Nicht anfassen:** die **MX-Einträge** (`dhmx01.emig.gmx.net`, `dhmx02.emig.gmx.net`)
> und den **TXT-Eintrag** `v=spf1 redirect=_spf.gmx.net`.
> Diese sorgen dafür, dass die E-Mails an @familie-soring.de weiter ankommen.

**Falls GMX keine eigenen A-/CNAME-Einträge erlaubt:**
Notlösung ist eine Weiterleitung bei GMX auf
`https://esoring.github.io/SoringWebsiteReboot/`. Dann steht in der
Adresszeile allerdings die github.io-Adresse. Die saubere Lösung wäre, die
Domain zu einem Anbieter mit voller DNS-Verwaltung umzuziehen. Das muss
wegen der E-Mails gut geplant werden. In dem Fall bitte Claude fragen.

---

## Schritt 7: Warten und HTTPS einschalten

1. DNS-Änderungen brauchen meist **einige Minuten bis wenige Stunden**,
   im Einzelfall bis zu 48 Stunden.
2. Repository → **Settings** → **Pages**: Sobald dort *„DNS check successful“*
   steht, stellt GitHub automatisch ein kostenloses Sicherheitszertifikat aus
   (bis zu 24 Stunden).
3. Dann das Häkchen **Enforce HTTPS** setzen.

---

## Schritt 8: Testen

- [ ] `https://www.familie-soring.de` zeigt die neue Seite (mit Schloss-Symbol)
- [ ] `familie-soring.de` ohne www leitet auf www weiter
- [ ] Alle Menüpunkte funktionieren, auch auf dem Handy
- [ ] Eine Test-E-Mail an eine @familie-soring.de-Adresse kommt an

Zeigt der Browser noch die alte Seite oder einen Fehler: anderen Browser oder
das Handy ohne WLAN probieren (der alte Stand ist oft nur zwischengespeichert).

---

## Später: Inhalte ändern

Jede Änderung, die in den Branch `main` gelangt, ist nach 1–2 Minuten automatisch
live. Kleine Textänderungen gehen direkt auf github.com: Datei öffnen →
Stift-Symbol → ändern → **Commit changes**. Fotos: in den Ordner `bilder/` →
**Add file** → **Upload files**.
