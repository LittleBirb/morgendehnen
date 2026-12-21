# Morgendehnen – Plan für die Weiterentwicklung

## Ziel
Eine morgendliche Dehn-Routine (ca. 11 Min.), die sich nicht langweilig anfühlt: Während der Übungen läuft je nach Stimmung ein Nachrichten-Podcast, ein Wissens-Podcast, ein Radiosender oder Lo-Fi-Musik. Alles muss **vollautomatisch** gehen. Die Nutzerin tippt morgens genau einmal (iOS verlangt eine Geste für Audio), und mit diesem Tipp wählt sie gleichzeitig die Stimmung.

Genutzt wird die Seite auf dem iPhone in Safari. Eine iOS-Kurzbefehl-Automation („Ladegerät getrennt“) öffnet die URL automatisch.

## Ausgangslage
`index.html` ist eine fertige, in sich geschlossene Seite (Vanilla JS/CSS, kein Build):
- Programm A/B im Wechsel (ca. 12 Min., 9 Stationen: Dehnen, Kräftigen für Fuß, Hüfte und oberen Rücken, ruhiger Abschluss); kurze Runde ca. 5 Min. Haltezeiten je Übung in `EXERCISES`, Reihenfolge in `PROGRAM`/`SHORT_PROGRAM` (index.html)
- Deutsche Sprachansage über `speechSynthesis`
- Lo-Fi-Musik live per Web Audio API synthetisiert, inkl. Ducking bei Sprache
- Stilles `<audio>`-Element als iOS-Workaround gegen den Stummschalter (muss erhalten bleiben)
- Screen Wake Lock, SVG-Sonne als Fortschrittsanzeige
- Wochenziel-Balken (5 Runden/Woche) in `localStorage`
- Enthält noch Code für die claude.ai-Runtime (`window.claude.use("db")`). Der ist außerhalb von claude.ai wirkungslos und kann entfernt werden.

## Übungen: Zielmuskel und warum sie drin sind
Persönlicher Hintergrund: Plattfüße, Knieschmerzen beim Joggen, Rundrücken, viel Sitzen, 31 Jahre, Ziel Vorbeugung. Die Begründungen sind plausible Zusammenhänge aus der Recherche, keine Diagnose; Evidenzlage siehe Chat-Verlauf bzw. Plan (Dehnen allein hilft bei Knieschmerz kaum, Kräftigen am meisten).

| Prog. | Übung | Zeit/Seite | Zielmuskel | Warum für dich |
|---|---|---|---|---|
| A, B | Brustwirbelsäule („Buch aufklappen“) | 45 s | Brustwirbelsäule, Rumpfdrehung, Zwischenrippenmuskeln | Rundrücken und Sitzalltag: ein beweglicher oberer Rücken richtet auf. Leichter, angenehmer Einstieg. |
| A, B | Brustmuskel (Türrahmen, beide Arme zugleich) | 60 s (einmal) | Großer Brustmuskel | Rundrücken: Schultern rutschen nach vorn, die Brust ist vorn verkürzt. |
| A, B | Oberschenkel-Rückseite (Fußspitze zu dir) | 60 s | Hamstrings, dabei auch der große Wadenmuskel (Gastrocnemius) | Dein Wunsch. Wird beim Sitzen kurz, spielt beim Laufen und für ein stabiles Becken mit. Die gezogene Fußspitze deckt die gestreckte Wade mit ab, deshalb gibt es keine eigene Übung dafür. |
| A, B | Hüftbeuger (hinterer Fuß zum Po, optional) | 60 s | Hüftbeuger (Iliopsoas), dabei der gerade Oberschenkelmuskel (Quadrizeps) | Durch langes Sitzen verkürzt, kippt das Becken und verstärkt den Rundrücken-/Hohlkreuz-Zug; beim Laufen fehlt Hüftstreckung. Der Quadrizeps wird mitgedehnt und entlastet die Kniescheibe beim Joggen. |
| A, B | Wade gebeugt | 45 s | Schollenmuskel (Soleus) | Plattfüße: Der Fuß kippt nach innen und das Knie dreht mit; kurze Waden verstärken das vermutlich. Der Soleus trägt beim Laufen viel Last und wird nur mit gebeugtem Knie erreicht. |
| A, B | Kurzer Fuß (beide Füße zugleich) | 30 s (einmal) | Kleine Fußmuskeln, Fußgewölbe (Tibialis posterior) | Plattfüße: stärkt das Gewölbe aktiv. Kleine Studien zeigen einen Effekt auf das Absinken. |
| A | Seitlage-Beinheben | 30 s | Mittlerer Gesäßmuskel (Gluteus medius) | Hält das Knie beim Laufen in Linie. Kräftigung der Hüfte hat bei Knieschmerz die beste Evidenz. |
| B | Einbeinige Brücke | 30 s | Großer und mittlerer Gesäßmuskel, hintere Oberschenkel | Sitzen „schaltet“ das Gesäß aus; einbeinig trainiert es zugleich die Stabilität wie beim Laufen. |
| A, B | Schulterblatt-Zug (Bauchlage, Arme als T) | 45 s (einmal) | Mittlerer und unterer Trapezmuskel, Rautenmuskeln, Rückenstrecker | Rundrücken: Dehnen allein richtet nicht auf, die Muskeln zwischen den Schulterblättern müssen kräftiger werden. Übliche Empfehlung, hier nicht per Studie geprüft. |
| A, B | Zur Ruhe kommen (Kindshaltung) | 30 s (einmal) | Unterer Rücken, Atmung | Ruhiger Abschluss; senkt die Anspannung zum Start in den Tag. |

Gestrichen wegen Überlappung: Gesäß-Dehnung (Sitzen verlängert das Gesäß eher), Wade gestreckt (von der Hamstring-Dehnung mit gezogener Fußspitze abgedeckt), Oberschenkel-Vorderseite als eigene Übung (vom Hüftbeuger-Stretch mit abgedeckt), Fußball (Wunsch der Nutzerin).

### Wochen-Dosis (5 Runden pro Woche, alle fünf Dehnungen täglich)
Faustregel (Thomas et al. 2018): ab ca. 5 Min. pro Woche und Muskel wird Dehnen wirksam; keine feste Schwelle. Die App zeigt das nicht pro Muskel an (Mini-Balken wurden wieder entfernt, zu viel Anzeige); es bleibt beim Runden-Balken und dem Hinweis zur 5-Min.-Regel.

| Dehnung | Zeit/Seite | Min./Woche bei 5 Runden | bei 7 Runden |
|---|---|---|---|
| Oberschenkel-Rückseite | 60 s | 5,0 ✔ | 7,0 |
| Hüftbeuger | 60 s | 5,0 ✔ | 7,0 |
| Brustmuskel | 60 s | 5,0 ✔ | 7,0 |
| Brustwirbelsäule | 45 s | 3,75 | 5,25 ✔ |
| Wade gebeugt | 45 s | 3,75 | 5,25 ✔ |

### Kräftigung: wie viel? (Recherche, Info-Fenster neben „Diese Woche“)
Das „i“ neben „Diese Woche“ zeigt pro Dehnung die Minuten (Ziel 5 pro Woche) und pro Kräftigungsübung die Einheiten (Ziel 3 pro Woche). Gezählt wird nur, wenn die Haltezeit wirklich abgelaufen ist.
- **Allgemein (ACSM):** 2–3 Tage pro Woche je Muskelgruppe, 2–4 Sätze à 8–12 Wiederholungen (neuere Fassung 2–3 Sätze); Krafttraining senkt Sportverletzungen deutlich (Lauersen 2018).
- **Hüfte bei Knieschmerz:** kein Konsens über Sätze/Wiederholungen; Studien nutzen oft 3 Einheiten pro Woche über ca. 6 Wochen; die Dosis scheint für die Schmerzlinderung weniger wichtig als das Dranbleiben.
- **Kurzer Fuß:** kein Konsens; Protokolle meist täglich oder 3-mal pro Woche, 1–3 Sätze à 10–25 Wiederholungen mit ca. 5 s Halten, über 4–12 Wochen; Studien klein.
- **Schulterblatt-Zug (Bauchlage, T/Y):** Praxisempfehlung 2–3-mal pro Woche, 3 × 10–12; Studienlage dünn.
- **Folge:** 3 Einheiten pro Woche als Ziel; mit 5 Runden erreichen Kurzer Fuß, Schulterblatt-Zug und Hüfte (Beinheben + Brücke zusammen) das. Eine Einheit in der App ist ca. 1 Satz (30 s pro Seite), weniger als die Studien (2–3 Sätze). Programm bewusst nicht geändert.

## Architektur
- **Hosting:** GitHub Pages (statisch). Hinweis: Pages für private Repos braucht einen bezahlten GitHub-Plan; sonst ist das Repo öffentlich.
- **Datenbeschaffung:** GitHub Action per Cron holt jeden Morgen die Podcast-Feeds (der Browser kann die RSS-Feeds wegen CORS meist nicht direkt lesen) und schreibt `data/today.json` ins Repo. Die MP3s selbst spielt der Browser direkt von den Original-URLs ab.
- Cron in UTC: Winter- und Sommerzeit beachten. Lieber zwei Läufe planen (z. B. 04:30 und 05:30 UTC), da GitHub-Cron sich verspäten kann.
- Kein Framework. Aufteilen in `index.html`, `app.js`, `style.css` ist ok.

### `data/today.json` (Vorschlag)
```json
{
  "updated": "2026-10-29T05:31:00Z",
  "channels": {
    "news":   { "title": "...", "show": "...", "audio": "https://...mp3", "duration": 640, "published": "..." },
    "welt":   { "title": "...", "show": "...", "audio": "https://...mp3", "duration": 720, "published": "..." }
  }
}
```

## Kanäle
| Kanal | Quelle (Vorschlag) | Hinweise |
|---|---|---|
| Nachrichten | „Was jetzt?“ (ZEIT) oder „15 Minuten“ (tagesschau), zufällig beim Start | App wählt zufällig unter den Quellen des Kanals |
| Welt (`welt`) | „Quarks Daily“ (WDR) oder „The Moth“ (Geschichten, englisch), zufällig | The Moth hat `skipShort` und läuft nicht bei der kurzen Runde; Folge = eine der letzten 10, tagesabhängig |
| Meditation (`meditation`) | „Mindful Minutes“ (englisch, ~8 Min., täglich) | Ersetzt „Daily Meditation Podcast“ (zu leise, Feed riesig) |
| Radio | egoFM (`https://streams.egofm.de/egoFM-hq`) oder FluxLounge (`https://streams.fluxfm.de/lounge/mp3-128/audio/`), zufällig | Stream-URL direkt im `<audio>`, CORS offen, verifiziert. egoFM hat Werbung; FluxLounge laut ifun.de (2020) werbefrei, nicht bestätigt. Probelauf, danach entscheiden, ob egoFM bleibt. |
| Lo-Fi | bestehende Web-Audio-Synthese | Standard-Fallback |

**Wichtig:** Feed- und Stream-URLs recherchieren und verifizieren, nicht raten. Feeds in einer Konfigurationsdatei (`feeds.json`) ablegen, damit sie leicht austauschbar sind.

## Verhalten im Player
- **Startseite:** vier große Stimmungs-Knöpfe (Nachrichten, Meditation, Welt, Radio; „Einfach Lo-Fi“ als breiter Standard-Knopf) statt „Ganze Runde starten“. Zuletzt gewählte Stimmung hervorheben. Kurze Runde bleibt als zweite Option erhalten.
- **iOS-Einschränkung:** `HTMLMediaElement.volume` ist auf iOS schreibgeschützt; Podcast/Radio lässt sich nicht unter die Ansage ducken. Daher:
  - Bei **neuer Übung**: Podcast pausieren, Ansage sprechen, nach `onend` fortsetzen.
  - Bei **Seitenwechsel** und **10 s vor Ende**: nur ein dezenter Gong über Web Audio, keine Sprache.
  - Beim Radio-Stream nach der Pause neu verbinden, falls nötig.
- Lo-Fi-Synthese läuft nur im Lo-Fi-Kanal.
- Pause/Überspringen/Beenden müssen Podcast und Timer gemeinsam steuern.
- Media Session API (Titel der Folge auf dem Sperrbildschirm) ist ein Nice-to-have.

## Nach der Runde
Podcast und Radio laufen weiter (Lo-Fi klingt aus). Eine zufällige Nachricht aus `AFFIRMATIONS` (index.html) wird angezeigt und vorgelesen; „Ton beenden“ stoppt den Ton.

## Fehlerfälle
- `today.json` fehlt oder ist älter als 36 h: trotzdem die letzte bekannte Folge spielen und klein „Folge von gestern“ anzeigen.
- Audio lädt nicht innerhalb von ca. 8 s: automatisch auf Lo-Fi wechseln und kurz Bescheid geben.
- Ohne Netz: Lo-Fi und Ansagen funktionieren weiterhin.

## Phasen
1. Repo anlegen, bestehende `index.html` übernehmen, claude.ai-Code entfernen, GitHub Pages aktivieren.
2. `feeds.json` + Node-Skript + GitHub Action, die `data/today.json` erzeugt. Lokal testbar machen (`npm run fetch`).
3. Stimmungs-Knöpfe und Audio-Player mit Pause-Logik aus „Verhalten im Player“.
4. Test auf dem iPhone in Safari: Stummschalter, Sperrbildschirm, Pausieren, Fallbacks.
5. Optional: KI-Briefing. Action holt Schlagzeilen per RSS (inkl. Lokales aus Tübingen), lässt ein Sprachmodell ein ca. 8-minütiges Briefing schreiben (API-Key als GitHub Secret) und legt den Text in `today.json` ab; die Seite liest ihn per `speechSynthesis` vor.

## Abnahmekriterien
- Morgens Handy abstecken → Seite öffnet sich → ein Tipp auf eine Stimmung → Routine und Audio laufen ohne weiteres Zutun bis zum Ende.
- Jeden Tag läuft automatisch die aktuelle Folge.
- Ansagen sind trotz Podcast verständlich, ohne dass der Podcast unnötig oft unterbrochen wird.

## Zweite Version „Kraft & Dehnen“ (`schmieren-dehn/`)
Für die Schwester (gleiche Probleme, macht es nicht morgens). Liegt als Unterordner im selben Repo und nutzt dieselben Daten (`../data/today.json`, gleiche GitHub Action). Adresse: `https://littlebirb.github.io/morgendehnen/schmieren-dehn/`. Eigene `localStorage`-Schlüssel (`kraftdehnen-…`), eigener Fortschritt.
Unterschiede zur Hauptversion:
- Überschrift „Schmieren-Dehn“ (Unterzeile „Werde biegsam wie ein Lappen“), kein „Guten Morgen“ und keine Morgen-Bezüge in den Texten.
- Nur drei Stimmungen: **Nachrichten** (tagesschau/Was jetzt?), **Wellness** (Entspannungsmusik, wird wie Lo-Fi in der App selbst erzeugt: kleine Spieluhr-Melodie in vier Takten mit leichter Begleitung und dezentem Echo, bewusst ohne Bass und tiefe Flächen, damit nichts dröhnt; immer gleich, keine Werbung, kein Netz nötig. Online-Sender wurden verworfen: SomaFM lieferte „403 Forbidden“, FluxLounge spielt Werbung vor. Bei Wellness gelten wie bei Lo-Fi die ausführlichen Ansagen) und **Nichts** (eigene Musik, z. B. Spotify).
- **Nichts:** Die Audio-Sitzung wird auf `ambient` gestellt und das stille Hintergrund-Audio nicht gestartet, damit Musik aus anderen Apps weiterläuft. Nicht auf dem iPhone getestet; `ambient` folgt dem Stummschalter, und ob die Sprachansage Spotify kurz unterbricht, hängt von iOS ab. Mit Nachrichten/Wellness übernimmt die App wie bisher den Ton.
- Im „i“-Fenster und in der Übungsliste steht zu jeder Übung, was sie trainiert und der „Nutzen“. Eigener Nachrichten-Pool: allgemein lebensfroh und gegen Gedankenkreisen.
- Programm, Haltezeiten, Wochenziel, Gong sind gleich.

### „Kraft & Dehnen“: drei Programme (A, B, C)
Die Schwester mag Abwechslung. Jede Übung gehört zu einer **Zone** (`slot`); alle Varianten einer Zone trainieren dieselben Muskeln und haben dieselben Zeiten, deshalb ist jedes Programm ca. 12,3 Min. (kurze Runde 4,9 Min.). Nach jeder vollen Runde folgt das nächste Programm (A → B → C → A), die kurze Runde ändert nichts. Der Fortschritt im „i“-Fenster zählt nach Zone und läuft über alle Programme zusammen.

﻿| Zone | A | B | C | Zeit |
|---|---|---|---|---|
| Brustwirbelsäule | Buch aufklappen (Seitlage) | Sphinx (Bauchlage auf Unterarmen) | Katze-Kuh | 45 s je Seite (A), B/C beidseitig 60 s |
| Oberschenkel-Rückseite | Liegend, Handtuch | Langsitz mit Handtuch | Hürdensitz | 60 s je Seite (A, C), B beidseitig 90 s |
| Hüftbeuger | Kniender Ausfallschritt | Rückenlage, Knie zur Brust, anderes Bein lang | Seitlage, Fuß zum Po | 60 s je Seite |
| Brustmuskel | Türrahmen | Rückenlage auf Handtuchrolle, Arme offen | Rückenlage, Hände im Nacken | A 60 s, B 90 s, C 75 s (beidseitig) |
| Wade tief | Wand, Knie gebeugt | Langsitz, Handtuch um den Fußballen | Halbknien, Knie nach vorn | 45 s je Seite |
| Fußgewölbe (Kraft) | Kurzer Fuß | Zehen-Piano | Handtuch-Raffen | 30–40 s, einmal |
| Hüfte/Gesäß (Kraft) | Seitlage-Beinheben | Einbeinige Brücke | Hydrant im Vierfüßler | 30 s je Seite |
| Oberer Rücken (Kraft) | Bauchlage T | Bauchlage Y | Bird-Dog | 45 s, einmal |
| Abschluss | Kindshaltung | Knie zur Brust, wiegen | Rückenlage, Fußsohlen zusammen | 30–45 s, einmal |

B und C bestehen fast nur aus Mattenübungen und sind bewusst andere Bewegungen als A (nicht nur Abwandlungen). Beidseitige Übungen dauern länger, damit alle drei Programme ca. 12 Min. haben (A 12,3, B 12,1, C 12,0).

Die Reihenfolge der Übungen innerhalb eines Programms wird bei jedem Start zufällig gemischt; nur die Abschluss-Entspannung bleibt am Ende (auch in der kurzen Runde).

Grenzen: Handtuch-Raffen trainiert vor allem die Zehenbeuger, weniger das Gewölbe selbst. Es gibt keine Studie, dass Abwechslung die Wirkung verbessert; sie hilft vermutlich nur beim Dranbleiben. Benötigt werden Stuhl, Handtuch, Türrahmen/Wand, Bettkante und eine Stufe.


### Gong-Lautstärke
Der Gong lief vorher bei Spitzenwerten um 1,7 und damit hart übersteuert. Jetzt: Eingangspegel 0,62, weiche Sättigung (WaveShaper, tanh) und Ausgangspegel 0,95. Messung offline: ca. 24–27 % mehr Lautstärke (RMS) bei Spitze 0,95; in der App gemessen RMS ca. 0,32 gegenüber 0,27 vorher. Der Hintergrund (Podcast/Radio) lässt sich auf iOS nicht leiser stellen (olume ist schreibgeschützt), deshalb wurde der Gong angehoben. In beiden Versionen gleich.


### Stimme in „Schmieren-Dehn“
Sprechtempo 0,9 statt 0,95. Die Standardstimme wird nach Qualität gewählt (Premium/Enhanced/Erweitert zuerst, die einfache Standardstimme „Anna“ zuletzt). Unter „Die Übungen“ gibt es eine Auswahl der deutschen Stimmen des Geräts mit „Probe hören“; die Wahl wird gespeichert. Grenze: Safari am iPhone zeigt Webseiten oft nur wenige Stimmen, heruntergeladene Premium-Stimmen erscheinen dort nicht zuverlässig. Auf dem iPhone nicht getestet.

### Verworfen: eigene Sprachaufnahmen
Versuch (10.–12.11.): 100 Sätze mit Piper und der Stimme Kerstin aufgenommen und in `schmieren-dehn/voice/` abgespielt. Auf dem iPhone sprach trotzdem weiter die Handy-Stimme „Anna“, der Spruch am Ende und der Gong fehlten; die Ursache blieb ungeklärt. Entscheidung der Nutzerin: keine Aufnahmen, es bleibt bei der Handy-Stimme. Code und Dateien wurden entfernt (Stand vorher: Commit 6959853 mit Stimmenauswahl). Die Heruntergeladenen Werkzeuge lagen nur im Arbeitsordner der Sitzung.

### Zurückgenommen (14.12.): Ton-Änderungen
Zwei Commits (7be8002 „Ton-Aussetzer …“ und 21a4718 „Lo-Fi: Begrüßung …“) wurden zurückgenommen, weil auf dem iPhone danach die Begrüßung abgehackt klang und die Musik verschwand. Sie enthielten: Gong als berechnete Klangdatei, 80 ms Wartezeit vor `speak()` mit 3-s-Sicherung, `keepAlive()` (alle 2 s `resume()`), eine Warteschlange `sayAfter()` und einen Gong in Lo-Fi. Alles ohne Test am iPhone entstanden. Stand jetzt wieder wie vor dem 14.12. (Mattenübungen in Schmieren-Dehn bleiben).
Offen: „Ton geht nicht immer“ (genauer Zeitpunkt/Modus unbekannt) und die lange Lo-Fi-Begrüßung (ca. 10–11 s) gegenüber der ersten Vorbereitung (10 s), die von „Und halten …“ abgebrochen werden kann. Erst eingrenzen (Modus, Browser, wann genau), dann nur eine Änderung auf einmal.
Umgesetzt (14.12.): Bei Lo-Fi (Morgendehnen) und Lo-Fi/Wellness (Schmieren-Dehn) dauert die erste Vorbereitung 14 statt 10 s, damit die Begrüßung nicht von „Und halten …“ abgeschnitten wird. Die Vorbereitungen vor weiteren Übungen (8 s mit Erklärung bei Lo-Fi) sind unverändert und können ähnlich knapp sein.
### Lo-Fi: Musik weg nach der ersten Ansage (14.12.)
Vermutung (iPhone, nicht bestätigt): iOS pausiert das stille Hintergrund-Audio (`silentEl`, hält die Audio-Sitzung auf „Wiedergabe“), sobald die Sprachausgabe startet. Dann stummt der Stummschalter die Web-Audio-Musik (Lo-Fi/Wellness). Maßnahme in beiden Versionen: `rearmIOSAudio()` startet `silentEl` und den Audio-Kontext wieder, wenn sie während einer Runde pausiert werden (Ereignis `pause`, zusätzlich am Ende jeder Ansage). Nach „Beenden“/Ende der Runde bleibt es bewusst aus. Im Browser getestet: von außen pausiertes `silentEl` läuft nach <= 0,4 s wieder.
Zweiter Versuch (14.12.): Musik war nach `rearmIOSAudio` weiterhin weg. Recherche: bekanntes WebKit-Problem, `speechSynthesis` kappt Web-Audio auf iOS (WebKit 218815, 278598; iOS-26-PWA-Audio: 291892), keine bestätigte Lösung. Neu `kickMusic()`: 300 ms nach jeder Ansage (nur Lo-Fi bzw. Lo-Fi/Wellness) `suspend()` und `resume()`, danach bei Bedarf nach 1,2 s und 2,6 s erneut `resume()`. Hilft das nicht: Musik als `<audio>`-Element (vorgerendertes WAV) statt Web Audio abspielen, so wie es bei Podcasts funktioniert.
Dritter Versuch (14.12.), größere Änderung: Auch `kickMusic` brachte nichts (Musik blieb nach der ersten Ansage weg). Lo-Fi (Morgendehnen) und Lo-Fi/Wellness (Schmieren-Dehn) werden jetzt einmal beim Start mit einem `OfflineAudioContext` vorab berechnet (Lo-Fi 27 s, Wellness 32 s Schleife, 22 kHz mono, als WAV-Blob) und über das schon entsperrte `silentEl`-Audio-Element abgespielt (wie die Podcasts). Das Web-Audio-Original bleibt als Rückfall (`startMusicWA` usw.), falls das Berechnen oder Abspielen scheitert. Folgen: kein Absenken (Ducking) der Musik mehr während der Ansage (Lautstärke von Audio-Elementen ist auf iOS nicht regelbar); Pause/Weiter und Stumm steuern das Element direkt. Der Gong bleibt Web Audio. Falls der Gong dann fehlt/aussetzt, wäre er der nächste Kandidat für eine Audiodatei.
Vierter Versuch (14.12.): Auch als Audiodatei war die Musik nach der ersten Ansage weg. Befund im Test: Die Musik startete erst ca. 0,3 s nach Beginn der ersten Ansage (Berechnung) und lief dann während der Sprache weiter. Jetzt wie beim Podcast: Musik wird während jeder Ansage angehalten (`musicHeld`) und danach wieder gestartet; startet die Berechnung erst während einer Ansage, beginnt die Musik erst danach. Außerdem zeigt eine kleine graue Statuszeile im Ablauf (nur bei Lo-Fi/Wellness) „v4 · Musik-Datei läuft/pausiert/PAUSIERT“ bzw. „Web-Audio …“, damit man am Handy sieht, ob die neue Version läuft und was der Ton tut. Folge: Bei Lo-Fi (viele Ansagen) ist die Musik zwischen den Ansagen zu hören, nicht darunter.
Fünfter Versuch (16.12.): (1) Podcast/Radio werden bei Ansagen nicht mehr pausiert, sondern nur stummgeschaltet (`podHold`/`podRelease`; `muted` geht auf iOS, `volume` nicht). Grund: Beim Start wurde der noch nicht geladene Podcast pausiert und danach per `play()` ohne Tipp-Geste fortgesetzt, das iOS ablehnt/verzögert. Folge: Der Podcast läuft während der Ansage unhörbar weiter (ein paar Sekunden fehlen), Radio ohne Neuverbinden. (2) Wächter (1x pro Sekunde): kommt nach einer Ansage kein `onend` (Safari), holt er Musik und Podcast nach 2,5 s zurück. (3) `play()`-Fehler der Lo-Fi-Musik werden nicht mehr verschluckt: ein zweiter Versuch nach 0,5 s und Anzeige „Fehler: …“ in der Statuszeile (jetzt „v5“). Nicht geändert: 80-ms-Pause zwischen cancel() und speak() (war Teil der zurückgenommenen Änderungen vom 14.12.), Länge der ersten Lo-Fi-Ansage.
Sechster Versuch (16.12.): Auf dem iPhone kam bei Meditation UND Nachrichten sofort „Die Folge ist zu Ende – es läuft Lo-Fi“. Die Datei ist in Ordnung (Meditation: 8,3 MB, Range-Download mit iPhone-Kennung ok), also meldet iOS das Ereignis `ended` zu früh. Jetzt: Liegt `ended` mehr als 5 s vor dem Ende der Folge (Dauer > 30 s), wird der Podcast bis zu 3-mal neu gestartet statt auf Lo-Fi zu wechseln; sonst steht „(x von y s)“ im Hinweis. Statuszeile (v6) zeigt jetzt auch bei Podcast/Radio: läuft/PAUSIERT, Sekunde von Dauer, stumm, Fehlercode, Neustart-Zähler.
Siebter Versuch (16.12., v7), Befund aus iPhone-Screenshots der Statuszeile: Bei Nachrichten/Welt/Radio stand der Podcast die ersten ca. 30 s auf „PAUSIERT · stumm“ (Dauer bekannt, also geladen), erst der 30-s-Notfall-Timer gab ihn frei. Deutung: iOS pausiert den Podcast, sobald die Sprachausgabe startet, und meldet das Ende der Ansage (`onend`) nicht rechtzeitig. Bei der Meditation kam „zu Ende (0 von 0 s)“, die Datei war nie geladen (Server ok, auch mit AppleCoreMedia-Kennung). Maßnahmen: (1) Hold-Dauer nach Textlänge (3,5 s + 90 ms/Zeichen, max. 30 s) statt 30 s; (2) `podKick()` = stilles `play()` ohne Lo-Fi-Rückfall; (3) Wächter startet einen ungewollt pausierten Podcast jede Sekunde neu (nicht während Ansage-Hold/Pause); (4) `ended` gilt nur als echtes Ende, wenn Dauer > 30 s und Position ≥ Dauer − 5 s; sonst bis zu 3-mal `load()`/`play()`; (5) Statuszeile zeigt zusätzlich `rs<readyState>`.
### Zurückgenommen (16.12.): alle Ton-Versuche vom 14.–16.12.
Nach sieben Versuchen (Warteschlange, Gong als Datei, Watchdogs, Musik als Audiodatei, Podcast stummschalten statt pausieren, Statuszeile v4–v7) ging auf dem iPhone weiterhin vieles nicht. Beide Apps stehen wieder auf dem Stand von Commit 43f397c (12.11., vor allen Ton-Änderungen) plus der längeren ersten Vorbereitung bei Lo-Fi/Wellness (14 s). Die Statuszeile ist damit auch weg. Nächster Schritt: nicht mehr raten, sondern auf dem iPhone mitlesen (Safari-Webinspektor oder eine eingebaute Protokoll-Anzeige), um zu sehen, was iOS bei Sprache/Audio wirklich meldet.
### Debug-Protokoll (21.12.)
Nur in `index.html` (Morgendehnen). Mit `?debug` hinter der Adresse (https://littlebirb.github.io/morgendehnen/?debug) erscheint unten eine Protokoll-Anzeige (Kopieren / Leeren / Klein-Groß). Sie ändert keine Ton-Logik, sondern hängt sich nur an: `speechSynthesis.speak/cancel` und deren Ereignisse (start/end/error), alle Audio-Elemente (play/pause/ended/error/waiting …, `play()`-Ergebnis), AudioContext-Zustand, `audioSession`, Sichtbarkeit der Seite und alle 2 s eine Zustandszeile (Schritt, Sprache, Podcast, stilles Element, Kontext, Modus). Ziel: auf dem iPhone sehen, was iOS wirklich meldet, statt zu raten.
### Messung auf dem iPhone und Reparatur (21.12.)
Das Debug-Protokoll (iOS 18.7, 73 Stimmen) zeigte: (1) ca. 1,8 s nachdem eine Ansage beginnt, pausiert iOS das stille Audio-Element und setzt den AudioContext auf „interrupted“. Nach dem Ende der Ansage startet nichts wieder, bis die Seite verlassen wird (bei Lo-Fi ist das die verschwundene Musik; bei Podcasts startet `podResume()` sie, deshalb ging Nachrichten mit Gong). `resume()`/`play()` ohne Tipp-Geste direkt nach Ansage-Ende funktionieren (belegt im Nachrichten-Protokoll). (2) `cancel()` während einer laufenden Ansage, direkt gefolgt von `speak()`, wird von Safari verschluckt („Sprache end“ ohne „start“; „Seite wechseln“ wurde nicht gesprochen). Reparatur nur in `index.html` (Morgendehnen): `rearmAudio()` nach jedem Ansage-Ende und alle 1,5 s, wenn nicht gesprochen wird (AudioContext `resume()`, stilles Element `play()`); `say()` wartet 150 ms zwischen `cancel()` und `speak()`, aber nur wenn gerade gesprochen wurde. Schmieren-Dehn noch nicht angepasst (gleiche Ursache zu erwarten). Beobachtet: Die Begrüßung dauert auf dem iPhone ca. 10 s, „Pod“-Start ist durch die Ansage (ca. 7 s) verzögert.
### Lo-Fi wieder als Audiodatei (21.12.)
Zweites Protokoll (iPhone): Podcasts laufen jetzt (Wiederstart nach Ansage klappt), Lo-Fi aber weiter „buggy“. Im Protokoll meldete der AudioContext nach der Ansage „running“, ob die Web-Audio-Musik dann auch hörbar ist, ist unsicher (bekanntes iOS-Verhalten); Audio-Elemente wie der Podcast starten dagegen belegt wieder. Deshalb Lo-Fi wie am 14.12. vorab mit `OfflineAudioContext` berechnen (27 s Schleife, WAV-Blob) und über das stille Audio-Element abspielen (`silentEl.src` getauscht). Diesmal ohne Halte-Logik: iOS pausiert das Element selbst, `rearmAudio()` startet es nach der Ansage wieder (so wie `stumm play() ok` im Protokoll). Web Audio bleibt als Rückfall und für den Gong. Nur Morgendehnen; Schmieren-Dehn folgt, wenn es auf dem iPhone klappt.
### Drittes Protokoll (21.12., v8)
Die Lo-Fi-Datei läuft auf dem iPhone (stilles Element wird getauscht, `t` läuft bis 27 s und springt auf 0; Wiederstart nach Ansage klappt, z. B. 23,7 s und 54,3 s). iOS pausiert sie nicht bei jeder Ansage, aber z. B. beim „Und halten“ und „Noch zehn Sekunden“. Die Begrüßung dauert ca. 14,5 s und wurde von der nächsten Ansage bei 16,2 s abgebrochen („Sprache error canceled“): erste Lo-Fi-Vorbereitung jetzt 19 s. Test: `?debug&ambient` setzt `navigator.audioSession.type = "ambient"` statt „playback“ (mischt mit Sprache, ggf. aber vom Stummschalter stumm); das Protokoll zeigt `as:` und ob iOS die Musik dann noch bei Ansagen pausiert.
### Viertes Protokoll (21.12., v9)
Rückmeldung: Bei Lo-Fi läuft die Musik, aber keine Sprachansage und nie ein Gong hörbar; „doppelt“ laufende Musik nach „interrupted“; mit `?ambient` ist alles still (Protokoll zeigt trotzdem „läuft“, typisch Stummschalter: der iPhone-Stummschalter ist vermutlich an, nur die Sitzung „playback“ umgeht ihn; `?ambient` ist damit keine Lösung). Hypothese: Läuft die Musik im selben Element wie das stille Halte-Audio und spielt gleichzeitig, wird die Sprache nicht hörbar; beim Podcast klappt es, weil er während der Ansage pausiert und das stille Element weiterläuft. Änderung: Lo-Fi-Musik läuft in eigenem Element `musicEl` (das stille `silentEl` bleibt unberührt), pausiert bei jeder Ansage (`musicHold`) und startet danach wieder (`musicRelease`, `rearmAudio`, Wächter nach 2,5 s). Offen: Ursache des „Doppelt“ (möglich: zweiter Tab/Home-Symbol mit alter Version läuft noch; Safari zeigte „2“ Tabs), Gong in Lo-Fi gibt es in diesem Stand nicht.
### Stummschalter (21.12., v10)
Nutzerin hat den iPhone-Stummschalter immer an. Befund: Musik/Podcast (Audio-Elemente) hörbar, Sprachansage und Gong nicht; mit Sitzung „ambient“ alles still. iOS unterbricht ca. 1,8 s nach Beginn jeder Ansage das stille Audio und den AudioContext (`interrupted`), vermutlich läuft die Sprache dann in einer eigenen Sitzung, die der Stummschalter stummt (früher offenbar nicht, evtl. seit iOS-Update). Test-Schalter: `?debug&as=<typ>` setzt `navigator.audioSession.type` (z. B. `play-and-record`, `transient-solo`, `transient`, `playback` ist Standard). Ziel: einen Typ finden, bei dem die Sprache mit Stummschalter hörbar ist. Hinweis: `play-and-record` könnte die Mikrofon-Anzeige/-Berechtigung auslösen; im Protokoll zeigt `as:` den aktiven Typ.
### v11 (21.12.): Stummschalter-Hinweis und Modus „Eigene Musik“
Befund: Mit Stummschalter auf „laut“ funktioniert alles (Nutzerin bestätigt, Debug-Lauf). Die Sitzungstypen `?as=play-and-record/transient-solo/transient` halfen bei „stumm“ nicht; Safari kann Sprachausgabe nicht am Stummschalter vorbeiführen. Änderungen: (1) Lo-Fi zeigt vor dem Start einen Hinweis „Stummschalter auf laut“, Start erst nach „OK“ (Abbrechen möglich). (2) Neuer Modus „Eigene Musik (z. B. Spotify)“: Sitzung „ambient“, kein stilles Halte-Audio, Gong + kurze Ansage wie bei Nachrichten (die Ansage ist dort sprachbasiert und braucht ebenfalls den Schalter auf „laut“). Kein Gong bei Lo-Fi (Entscheidung Nutzerin).
### Schmieren-Dehn nachgezogen (21.12.)
Übernommen aus Morgendehnen v9–v11: Ansage wird nach cancel um 150 ms verzögert, `rearmAudio` + Wächter (setzt Audio nach der Ansage fort), Musik (Wellness und Lo-Fi-Rückfall) als vorab berechnete Audiodatei in eigenem Element, pausiert bei Ansagen wie der Podcast, erste Vorbereitung bei Musik 19 s, Hinweis „Stummschalter auf laut“ vor Wellness (Start erst nach OK). Der Modus „Nichts – meine eigene Musik“ gab es dort schon. Kein Debug-Panel in Schmieren-Dehn. Auf dem iPhone noch ungetestet.
### Eigene Musik (21.12.)
Test der Nutzerin: Mit ausgeschalteter Sprachansage läuft Spotify weiter, mit Sprache geht Spotify nach ca. 3 s aus (iOS pausiert andere Apps, sobald die Sprachausgabe hörbar wird). Deshalb gibt es im Modus „Eigene Musik“ (Morgendehnen) keine Sprachausgabe mehr, nur den Gong (am Start, bei Pausenbeginn und -ende, am Schluss). Hinweistext vor dem Start nennt dort nur den Gong. Schmieren-Dehn („Nichts“) hat dieselbe Sprach-Ansage und ist noch nicht angepasst.
### Schmieren-Dehn: Nichts nur mit Gong (21.12.)
Wie bei Morgendehnen (dort von der Nutzerin auf dem iPhone bestätigt): Im Modus „Nichts – meine eigene Musik“ keine Sprachausgabe mehr, nur Gong (Start, Pausenbeginn, Pausenende, Schluss), damit Spotify weiterläuft. Hinweistext vor dem Start nennt nur den Gong. Auf dem iPhone in Schmieren-Dehn noch ungetestet.
### Schmieren-Dehn: Ansage fehlt am Anfang (21.12., S2)
Protokoll S1 (iPhone, sofort nach dem Öffnen getippt): speak() bei 2,6 s, „Sprache start“ sofort, dann nie „Sprache end“ bis zum Abbruch bei 19,7 s; Nutzerin hörte die Anfangsansage nicht. Vermutung: Die Vorberechnung der Wellness-Musik (64 s, 22 kHz) lief noch und bremste die Sprachausgabe. Änderung: Wellness-Datei nur 32 s (8 Takte), 16 kHz, Vorberechnung schon 0,4 s nach dem Laden. Gemessen am Rechner: Rechenzeit 745 ms → 148 ms. Auf dem iPhone ungetestet; Debug-Kopf „S2“.