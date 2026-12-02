# Baue dein eigenes Sprachcafé — eine Schritt-für-Schritt-Anleitung

*Nach dem Vorbild von „Caffè Italiano“ von Jan den Hollander, einem kostenlosen, nicht kommerziellen Hobbyprojekt.*
*© 2026 Jan den Hollander. Kostenlos für nicht kommerzielle Zwecke nutzbar, mit Quellenangabe. Kopiere keine Schlüssel, Codes oder Konten von anderen; lege deine eigenen an.*

---

## 0. So benutzt du diese Anleitung

**Wenn du die Person bist:** Füge diese ganze Datei (oder ihren Link) in deinen eigenen Claude ein und schreibe:

> „Lies diese Anleitung. Führe mich Schritt für Schritt durch den Bau meines eigenen Sprachcafés. Nutze einfache Sprache, immer nur einen kleinen Schritt, und warte auf meine Antwort, bevor du zum nächsten gehst.“

**Wenn du Claude (der Helfer) bist:**

- Arbeite immer nur einen Schritt auf einmal. Erkläre in einfachen Worten. Die Person ist vielleicht Hobbyentwickler und arbeitet nur mit dem Handy.
- Erst überlegen, Code erst, wenn die Person es sagt.
- Bitte die Person nie, geheime Schlüssel in den Chat einzufügen. Schlüssel gehören nur in die Einstellungen des Hostings (siehe Schritt 4 und 7).
- Sage nach jeder Änderung, welche Dateien hochzuladen sind und dass die Cache-Nummer in `sw.js` erhöht werden muss.
- Frage, für welche Sprache das Café gedacht ist, und passe alle Beispiele unten daran an.
- Prüfe vor dem Einsatz aktuelle Bedingungen, Preise und Grenzen aller Dienste. Sie ändern sich.

---

## 1. Was du baust

Eine kostenlose Web-App (PWA, auf dem Handy wie eine App nutzbar), in der Menschen eine Sprache üben, indem sie **in kleinen Gruppen sprechen, nur Audio**, wie in einem echten Café.

- Die Besucherin öffnet einen Link, gibt einen Zugangscode ein, wählt einen Avatar und setzt sich an einen Tisch.
- Ein **Tisch** ist ein Sprachraum für höchstens 4 Personen. Die Tische unterscheiden sich im Tempo (zum Beispiel: langsam, plaudernd, schnell, offen).
- Kein Video. Ein Café-Foto ist der Hintergrund, jede Person hat einen runden Avatar. Ein grüner Ring zeigt, wer gerade spricht.
- Das Café ist **nur zu festen Zeiten geöffnet** (zum Beispiel ein Abend pro Woche, eine Stunde). Außerhalb zeigt ein „Geschlossen“-Bildschirm, wann es öffnet.
- Ein **Eisbrecher-Knopf** gibt einen Gesprächsanfang (keine Politik).
- Der Gastgeber sieht (per Mail), wer sich an welchen Tisch setzt.

---

## 2. Konten, die du brauchst (alle kostenlos; prüfe die aktuellen Grenzen)

| Zweck | Dienst | Hinweis |
|---|---|---|
| Code speichern | GitHub | ein Repository für das Café |
| Hosting | Vercel (kostenloser Hobby-Plan) | deployt von GitHub; führt eine kleine Server-Funktion aus |
| Sprachräume | Digital Samba Embedded | kostenloser Plan mit monatlichem Minutenlimit (aktuelle Zahl prüfen) |
| Wer sitzt wo, Minutenzähler | Firebase Realtime Database | der kostenlose Bereich reicht |
| Benachrichtigungs-Mails (optional) | Web3Forms | schickt dem Gastgeber eine Mail, wenn sich jemand setzt |
| Postfach für Anfragen | beliebige E-Mail-Adresse | Besucher bitten hier um den Zugangscode |

Lege jedes Konto selbst an. Gib niemandem deine Passwörter oder Schlüssel, auch nicht in diesem Chat.

---

## 3. Reihenfolge der Arbeit (nicht vorspringen)

1. Grundlagen festlegen (Schritt 4).
2. Sprachanbieter: Räume anlegen (Schritt 5).
3. Firebase: Datenbank und Regeln (Schritt 6).
4. GitHub-Repository und Vercel-Projekt (Schritt 7).
5. Die Dateien und was jede tut (Schritt 8).
6. Testen (Schritt 9).
7. Für Besucher öffnen; Minuten beobachten (Schritt 10).

---

## 4. Zuerst die Grundlagen festlegen

Schreibe dies auf, bevor du etwas baust:

- **Sprache und Name** des Cafés.
- **Öffnungszeiten**: Beginne mit einer Stunde pro Woche. Mehr geht später immer.
- **Tische**: zum Beispiel 4 Tische mit je 4 Plätzen. Plätze pro Raum = maximale Personen pro Tisch.
- **Zugangscode**: ein Code, den du persönlich weitergibst. Er ist eine weiche Schranke, keine hohe Sicherheit.
- **Kostenlos und nicht kommerziell.** Sage das auf der ersten Seite.

**Minutenbudget (wichtig).** Sprachanbieter zählen *Teilnehmerminuten*: eine Person, die eine Minute spricht, = 1 Minute. Beispiel: 4 Tische × 4 Personen × 60 Minuten = 960 Minuten pro Öffnungsstunde. Bei etwa 4,3 Öffnungsabenden im Monat sind das rund 4.100 Minuten. In manchen Monaten gibt es 5 gleiche Wochentage, plane also mit 5. Rechne das für deinen eigenen Plan, bevor du das Café ankündigst, und lass Spielraum unter dem Monatslimit.

---

## 5. Sprachanbieter (Digital Samba Embedded oder ähnlich)

1. Lege ein Konto und ein „Team“ an.
2. Lege **einen Raum pro Tisch** an. Typische Einstellungen: privat, **nur Audio**, Ende-zu-Ende-Verschlüsselung aus, höchstens 5 pro Raum, die Teilnehmerrolle ist „Gast“.
3. Notiere die **Team-ID** und den **Developer-Key**. Der Developer-Key ist geheim. Er kommt **nur** in die Vercel-Einstellungen (Schritt 7), nie in GitHub, nie in den Chat.
4. Die App nutzt den Raumlink nicht direkt. Eine kleine Server-Funktion (`api/token.js`) erstellt pro Besucher eine kurzlebige Eintrittskarte (siehe Schritt 8). So werden Zugangscode und Öffnungszeiten durchgesetzt.

Tipp: Lass die Logoleiste des Anbieters sichtbar; sie gehört zu seinen Bedingungen.

---

## 6. Firebase (wer sitzt wo, und der Minutenzähler)

1. Lege ein Projekt und eine **Realtime Database** an.
2. Datenstruktur (einfach):
   - `presence/<tisch>/<personen-id>`: Name, Dateiname des Avatars, Niveau (0–4), Beitrittszeit.
   - `usage/JJJJ-MM`: der Minutenzähler für den Monat.
3. **Regeln**: Lass Claude Regeln schreiben, die nur diese Pfade erlauben und die Werte prüfen (Avatarnamen aus fester Liste, Niveau 0–4, kurze Namen). Lass die Datenbank nicht für beliebige Schreibzugriffe offen. Veröffentliche die Regeln und teste mit einem falschen Wert.
4. Die App addiert Minuten zum Zähler, solange Leute an Tischen sitzen, und der Gastgeber bekommt bei 85 % des Limits eine Mail (der Anbieter mailt zusätzlich bei seinem eigenen Prozentsatz). **Das Dashboard des Anbieters ist immer die Wahrheit.**

---

## 7. GitHub und Vercel

1. Lege ein GitHub-Repository für das Café an (öffentlich oder privat).
2. Lade die Dateien hoch (Schritt 8). Auf dem Handy: GitHub im Browser → Add file → Upload files / Create new file.
3. Lege ein Vercel-Projekt aus diesem Repository an. Jeder Upload zu GitHub wird dann automatisch deployt.
4. In Vercel → Settings → **Environment variables** (für Production, Preview und Development) lege an:
   - `DS_TEAM_ID` und `DS_DEV_KEY` (aus Schritt 5)
   - `TOEGANGSCODE` (der Zugangscode; benenne ihn, wie du willst, aber halte ihn mit `api/token.js` im Gleichklang)
   - optional eine zweite Code-Variable, damit du **rotieren** kannst: den neuen Code in die zweite Variable, später tauschen, statt zu löschen.
5. Nach jeder Änderung einer Variable musst du in Vercel **Redeploy** auslösen, sonst bleibt der alte Wert aktiv.
6. **Code später ändern** = Wert der Variable ändern, redeployen, dann in einem privaten/Inkognito-Fenster testen, dass der alte Code abgelehnt wird.

Lege nie Schlüssel in GitHub ab. Wenn ein Schlüssel je im Repository oder im Chat landet, erstelle beim Anbieter einen neuen Schlüssel und ersetze ihn.

---

## 8. Die Dateien

| Datei | Was sie tut |
|---|---|
| `index.html` | Einladungsseite: was, wie, warum, Öffnungszeiten, Mail-Knopf „Zugangscode anfragen“, Link zum Café |
| `app.html` | Das Café selbst: Code-Bildschirm, Avatar-Wahl, Tische, Gesprächsbildschirm, Geschlossen-Bildschirm |
| `api/token.js` | Server-Funktion: prüft Zugangscode und Öffnungszeiten auf dem Server und holt dann beim Anbieter eine Eintrittskarte für den richtigen Raum |
| `toegang.js` | Kleines Skript, das den Code der Besucherin an `api/token.js` schickt |
| `sw.js` | Service Worker (Offline-Hülle, Cache). **Erhöhe `CACHE_NAME` (v9 → v10 …) bei jeder Änderung**, sonst behalten Handys die alte Version |
| `manifest.json` | Macht die App wie eine App installierbar; `"orientation": "portrait"` |
| `avatars/` | Kleine PNG-Avatare (64×64), ein Café-Hintergrundfoto und optional ein leiser Hintergrundklang |
| `icon-192.png`, `icon-512.png` | App-Icons |

Gestaltungsentscheidungen, die sich bewährt haben:

- **Nur Hochformat.** Im Querformat fallen die Knöpfe vom Bildschirm. Zeige „Dreh dein Handy aufrecht“, wenn das Handy liegt, und decke die Knöpfe damit ab.
- **Nur Audio**, Avatare statt Gesichter: leichter, ruhiger und weniger stressig für Lernende.
- **Schließen in 3 Schritten:** Warnung bei 5 Minuten, nochmal bei 1 Minute, dann ein freundlicher Abschied und automatisches Verlassen.
- **Café-Hintergrundklang:** sehr leise während des Gesprächs (Lautstärke ca. 2 %), mit einem kleinen Lautstärkeknopf (Tippen = lauter, mehr Tippen = noch lauter, letztes Tippen = aus).
- **Bildschirm wach halten** während des Gesprächs (Wake Lock). Ein schlafender Bildschirm kann dazu führen, dass jemand vom Tisch verschwindet, obwohl das Audio noch läuft.
- **Wer an einem Tisch sitzt, sieht die anderen Tische nicht.** Baue einen kleinen Knopf ein, der zeigt, wer wo sitzt, damit niemand denkt, er sei allein.
- **Voll ist voll.** Sitzen 4 Personen an einem Tisch, wird der nächsten Person ein anderer Tisch angeboten.
- **Eisbrecher-Knopf:** 20–50 neutrale Sätze (Wohnen, Arbeit, Essen, Wochenende, „Woher kommst du?“), keine Politik. Ein Tipp = nächster Satz.
- **Anwesenheit des Gastgebers (optional, „Barista“):** der Gastgeber als besonderer Avatar hinter einer Theke; grüner Punkt, wenn er an der Theke oder an deinem Tisch ist, roter Punkt, wenn er woanders ist.

---

## 9. Testen (immer in dieser Reihenfolge)

1. Teste zuerst auf einer **Testseite** (eine Kopie der App, erreichbar mit der Endung `#prova`, die die Öffnungszeitprüfung überspringt, nur für Leute, die du selbst einlädst).
2. Teste in einem **Inkognito-Fenster**: richtiger Code, falscher Code, alter Code.
3. Teste mit **zwei Handys** am selben Tisch (Sprechring, Avatar sichtbar, Verlassen, Wiedereintreten).
4. Teste außerhalb der Öffnungszeiten (Geschlossen-Bildschirm) und währenddessen.
5. Teste auf einem alten Handy oder Tablet; zeige eine freundliche Meldung „Bitte aktualisiere deinen Browser“, wenn es nicht lädt.
6. Behalte das vorherige funktionierende `app.html` als `app-oud.html`, bis das neue sich bewährt hat.
7. Wenn auf einem Handy etwas alt aussieht: Cache-Nummer in `sw.js` erhöhen, redeployen und neu laden (oder die Websitedaten löschen).

---

## 10. Das Café betreiben

- Prüfe in den ersten Monaten regelmäßig den Minutenverbrauch beim Anbieter.
- Wechsle den Zugangscode ab und zu (zum Beispiel einmal im Quartal oder jeden Januar), wenn er sich verbreitet.
- Die Öffnungszeiten werden auch auf dem Server in `api/token.js` durchgesetzt; wer den Testlink und den Code hat, kann trotzdem außerhalb der Zeiten hinein, teile diesen Link also nur mit Vertrauten.
- Halte die maximale Gruppengröße klein. „Voll ist voll“ schützt das Minutenbudget und die Qualität des Gesprächs.

---

## 11. Für eine andere Sprache (zum Beispiel Deutsch)

- Übersetze jeden sichtbaren Text: Code-Bildschirm, Begrüßung, Geschlossen-Bildschirm, Anleitung, Meldungen, Tischnamen, Eisbrecher.
- **Stimme (Text-to-Speech):** Wenn eine Begrüßung vorgelesen wird, nimm eine echte Stimme der Sprache (zum Beispiel `de-DE`) und falle **nie** auf eine Stimme einer anderen Sprache zurück; das klingt falsch und lehrt falsche Laute. Eine vorab aufgenommene Begrüßungsdatei (mp3) ist am zuverlässigsten.
- Denke bei den Öffnungszeiten an Zeitzonen.
- Wenn du Hilfssprachen willst (zum Beispiel Englisch oder Niederländisch unter der Zielsprache), baue sie als kleine Schicht ein, nicht als Neuschreibung. Halte die Zielsprache groß und die Hilfssprache klein.
- Ändere Namen, Bilder und Icons, damit dein Café klar dein eigenes ist.

---

## 12. Erfahrungen

1. Erhöhe die `sw.js`-Cache-Nummer bei jedem Upload.
2. Nach jeder Änderung einer Variable in Vercel: redeployen.
3. Halte Schlüssel aus GitHub und aus dem Chat heraus.
4. Eine Änderung nach der anderen, testen, dann die nächste.
5. Rechne die Minuten, bevor du ankündigst; Monate mit fünf gleichen Wochentagen gibt es.
6. Ein kleineres, ruhigeres Café ist besser als ein großes, hektisches.
7. Schreibe am Ende jeder Arbeitssitzung eine kurze „Übergabe“-Zusammenfassung (Entscheidungen, Stand, was offen ist), damit ein neuer Chat nahtlos weitermachen kann.

---

*Fragen zu dieser Anleitung: Eröffne ein Issue im Repository, in dem du sie gefunden hast, oder frage deinen eigenen Claude.*
