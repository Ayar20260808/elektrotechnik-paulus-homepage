# Arbeitsstand — Homepage Elektrotechnik Paulus

Stand: 10.09.2026 · Branch `claude/home-page-rdyw91`
**Zweiter Name fuer denselben Stand:** `claude/gracious-einstein-kd9y44`
(am 10.09.2026 vorgespult, beide zeigen auf denselben Commit)
Aktueller Commit: `git log --oneline -1` fragen, nicht hier nachschlagen —
eine fest eingetragene Nummer veraltet mit dem naechsten Commit.

**Diese Datei ist die einzige Quelle der Wahrheit.** Sie ersetzt die früheren
`PROJEKTSTAND.md` und `CHAT-ZUSAMMENFASSUNG.md`, die drei verschiedene und
teilweise falsche Stände behauptet haben.

Eine KI-Sitzung hat kein Gedächtnis. Was hier nicht steht, ist beim nächsten
Mal weg. Deshalb: **nach jedem erledigten Punkt hier zwei Zeilen nachtragen und
committen** — nicht erst am Ende der Sitzung. Sitzungen enden abrupt, und wer
erst am Schluss schreibt, verliert den Schluss.

---

## 1. Wo alles liegt

| | |
|---|---|
| Repository | `Ayar20260808/elektrotechnik-paulus-homepage` |
| Arbeitsbranch | `claude/home-page-rdyw91` — **gleichwertig:** `claude/gracious-einstein-kd9y44`, seit 10.09.2026 derselbe Commit |
| Vorschau (dieser Branch) | `https://ayar20260808.github.io/elektrotechnik-paulus-homepage/vorschau/claude-home-page-rdyw91/` |
| Fertige Seite (`master`) | `https://ayar20260808.github.io/elektrotechnik-paulus-homepage/` |
| Hostinger-Testadresse | `https://magenta-crocodile-313036.hostingersite.com/` |
| Zieladresse | `https://elektrotechnik-paulus.de` — **seit 03.09.2026 bei Hostinger**, Domain dort registriert |
| Uebergabe an eine neue Sitzung | `docs/UEBERGABE.md` — fertiger Prompt zum Kopieren |

`master` steht bei `250809a` und hat **keine eigenen Commits**; der
Arbeitsbranch liegt 198 Commits davor (nachgezaehlt am 10.09.2026 mit
`git rev-list --count origin/master..HEAD`). Ein Vorspulen waere also sauber
moeglich. Ob und wann gemergt wird, ist offen (siehe Abschnitt 5).

---

## 2. Aufbau

Statisches HTML/CSS/JS. Kein Framework, kein Build-Schritt, keine
Abhaengigkeiten.

Zehn Seiten: `index.html` plus neun `leistung-*.html`. **CSS und JavaScript
stehen inline in jeder einzelnen Datei und sind ueber alle zehn dupliziert.**
Jede Aenderung an Kopf, Fusszeile, Menue oder an einem gemeinsamen Skript muss
in alle zehn — und danach nachgewiesen werden, dass sie ueberall bytegleich
angekommen ist.

Dazu:

| Datei / Ordner | Inhalt |
|---|---|
| `kontakt.php` | Eigener Mailversand per SMTP, ohne Composer |
| `kontakt-konfig-beispiel.php` | Vorlage fuer die Zugangsdaten |
| `marke.css` | Farben `#232F3B` / `#FFD700`, laedt IBM Plex Sans lokal aus `schriften/` |
| `skyline-koeln.svg` | Koelner Silhouette, als Maske in Kopf und Fusszeile |
| `elektrosymbole/` | 169 PNG-Symbole plus `manifest.json` |
| `schriften/` | Drei woff2-Dateien plus `LIZENZ.txt` |
| `png/` | Zwei grosse Logo-Fassungen fuer Vorschaubilder |

### Abschnitte der Startseite

Wechselt bewusst zwischen dunkel und hell: Hero (dunkel) · Vertrauensleiste
(hell) · Leistungen (dunkel, Planhintergrund mit Symbolanimation) · Marken
(weiss, Laufband) · Unsere Kunden (dunkel) · Aus dem Arbeitsalltag (weiss,
Bilderband) · Ablauf (hellgrau) · Referenzen (weiss) · Bewertungen (hellgrau) ·
Ansprechpartner (weiss) · Kontakt (hellgrau).

---

## 3. Die beweglichen Teile

### 3.1 Hero-Bilderfolge

**Neun** Bildebenen uebereinander, sichtbar ist immer genau eine. Alle
**3,5 Sekunden** wechselt die aktive Ebene (`setInterval(..., 3500)`, im Quelltext
nachgelesen -- die frueher hier stehenden „vier Sekunden" waren falsch),
Ueberblendung 1,1 s, dazu ein Zoom ueber dieselben 3,5 s. Bildebene Deckkraft
`.86` auf dem Rechner, `1` unter 1000 px. Ein voller Umlauf dauert damit
31,5 Sekunden.

**Regel fuer die Reihenfolge: nie zwei Mitarbeiterfotos hintereinander.**
Zwischen jedem Foto mit Menschen steht eines ohne -- Sachfoto, Mitarbeiter,
Sachfoto. Vier der neun Bilder zeigen Menschen, sie stehen deshalb auf den
Plaetzen 1, 3, 5 und 7; auch der Umlauf von Platz 8 auf Platz 0 trifft kein
zweites Menschenfoto.

Reihenfolge (Stand 27.09.2026), dahinter `data-deckung / data-quer`, eine
abweichende Bildlage, wo eine gesetzt ist, und das Motiv:

    0  hero-echeck.jpg        0.74 / 0.74                      E-Check-Zeichen
    1  hero-0.jpg             0.68 / 0.66    Lage 20% center   Irfan
    2  hero-eauto.jpg         0.71 / 0.66                      Wallbox am Auto
    3  hero-kabel.jpg         0.70 / 0.66    Lage center top   Leon
    4  hero-solar.jpg         0.68 / 0.66                      Solaranlage
    5  hero-tiefenerder.jpg   0.65 / 0.62    Lage 12% center   Paulus
    6  waermepumpe-hero.jpg   0.74 / 0.70                      Waermepumpe
    7  hero-montage.jpg       0.62 / 0.66    Lage 12% top      zwei Mitarbeiter
    8  hero-4.jpg             0.74 / 0.70                      Lampen

**Seit 30.09.2026 deckt am Handy gar nichts mehr ab -- die Schrift traegt
ihren eigenen Ring.** Um jeden Buchstaben liegen acht versetzte, unscharfe
Kopien im Abstand von 2,5 px, darueber drei weite, schwache Schatten. Dadurch
ist nur noch die Flaeche unmittelbar am Zeichen dunkel, dazwischen steht das
Foto frei. Gemessen ueber alle neun Motive bei 390 und 360 px, Uebergaenge im
Test abgeschaltet:

    Loesung                     Hero sichtbar   Vorzeile   Ueberschrift
    Flaeche hinter dem Text         105,8         5,73:1      7,46:1
    nur weiche Schatten             121,8         1,55:1      3,85:1
    Ring 2,5 px + Schatten          118,1         5,10:1     19,36:1

Die mittlere Zeile ist der Grund fuer den Ring: weiche Schatten allein machen
das Foto am hellsten, lassen die gelbe Vorzeile auf dem fast weissen
E-Check-Motiv aber auf 1,55:1 fallen -- unlesbar. Mit dem Ring kommt das Foto
immer noch 12 Prozent heller an als mit der Flaeche, die Ueberschrift wird von
7,46:1 auf 19,36:1 deutlicher, und **kein einziger der 36 Messwerte liegt
unter 4,5:1**. Kein `-webkit-text-stroke`: eine Kontur frisst die Buchstaben
von aussen an, und `paint-order: stroke fill` dreht das nicht in jedem Browser
um. Ein Schatten liegt immer hinter dem Zeichen.

**Der Absatz darunter beschreibt den Stand vom 27.09.2026 und ist ueberholt.**

**Am Handy deckte seit 27.09.2026 nur noch der Textkasten ab.** Vorher lag ein
Verlauf ueber dem halben Bild; das Foto kam mit 63 bis 121 von 255 an und sah
ausgewaschen aus. Der Grund war nie der Verlauf, sondern die gelbe Vorzeile:
sie braucht 4,5:1, und das bekommt man ueber einem hellen Foto nur mit viel
Deckung. Jetzt liegt die Deckung auf `.hero-text`, einer Huelle um Vorzeile
und Ueberschrift; das uebrige Bild bekommt nur noch einen leichten Schleier
von 0,16 bis 0,34 gegen Blendung. Gemessen bei 390 px, je Bild:

    hero-echeck        121 -> 147        hero-tiefenerder    64 ->  70
    hero-0              87 -> 105        hero-montage        89 -> 103
    hero-eauto          69 ->  76        waermepumpe-hero    93 -> 111
    hero-kabel          63 ->  72        hero-4              84 -> 103
    hero-solar          75 ->  85

Jedes Bild wurde heller, im Mittel um 17 Prozent. Der Kontrast stieg dabei
mit: mindestens 7,02:1 statt der frueher gemessenen 4,83:1. Beides zugleich
geht, weil die dunkle Flaeche jetzt genau dort sitzt, wo sie gebraucht wird.

**Dabei musste zweierlei umziehen:** Das Skript setzt `--hero-deckung` und
`--hero-quer` jetzt auf `.hero` statt auf `.hero-overlay` -- nur von dort
erben sie beide Kinder. Und die weiche Ueberblendung der beiden Werte musste
mit umziehen: an einem Kind deklariert liefe sie ins Leere, weil sich dort
nur der geerbte Wert aendert. Nachgemessen waehrend eines Wechsels:
0,624 0,636 0,659 0,686 0,712 0,731 0,739 -- es blendet, es springt nicht.

**Wozu die Bildlage gut ist.** Der Hero schneidet zu (`background-size:cover`).
Auf breiten Schirmen ist das Bild breitenbegrenzt -- dort aendert eine
waagerechte Lage **nichts**, es wird oben und unten geschnitten. Am Handy ist
es hoehenbegrenzt, dort schneidet der Browser links und rechts ab, und erst
dort wirkt die Lage. Gemessen am 19.09.2026 bei 390 px Fensterbreite, welcher
Ausschnitt der 1600 px breiten `hero-tiefenerder.jpg` ankommt:

    50 % (Voreinstellung)   x  548 .. 1053
    12 %                    x  178 ..  682
    19 %                    x  246 ..  751
    25 %                    x  304 ..  809

Der scharfe Kern des Bildes liegt bei x 180 bis 735. Mit der Voreinstellung
kamen davon nur 187 von 555 Pixeln an -- der Mann stand am linken Rand und war
fast weggeschnitten. Mit 12 % sind es 502 von 555.

**Senkrecht ist es umgekehrt.** Am Handy ist das Bild hoehenbegrenzt, dort hat
eine senkrechte Lage **keinen** Spielraum -- `top`, `center` und `30%` liefern
dasselbe Bild. Auf dem Rechner wirkt sie. Bei `hero-montage.jpg` steht deshalb
`12% top`: der obere Mitarbeiter steht am oberen Bildrand und wurde mit
`center` bei 1440 px abgeschnitten (sichtbar war nur y 139..761 von 900).

**`data-deckung` und `data-quer` sind keine Geschmackswerte.** Sie steuern, wie
stark der dunkle Verlauf ueber dem Textband deckt -- je heller das Motiv, desto
mehr braucht die Schrift. Statt zu raten laesst sich das messen: Bild im
Browser auf ein Canvas zeichnen, im Bereich 20-78 % der Hoehe die mittlere
Helligkeit und den Anteil heller Pixel (Luminanz > 180) bestimmen, dann gegen
die bekannten Werte einordnen. Gemessen am 04.09.2026:

    hero-solar          89,5    3,4 % hell    0.68 / 0.66
    hero-4             111,7   26,9 %         0.74 / 0.70
    hero-eauto         113,4   22,8 %         0.71 / 0.66
    hero-0             113,5    9,9 %         0.68 / 0.66
    waermepumpe-hero   134,0   25,3 %         0.74 / 0.70   <- daraus abgeleitet
    hero-echeck        240,7   92,5 %         0.74 / 0.74

Der helle Flaechenanteil sagt mehr als der Mittelwert: `hero-0` und
`hero-eauto` haben fast dieselbe mittlere Helligkeit, aber unterschiedliche
Werte -- der Unterschied liegt im Anteil heller Flaechen.

Unter 1000 px laeuft der Verlauf **senkrecht**, weil der Text dort ueber die
volle Breite geht und sonst ueber der hellen rechten Seite stuende. Vorher lag
der Kontrast am Handy bei 2,3 : 1.

Die Deckung ist inzwischen pro Foto gemessen: der Verlauf deckt nur noch das
Textband ab und laeuft oben und unten auf 0,30 aus.

### 3.2 Symbolanimation (Leistungen, Kunden, Kontakt)

Ein Modul, mehrfach aufgerufen:

```js
symbolFlaeche({ bg, karten, kopf, raster })
```

Auf `index.html` zweimal (`#leistungen`, `#kontakt`), auf jeder
`leistung-*.html` einmal (`#angebot`). Jede Flaeche laeuft unabhaengig.

- **Plaetze:** Best-Candidate-Sampling — pro Punkt 300 Kandidaten wuerfeln, den
  am weitesten entfernten nehmen. Gleichmaessig ohne Raster.
- **Frei bleiben** Karten und Ueberschriften. Bei der Ueberschrift wird die
  tatsaechliche Textbreite je Zeile gemessen (`Range.getClientRects()`), nicht
  der volle Block.
- **Groesse schwankt:** bei 1024–1200 px sind die Fugen zu schmal fuer 54 px.
  Wird schrittweise reduziert 54 → 46 → 40 → 34 px.
- **Ohne Wiederholung:** Ziehen ohne Zuruecklegen aus einem gemischten Stapel
  aller 169 Indizes.
- **Lebenszyklus je Platz:** 1400 ms einblenden, 1500 ms stehen, 220 ms
  ausblenden, 600 ms Pause. Startversatz gestreut, damit nichts im Gleichtakt
  blinkt.
- **Verzoegerte Messung:** Ein IntersectionObserver wartet die Einfahrt der
  Karten ab und misst erst 850 ms spaeter. Sonst landen Symbole an der noch
  nicht fertigen Kartenposition und liegen danach auf der Karte.

### 3.3 Leistungskarte beim Ueberfahren

Waechst um 20 Prozent (`SCALE = 1.2`), zeigt das Foto vollstaendig, klappt
sechs Detailpunkte aus.

- **Schrift wird zurueckgerechnet** — Schriftgroessen und Abstaende durch
  denselben Faktor geteilt, sonst zoege die Skalierung den Text mit auf.
- **Rasterhoehe eingefroren** in `--ep-hoehe`, dazu `contain:size`. Ohne das
  gab die Zeile bei 1024 px um 28 px nach.
- **Auswahl folgt der Ruheposition**, nicht dem Element unter dem Zeiger.
  Vorher hielt das verlaengerte Feld den Zeiger fest.
- **Aus unter 768 px**, bei einspaltigem Raster und bei abgestellter Bewegung.

### 3.4 Bilderband „Aus dem Arbeitsalltag"

18 verschiedene Bilder (nachgezaehlt am 13.10.2026; die frueher hier stehenden
13 waren veraltet), **jedes zweimal eingebunden** (das Band wird
verdoppelt, damit es nahtlos umlaeuft) — 36 Bildplaetze. Laufzeit steht in
`.marquee-track.slow{animation-duration:167s}`. Am 13.10.2026 kamen drei
eigene Projektfotos dazu (Haus, Klingelanlage, Wolf-Waermepumpe); die
Laufzeit wurde dafuer von 140 auf 168 s verlaengert (140 x 18/15), damit
das Tempo gleich bleibt. Danach wurde das Hausfoto hoeher geschnitten
(1,6:1 statt 2:1, mit Himmel); die Bandhaelfte schrumpfte bei 1440 px von
2844 auf 2812 px, die Laufzeit deshalb 168 x 2812/2844 = 166 s.
Noch einmal enger geschnitten (Haus fuellt die Breite, 1,73:1): Bandhaelfte
2823 px, Laufzeit 166 x 2823/2812 = 167 s.

Das Band wurde auf Wunsch um ein Fuenftel hoeher gemacht, die Laufzeit blieb
gleich — dadurch laeuft es **19,7 % schneller** als vorher. 168 s wuerden das
alte Tempo wiederherstellen. **Ungeklaert, ob das gewuenscht ist** (siehe
Abschnitt 5).

---

## 4. Getroffene Entscheidungen

Damit sie nicht in jeder Sitzung neu erfragt werden.

| Datum | Entscheidung | Begruendung |
|---|---|---|
| 01.11.2026 | Bilderband „Aus dem Arbeitsalltag“ so breit wie die Kundenkacheln: `#kunden > .bilderband` mit seitlichem Abstand `clamp(20px,5vw,72px)` wie `.kunden-grid`, statt von Kante zu Kante. Alle Breiten. | Nutzerwunsch: volle Breite sah schlecht aus. Gemessen linke/rechte Kante Band = Kacheln: 2560 72/2473, 1920 72/1833, 1440 72/1353, 901 45/841, 390 20/355. Band am Rechner weiter buendig unten. Kein Querscrollen. |
| 01.11.2026 | Markenband und Bilderband getauscht: Markenband jetzt am Ende von „Unsere Kunden“, Bilderband unter „So arbeiten wir“. Beide Baender so breit wie der Kopf (`width:var(--inhalt-breite)` wie `.nav-inner`, mittig). `#ablauf` zieht jetzt `--band-bilder-hoehe` ab, Handy-Reihenfolge `.seitenfolge > .bilderband`. | Nutzerwunsch: unter den Kundenkacheln zu viele Bilder hintereinander. Gemessen Bandkanten = Kopf: 2560 493/2053, 1920 273/1633, 1440 33/1393, 1280 64/1201, 901 45/841, 390 20/355. Kunden 1120 = 1223 - 103 (Kopf klein), Ablauf+Bilderband 1123. |
| 01.11.2026 | Bandbreite korrigiert: beide Baender wieder ueber die volle Fensterbreite wie der Kopf-Balken (Regel `width:var(--inhalt-breite)` entfernt). Tausch der Plaetze bleibt. | Nutzer meinte die Breite des Kopf-Balkens, nicht die des Kopfinhalts; schmal wirkte abgeschnitten. Gemessen Band = header: 2560 0/2545, 1920 0/1905, 1440 0/1425, 901 0/886, 390 0/375. Kein Querscrollen. |
| 01.11.2026 | Bilderband so hoch wie der Kopf (`--band-bildhoehe` = Kopfhoehe minus Luft und Schrift) und unten auf die Kontaktseite ueber die Fusszeile verschoben; `#ablauf` fuellt allein einen Bildschirm, `#kontakt` zieht Band und Fusszeile ab. Ab 1101 px: Kontakt in Kopfinhaltsbreite, Text .55fr / Formular 1.45fr, Formular dreispaltig (Vorname/Nachname/E-Mail, Telefon/Anliegen, Nachricht/Fotos), Rand 36 statt 84 px. Handy: Band nach Kontakt (order 4). | Nutzerwunsch: Band zu hoch, gehoert ans Seitenende ueber das Impressum, Formular breiter (Variante gewaehlt). Gemessen: Band 105 px bei Kopf 103; Kontakt+Band+Fusszeile 1123 bei Bildschirm 1120 (2560x1223); bei 1920x1000 1137 statt 897, dort wird gescrollt. Formular 572 statt 647 px hoch. Kein Querscrollen. |
| 01.11.2026 | Baender zurueck: Bilderband (so hoch wie der Kopf) wieder am Ende von „Unsere Kunden“, Markenband wieder unter „So arbeiten wir“; Kontaktseite endet mit der Fusszeile. `#ablauf` zieht wieder `--band-marken-hoehe` ab, `#kontakt` nur noch die Fusszeile. Handy: Markenband vor Ablauf (order 1). | Nutzerwunsch: Fotoband gehoert zu den Kunden; Platz des Markenbands per Rueckfrage gewaehlt. Gemessen 2560x1223: Bilderband 105 px, Kunden 1120, Ablauf+Markenband 1123, Kontakt+Fusszeile 1120 je bei Bildschirm 1120. Kein Querscrollen. |
| 01.11.2026 | Baender erneut getauscht: Markenband am Ende von „Unsere Kunden“, flaches Bilderband unter „So arbeiten wir“. Beide ueber die volle Fensterbreite wie der Kopf-Balken (per Rueckfrage bestaetigt). `#ablauf` zieht `--band-bilder-hoehe` ab, Handy: Bilderband vor Ablauf (order 1). | Nutzerwunsch. Gemessen Band = header: 2560 0/2545, 1920 0/1905, 901 0/886, 390 0/375. 2560x1223: Kunden 1120, Ablauf+Bilderband 1123 bei Bildschirm 1120. Kein Querscrollen. |
| 01.11.2026 | „So arbeiten wir“ groesser und ausfuehrlicher: Schritt-Ueberschrift 24 statt 19 px, Text 17 statt 15 px, Spaltenabstand 40 statt 28 px. Schritt 03 heisst „Faires Angebot“ statt „Festes Angebot“: faires, schriftliches Angebot, jede Position nachvollziehbar, gegebenenfalls mit Hinweis auf Foerderungen. Schritte 01, 02, 04 ausfuehrlicher. | Nutzerwunsch: kein „festes“ Angebot versprechen. Gemessen 2560x1223: Ablauf+Bilderband 1123 bei Bildschirm 1120, passt weiter. Kein Querscrollen. |
| 01.11.2026 | „So arbeiten wir“ ab 1101 px so breit wie der Kopfinhalt (`#ablauf > .wrap` mit `width:var(--inhalt-breite)`), wie der Kontakt. | Nutzerwunsch: auf grossen Bildschirmen wirkte der Abschnitt klein. Gemessen Schritte = Kopfinhalt: 2560 493/2053, 1920 273/1633, 1440 33/1393, 1101 55/1031. Ablauf+Bilderband 1123 bei Bildschirm 1120. Kein Querscrollen. |
| 01.11.2026 | Texte Schritt 03/04: „Sie bekommen ein schriftliches Angebot, in dem jede Position nachvollziehbar ist.“ (ohne doppeltes „fair“, Hinweis auf Foerderungen bleibt); Schritt 04 „Nach der Einweisung uebergeben wir Ihnen die Anlage mit Protokoll.“ | Wortlaut vom Nutzer. |
| 01.11.2026 | Koeln-Silhouette in der Fusszeile entfernt (`footer.legalbar::before` geloescht), im Kopf bleibt sie. | Nutzerwunsch: zweimal sieht nicht gut aus. Gemessen: Fusszeile ::before = none, Kopf ::after weiter vorhanden. |
| 01.11.2026 | Koeln-Silhouette auch auf allen 13 Unterseiten aus der Fusszeile entfernt (Kunden- und Leistungsseiten). | Nutzerwunsch: ueberall raus, wo sie doppelt erscheint. Gemessen auf leistung-wallbox.html: Fusszeile ::before = none, Kopf ::after vorhanden, kein Querscrollen. |
| 01.11.2026 | Bilderband: Bilder fuellen das ganze Band (Hoehe = Kopf, `--band-bildhoehe: var(--header-hoehe)`), kein Innenabstand, keine Linie unten. „Aus dem Arbeitsalltag“ liegt waagerecht mittig ganz oben direkt unter dem Strich, auf leicht weissem Grund (rgba 255/.85), 25 px hoch. | Nutzerwunsch nach Vorschau. Gemessen 2560: Band 103, Bild 103, Titel oben = Bandoberkante. |
| 01.11.2026 | Leiste unter dem Kopfbild: Zeichen um die Haelfte groesser (Symbole 33 statt 22 px, Innungszeichen 39 statt 26 px). | Nutzerwunsch. Leiste bleibt 103 px hoch. |
| 01.11.2026 | Kontaktformular: Hinweis unter „Fotos oder Video“ gekuerzt (ohne „Ein Bild sagt …“), darunter fett „Am Handy koennen Sie direkt aus dem Kontaktformular Fotos und Kurzvideos aufnehmen und mitschicken.“ Absendeknopf im Design des schwebenden Knopfs (gelb, dunkler Rahmen, Schatten, Punkt, 46 px). | Wortlaut und Design vom Nutzer. Gemessen: Farbe, Rahmen, Hoehe, Schrift, Schatten identisch mit .float-cta. |
| 01.11.2026 | Zeichen „Innungsbetrieb“ (aus Briefkopf v6, `innungsbetrieb.png` 690x200) 39 px hoch links in der Fusszeile. In Baendern und als schwebendes Zeichen ausprobiert und auf Wunsch wieder entfernt. | Quelle: Supabase firmen-dateien/firma/briefkopf/7a-innung-2026-10-26-v6/innungszeichen_quer.png. |
| 01.11.2026 | Schwebender Knopf „Angebot anfragen“ am Rechner immer an derselben Stelle: senkrecht mittig auf Hoehe der Leisten/Baender unten (Mitte 52 px ueber Rand). Verschwindet beim Scrollen und erst, wenn „Lassen Sie uns ueber Ihr Projekt sprechen“ erscheint (auch danach weg). | Nutzerwunsch. Gemessen bei 2560x1223 auf Start, Kunden, Ablauf gleich. |
| 01.11.2026 | Waermepumpen-Stockfoto (band-09-waermepumpe.jpg, alpha innotec) aus dem Bilderband entfernt und geloescht; dafuer eigenes Wolf-Foto vom Neubau (band-waermepumpe-neubau.jpg, Ausschnitt aus leistung-waermepumpe-eigen.jpg). | Nutzerwunsch: nur eigene Fotos. |
| 01.11.2026 | Startbild: Waermepumpen-Stockfoto (waermepumpe-hero.jpg, alpha innotec) durch eigenes Wolf-Foto ersetzt: `hero-waermepumpe-eigen.jpg` = leistung-waermepumpe-eigen.jpg unveraendert links, rechts 300 px weicher Uebergang in Anthrazit #232F3B, Ebene mit inset:0 und background-size:auto 100%. | Nutzerwunsch: ganzes Foto mit Umfeld, nicht formatfuellend, keine Weichzeichnung, rechts auslaufen lassen. waermepumpe-hero.jpg bleibt fuer leistung-waermepumpe.html. |
| 01.11.2026 | Unterseite leistung-waermepumpe.html: Kopfbild `waermepumpe-seite-eigen.jpg` (eigenes Wolf-Foto rechts, links 300 px Uebergang in Anthrazit) statt Stockfoto; waermepumpe-hero.jpg nirgends mehr verwendet und geloescht. | Nutzerwunsch: nur eigene Fotos. |
| 01.11.2026 | Alle 13 Unterseiten: Kopffoto 70 statt 45 % Deckkraft, Schleier links dunkel, nach rechts auslaufend. Kopfbilder wie die ersten Kartenfotos der Startseite: Elektroinstallation = Installationszonen (elektroinstallation-seite.jpg), Wallbox = E-Auto an Ladesaeule (wallbox-seite.jpg), Smart Home ganz (smarthome-seite.jpg); jeweils ganzes Bild rechts, links 30 % weicher Uebergang in Anthrazit. Innungsbetrieb-Zeichen 39 px in allen Fusszeilen. | Nutzerwuensche. Offen: Foto fuer Messungen (Installationstester-Set mit Geraeten, Leitungen, Steckern) -- frei nicht zu finden (Pexels, Unsplash, Pixabay, Wikimedia geprueft), Nutzer sucht selbst eins. |
| 01.11.2026 | Leiste ueber der Fusszeile (.closing) auf allen Unterseiten weiss statt gelb; Satz, „Angebot anfragen“ und Telefon als gelbe Kaesten im Design des schwebenden Knopfs (Knoepfe mit pulsierendem Punkt). Alte Regel fuer transparente Knoepfe im gelben Band entfernt. Alle Angebot-Knoepfe (schwebend, Formular, Leiste) beim Ueberfahren weiss. | Nutzerwunsch: zu viel Gelb; weisser Hover gefiel ihm. |
| 02.11.2026 | Impressum: Geschaeftsfuehrer statt Vertreten durch; Handwerksrolle Elektrotechniker-Handwerk, Handwerkskammer zu Koeln (Heumarkt 12, 50667 Koeln, geprueft auf hwk-koeln.de), HwO mit Link; Verantwortlich nach § 18 Abs. 2 MStV. Datenschutzerklaerung neu (11 Abschnitte: Hostinger, Logfiles, TLS, Kontaktformular per SMTP ueber Google Workspace ohne Speicherung auf dem Webserver, keine Cookies/Tracking/externen Dienste, Rechte Art. 15-21, LDI NRW, Stand 02.11.2026). .htaccess: /impressum und /datenschutz 301 auf die Abschnitte; Fusszeilen-Links mit href. | Vorgabe des Nutzers. Offen [PRUEFEN]: Datenschutzbeauftragter (§ 38 BDSG), Hostinger-Vertragspartner und Anschrift, AV-Vertrag Hostinger, Logfile-Speicherdauer, AV-Zusatz Google Workspace. |
| 09.11.2026 | Handy: Baender in derselben Reihenfolge wie am Rechner (Umsortierung per order entfernt, vorher lagen Marken- und Bilderband aufeinander). Gegen Flackern beim Scrollen: Karten-Hover ohne Mauszeiger aus (@media(hover:none)), Planfoto-Zoom unter 900 px aus (alle 14 Seiten). Telefon und E-Mail im Kontaktbereich als gelbe Knoepfe (tel:/mailto:). Neue Google-Bewertung Kat E. (11/2026) als letzte Karte, 6 Bewertungen. Handy-Hinweis im Formular als hellgelber Kasten nur am Rechner, am Handy nur die Kamera-Knoepfe. | Nutzerwuensche. Gemessen 390 px: Kunden, Markenband, Ablauf, Bilderband, Kontakt; kein Querscrollen. Alle sichtbaren Telefonnummern/Mails sind tel:/mailto:-Links. |
| 13.11.2026 | Startseite: Bilder mit loading=lazy werden nach dem Laden der Seite (load + 500 ms) im Hintergrund vorgeladen (loading=eager), rund 2,7 MB. | Gemeldet: Kartenbilder (Netzwerk, Tuersprechanlage, Kunden) und Markenband beim Scrollen leer. Auf dem Server waren alle Bilder da (alle 200); live nach Durchscrollen 6 Kundenbilder ungeladen. Lokal nach 5 s ohne Scrollen 101 von 101 geladen. Kamerafahrten im Startbild (11.11.) ausprobiert und auf Wunsch verworfen. |
| 02.12.2026 | Startbild: zwei neue Fotos in der Bildfolge an Stelle 3 und 4 (hero-zaehlerschrank.jpg 1920x1433, eigener Zaehlerschrank, Helligkeit je Kanal r 0,914 g 0,894 b 0,880 an das Monteurfoto angeglichen; hero-monteur.jpg 1920x1524, Monteur am Zaehlerschrank). Beide bildschirmfuellend mit inset:0, also ohne die 8 % Vorab-Ausschnitt der anderen Fotos; Schleier 0,6/0,5 statt 0,74/0,70. | Nutzerwunsch. Verworfen: Zaehlerschrank als ganzes Foto links mit dunklem Auslauf (fing zu klein an), Monteur nachgeschaerft (gefiel nicht). |
| 02.12.2026 | Startbild Foto 4 (Monteur): ganzes Foto 1792x1422 links, Hoehe = Startbild (background-size auto 100%), rechts 380 px weich in #232F3B auslaufend, wie die Waermepumpe. | Nutzerwunsch: bildschirmfuellend schnitt Hand und Schraubendreher ab, man sah nicht, dass er arbeitet. |
| 20.12.2026 | Leistungskarte Wallbox: drittes Wechselfoto leistung-wallbox-ladebuchse.jpg (2000x900), Standbild aus Irfans Video VID_20260914_115546.mp4 (Borochi-Wallbox, blauer Ring). Ganze Wallbox mittig, Seiten mit gespiegelten Streifen der Putzwand aus demselben Bild aufgefuellt, 40 px weicher Uebergang. | Nutzerwunsch. Video nicht als Kurzvideo genommen: 1,95 s, praktisch ohne Bewegung, 2,5 MB. Erster Zuschnitt (nur Ladebuchse) verworfen: Wallbox sollte ganz zu sehen sein. |
| 20.12.2026 | Leistungskarte Wallbox: zweites Foto als leistung-wallbox-laden-hell.jpg aufgehellt (Gamma 0,62, mittlere Helligkeit 58 -> 91), nur in der Karte (weiter unten steht noch das dunkle Original). Wechsel-JS: erste Karte wechselt in der ersten Runde zuletzt, Startfoto (Auto mit Wallbox) steht so rund 10 s statt 1,5 s. Gemessen lokal: 0 s Auto, 9,4 s Ladesaeule, 19,8 s Borochi, 30,4 s Auto. | Nutzer: Auto mit Wallbox soll zuerst kommen, zweites Foto zu dunkel. Drittes Foto war nur wegen Browser-Cache nicht zu sehen. |
| 12.12.2026 | Startbild Foto 4 (Monteur) am Handy (bis 700 px Breite): Ausschnitt auf 80 % statt links, damit Kopf, Gesicht, Hand und Schraubendreher zu sehen sind. Am PC unveraendert. Geprueft bei 360, 375 und 430 px. | Nutzerwunsch: am Handy sah man nur den Schraubendreher, nicht den Kollegen. Verworfen: 85 % (Zoom schnitt den Hinterkopf an). |
| 25.12.2026 | Betriebsferien-Hinweis auf allen 14 Seiten: fester Kasten unten links (Handy: Leiste ganz unten, Angebot-Knopf und Seitenende ruecken um ihre Hoehe hoch), Text "Betriebsferien vom 24. Dezember 2026 bis 3. Januar 2027. Ab Montag, 4. Januar 2027, sind wir wieder fuer Sie erreichbar." Blendet sich ab 04.01.2027 per Skript selbst aus; Block vor </body> kann danach entfernt werden. | Irfan: Hinweis fest auf allen Seiten, nicht im Kontaktbereich, "Betriebsferien" statt "Betriebsurlaub" |
| 25.12.2026 | Betriebsferien-Hinweis verschoben: statt festem Kasten unten links jetzt deutlicher Kasten (gelber Rahmen, links 8 px, Schrift 16-21 px) im Startbild direkt unter der ersten h1 jeder Seite, per Skript dorthin gesetzt; scrollt mit. Weiter automatisch aus ab 04.01.2027. | Irfan: "eher mittig und ziemlich deutlich, mitten im Bildschirm unter diese Schrift" |
| 31.10.2026 | `#kunden` ab 901 px ohne Innenabstand unten: Bilderband sitzt buendig am Bildschirmrand, kein grauer Streifen mehr darunter (ersetzt am Rechner „Grau oben = unten“). Handy unveraendert (23 px). | Nutzerwunsch: Band ganz unten, damit Ueberschrift und Kacheln darueber mehr Raum haben. Gemessen nach Sprung auf #kunden, Bandunterkante zu Bildschirmunterkante: 2560x1223, 2560x1300, 1920x1080 je 0 px. 1440x900 Inhalt hoeher als Bildschirm (Band 87 px darunter). Kein Querscrollen. |
| 31.10.2026 | `#kunden` ab 901 px mindestens `100vh - --header-klein` hoch (Flex-Spalte, Ueberschrift und Kacheln mittig, Bilderband unten). Nach dem Sprung auf „Unsere Kunden“ schliesst das Band den Bildschirm unten ab, wie das Markenband beim Ablauf. Handy unveraendert. | Nutzerwunsch: Band sass zu weit oben. Gemessen nach Sprung auf #kunden, Abstand Bandunterkante zu Bildschirmunterkante = grauer Rand: 2560x1223 33 px, 2560x1300 36, 1920x1080 29. Bei 1600x800, 1440x900, 1366x768, 1280x720 ist der Inhalt hoeher als der Bildschirm (Band 85-166 px unterhalb), dort keine Aenderung. Kein Querscrollen. |
| 31.10.2026 | Markenband: Logos doppelt so gross (68 statt 34 px), Name „Ohme“ 42 statt 21 px, `--band-marken-hoehe` mit 68 px gerechnet, Laufzeit 102 -> 161 s. Seiteneinteilung `#ablauf` rechnet ueber die Variable mit. | Nutzerwunsch: Markenband so praesent wie das Bilderband. Gemessen 2560 px: Band 101 statt 67 px (Bilderband 163), Gruppe 5051 statt 3197 px, Tempo 31,5 px/s (vorher 31,3), 0 kaputte Logos, kein Querscrollen, 0 Konsolenfehler. 390 px: Band 101 px, Logo 68 px, kein Querscrollen. Breite war schon vorher gleich (Kante zu Kante). c29dead ist seit 31.10. live bei Hostinger; diese Aenderung noch nicht hochgeladen. |
| 31.10.2026 | Leistungskarte E-Auto/Wallbox: zweites Foto `leistung-wallbox-saeule.jpg` aus dem Wechsel genommen. Wechsel jetzt: leistung-eauto.jpg > leistung-wallbox-laden.jpg. Datei bleibt im Repo, wird nirgends mehr verwendet. | Nutzerwunsch. Gemessen: 20 s beobachtet, nur diese zwei Bilder, 0 Fehler, 0 kaputte Bilder. |
| 31.10.2026 | Bilderband „Aus dem Arbeitsalltag“ steht jetzt am Ende von `#kunden` (vorher in `#leistungen`). Abstand ueber und unter dem Band gleich, im hellen Grau der Kunden: 29/24/19/23 px (1920/1440/1280/390). Leistungen unten wieder wie vor dem Umzug (8 px bei 1440). | Nutzerwunsch: Band bei den Kunden. Reihenfolge PC: Leistungen > Kunden > Band > Ablauf > Markenband > Kontakt; Handy: Kunden > Band > Markenband > Ablauf > Kontakt. 0 Fehler, 0 kaputte Bilder, kein seitliches Scrollen. |
| 31.10.2026 | Karte Elektroinstallation: Text jetzt „Von der einfachen Steckdose bis zur neuesten Technik – sinnvoll eingesetzt, nach den anerkannten Regeln der Technik und VDE-Vorschriften ausgeführt.“ | Nutzerwunsch, alter Text „Basisinstallation…“ klang nicht gut. Folge gemessen: Text 3 statt 2 Zeilen, erste Kartenreihe 417 statt 392 px (1440x900). |
| 31.10.2026 | Bilderband: Bildfaktor 2 statt 1,6, grauer Rand unter dem Band so breit wie ueber dem Band. Gemessen Bild 130/110/88 px (1440/1280/390), Grau oben = unten (8/6/8 px). | Nutzerwunsch: Bilder groesser, unten zu viel Grau. Quellbilder 200 px hoch: auf hochaufloesenden Schirmen leicht weicher (nicht gemessen). |
| 31.10.2026 | Bilder im Bilderband groesser: Faktor 1,6 statt 1,2 (`--band-bildhoehe`). Gemessen 104 px (1440/1920), 88 px (1280), 70 px (390) statt 78/66/53. | Nutzerwunsch: Bilder proportional groesser und deutlicher. Quellbilder mind. 200 px hoch. 0 Fehler, 0 kaputte Bilder, kein seitliches Scrollen. |
| 31.10.2026 | Bilderband „Aus dem Arbeitsalltag“ steht jetzt innerhalb von `#leistungen`; unter dem Band ein grauer Streifen des Leistungshintergrunds (15–19 px gemessen), darunter direkt Kunden. | Nutzerwunsch: Das Band wirkte, als gehoere es zu den Kunden. Gemessen 1440/1280/390 px, mit und ohne reduzierte Bewegung: 0 Fehler, 0 kaputte Bilder, kein seitliches Scrollen. |
| 30.10.2026 | **Entwurf: Bilderband „Aus dem Arbeitsalltag“ steht jetzt zwischen „Unsere Leistungen“ und „Unsere Kunden“** (vorher am Ende, nach dem Kontakt). Kontaktbereich am Rechner jetzt `min-height: 100vh - Kopf` statt minus Bandhoehe; Handy-Regel `.seitenfolge > .bilderband{order:3}` entfernt. Nur auf `claude/affectionate-thompson-uq3amz`, noch nicht im Arbeitsbranch | Auf Wunsch Irfan („passt besser unter die Leistungen“). Gemessen bei 1440 und 390 px: Reihenfolge Leistungen > Bilderband > Kunden, Band laeuft, 0 kaputte Bilder, kein Querscrollen, 0 Fehler; Kontakt 1199 px hoch bei 900 px Fenster (durch die Bewertungsleiste hoeher als eine Seite) |
| 30.10.2026 | **Freigabe Irfan: Google-Bewertungsleiste uebernommen.** Arbeitsbranch `claude/home-page-rdyw91` auf den Stand von `claude/affectionate-thompson-uq3amz` vorgespult (Bewertungsleiste am Anfang des Kontaktbereichs + Festnetznummer). Paket `seite-30-10b.zip` | Vorher komplett gemessen: alle 14 Seiten ohne alte Nummer, je 3 Anruf-Links `tel:+4922129894083`, 0 Fehler; Bewertungsleiste bei 1440 und 390 px vor der Kontakt-Ueberschrift; Wechselfotos 10 Takte, 0 kaputte Bilder |
| 30.10.2026 | **Telefonnummer zurueck auf Festnetz:** `0157 7544 0510` -> `0221 29894083`, `+4915775440510` -> `+4922129894083` (auch `tel:` und strukturierte Daten) | Auftrag Irfan (Uebergabe 30.10.2026): die Handynummer war laut Abschnitt 5 eine Uebergangsloesung bis zur Vodafone-Leitung. Gemessen: 52 sichtbare und 43 `tel:`/`telephone`-Vorkommen in 14 Dateien ersetzt, danach 0 Treffer der alten Nummer; im Browser alle 14 Seiten geprueft, je 3 Anruf-Links alle `tel:+4922129894083`, 0 Skriptfehler. Google Ads muss dieselbe Nummer zeigen -- ausserhalb dieses Projekts |
| 30.10.2026 | **Conversion-Tracking (Google Ads `AW-16669401922`) noch NICHT eingebaut** | Das Tag setzt Cookies und uebertraegt Daten an Google; dafuer braucht es nach § 25 TDDDG und DSGVO eine Einwilligung. Die Seite hat keinen Cookie-Banner (0 Treffer „cookie“ in `index.html`), die Datenschutzerklaerung erwaehnt Google nicht. Entscheidung Irfan offen |
| 29.10.2026 | **Bewertungskarten als liegende Rechtecke:** 3 breite Karten am Rechner statt 5 schmaler (2 bis 1100 px, 1 am Handy), Text 2 statt 3 Zeilen, Name und Datum in einer Zeile | Auf Wunsch Irfan („nicht quadratisch, rechteckig schoener“). Gemessen: Karte 343 x 138 px (2,5:1) bei 1440, 454 x 138 (3,3:1) bei 1024, 301 x 138 (2,2:1) bei 390; Pfeile sichtbar, kein Querscrollen, 0 Fehler |
| 29.10.2026 | **Bewertungsleiste eroeffnet jetzt den Kontaktbereich** -- als erster Block in `#kontakt` (weisse Karten auf dunklem Grund), darunter Ueberschrift, Kontaktdaten und Formular. Der eigene Abschnitt zwischen „Unsere Kunden“ und „So arbeiten wir“ entfaellt | Auf Wunsch Irfan; Begruendung: Bewertungen wirken am Entscheidungspunkt am staerksten (allgemeine Erfahrung, an dieser Seite nicht gemessen -- es gibt keine Besucherstatistik). Gemessen bei 1440 und 390 px: Leiste 86 px unter der Oberkante von `#kontakt`, vor der Ueberschrift, kein Querscrollen, 0 Fehler |
| 29.10.2026 | **Bewertungsleiste: Schrift einen Tick groesser** -- Text 13 -> 14,5 px, Name/Datum 11,5 -> 12,5 px, Kopfzeile 13 -> 14 px, Sterne 11 -> 12,5 px, „mehr“ 12 -> 13 px; Datum und Quelle in eigene Zeile | Auf Wunsch Irfan („etwas groesser, Tick deutlicher“). Gemessen: Abschnitt 296 px bei 1440, 338 bei 1024, 366 bei 390; „mehr“ klappt auf und zu, 0 Links, kein Querscrollen, 0 Fehler |
| 29.10.2026 | **Hinweis zur Entscheidung durch Irfan: Das Montagefoto zeigt einen Mitarbeiter auf den Schultern eines Kollegen** -- `hero-montage.jpg` (Hero, Platz 7) und `band-montage.jpg` (Bilderband). Nicht geaendert, nur gemeldet | Aufgefallen beim Zusammenstellen der Check24-Galerie. Steigen auf einen Kollegen statt auf Leiter/Tritt ist ein Arbeitsschutzverstoss (DGUV Information 208-016 Leitern und Tritte); auf der Seite eines Elektrofachbetriebs wirkt das unprofessionell. Aus der Check24-Galerie herausgelassen. Ob es auf der Homepage bleibt, entscheidet Irfan |
| 29.10.2026 | **Check24-Galerie vorbereitet:** 5 eigene Fotos (Haus hochkant, Wolf-Waermepumpe, Klingel-/Briefkastenanlage mit leeren Namensschildern, Kabelverlegung an Ziegelfassade, Tiefenerder), ohne Kontaktdaten, als ZIP an Irfan | Check24 verlangt Galeriebilder, sonst wird das Profil nicht freigeschaltet (Mail 29.10.2026); Fotos mit Kontaktdaten nimmt Check24 nicht an |
| 29.10.2026 | **Check24 jetzt erreichbar, aber kein oeffentliches Profil; Hostinger-Secrets weiter leer** | Netzfreigabe fuer `profis.check24.de`, `handwerk.check24.de`, `www.check24.de` wirkt (301/302 statt Sperre). Gemessen mit Browser: `profis.check24.de/nw/koeln/elektrotechniker` leitet auf die Handwerker-Werbeseite um, `www.check24.de/profis/elektriker/koeln/` liefert 404, nirgends „Paulus“. Mail von Check24 vom 29.10.2026: „Schalten Sie Ihr Profil frei“ -- es fehlen Galeriebilder; das Profil ist damit sehr wahrscheinlich nicht oeffentlich. Hostinger-Probelauf 24 (`probelauf=true`, nichts uebertragen): `SERVER`, `BENUTZER`, `PASSWORT` leer |
| 29.10.2026 | **Bewertungsleiste noch kleiner, ohne Links nach aussen:** kein grosser Titel mehr (nur „Kundenstimmen“ + „5,0 · 5 Bewertungen bei Google“ in einer Zeile), alle 5 Karten nebeneinander ab 1100 px, Text 13 px nach 3 Zeilen mit „mehr“ zum Aufklappen an Ort und Stelle, Pfeile nur wenn es etwas zu blaettern gibt. „Alle Bewertungen auf Google“ und die Links je Karte entfernt | Auf Wunsch Irfan: „zu auffaellig, aufdringlich“; der Google-Link oeffnete Google Maps mit Foto und Adresse statt der Bewertungen. Gemessen: Abschnitt 282 px hoch bei 1440 px (vorher rund 500), 306 bei 1024, 333 bei 390; 0 Links im Abschnitt, „mehr“ klappt auf und zu, kein Querscrollen, 0 Fehler. Check24 weiter offen: `profis.check24.de` wird von der Netzregel der Umgebung abgewiesen |
| 23.10.2026 | **Bewertungsleiste dezenter:** 4 statt 3 Karten am Rechner, duenne Linien, Schrift 14 statt 15,5 px, Sterne 13 px, Text nach 5 Zeilen gekuerzt, Abschnitt 56 statt 84 px Abstand, Schnitt-Zahl 28 statt 44 px, Textlink statt Rahmenknopf | Auf Wunsch Irfan („faellt zu sehr auf, Kaestchen kleiner“). Gemessen bei 1440 und 390 px: Pfeile blaettern und schalten am Ende ab, kein Querscrollen, 0 Fehler. Check24-Bewertungen noch offen: Check24 ist von hier gesperrt (`ENOTFOUND www.check24.de`), keine Bewertungsmails im Postfach, Profiladresse unbekannt |
| 23.10.2026 | **Netlify-Vorschau angelegt:** Projekt `homepage-paulus-vorschau` (Site-ID `fed3f301-8634-4f7b-b06d-67cf4d130903`), Adresse `https://homepage-paulus-vorschau.netlify.app/`, Stand `01b864f` mit Bewertungsleiste | Auf Wunsch Irfan. Hochgeladen aus `paket.py --ordner`, ohne `.htaccess` und PHP (Netlify fuehrt kein PHP aus -- das Kontaktformular sendet dort nicht). Eigene `netlify.toml`: kein Build, `X-Robots-Tag: noindex, nofollow` gegen Doppelinhalt. Gemessen: Deploy „ready“; Aufruf von hier liefert 401 „Login Redirect“, weil das Netlify-Team fuer alle Projekte die Team-Anmeldung verlangt -- sichtbar also nur angemeldet bei Netlify |
| 23.10.2026 | **Entwurf: Bewertungsleiste mit den 5 Google-Bewertungen** zwischen „Unsere Kunden“ und „So arbeiten wir“ (`#bewertungen`), nur auf `claude/affectionate-thompson-uq3amz`, noch nicht im Arbeitsbranch | Auf Wunsch Irfan. Abgerufen am 23.10.2026 ueber Composio/Google Maps (Places API, Ort `ChIJOXnzIWiEK0YRs3VgzyWHNBM`, „Elektrotechnik Paulus GmbH, Wartburgstrasse 12, 50733 Koeln“): 5,0 Sterne, 5 Bewertungen, alle fuenf uebernommen. Texte wortgetreu, Namen gekuerzt (Vorname + Initial), je Karte Link auf die Originalbewertung, darunter „Alle Bewertungen auf Google“ (`maps.google.com/?cid=1383879581972329907`). Die Places API liefert hoechstens 5 Bewertungen. Gemessen bei 1440 und 390 px: 3 bzw. 1 Karte sichtbar, Pfeile blaettern und schalten sich am Anfang/Ende ab, zwei lange Texte nach 7 Zeilen gekuerzt mit „weiterlesen auf Google“, kein Querscrollen der Seite, 0 Fehler. Spaeter: MyHammer und Check24 |
| 14.10.2026 | **Erneuter Hochladeversuch, beide Wege gemessen gescheitert** | Direkt aus der Sitzung: elektrotechnik-paulus.de und die Hostinger-Testadresse antworten mit `CONNECT tunnel failed, response 403` (Netzregel der Umgebung). Ueber GitHub: Lauf 17 von Hand auf `claude/home-page-rdyw91` gestartet, Paket zusammengestellt, dann „Noch kein Zugang hinterlegt -- es wird nichts uebertragen“: `HOSTINGER_FTP_SERVER`, `_BENUTZER`, `_PASSWORT` sind leer. Ein Werkzeug zum Eintragen von Secrets gibt es in der Sitzung nicht |
| 13.10.2026 | **Freigabe Irfan: Wechselfotos und Pruefplaketten veroeffentlichen.** Arbeitsbranch `claude/home-page-rdyw91` auf `03dc005` vorgespult (von `claude/affectionate-thompson-uq3amz`). Paket `seite-13-10.zip` gebaut: 271 Dateien, 4,88 MiB, `index.html` = 182.045 Bytes = **177,78 KiB** (Pruefwert fuer den Dateimanager) | Die Automatik hat **nicht** hochgeladen, gemessen im Lauf 14: `HOSTINGER_BRANCH` ist leer, der Ablauf wartet deshalb auf `master` und meldet „claude/home-page-rdyw91 ist nicht der hochzuladende Branch (master) -- nichts zu tun“. Hochladen also wieder von Hand per ZIP, oder Variable und drei FTP-Secrets eintragen (Abschnitt 5, Punkt 2) |
| 13.10.2026 | **Wechsel schneller: alle 3 s statt 4 s** (`TAKT = 3000`); **Solaranlagen-Karte wechselt mit dem Solarfoto aus dem Hero** (`hero-solar.jpg`, dieselbe Datei, keine Kopie) | Auf Wunsch Irfan („ein Tick schneller“, „Solaranlagenfoto vom Hero mit dazu“). Gemessen bei 1440 und 390 px: 10 Takte, immer nur eine Karte im Wechsel, 0 kaputte Bilder, 0 Fehler; Waermepumpe 9 s unter der Maus ohne Wechsel |
| 13.10.2026 | **Hausfoto zeigt jetzt das ganze Haus** vom Dach bis zum Erdgeschoss, Seiten mit weichgezeichnetem Himmel aus demselben Foto aufgefuellt (1200 x 694 bzw. 520 x 301 im Band); Pruefplaketten-Reihenfolge bestaetigt: E-Check zuerst, dann 0100-600, 0105-100, DGUV V3 | Auf Wunsch Irfan: „auf den ersten Blick mehr vom Haus, Haus groesser und den Himmel“. Der enge Ausschnitt zeigte nur Dach und erstes Obergeschoss. Gemessen: Kartenbild bei 1440, 1920 und 390 px mit Dach und Himmel; Bandhaelfte unveraendert 2823 px, Laufzeit bleibt 167 s; 0 kaputte Bilder, 0 Fehler |
| 13.10.2026 | **Messungen-Karte: nach dem E-Check wechseln drei eigene Pruefplaketten** -- DIN VDE 0100-600 (Erstpruefung), DIN VDE 0105-100 (Wiederholungspruefung ortsfester Anlagen), DGUV V3 (Geraete nach DIN VDE 0701-0702). Eigene Gestaltung in Anthrazit/Gelb mit Monats- und Jahresring und „Elektrotechnik Paulus“, keine fremden Zeichen. Dateien `pruefzeichen-*.png`, 720 px, je rund 27 KB. Klasse `.wechsel.zeichen`: ganz gezeigt, auf hellem Grund, ohne Vergroesserung | Auf Wunsch Irfan („Messungen nach diesem E-Check“). Die genannte „VDE 0100-5100“ gibt es nicht; die Wiederholungspruefung ortsfester Anlagen steht in DIN VDE 0105-100. Fotos aus dem Netz gehen weiter nicht (Abschnitt 4, 27.09.2026). Gemessen bei 1440 und 390 px: 12 Takte, Messkarte laeuft 0-1-2-3, immer nur eine Karte wechselt; vergroesserte Karte zeigt die Plakette vollstaendig; 0 kaputte Bilder, 0 Fehler |
| 13.10.2026 | **Hausfoto noch groesser:** eng auf das Gebaeude geschnitten (1,73:1), oben ein Streifen Himmel | Auf Wunsch „so gross wie es geht“ |
| 13.10.2026 | **Hausfoto hoeher geschnitten: Himmel, Dach und Gaube sichtbar** -- 1,6:1 statt 2:1, in der Leistungskarte oben ausgerichtet (`.wechsel.lage-oben`); Band-Laufzeit 168 -> 166 s | Auf Wunsch Irfan: „Gebaeude groesser, dass man den Himmel noch sieht“. Kartenbild gemessen: 1,73:1 bei 1440 px, 1,95:1 bei 1920 px, 1,52:1 bei 390 px -- bei allen drei steht der Himmel ueber der Gaube. Bandhaelfte 2812/2812 px, 0 kaputte Bilder, 0 Fehler |
| 13.10.2026 | **Die drei Projektfotos laufen auch im Bilderband „Aus dem Arbeitsalltag“ mit** -- Haus nach der Steckdose, Klingelanlage nach dem Trennschleifer, Wolf-Waermepumpe nach der Montage; Laufzeit 140 -> 168 s, Tempo unveraendert | Auf Wunsch Irfan. Gemessen bei 1440 und 390 px: 36 Bildplaetze, alle gleich breit (156 bzw. 106 px), beide Bandhaelften gleich lang (2844 bzw. 1937 px, also nahtloser Umlauf), 0 kaputte Bilder, 0 Fehler |
| 13.10.2026 | **Leistungskarten zeigen wechselnde Projektfotos.** Weitere Fotos liegen als `<img class="wechsel">` ueber dem ersten Bild; reihum wechselt immer nur eine Karte, alle 4 s, Ueberblendung 1,6 s. Unter der Maus oder vergroessert bleibt eine Karte stehen, bei `prefers-reduced-motion` gibt es keinen Wechsel | Auf Wunsch Irfan: eigene Fotos zeigen, nach und nach mehr dazunehmen, „nacheinander, nicht alles auf einmal“. Erste Fotos aus dem fertigen Projekt Mehrfamilienhaus (Bauherr einverstanden): Haus bei Elektroinstallation, Wolf-Waermepumpe bei Waermepumpe, Klingel-/Briefkastenanlage bei Tuersprechanlage. Namensschilder durch leere Schilder ersetzt, Hausnummer und Spiegelbild weggeschnitten. Gebaut auf `claude/affectionate-thompson-uq3amz` aus diesem Arbeitsbranch, dort noch nicht uebernommen. Gemessen bei 1440 und 390 px: Wechselfolge 6 Takte je Karte einzeln, 0 kaputte Bilder, 0 Konsolenfehler; Waermepumpe 9 s unter der Maus ohne Wechsel |
| 30.09.2026 | **Am Handy verschwindet die abdunkelnde Flaeche hinter dem Hero-Text.** Lesbar bleibt die Schrift durch einen engen Ring aus acht versetzten Schatten | Auf Wunsch: „das nimmt viel zu viel von den Bildern weg“. Gemessen ueber alle neun Motive bei 390 und 360 px: der sichtbare Hero wird von 105,8 auf 118,1 von 255 heller (+12 Prozent), die Ueberschrift steigt von 7,46:1 auf 19,36:1, die gelbe Vorzeile faellt von 5,73:1 auf 5,10:1 und bleibt damit ueber 4,5:1 -- keiner der 36 Messwerte darunter. Ein Zwischenschritt mit nur weichen Schatten war heller (121,8), liess die Vorzeile auf dem E-Check-Motiv aber auf 1,55:1 fallen; deshalb der geschlossene Ring |
| 28.09.2026 | **Die Telefonnummer auf der Seite bleibt, wie sie ist** -- `0157 7544 0510` war bereits die gewuenschte Handynummer | Auftrag war, die Seite auf die Handynummer umzustellen. Nachgemessen, bevor etwas geaendert wurde: die genannte `015775440510` ist ziffernweise dieselbe, die seit dem 15.09.2026 ueberall steht; im ganzen ausgelieferten Stand kommt **keine andere Telefonnummer** vor. Es war also nichts zu tun -- offen bleibt nur, ob das aktuelle Paket auf dem Server liegt. Fuer Google Ads ist ein Prompt uebergeben worden, weil dort noch die alte Festnetznummer stehen kann |
| 28.09.2026 | **Die Automatik laedt ueber GitHub Actions hoch, nicht aus der Arbeitssitzung** -- und der Branchname steht dabei in einer Repository-*Variable*, nicht in der Ablaufdatei | Auf Wunsch vorbereitet. Ueber GitHub, weil diese Umgebung Hostinger nicht erreicht (Port 21, 22, 65002 abgewiesen, HTTPS `connect_rejected`). Der Branchname in einer Variablen statt in der YAML-Datei, weil nach CLAUDE.md alles, was veralten kann, nur in dieser Datei hier stehen darf -- eine Variable im Repository ist keine Datei im Projekt und kann ihr nicht widersprechen. Was hochgeht, entscheidet `docs/werkzeuge/paket.py` (neuer Schalter `--ordner`), damit es nicht zwei Antworten darauf gibt, was auf den Webserver gehoert |
| 28.09.2026 | `docs/werkzeuge/paket.py` nimmt **keine `.zip`-Dateien** mehr ins Paket | Die frueheren Pakete liegen selbst im Git-Verlauf, und die Aufnahmeregel des Werkzeugs („alles, was Git kennt, minus der Entwicklungsdateien“) hatte sie nicht ausgeschlossen. Gemessen: 5,0 MiB von 11 MiB waren alte Pakete -- sie haetten auf dem Webserver oeffentlich zum Herunterladen gelegen. Das neue Paket ist dadurch 4,36 statt rund 9 MiB gross |
| 28.09.2026 | **Die Homepage bleibt bei Hostinger; Supabase kommt dafuer nicht in Frage** | Auf die Frage, ob nach Supabase hochgeladen werden kann. Supabase ist eine Datenbank mit Dateiablage und Serverfunktionen, kein Webhoster; `kontakt.php` liefe dort nicht. Dazu gemessen: diese Umgebung erreicht weder Supabase noch Hostinger (`CONNECT tunnel failed, response 403`), und die 27 Supabase-Werkzeuge haben keine Dateiablage. Das vorhandene Projekt `Ayar20260808's Project` (eu-west-1, seit 08.08.2026) gehoert zu Elektrohub und hat mit der Homepage nichts zu tun |
| 27.09.2026 | Im Hero steht die **Waermepumpe zwischen Tiefenerder und Montage**; Regel dahinter: nie zwei Mitarbeiterfotos hintereinander | Auf Wunsch: „Jeweils ein anderes Foto, und dann Mitarbeiter.“ Die vier Fotos mit Menschen (`hero-0`, `hero-kabel`, `hero-tiefenerder`, `hero-montage`) liegen jetzt auf den Plaetzen 1, 3, 5, 7. Die Tabelle in 3.1 war dabei veraltet -- sie zeigte noch den Stand vor der Umsortierung vom selben Tag; jetzt steht dort die wirkliche Reihenfolge samt Motiv |
| 27.09.2026 | **Jede Reaktion auf `resize` laeuft ueber `epBeiFensteraenderung`.** Auf Geraeten ohne Mauszeiger wird nur noch neu gerechnet, wenn sich die **Breite** aendert | Auf Wunsch: „beim Scrollen auf dem Handy flackern die Bilder“. Ursache gemessen: die Adressleiste faehrt beim Scrollen ein und aus, der Browser meldet das als `resize`, obwohl sich nur die Hoehe aendert. `--sh` haengt an `window.innerHeight`, und 37 Groessen haengen an `--sh`. Gemessen bei 390 px allein ueber diese 56 Pixel: Leistungsbild 198,6 -> 215,4 px, Kundenbild 140,0 -> 150,8 px, Seite 302 px laenger. Danach: alle drei Werte unveraendert, Breitenwechsel rechnet weiter neu, am Rechner alles wie bisher (53 Pruefungen gruen). **Beim Einbau entstand zuerst eine Endlosschleife**, weil die Weiche ihren eigenen `addEventListener` ersetzt bekam -- auf allen 14 Seiten, gefunden vom Test, nicht vom Auge |
| 27.09.2026 | **Freie Stockfotos aus dem Netz sind aus dieser Umgebung nicht erreichbar** -- die Netzregel der Umgebung lehnt sie ab: `CONNECT tunnel failed, response 403` | Erneut gemessen am 27.09.2026 fuer alle acht Quellen (unsplash.com, images.unsplash.com, pexels.com, images.pexels.com, pixabay.com, commons.wikimedia.org, upload.wikimedia.org, openverse.org). **Was stattdessen hilft:** die Netzregel der Umgebung erweitern (Menue der Cloud-Umgebung in der Kopfzeile der Sitzung, *Edit*, *Network access*), oder die Fotos selbst herunterladen und in den Chat legen. Offen bleiben dadurch das Mehrfamilienhaus fuer Hausverwaltungen und die Fabrikhalle mit Foerderband fuer Industrie/Gewerbe |
| 27.09.2026 | **Korrektur an einer eigenen Messung:** die am selben Tag gemeldeten „mindestens 7,02:1" fuer die gelbe Vorzeile am Handy waren mitten in der 1,1-s-Ueberblendung abgelesen. Eingeschwungen waren es 5,8:1 | Aufgefallen, weil zwei Messungen derselben Einstellung 5,78 und 7,13 ergaben. Nachgestellt: die CSS-Variable stand beim Ablesen noch bei 0,748 statt 0,68. **Lehre: bei allem, was ueber `transition` laeuft, im Test `transition:none` setzen -- nicht nur warten.** Die Schlussfolgerung von damals bleibt richtig, nur die Zahl war zu guenstig |
| 27.09.2026 | **Im Git-Verlauf liegen 79 freie Stockfotos**, die einmal im Projekt lagen und als unbenutzt entfernt wurden (Unsplash, Pexels, Pixabay) | Gefunden beim Suchen nach Kundenfotos. Sie sind der Ersatz dafuer, dass diese Umgebung keine Fotoseite erreicht. Herausholen: `git log --all --pretty=format: --name-only -- '*.jpg' \| sort -u`, dann je Datei `git show <commit>^:<datei>`. **Was darin fehlt:** ein deutsches Mehrfamilienhaus und eine Produktionslinie oder Lagerhalle mit Foerderband |
| 27.09.2026 | Die Fotos der Kundenkacheln kommen aus den alten, eigens dafuer gemachten Bildern von August 2026 -- sie lagen noch im Git-Verlauf | Auf Wunsch, die Behelfsfotos aus den Leistungsseiten passten nicht. Wiederhergestellt aus `14b5949^`: Wohnzimmer, Buerogebaeude, Baustelle mit Kraenen, Industriehalle. Bei Privatkunden blieb es auf Wunsch bei der Wallbox, nur enger geschnitten, aufgehellt und geschaerft. **Freie Fotos aus dem Netz gehen nicht:** Unsplash, Pexels, Pixabay, Wikimedia Commons und Openverse sind aus dieser Umgebung alle gesperrt (gemessen am 27.09.2026) |
| 27.09.2026 | Die vier Kundenkacheln auf der Startseite bekommen Fotos und dieselbe Bewegung wie die Leistungskacheln | Auf Wunsch. Bilder: `leistung-wallbox.jpg`, `leistung-elektroinstallation.jpg`, das neue `kunden-bauunternehmen.jpg` (Zuschnitt aus `hero-montage.jpg`) und `leistung-vde.jpg` -- drei davon kamen auf der Startseite noch nicht vor, nur das Rohbaumotiv steckt auch in der Hero-Folge. Uebernommen ist das Heranziehen des Fotos und der Schatten von unten; **nicht** uebernommen ist das Aufklappen auf 120 Prozent, dort klappen bei den Leistungen Detailpunkte aus, hier gibt es keine |
| 27.09.2026 | Am Handy deckt nicht mehr ein Verlauf das halbe Hero-Bild ab, sondern nur noch eine Flaeche direkt hinter dem Text (`.hero-text`) | Auf Wunsch: die Fotos waren am Handy zu dunkel. Gemessen kamen vorher 63 bis 121 von 255 an, jetzt 70 bis 147 -- jedes der neun Bilder wurde heller, im Mittel um 17 Prozent. Der Kontrast der gelben Vorzeile stieg dabei mit, von gemessenen 4,83:1 auf mindestens 7,02:1, weil die Flaeche direkt hinter der Schrift sitzt statt ueber dem ganzen Bild. Die Werte in `data-deckung` bleiben gueltig und gelten jetzt fuer diese Flaeche |
| 27.09.2026 | Aus dem Menuepunkt "Hausverwaltungen" wird ein Aufklappmenue "Unsere Kunden" mit vier Kundengruppen, jede mit eigener Seite | Auf Wunsch. Neue Seiten: `privatkunden.html`, `bauunternehmen.html`, `industrie-gewerbe.html`; `hausverwaltungen.html` bleibt unveraendert. Die vier Kacheln im Abschnitt `#kunden` der Startseite tragen dieselben Namen und verlinken auf dieselben Seiten. Dafuer sind die frueheren Kacheln "Gewerbekunden", "Architekten & Planer" und "Private Bauherren" entfallen -- vier Gruppen im Menue und fuenf auf der Seite waeren zwei verschiedene Antworten auf dieselbe Frage |
| 19.09.2026 | Ab 901 px bleibt der Header durchgehend gross, er schrumpft beim Scrollen nur noch am Handy | Auf Wunsch. Die Schrumpfregeln stehen jetzt in `@media(max-width:900px)`. Der Waechter im Skript setzt `.geschrumpft` weiterhin auf jeder Breite -- darueber misst `--header-klein` am Rechner jetzt die wirklich sichtbare Kopfhoehe, und die Seiteneinteilung von Ablauf und Kontakt rechnet ohne Zutun richtig weiter. Nur der schwebende Knopf hing an derselben Variablen und waere auf 103 px gewachsen; er steht ab 901 px auf festen 46 px, dem Wert von vorher |
| 19.09.2026 | Der Header faehrt am Seitenende **nicht mehr** nach oben aus dem Bild, dafuer sind Logo und die Menuepunkte Start/Leistungen/Ablauf/Kontakt aus der Fusszeile entfernt | Auf Wunsch. Beides haengt zusammen: die Menuepunkte standen nur deshalb in der Fusszeile, weil der Header dort verschwand. Er bleibt jetzt bis zum Kontaktabschnitt sichtbar, also braucht die Fusszeile sie nicht mehr. Sie traegt jetzt nur noch Anschrift, Impressum, Datenschutz und Copyright |
| 19.09.2026 | `hero-montage.jpg` (zwei Mitarbeiter, Rohbau) als siebte Ebene hinter `hero-solar` in die Hero-Folge | Auf Wunsch. Das Motiv war am 19.09.2026 schon einmal aus dem Hero genommen worden, weil im damaligen Hochformat nur ein Mitarbeiter zu sehen war; die jetzt gelieferte breite Fassung 1562x749 zeigt beide |
| 19.09.2026 | `hero-tiefenerder.jpg` durch die breite Fassung ersetzt, die Irfan geliefert hat | Auf Wunsch. Die Quelle ist 1562x749 und bringt die Unschaerfe-Fuellung schon mit; die vorherige Fassung war eine hier gebaute Montage aus dem Hochformat 462x749 |
| 02.09.2026 | Bei „Bewegung reduzieren" verschwinden die Hintergrundsymbole **vollstaendig** (nicht: ruhig stehenbleiben) | Barrierefreiheit — wer Bewegung abschaltet, will die dekorative Ebene nicht. Umgesetzt in `67a8b97` |
| 02.09.2026 | Bei der Geraetepruefung faellt der Zusatz „auf Wunsch" **ueberall** weg | Entscheidung Irfan. `index.html` (Leistungskarte) und `leistung-vde.html` (Checkliste) in `feb59a3`, die FAQ derselben Seite nachgezogen. Die uebrigen acht „auf Wunsch" im Projekt betreffen andere Themen (PV-Kopplung, App, Tueroeffner, Foerderhinweis) und bleiben |
| 02.09.2026 | Homepage wird **nicht** nach `master` gemergt, solange nicht ausdruecklich gewuenscht | Entscheidung Irfan, offen gelassen |
| frueher | Pflichtfelder im Formular sind **nur Vorname und Nachname** | So gewuenscht. Folge: eine Anfrage kann ohne Rueckmeldeweg ankommen, `Reply-To` entfaellt dann — ist so gebaut und geprueft |
| frueher | Standort im Kontaktblock heisst **„Koeln"**, nicht „Koeln Nippes" | Gekuerzt auf Wunsch |
| frueher | Alle Knopfbeschriftungen heissen **„Angebot anfragen"** (53 Stueck) | Vereinheitlicht auf Wunsch |
| frueher | Kein Formspree mehr, eigener Versand ueber `kontakt.php` | Unabhaengigkeit, keine Drittdaten |
| frueher | `hero-5.jpg` (Foto des Inhabers) ist aus der Hero-Folge genommen | Auf Wunsch |

---
| 07.12.2026 | **Live bei Hostinger: Stand `94617fd`** (Herkunft-Feld im Kontaktformular, Wallbox-Seite § 14a statt 22 kW). 15 Dateien aus `homepage/pakete/2026-12-06/homepage-aenderung-2026-12-06.zip` per Dateimanager in `public_html` hochgeladen, „Replace all“. | Freigabe Irfan 06.12.2026. Gemessen live 07.12.2026 21:45: 14 HTML-Seiten SHA-256-gleich mit dem Repo, `kontakt.php` 22.925 Bytes (22,39 KiB) und GET -> Weiterleitung (PHP laeuft), `#herkunft` vorhanden, mit `?utm_source=google&utm_term=test` Wert „Google-Anzeige \| Keyword: test“ (Formular nicht abgesendet), leistung-wallbox.html: „§ 14a“ 2x, „22 kW“ 0x. |
| 12.12.2026 | **Live bei Hostinger: Stand `e37c03e`** (Foto 4 Monteur am Handy auf 80 %). Nur `index.html` per Dateimanager (hPanel → Dateimanager → public_html, Upload, „Replace all files in destination folder“) ersetzt, danach Dashboard → Cache leeren. Hochgeladen aus `git show HEAD:index.html` (LF), nicht aus der Arbeitskopie (CRLF, 222.224 Bytes). | Freigabe Irfan 12.12.2026. Vorher gemessen: live `index.html` SHA-256-gleich mit `94617fd`, seitdem nur `index.html` geaendert. Danach gemessen: Dateimanager 213,42 KiB; `elektrotechnik-paulus.de/`, `/index.html` und `www.` liefern je 218.544 Bytes, SHA-256-gleich mit dem Repo, neue Regel enthalten. Das CDN liefert `hero-monteur.jpg` verkleinert aus (1600x1270 statt 1792x1422, gleiches Seitenverhaeltnis), der 80-%-Ausschnitt bleibt dadurch gleich. |

## 5. Was offen ist

### Stand 29.10.2026 -- zum Weitermachen

1. ~~**Bewertungsleiste freigeben?**~~ **Freigegeben 30.10.2026, im Arbeitsbranch.** Kleine Fassung mit 5 Google-Bewertungen auf
   `claude/affectionate-thompson-uq3amz` (Vorschau
   `.../vorschau/claude-affectionate-thompson-uq3amz/` und Netlify
   `homepage-paulus-vorschau`). Noch **nicht** im Arbeitsbranch.
2. **Check24-Profil freischalten:** Galeriebilder hochladen (ZIP liegt bei
   Irfan). Danach Bewertungen holen -- Netz zu Check24 ist freigegeben.
3. **Hostinger-Automatik:** drei FTP-Secrets und Variable `HOSTINGER_BRANCH`
   bei GitHub eintragen (Probelauf 24 am 29.10.: alle leer).
4. **Montagefoto mit Mitarbeiter auf den Schultern** -- im Hero und im
   Bilderband lassen oder ersetzen? Entscheidung Irfan.
5. Ob `seite-13-10.zip` hochgeladen ist, ist unbekannt.


### Stand am Ende der Sitzung vom 19.09.2026

Alles committet und gepusht, Arbeitsverzeichnis sauber. Letzter Commit
`060caf9`. Was diese Sitzung gemacht hat, von hinten nach vorn:

| Commit | Was |
|---|---|
| `ee8378d` | Am Rechner bleibt der Header durchgehend gross, er schrumpft nur noch unter 901 px |
| `669b373` | Header faehrt am Seitenende nicht mehr weg; Logo und die vier Menuepunkte sind aus der Fusszeile entfernt |
| `dbaee4a` | `hero-montage.jpg` als siebte Hero-Ebene hinter der Solaranlage |
| `1c18058` | `hero-tiefenerder.jpg` durch die von Irfan gelieferte breite Fassung ersetzt |

**Offen, und das Wichtigste zuerst:**

1. **Das Vollpaket `seite-30-09.zip` ist gebaut und an Irfan uebergeben
   (30.09.2026); hochladen muss er es selbst.** 262 Dateien, 4,37 MiB, Stand
   `037cdf0`. **Der Versuch, es ueber die Automatik hochzuladen, ist am
   30.09.2026 belegt gescheitert:** der von Hand gestartete Lauf
   (`workflow_dispatch`, Lauf 6) meldete „Noch kein Zugang hinterlegt" und
   uebersprang die Uebertragung -- die drei FTP-Secrets fehlen weiterhin.
   Chrome fernsteuern geht aus dieser Sitzung ebenfalls nicht: die Werkzeuge
   der Erweiterung sind hier nicht vorhanden (geprueft am 30.09.2026).
   Das Vorgaengerpaket war `seite-28-09.zip`, Stand `639c87a`. Gegengeprueft: Archiv lesbar, alle vierzehn HTML-Seiten darin,
   dazu `.htaccess` und `kontakt.php`, nichts Fremdes, `index.html` und
   `hausverwaltungen.html` bytegleich mit der Arbeitskopie. **Entpacken nach**
   `/files/domains/elektrotechnik-paulus.de/public_html/`, **danach den
   CDN-Cache leeren.** `kontakt-konfig.php` liegt nur auf dem Server und ist
   nicht im Paket -- das Entpacken fasst sie nicht an. Neu bauen jederzeit mit
   `python3 docs/werkzeuge/paket.py`.
   **Ob es oben liegt, ist ungeprueft** -- die Maschine sieht die Live-Seite
   nicht (siehe unten). Zum Unterscheiden dient ein Blick, der ohne Werkzeug
   auskommt: am Rechner nach unten scrollen. **Bleibt der Kopf gross, ist das
   neue Paket drauf; schrumpft er auf einen schmalen Streifen, ein alter
   Stand.** Solange das nicht geklaert ist: erst fragen, bevor etwas darauf
   aufbaut.
2. **Die Automatik ist gebaut und wartet nur noch auf die Zugangsdaten.**
   `.github/workflows/hostinger-hochladen.yml` laedt das Paket per FTP nach
   `public_html`. Das geht nur ueber GitHub: dessen Server erreichen Hostinger,
   diese Umgebung nicht (gemessen am 28.09.2026 -- Port 21, 22 und 65002
   abgewiesen, HTTPS zur Seite `connect_rejected`).

   **Was noch fehlt, und nur Irfan kann es eintragen** -- drei *Secrets* des
   Repositories:

       HOSTINGER_FTP_SERVER      die FTP-Adresse aus dem Hostinger-Konto
       HOSTINGER_FTP_BENUTZER
       HOSTINGER_FTP_PASSWORT

   Dazu eine *Variable* `HOSTINGER_BRANCH` mit dem Arbeitsbranch aus Abschnitt 1
   dieser Datei. **Ohne sie laedt der Ablauf den Standardbranch hoch** -- also
   `master`, und da wird nicht hineingemergt. Zweite, freiwillige Variable:
   `HOSTINGER_ZIELORDNER`, ohne Angabe `public_html`.

   Solange kein Secret hinterlegt ist, endet jeder Lauf gruen und uebertraegt
   nichts; fehlt nur eines von dreien, bricht er ab. Zum Ausprobieren gibt es
   den Ablauf auch von Hand mit zwei Schaltern: `probelauf` zeigt nur, was
   hochginge, `aufraeumen` loescht auf dem Server, was es hier nicht mehr gibt
   (Voreinstellung: nicht loeschen -- im Webverzeichnis liegt noch eine alte
   Kopie von `public_html`, siehe weiter unten).

   **Ungeprueft bleibt die FTP-Verbindung selbst.** Diese Umgebung kommt nicht
   an den Server. Der erste echte Lauf ist die Probe; wahrscheinlichster
   Stolperstein ist die TLS-Einstellung (`ftp:ssl-force`), falls Hostinger auf
   diesem Zugang kein FTPS anbietet. Die Fehlermeldung sagt es dann deutlich.
3. ~~**Die Handynummer auf der Seite ist eine Uebergangsloesung.**~~ **Erledigt 30.10.2026: zurueck auf `0221 29894083`.** Solange die
   Vodafone-Leitung nicht laeuft, steht ueberall `0157 7544 0510`. Sie steht
   dort schon seit dem 15.09.2026 -- am 28.09.2026 nachgemessen und bestaetigt:
   in allen vierzehn Dateien nur diese eine Nummer, sichtbar und als
   `tel:`-Form, und keine andere. **Sobald Vodafone laeuft, muss sie an
   95 Stellen zurueck** -- und zwar zusammen mit Google Ads, sonst passen
   Anzeige und Zielseite nicht mehr zusammen.
4. **Eine unbeantwortete Rueckfrage:** In der Fusszeile steht noch die Koelner
   Silhouette (`footer.legalbar::before`, Maske aus `skyline-koeln.svg`).
   Irfan hatte „Logo und Icon loeschen" gesagt; entfernt wurde das Logo mit
   seinem Quadrat -- beides steckt in einer einzigen SVG-Datei und laesst sich
   nicht halbieren. Ob die Silhouette auch weg soll, ist **nicht beantwortet**.
5. **Zwei aeltere Fragen, seit dem 15.09.2026 offen:** Ist die Testanfrage vom
   Handy als Mail bei `info@elektrotechnik-paulus.de` angekommen? Und: ohne
   JavaScript ist weder der Erfolgs- noch der Fehlerkasten des Formulars
   sichtbar -- das besteht seit dem 02.09.2026 und wurde nie entschieden.

**Nachgemessen am 19.09.2026, was diese Maschine erreicht** (das Ergebnis vom
12.09. ist damit bestaetigt und praeziser):

    github.com, api.github.com, raw.githubusercontent.com   erreichbar
    registry.npmjs.org, pypi.org                            erreichbar
    ayar20260808.github.io  (die Vorschau)                   403 gesperrt
    elektrotechnik-paulus.de                                 403 gesperrt
    magenta-crocodile-313036.hostingersite.com               403 gesperrt
    hpanel.hostinger.com, statuspage.hostinger.com           403 gesperrt
    google.com, wikipedia.org                                403 gesperrt

Ports 21 (FTP), 22 und 65002 (SFTP) sind ebenfalls zu, Zugangsdaten liegen
keine in Projekt oder Umgebung. **Hochladen kann diese Maschine also nicht,
in keinem Protokoll.** Geprueft mit `curl` und mit dem Web-Werkzeug, gleiches
Ergebnis. Nicht erneut versuchen.

**Die Vorschau-Adresse, die der Nutzer bekommt, sieht die Maschine nie.**
Geprueft wird gegen einen lokalen Server im Arbeitsverzeichnis
(`python3 -m http.server 8080 --bind 127.0.0.1`). Derselbe Quelltext, also
belastbare Messwerte -- aber alles, was nur auf dem Server schiefgehen kann
(Dateirechte, Cache, unvollstaendig entpackt), ist von hier aus unsichtbar.

---

### Braucht eine Entscheidung von Irfan

1. ~~**Bilderband-Tempo.**~~ **Am 04.09.2026 ausgemessen und erledigt — es
   bleibt bei 140 s.** Im Browser gemessen, alle 26 Bilder geladen:

       Fenster  390 px   Bild 106x53   Gruppe 1399 px   10,0 px/s
       Fenster 1280 px   Bild 132x66   Gruppe 1742 px   12,4 px/s
       Fenster 1920 px   Bild 156x78   Gruppe 2054 px   14,7 px/s

   Uebliche Laufbaender liegen bei 30 bis 80 px/s. Die Frage „laeuft es zu
   schnell" beantwortet sich damit von selbst: Es laeuft sehr langsam. 168 s
   wuerden auf 8 bis 12 px/s bremsen, dann wirkt es stillstehend. Der
   CSS-Kommentar nannte falsche Werte (2650 px, 19 px/s) und ist korrigiert.

   **Messfalle dabei:** `--header-hoehe` steht im CSS nur als Rueckfallwert
   139px, gesetzt wird sie per JavaScript auf 82 bis 103 px. Wer mit 139
   rechnet, kommt auf ein Drittel zu viel. Und die Bandbilder sind `lazy` —
   ohne Scrollen zum Band misst man Breite 0.
2. ~~**Herkunft der Koelner Silhouette.**~~ **Geklaert am 04.09.2026: von
   Irfan selbst erstellt.** Damit liegen die Rechte beim Betrieb, es braucht
   keine Lizenz und niemand kann nachfordern. Nicht erneut aufwerfen.
3. **Datenschutztext zum Kontaktformular.** Der Abschnitt nennt keinen
   Dienstleister. Ob der Versand ueber Google Workspace genannt werden muss,
   ist eine Rechtsfrage — **nicht eigenmaechtig aendern.**
4. **`master`-Frage.** 163 Commits liegen davor. Vorspulen waere sauber, ist
   aber nicht entschieden.

### Kann ohne Rueckfrage gemacht werden

5. **Zweite Domain** `elektropersonal-aya…` haengt am selben Wix-Konto —
   Entscheidung ueber ihr Schicksal offen.
6. **Jimdo pruefen** (die alte Domain lag frueher dort).
7. ~~**Formspree-Konto abschalten**~~ **Erledigt am 12.09.2026 -- Konto
   geloescht, von Irfan gemeldet.** Damit haelt kein Drittanbieter mehr
   Kontaktdaten dieses Betriebs; der Weg laeuft vollstaendig ueber
   `kontakt.php` und Google Workspace.

   **Offen und nachzufragen: Wurden die alten Anfragen vorher gesichert?**
   Es waren Kundendaten, und das Loeschen ist endgueltig. **Falls nicht:**
   Formspree hat die Anfragen damals per Mail weitergeleitet -- sie
   liegen also mit hoher Wahrscheinlichkeit noch im Postfach. Dort nach
   alten Formspree-Mails suchen. **Ungeprueft**, aber die naheliegende
   Rettung.

   **Vor dem Abschalten gemessen: Es hing nachweislich nichts mehr daran.**
   Das Formular sendet an `action="kontakt.php"`, und `kontakt.php`
   verschickt ueber einen eigenen SMTP-Client. Das Wort "formspree" kommt
   im gesamten ausgelieferten Stand **genau einmal** vor -- als Kommentar
   in `kontakt.php`, der die Geschichte erklaert ("Ersetzt den Umweg ueber
   Formspree -- die Daten verlassen das Haus nicht mehr"). **Keine
   Abhaengigkeit.** Abschalten ist gefahrlos.

   **Reihenfolge, weil Loeschen dort endgueltig ist:**

   1. Anmelden
   2. **Zuerst die alten Anfragen sichern** -- es sind Kundendaten. Ob sie
      aufbewahrt werden muessen, ist eine kaufmaennische Frage; sichern
      kostet nichts, also sichern. Moeglicherweise liegen sie ohnehin
      im Postfach, weil Formspree sie weitergeleitet hat -- das aber
      **pruefen**, nicht annehmen.
   3. Erst danach Formular bzw. Konto loeschen
   4. Bestaetigung aufbewahren

   **Die Oberflaeche von Formspree hat diese Sitzung nie gesehen.** Keine
   Klickwege aus dem Gedaechtnis nennen -- Screenshot anfordern.

---

## 6. Umzug nach Hostinger

**Erledigt:** Konto und PHP-Website angelegt, Seite hochgeladen, auf der
Testadresse geprueft.

### Reihenfolge — daran haengt die Domain

| # | Schritt | Wer |
|---|---|---|
| 1 | Aktuelles Paket in `public_html` hochladen | **erledigt 02.09.2026** |
| 2 | Google-App-Passwort erzeugen | **erledigt 02.09.2026** |
| 3 | `kontakt-konfig.php` **ueber** `public_html` anlegen | **erledigt 02.09.2026** |
| 4 | Testanfrage abschicken, Ankunft bei `info@…` pruefen | **erledigt 02.09.2026 — Mail kam an** |
| 5 | DNS bei Wix: A-Record auf `92.113.18.111`, `www` als CNAME | **erledigt 03.09.2026** |
| 6 | AuthInfo-Code bei Wix holen, Domain uebertragen | **erledigt 03.09.2026** |
| 7 | Wix kuendigen | Irfan |

**Zu Schritt 1 (erledigt am 02.09.2026):** 246 Dateien als ZIP hochgeladen und
im hPanel-Dateimanager entpackt. Das Extract-Fenster setzt das Ziel aus
*Choose folder name* + *Select the destination* zusammen. Richtig ist deshalb:
im Zielwaehler einmal auf `..` (Ziel wird
`/files/domains/elektrotechnik-paulus.de/`), als Ordnernamen `public_html`
eintippen, *Overwrite existing files* anhaken. **Der Dateimanager aktualisiert
die Liste danach nicht von selbst** — es sieht aus, als sei nichts passiert.
Erst F5 zeigt das Ergebnis.

Nachgewiesen ueber vorausberechnete Dateigroessen: `index.html` 125,05 →
**132,46 KiB**, `kontakt.php` 9,67 → **10,09 KiB**, beide auf die Stelle genau
wie erwartet. Diese Methode ersetzt die unzuverlaessige Speicheranzeige.

**Aufgeraeumt am 03.09.2026:** Die zwei oeffentlich abrufbaren ZIP-Dateien in
`public_html` — `homepagehostinger.zip` und `elektrotechnikpauluswebsite.zip` —
sind geloescht. Merkregel fuer kuenftige Uploads: **das Upload-ZIP nach dem
Entpacken sofort loeschen**, es liegt sonst offen im Netz.

**Stand Kontaktformular (02.09.2026).** `kontakt-konfig.php` liegt richtig unter
`/files/domains/elektrotechnik-paulus.de/` und **wird gefunden** — nachgewiesen
dadurch, dass ein direkter Aufruf von `kontakt.php` auf die Startseite mit dem
roten Fehlerkasten umleitet statt mit HTTP 500 abzubrechen. Der Versand
scheitert erst an der Anmeldung bei Google.

**Das Formular laeuft seit 02.09.2026.** Der Weg dorthin, damit ihn niemand
nochmal suchen muss:

Google prueft Benutzername und Passwort **als Paar**. In der Konfiguration
steht `info@elektrotechnik-paulus.de` als `smtp_benutzer`, also muss das
App-Passwort auch aus **diesem** Konto stammen. Das erste stammte aus
`ayar@elektrotechnik-paulus.de` und wurde deshalb abgelehnt.

Fuer `info@` waren App-Passwoerter zunaechst gar nicht verfuegbar („Die
gesuchte Einstellung ist fuer Ihr Konto nicht verfuegbar"), weil die
Zwei-Schritt-Bestaetigung fehlte. Nach dem Einschalten erschien die Funktion.

**Beim Wechsel zwischen Konten aufpassen:** Google haengt an die Adresse eine
Kontonummer (`/u/0/`, `/u/2/`). Wer sie von Hand eintippt, landet im
Standardkonto — genau so entstand der erste Fehlversuch. Sicherer ist der Weg
ueber das Suchfeld „Google-Konto durchsuchen" innerhalb des richtigen Kontos.

**Achtung fuer die Fehlersuche:** Die Seite loescht `?gesendet=1` und
`?fehler=1` sofort wieder aus der Adresszeile (`adresseSaeubern()` per
`history.replaceState`). Das Ergebnis steht also **nicht** in der Adresszeile,
sondern auf der Seite: „Anfrage ist raus" bei Erfolg, roter Kasten „Die Anfrage
konnte nicht gesendet werden" bei Misserfolg. Den genauen Grund protokolliert
`kontakt.php` per `error_log` — ohne das Passwort, das ist im Code
ausdruecklich abgesichert.

**Ebenfalls gemessen:** Die Hostinger-Testadresse ersetzt im ausgelieferten
Text die echte Domain durch die Testdomain. Auf der Seite steht deshalb
`info@magenta-crocodile-313036.hostingersite.com`. Im Quelltext ist die Adresse
fest und richtig eingetragen (`index.html:1259`), und nirgends wird sie aus dem
Hostnamen gebaut — kein Fehler der Seite.

### Schritt 5 — die genauen Werte (02.09.2026 bei Hostinger abgelesen)

Hostinger bietet **zwei** Wege an. **Der empfohlene ist fuer uns der falsche.**

| Weg | Was passiert | Folge fuer die Mail |
|---|---|---|
| „Ueber Nameserver verbinden" | Die ganze DNS-Verwaltung wandert zu Hostinger (`athena.dns-parking.com`, `apollo.dns-parking.com`) | **Toedlich, solange MX und SPF dort nicht angelegt sind.** Die alten Eintraege bei Wix werden nicht mehr gefragt |
| **„Ueber DNS-Eintraege verbinden"** | Nur A und CNAME aendern, Nameserver bleiben bei Wix | **Sicher** — MX und TXT bleiben unberuehrt |

**Also den zweiten Weg nehmen.** Diese Eintraege sind bei Wix zu setzen:

| Typ | Name | Wert | TTL |
|---|---|---|---|
| A | `@` | `92.113.18.111` | 300 |
| CNAME | `www` | `elektrotechnik-paulus.de` | 300 |

Hostinger weist ausserdem darauf hin: **alle anderen bestehenden A- oder
CNAME-Eintraege fuer `@` und `www` entfernen.** Bei Wix zeigen die heute auf
Wix-Server. Alles andere — MX, TXT, und was sonst noch da ist — bleibt stehen.

Bestaetigt am 02.09.2026 durch Hostinger selbst: die aktuellen Nameserver sind
`ns10.wixdns.net` und `ns11.wixdns.net`. Die Messung aus der frueheren Sitzung
stimmt also.

**Spaeter, vor der Wix-Kuendigung:** Mit der Kuendigung verschwinden auch die
Nameserver bei Wix — die DNS-Verwaltung muss dann umziehen. Reihenfolge dabei:
**erst MX und SPF bei Hostinger anlegen und pruefen, dann die Nameserver
umschalten.** Nie andersherum.

### Mail repariert — nachgemessen am 04.09.2026, 05:34 Uhr

Der Vorfall vom Vorabend ist behoben. Beide autoritativen Nameserver liefern
jetzt:

    MX   @   Prio 10  aspmx.l.google.com
    TXT  @   v=spf1 include:_spf.google.com ~all

Kein Hostinger-MX mehr, kein Hostinger-SPF. Nachgewiesen mit
`python3 docs/werkzeuge/dnsfrage.py --autoritativ`, inklusive
NXDOMAIN-Kontrolle gegen Zwischenspeicher.

**Was am Vorabend passiert war:** Hostinger hat beim Transfer entgegen der
gewaehlten Option eigene Nameserver gesetzt (`aurora`/`nebula.dns-parking.com`)
und die Zone mit eigenen Mail-Eintraegen befuellt — obwohl der
Bestaetigungsdialog vorher die richtigen Google-Werte anzeigte. Vier Stunden
lang faengt `mx1.hostinger.com` mit Prioritaet 5 die Mail ab.

**Die Lehre, die bleibt:** Ein Bestaetigungsdialog, der die richtigen Werte
anzeigt, ist kein Beweis, dass sie auch angelegt werden. Nach jeder Uebernahme
autoritativ nachmessen. Und: die Loeschungen brauchten mehrere Stunden bis sie
griffen — nicht vorschnell auf „hat nicht geklappt" schliessen, sondern
nachmessen und Zeit geben.

### Die Seite laeuft jetzt ueber Hostingers CDN — offen, ob gewollt

Ebenfalls am 04.09.2026 gemessen:

    elektrotechnik-paulus.de       A      89.116.213.50 , 91.108.127.221
    www.elektrotechnik-paulus.de   CNAME  www.elektrotechnik-paulus.de.cdn.hstgr.net

`hstgr.net` ist Hostinger. Die frueheren Werte (`92.113.18.111`, `www` als
CNAME auf die Domain selbst) sind ersetzt. Unklar, ob Irfan den CDN-Schalter
umgelegt hat oder Hostinger es selbst tat.

**Nachgemessen am 12.09.2026 mit `dnsfrage.py`, sechs uebereinstimmende
Antworten:**

    NS    aurora.dns-parking.com | nebula.dns-parking.com
    MX    Prio 10 aspmx.l.google.com
    TXT   v=spf1 include:_spf.google.com ~all
    A     191.101.104.10 | 212.1.212.187

**MX, TXT und NS stehen unveraendert -- die Geschaeftsmail ist unberuehrt.**

**Die A-Adressen sind aber andere als am 04.09.** Damals `89.116.213.50`
und `91.108.127.221`, jetzt `191.101.104.10` und `212.1.212.187`. **Das
ist kein Fehler:** Hinter einem CDN wechseln die Ausliefer-Adressen, das
ist sein Normalbetrieb. Belegt dadurch, dass die Seite am selben Tag
nachweislich ausliefert -- Google hat die Sitemap erfolgreich geholt.

**Wichtig fuer kuenftige Sitzungen: die Zahlen vom 04.09. nicht als
Sollwert behandeln und nicht "wiederherstellen".** Ein A-Eintrag, der von
der Dokumentation abweicht, ist hier erwartbar. Verlaesslich sind MX, TXT
und NS -- die muessen stehen.

**Praktische Folge:** Geaenderte Dateien kommen verzoegert bei Besuchern an,
der Zwischenspeicher liefert erst die alte Fassung. Vor jedem Sichttest nach
einem Upload den CDN-Zwischenspeicher im hPanel leeren.

### CDN und Cache — Wege im hPanel, am 04.09.2026 am Bildschirm gefunden

**hPanel → Websites → in der Zeile der Domain auf „Armaturenbrett".** Nicht ins
Drei-Punkte-Menue daneben: dort steht „Loeschen", das entfernt die Website.

Auf dem Armaturenbrett oben rechts drei Statusabzeichen, alle gruen:
**Malware-geschuetzt, SSL, CDN.** Damit ist zweierlei belegt — Hostinger hat
nach der Domain-Uebernahme ein gueltiges Zertifikat ausgestellt, und das CDN
laeuft tatsaechlich. Hostingers Doku nennt CDN erst ab „Premium", der Tarif
hier ist **Einzel** — die Doku ist also veraltet, nicht die Messung.

**Nachgeprueft am 11.09.2026 auf einem Screenshot der Seite.** Geaendert hat
sich nur der Name des Menuepunktes: er heisst jetzt **Dashboard**, nicht mehr
*Armaturenbrett*. Alles andere steht unveraendert -- Kasten
**Grundausstattung**, Abschnitt **Cache**, beide Knopfnamen gleich.

**Korrektur vom 12.09.2026 -- die folgende Wegangabe war irrefuehrend.**
Sie beschreibt das Menue **innerhalb einer Website**, nicht das der
Kontoebene. Am 12.09. wurde die Kontoebene auf einem Screenshot gesehen;
dort gibt es **keinen** Eintrag *Dashboard* und auch kein *Hosting-Plan*.
Die linke Leiste enthaelt dort:

    Home · Agent · Websites · Domains · E-Mails · Weitere Dienste
    Hostinger Apps:  KI Builder · E-Mail-Marketing · Ecommerce
    KI-Agenten:      OpenClaw · Hermes Agent · n8n · Paperclip
    Entwickler-Tools: VPS · GPU · API · ai-router (nexos.ai)

**Es braucht also zuerst einen Schritt tiefer: `Websites` anklicken, dann
die Zeile der Domain.** Erst dort erscheint das Menue mit *Dashboard*.
Wer die Angabe unten auf der Kontoebene sucht, findet sie nie -- genau das
ist am 12.09. passiert.

Der Weg **innerhalb der Website**: linkes Menue **Dashboard** (erster
Eintrag unter dem Suchfeld, ueber *Hosting-Plan*), dann im Kasten
**Grundausstattung** der vierte Abschnitt **Cache**, zwischen
*Dateimanager* und *Hosting-Plan*. Dort zwei Knoepfe:

- **„Cache leeren"** — wirft die Kopien auf den CDN-Zwischenservern weg
- **„Vorschau ohne Cache"** — zeigt die Seite direkt vom Server, am
  Zwischenspeicher vorbei

**Reihenfolge nach einem Upload:** erst *Vorschau ohne Cache* (stimmt die
Aenderung?), dann *Cache leeren* (damit Besucher sie auch bekommen). So wird
erst geprueft und dann veroeffentlicht.

`Strg`+`F5` hilft hier nicht — das leert nur den Browser, nicht den
CDN-Server davor.

### Entscheidung 04.09.2026: `elektropersonal-ayar.de` laeuft aus

Irfan nimmt die zweite Domain nicht mit zu Hostinger. Gemessen vor der
Entscheidung, damit klar ist, was verloren geht:

    elektropersonal-ayar.de   NS   ns10/ns11.wixdns.net
                              A    185.230.63.107 / .171 / .186   (Wix)
                              MX   — kein Eintrag
                              TXT  — kein Eintrag

**Kein MX, kein SPF: auf der Domain laeuft keine E-Mail.** Sie leitet nur auf
die Hauptseite um und zeigt dafuer noch auf die alten Wix-Adressen. Verloren
geht also ausschliesslich die Weiterleitung.

**Restrisiko, das Irfan selbst pruefen muss:** Steht die Adresse gedruckt
irgendwo — Visitenkarten, Fahrzeug, Stempel, Branchenbuch, Signatur? Eine freie
`.de` wird oft binnen Tagen neu registriert; danach zeigt eine gedruckte
Adresse auf fremde Inhalte.

Wann sie frei wird, haengt von der Abwicklung der Wix-Kuendigung ab. Bis dahin
ist die Entscheidung umkehrbar: ein Transfer kostet 4,99 € inklusive einem Jahr.

### Urlaubshinweis — wie er funktioniert und wo die Falle liegt

Ueber dem Kontaktformular in `index.html` steht ein Kasten, der einen Urlaub
ankuendigt. Er besteht aus drei Teilen, die zusammengehoeren:

    HTML   <div class="form-urlaub" id="urlaubshinweis" data-bis="2026-09-06">
    CSS    .form-urlaub{...}          heller Grund, gelbe Kante links
    JS     if (new Date() > bis) hinweis.remove();

**`data-bis` ist der letzte Urlaubstag.** Danach nimmt das JavaScript den
Kasten aus der angezeigten Seite. Wichtig zu verstehen: Es loescht ihn **aus
der Anzeige, nicht aus der Datei**. Der Text bleibt im Quelltext stehen und
wird von jedem Besucher mitgeladen. Ohne JavaScript -- etwa bei Suchmaschinen
-- waere ein veralteter Hinweis weiterhin sichtbar. Wer sicher gehen will,
nimmt den Block nach dem Urlaub aus der Datei.

**Die Falle: Das Datum steht an zwei Stellen.** Einmal als `data-bis` im
Attribut, einmal ausgeschrieben im Text. Wer nur eines aendert, bekommt eine
Seite, die etwas anderes sagt als sie tut. Deshalb steht im Code ein Kommentar
darueber, der genau darauf hinweist.

**Beim Entfernen aufpassen:** Der umschliessende `<div data-reveal>` umfasst
Hinweis **und** Formular. Nimmt man ihn mit, verliert das Formular seine
Einblendung und bleibt auf Deckkraft 0 -- also unsichtbar. Nur den inneren
Block anfassen.

**Pruefen ohne zu warten:** Mit Playwright laesst sich die Uhr des Browsers
stellen (`addInitScript`, `Date` ueberschreiben). Am 04.09.2026 so geprueft:
am 4. und 6. September sichtbar, am 7. verschwunden.

**Am 09.09.2026 unter echten Bedingungen bestaetigt**, ohne gestellte Uhr, mit
dem tatsaechlichen Datum drei Tage nach dem letzten Urlaubstag:

| Messwert | Ergebnis |
|---|---|
| `document.getElementById('urlaubshinweis')` | `null` -- Kasten hat sich selbst entfernt |
| Formular Breite x Hoehe | 584 x 568 px |
| Formular `opacity` | **1** -- die Einblendung hat gegriffen |
| Formular `display` | `grid` |
| Eingabefelder | 7, alle vorhanden |

Damit ist die oben beschriebene Falle nachweislich **nicht** eingetreten: Das
JavaScript fasst nur `#urlaubshinweis` an, der umschliessende `<div data-reveal>`
bleibt stehen und blendet das Formular normal ein. Ein Screenshot des Formulars
lag vor.

**Am 10.09.2026 aus der Datei genommen.** Entfernt wurden genau acht Zeilen
in `index.html` (Kommentar plus `div.form-urlaub`), nichts hinzugefuegt.
`<div data-reveal>` davor und `<form>` dahinter blieben stehen.

**Die Mechanik ist absichtlich stehengeblieben** — CSS `.form-urlaub`, das
JavaScript und der Eintrag in der Symbolanimation. Beides ist ohne den Block
nachweislich harmlos: das JavaScript steigt bei `if (!hinweis) return;` aus,
und ein Selektor ohne Treffer liefert eine leere Liste. Der Vorteil: Der
Kasten ist beim naechsten Urlaub mit vier Zeilen wieder da, statt neu gebaut
werden zu muessen. Dieser Schnipsel gehoert dann direkt vor `<form id="kontaktform"`:

```html
<div class="form-urlaub" id="urlaubshinweis" data-bis="JJJJ-MM-TT">
  <b>Wir sind bis zum T. Monat JJJJ im Urlaub.</b>
  <p>Ihre Anfrage erreicht uns trotzdem — wir beantworten sie, sobald wir zurück sind.</p>
</div>
```

**Das Datum steht auch dann wieder an zwei Stellen** (`data-bis` und der Text).
Beide anpassen, sonst sagt die Seite etwas anderes als sie tut.

Nachgemessen ueber 3 Breiten x 2 Bewegungsmodi, **null Befunde**:

| Breite | Formular | opacity | Felder | Symbole ueber dem Formular |
|---|---|---|---|---|
| 390 px | 350 x 718 | 1 | 7 | 0 |
| 768 px | 691 x 544 | 1 | 7 | 0 |
| 1440 px | 575 x 568 | 1 | 7 | 0 |

Die Hoehe 568 px bei 1440 px ist dieselbe wie am 09.09. — das Entfernen hat
das Formular selbst nicht angetastet. Bei `prefers-reduced-motion` waren es
0 statt 2 Symbole, die Entscheidung vom 02.09. gilt also weiter.

### Paket in ein volles public_html entpacken (04.09.2026)

Das Entpacken bricht mit **409 Conflict** ab, wenn die Zieldateien schon
existieren. Der Fehler kommt vom Entpacken, nicht vom Hochladen -- das ZIP ist
danach trotzdem da.

**Loesung: im Extract-Fenster „Overwrite existing files" anhaken.** Am
04.09.2026 geprueft, funktioniert. Beim ersten Upload am 02.09. war
`public_html` noch leer, deshalb war das vorher nie getestet.

**Dateinamen verlieren beim Herunterladen die Bindestriche** --
`seite-04-09-c.zip` kam als `seite0409c.zip` an. Beim ZIP egal, weil die Namen
im Archiv unversehrt bleiben. Genau deshalb immer ein Paket schicken und nie
Einzeldateien.

**Reihenfolge nach dem Entpacken:** F5 (der Dateimanager aktualisiert nicht von
selbst) → Groesse von `index.html` gegen den erwarteten Wert halten → das ZIP
loeschen, sonst liegt es oeffentlich abrufbar herum → *Vorschau ohne Cache*
→ *Cache leeren*.

### Stand der Veroeffentlichung

**11.09.2026: Commit `9420917` ist live.** Paket
`seite-11-09-9420917.zip` von Irfan nach `public_html` entpackt. Belegt ueber
die Dateigroesse: `index.html` zeigt im Dateimanager 142,57 KiB = 145.992
Bytes, genau der erwartete Wert. **Die Seite selbst ist noch nicht im Browser
nachgesehen** -- und von dieser Sitzung aus auch nicht nachsehbar, der
Netzzugang weist beide Adressen ab (`connect_rejected`, Richtlinie des
Proxys). Offen bleibt damit die Sichtpruefung, und ob das ZIP aus
`public_html` geloescht wurde.

Enthalten ist alles seit `04487d7`, darunter: Kontaktseite beginnt mit dem
Band, Baender am Seitenende, enge Bandhoehen, Anliegen-Feld anfangs leer,
Standort Koeln Nippes, Einleitungssatz aus dem Hero entfernt, Hero-Animation
schneller und heller, Kopf bleibt beim Klick auf Start gross, Hero-Text am
Handy hoeher.

**Doppelter Ordner nach dem Upload (11.09.2026).** In
`domains/elektrotechnik-paulus.de` liegen seither zwei Ordner nebeneinander:

    public.html    mit Punkt        das Versehen
    public_html    mit Unterstrich  das echte Webverzeichnis

Beide enthalten `index.html` mit 142,57 KiB, das Entpacken lief also zweimal.
Ausgeliefert wird nur der Unterstrich-Ordner; der Punkt-Ordner liegt
ausserhalb des Webverzeichnisses und ist von aussen nicht abrufbar. Er ist
damit kein Sicherheitsproblem, sondern Ballast: 3,45 MB von 10 GiB.

Entstanden vermutlich, weil im Extract-Feld einmal ein Punkt statt eines
Unterstrichs stand. **Merkmal fuer die naechste Sitzung:** in der nach Name
aufsteigend sortierten Liste steht der Punkt-Ordner **oben**, weil der Punkt
im Zeichensatz vor dem Unterstrich kommt. Punkt und Unterstrich sind auf
einem Screenshot nicht sicher zu unterscheiden -- die Reihenfolge schon.

**Vor dem Loeschen erst umbenennen.** Umbenennen ist umkehrbar, Loeschen ist
es nur ueber *Trash bin*. Faellt die Seite nach dem Umbenennen aus, war es der
falsche Ordner.

**Dazu ein zweiter, aelterer Fund (11.09.2026).** Im Dateimanager, Pfadzeile
`domains > elektrotechnik-paulus.de > public_html`, liegt **noch ein**
`public_html`, geaendert vor 7 Tagen -- also aus einem frueheren Upload, nicht
aus dem von heute. Damit sind es drei Ordner:

    domains/elektrotechnik-paulus.de/
      pub.html               11.09.  Versehen, ausserhalb des Webverzeichnisses
                                     (hiess zuerst public.html)
      public_html/                   das echte Webverzeichnis
        public_html/         ~04.09. alte Kopie, INNERHALB des Webverzeichnisses
        .gitignore     90 B  ~04.09. gehoert nicht aufs Ziel, paket.py schliesst sie aus

**Zum Namen des ueberzaehligen Ordners, aufgeklaert von Irfan.** Er hiess
`public.html` und wurde von ihm auf `pub.html` umbenannt -- nach dem Verfahren
"erst umbenennen, dann pruefen, dann loeschen". Die zwei verschiedenen
Lesungen aus den Screenshots waren also kein Lesefehler, sondern zwei
Zeitpunkte.

Die Lehre bleibt trotzdem stehen: **aus einem Bild allein war nicht zu
entscheiden, welche der beiden Lesungen gilt.** Verlaesslich ist die
**Position** -- in der nach Name aufsteigend sortierten Liste steht der
ueberzaehlige Ordner ueber `public_html`, weil sowohl der Punkt als auch die
kuerzere Zeichenfolge im Zeichensatz vor dem Unterstrich einsortiert werden.

Der Unterschied zaehlt: `public.html` ist von aussen nicht erreichbar, der
innere `public_html` dagegen schon -- erwartbar unter
`elektrotechnik-paulus.de/public_html/`. **Nicht gemessen**, diese Sitzung
kommt nicht an den Server. Falls er ausgeliefert wird, steht dort eine zweite,
alte Fassung der Seite im Netz: schlecht fuer die Suchmaschine, weil derselbe
Inhalt zweimal auffindbar ist.

Der Upload vom 11.09. ist richtig gelandet, belegt ueber die Zeitstempel:
`band-01-steckdose.jpg` und die uebrigen Banddateien zeigen im echten
`public_html` "vor 18 Minuten".

**04.09.2026: Commit `04487d7` war live auf `elektrotechnik-paulus.de`.**
Enthalten: Waermepumpe als fuenftes Hero-Bild, Urlaubshinweis bis 06.09.,
Datenschutz-Ueberschrift *Kontakt in Datenschutzfragen*, Pruefplakette ohne
*auf Wunsch*, `kontakt.php` mit der Passwort-Korrektur. Vom Nutzer im Browser
bestaetigt.

Ablauf, der funktioniert hat: ZIP nach `public_html`, Extract **mit**
*Overwrite existing files*, F5, ZIP loeschen, *Vorschau ohne Cache* zur
Kontrolle, dann *Cache leeren*.

### Suchmaschinen (11.09.2026)

Bei Wix hat die Plattform `robots.txt` und `sitemap.xml` selbst erzeugt. Nach
dem Umzug zu Hostinger fehlten beide. Am 11.09. angelegt, Commit `9a885eb`,
mit Paket `seite-11-09-dc9a801.zip` hochgeladen und Cache geleert. **Beide
Adressen liefern Text**, von Irfan im Browser geprueft:

    https://www.elektrotechnik-paulus.de/robots.txt
    https://www.elektrotechnik-paulus.de/sitemap.xml

Damit ist der Live-Stand `dc9a801`. An `index.html` hat sich gegenueber
`9420917` nichts geaendert, die Datei ist bytegleich -- der Upload brachte nur
die zwei neuen Dateien.

**Adressform: mit `www.`** Alle zehn HTML-Dateien nennen in ihrer
canonical-Zeile `https://www.elektrotechnik-paulus.de/` -- 32 Vorkommen mit
`www.`, null ohne. `sitemap.xml` und `robots.txt` folgen dieser Form.

Von Irfan am 11.09. geprueft: **beide Adressformen funktionieren**, mit und
ohne `www.` Ob die eine auf die andere umleitet oder beide unabhaengig
ausliefern, ist **nicht geprueft**. Fuer Google ist das unkritisch, solange
die canonical-Zeilen einheitlich sind -- und das sind sie. Eine Umleitung
waere sauberer, ist aber kein offener Fehler.

**Search Console ist bereits eingerichtet** und auf
`https://www.elektrotechnik-paulus.de/` verifiziert -- am 11.09. am Bildschirm
gesehen. Ein Bestaetigungs-Tag in der Seite ist damit **nicht noetig**. Die
Vermutung, das muesse erst noch eingerichtet werden, war falsch.

Zugang ueber das Konto *Elektrotechnik Paulus*, `ayar@elektrotechnik-paulus.de`.
Im Konto-Umschalter stehen ausserdem `irfan.ayar@gmail.com`,
`info@elektrotechnik-paulus.de`, `info@elektropersonal-ayar.de` und
`irfanprivat@googlemail.com` -- wer sich mit dem falschen anmeldet, sieht die
Property nicht.

**Befund vom 11.09.2026, Uebersichtsseite:**

    Indexierung    3 indexierte Seiten
                  10 nicht indexierte Seiten
    Leistung     120 Klicks aus der Websuche, 09.06. bis 01.09.2026
    Core Web Vitals   keine Daten, Mobil wie Computer

**Die Seite hat zehn Seiten, im Index sind drei.** Unter
*Indexierung → Seiten* stehen vier Gruende:

    Nicht gefunden (404)                  Website           4
    Seite mit Weiterleitung               Website           1
    Gefunden - zurzeit nicht indexiert    Google-Systeme    4
    Gecrawlt - zurzeit nicht indexiert    Google-Systeme    1

**Die vier 404 waren die einzige Zeile, bei der Besucher verloren gingen.**
Es sind die Seitennamen aus der Wix-Zeit:

    /cookie-einstellungen/   zuletzt geprueft 27.05.2026
    /unsere-leistungen/      13.05.2026
    /kontakt/                12.05.2026
    /ueber-uns/              28.04.2026

Dafuer ist am 11.09. eine `.htaccess` entstanden, Commit `3a5b69f`, siehe
unten. Die beiden Zeilen *zurzeit nicht indexiert* loesen sich meist von
selbst; dafuer ist die Sitemap da. *Gecrawlt - zurzeit nicht indexiert*
heisst, dass Google die Seite gelesen und abgelehnt hat -- welche das ist,
wurde **nicht nachgesehen**.

### LUECKE: `/impressum/` liefert 404 (gefunden 12.09.2026)

**Befund aus der Search Console, Zeile *Seite mit Weiterleitung*:**

    https://www.elektrotechnik-paulus.de/impressum/     zuletzt gecrawlt 22.07.2026
    Erstmals erkannt am 17.08.24                        Betroffene Seiten: 1

**Gemessen gegen den lokalen Apache mit der heutigen `.htaccess`:**

    /impressum/      HTTP 404
    /impressum       HTTP 404
    /datenschutz/    HTTP 404
    /kontakt/        HTTP 301  (zum Vergleich: funktioniert)

**Auf der Startseite gibt es `id="impressum"`**, das Sprungziel ist also
da -- nur die alte Adresse fuehrt nicht mehr hin.

**Wie die Luecke entstand.** Am 11.09. wurde die Offen-Liste aus der
Search Console gebaut und dabei vermerkt: *"Die vier 404 waren die
einzige Zeile, bei der Besucher verloren gingen."* Das stimmte **zu jenem
Zeitpunkt** -- `/impressum/` stand in der Zeile *Seite mit Weiterleitung*,
und eine Weiterleitung ist kein Verlust. Uebersehen wurde, dass diese
Weiterleitung von **Wix** stammte. Mit dem Umzug ist sie verschwunden;
Googles Eintrag ist seit dem 22.07. nur nicht nachgefuehrt.

**Die Lehre: Nach einem Plattformwechsel ist auch die Zeile *Seite mit
Weiterleitung* zu pruefen, nicht nur die 404er.** Was dort steht, hat die
alte Plattform geleistet -- und die gibt es nicht mehr.

**Warum es zaehlt:** Das Impressum ist in Deutschland Pflicht und muss
leicht auffindbar sein. Wer einem alten Google-Treffer, einem Lesezeichen
oder einem Branchenbucheintrag auf `/impressum/` folgt, landet derzeit auf
einer Fehlerseite.

**Vorgeschlagene Ergaenzung der `.htaccess`, noch nicht eingebaut:**

    RedirectMatch 301 ^/impressum/?$   https://www.elektrotechnik-paulus.de/#impressum

**Korrektur am selben Tag: `/datenschutz` hat es sehr wohl gegeben.** Die
Zeile *Gefunden - zurzeit nicht indexiert* nennt sie ausdruecklich. Die
Aussage "kein Beleg" war falsch -- ich hatte nur die 404- und die
Weiterleitungs-Zeile angesehen, nicht diese dritte.

### Vier weitere alte Wix-Adressen (12.09.2026)

Aus der Zeile *Gefunden - zurzeit nicht indexiert*, vier Seiten:

    /book-online                          Zuletzt gecrawlt: Nicht zutreffend
    /datenschutz                          Nicht zutreffend
    /service-page/anlagenmodernisierung   Nicht zutreffend
    /service-page/elektroinstallation     Nicht zutreffend

**"Nicht zutreffend" heisst: Google kennt die Adresse, hat sie aber nie
abgerufen.** Vermutlich aus der alten Wix-Sitemap. Ueber Google kommt dort
also derzeit niemand an -- ueber Lesezeichen, Druckerzeugnisse oder
fremde Verlinkungen schon.

**Alle fuenf gemessen gegen den lokalen Apache, alle 404:**

    /book-online                           404
    /datenschutz                           404
    /service-page/anlagenmodernisierung    404
    /service-page/elektroinstallation      404
    /impressum/                            404

**Alle noetigen Sprungziele sind da:** `id="impressum"`, `id="datenschutz"`,
`id="kontakt"`, `id="leistungen"` -- je genau einmal in `index.html`.
"Anlagenmodernisierung" kommt im Projekt **nirgends** vor, dafuer gibt es
also kein Gegenstueck.

**Das eigentliche Argument fuer die Ergaenzung:** Diese vier stehen heute
nicht unter *404*, weil Google sie noch nie geholt hat. **Holt es sie
irgendwann, werden sie zu 404** und wandern in die Fehlerzeile. Eine
Weiterleitung jetzt verhindert das, bevor es passiert.

**Vollstaendiger Vorschlag, noch nicht eingebaut:**

    ^/impressum/?$                        -> /#impressum
    ^/datenschutz/?$                      -> /#datenschutz
    ^/book-online/?$                      -> /#kontakt
    ^/service-page/elektroinstallation/?$ -> /leistung-elektroinstallation.html
    ^/service-page/                       -> /#leistungen

**Die letzte Zeile ist bewusst eine Verallgemeinerung**, kein geratener
Einzelfall: Jede Adresse unter `/service-page/` war bei Wix eine
Leistungsseite, und der Leistungsbereich ist dafuer das richtige Ziel.
Sie faengt damit auch `anlagenmodernisierung` und alles, was Google noch
nicht aufgelistet hat.

### Die vollstaendige Liste der alten Wix-Adressen (12.09.2026)

Aus allen vier Zeilen der Search Console zusammengetragen. **Zehn
Adressen, davon sind vier erledigt und sechs offen:**

| Alte Adresse | Zeile | Zuletzt gecrawlt | heute | Regel vorhanden |
|---|---|---|---|---|
| `/cookie-einstellungen/` | 404 | 27.05.2026 | 301 | ja |
| `/unsere-leistungen/` | 404 | 13.05.2026 | 301 | ja |
| `/kontakt/` | 404 | 12.05.2026 | 301 | ja |
| `/ueber-uns/` | 404 | 28.04.2026 | 301 | ja |
| `/impressum/` | Weiterleitung | 22.07.2026 | **404** | **nein** |
| `/datenschutz/` | Gecrawlt | 17.05.2026 | **404** | **nein** |
| `/datenschutz` | Gefunden | nie | **404** | **nein** |
| `/book-online` | Gefunden | nie | **404** | **nein** |
| `/service-page/elektroinstallation` | Gefunden | nie | **404** | **nein** |
| `/service-page/anlagenmodernisierung` | Gefunden | nie | **404** | **nein** |

**Damit ist Offen-Punkt 3 beantwortet: die Seite unter *Gecrawlt -
zurzeit nicht indexiert* ist `/datenschutz/`.** Sie wurde am 17.05.2026
gelesen und nicht aufgenommen -- **kein Inhaltsproblem einer echten
Seite**, sondern eine alte Adresse, die heute ins Leere fuehrt.

**Widerlegt:** Der Verdacht, es koenne `leistungvde.html` sein
(geschaetzt einer von vier), war falsch. Google fuehrt die Datei in
keiner der vier Zeilen -- sie ist ihm offenbar unbekannt, weil sie
nirgends verlinkt ist und nicht in der Sitemap steht. Sie soll trotzdem
weg (Offen-Punkt 8), aber sie schadet der Suchmaschine derzeit nicht.

**`^/datenschutz/?$` deckt beide Schreibweisen ab**, mit und ohne
Schraegstrich -- die Search Console fuehrt sie als zwei getrennte
Eintraege.





### Weiterleitungen, `.htaccess` (11.09.2026)

Zuordnung der vier alten Adressen:

    /unsere-leistungen/      ->  /#leistungen
    /kontakt/                ->  /#kontakt
    /cookie-einstellungen/   ->  /#datenschutz
    /ueber-uns/              ->  /

301 statt 302, damit Google die Bewertung der alten Adresse auf die neue
uebertraegt. Der Teil hinter der Raute zaehlt fuer Google nicht, dort landet
also alles auf der Startseite -- richtig so, denn dort steht der Inhalt.

**Zwei Punkte, die vor dem Hochladen zu klaeren sind:**

1. **Liegt in `public_html` schon eine `.htaccess`?** Sie ist eine versteckte
   Datei und wird nicht immer angezeigt. Das Paket wuerde sie ueberschreiben
   und damit moeglicherweise Einstellungen von Hostinger loeschen. **Nicht
   geprueft.**
2. ~~**Die Syntax ist ungeprueft.**~~ **Am 11.09.2026 gemessen, sie
   stimmt.** Der Container hatte zwar keinen Apache, aber einer liess sich
   nachinstallieren: `apt-get update && apt-get install -y apache2`. Damit
   wurde die echte `.htaccess` unter einem lokalen Apache 2.4.58 ausgeliefert
   (`AllowOverride All`, `mod_alias` an) und jede Adresse einzeln abgerufen:

       /unsere-leistungen     301 -> https://www.elektrotechnik-paulus.de/#leistungen
       /kontakt               301 -> https://www.elektrotechnik-paulus.de/#kontakt
       /cookie-einstellungen  301 -> https://www.elektrotechnik-paulus.de/#datenschutz
       /ueber-uns             301 -> https://www.elektrotechnik-paulus.de/

   Jede davon mit **und** ohne abschliessenden Schraegstrich, also acht
   Abrufe, alle acht richtig. Gegenprobe, damit die Regeln nichts Echtes
   mitreissen: alle zehn HTML-Seiten, `kontakt.php`, `robots.txt` und
   `sitemap.xml` liefern **200, keine Umleitung** -- besonders wichtig bei
   `kontakt.php`, denn `^/kontakt/?$` sieht ihr gefaehrlich aehnlich; das `$`
   verhindert den Treffer. `/gibtesnicht/` bleibt 404, im Fehlerprotokoll
   keine einzige Beanstandung. Die drei Sprungziele `#leistungen`,
   `#kontakt` und `#datenschutz` gibt es in `index.html` je genau einmal.

   **Was damit NICHT bewiesen ist:** welche Serversoftware Hostinger
   einsetzt. Gemessen wurde gegen Apache. Liefe dort etwas anderes, koennte
   das Ergebnis abweichen. Der Handgriff danach bleibt derselbe und faengt
   auch diesen Fall ab: Ein Fehler in einer `.htaccess` legt die **ganze**
   Seite mit einem Fehler 500 lahm. Nach dem Upload deshalb **zuerst die
   Startseite aufrufen**, vor allem anderen. Wiederherstellung: die Datei im
   Dateimanager loeschen oder umbenennen, die Seite ist sofort wieder da.

**Falls doch einmal neu verifiziert werden muss: HTML-Tag-Methode, nicht
DNS.** Die DNS-Methode verlangt einen zusaetzlichen TXT-Eintrag in derselben
Zone, in der der SPF-Eintrag der Geschaeftsmail steht -- und an MX und TXT
wird nicht gearbeitet.

### Noch offen — kurz und konkret

Offene Punkte zuerst, danach das Erledigte zum Nachschlagen.

| | Was | Warum es zaehlt |
|---|---|---|
| — | ~~**`.htaccess` hochladen**~~ | **Erledigt am 12.09.2026.** Beim zweiten Anlauf richtig entpackt. Irfan meldet: *"kontaktseite funtioniert"* -- `/kontakt/` leitet also um, die Datei ist im Webverzeichnis und aktiv. Siehe *Weiterleitungen sind live* |
| — | ~~**Sitemap in der Search Console eintragen**~~ | **Erledigt 12.09.2026.** Status *Erfolgreich*, 10 erkannte Seiten, gelesen am 12.09. |
| — | ~~Welche Seite ist *Gecrawlt - zurzeit nicht indexiert*?~~ | **Beantwortet 12.09.2026: `/datenschutz/`**, zuletzt gecrawlt 17.05.2026. Eine alte Wix-Adresse, die heute 404 liefert -- kein Inhaltsproblem einer echten Seite |
| 4 | Alte Wix-Seite: ist sie noch oeffentlich erreichbar? | Sie laeuft bis Fruehjahr 2027 weiter, nur ohne die Domain. Steht derselbe Text unter einer Wix-Adresse im Netz, sieht Google ihn doppelt. **Ungeprueft** -- die Adresse ist in dieser Sitzung nicht bekannt |
| 5 | ~~`.gitignore` in `public_html` entfernen~~ | **Erledigt bzw. gegenstandslos, 12.09.2026.** Die vollstaendige Liste von oben bis unten zeigt keine Datei mit fuehrendem Punkt. Dass der Dateimanager solche anzeigt, ist zweifach belegt: am 11.09. wurde `.gitignore` **mit Groesse (90 B)** abgelesen, und im Extract-Fenster steht `.trash`. Die Datei ist also weg |
| — | ~~Zertifikatswarnung pruefen~~ | **Beantwortet 12.09.2026 ohne Browsertest.** Google hat die Sitemap ueber `https://www.` erfolgreich geholt. Googlebot bricht bei einer Zertifikatswarnung ab, statt sie wegzuklicken -- der erfolgreiche Abruf belegt also ein gueltiges Zertifikat auf dem `www.`-Weg hinter dem CDN |
| — | ~~**`leistungvde.html` vom Server loeschen**~~ | **Erledigt 12.09.2026, von Irfan gemeldet.** Nicht unabhaengig nachgeprueft -- diese Sitzung kommt nicht an den Server. Urspruenglich: ohne Bindestrich, 63,68 KiB, 9 Tage alt -- der Rest des Namensfehlers vom 03.09. Sie steht **im Webverzeichnis und ist oeffentlich abrufbar** unter `/leistungvde.html`, als veraltete Zweitfassung der VDE-Seite. `robots.txt` sperrt nichts (`Allow: /`). Genau der doppelte Inhalt, der unter Punkt 4 als Risiko benannt ist -- nur nicht bei Wix, sondern auf dem eigenen Server. Im Projekt gibt es die Datei nicht, sie kann also ersatzlos weg |
| — | ~~Untermenue *Leistungen* ragt rechts aus dem Fenster~~ | **Erledigt 12.09.2026.** Irfan hat Variante B gewaehlt, `left:-18px` → `-74px` in allen zehn Dateien. 320 Pruefungen, null Befunde |

Erledigt:

| | Was | |
|---|---|---|
| — | ~~Paket hochladen~~ **04.09.2026** — Commit `04487d7` live. ~~Die verirrte `leistungvde.html` wurde beim Ueberschreiben gegenstandslos~~ **Falsch, widerlegt am 12.09.2026:** die Datei liegt weiterhin auf dem Server. Siehe Offen-Punkt 8 | |
| — | ~~`elektropersonal-ayar.de` mitnehmen?~~ **04.09.2026: auslaufen lassen** | siehe unten |
| — | ~~Ersparnis neu rechnen~~ **09.09.2026: mindestens 223,63 €/Jahr** | drei Zahlen fehlen noch, siehe Kostenkapitel — **zwei davon nur bis zur Wix-Kuendigung ablesbar** |
| — | ~~`seite-10-09.zip` hochladen~~ **ueberholt 11.09.2026** — hochgeladen wurde `seite-11-09-9420917.zip` mit demselben Inhalt und allem Spaeteren | |
| — | ~~Seite im Browser nachsehen~~ **11.09.2026** — ueber *Vorschau ohne Cache*, "sieht gut aus" | |
| — | ~~ZIP aus `public_html` loeschen~~ **11.09.2026** | |
| — | ~~Inneren `public_html` entfernen~~ **11.09.2026** — im Dateimanager stehen nur noch `elektrosymbole`, `png`, `schriften` und die Seitendateien | |
| — | ~~Cache leeren~~ **11.09.2026**, von Irfan bestaetigt. Damit ist `9420917` fuer Besucher ausgeliefert, nicht nur auf dem Server | |
| — | ~~`pub.html` loeschen~~ **11.09.2026** — damit ist die Ebene ueber `public_html` wieder aufgeraeumt | |
| — | ~~Im Maerz und April 2027 nachsehen, dass Wix nichts abbucht~~ **als Kalendereintrag gesetzt, 11.09.2026** — drei ganztaegige Termine in `ayar@elektrotechnik-paulus.de`: 14.03.2027 (Premiumpaket), 04.04.2027 (Brand Maker), 19.04.2027 (Kontoauszug und PayPal). Jeder Termin traegt die Anleitung im Text, damit er in anderthalb Jahren ohne Rueckfrage verstaendlich ist | |
| — | ~~Automatische Verlaengerung einschalten~~ **steht auf AN**, am 11.09.2026 auf zwei Seiten gesehen: *Domain-Portfolio* und *Domain-Uebersicht*. Der Eintrag "steht auf AUS" vom 04.09. war veraltet | |
| — | ~~Testmail an `info@elektrotechnik-paulus.de`~~ **11.09.2026** — "mail funktioniert", von Irfan bestaetigt. Damit ist belegt, dass die Geschaeftsmail den Domain-Umzug ueberstanden hat: die MX-Eintraege zeigen weiter auf Google Workspace | |
| — | ~~Wix kuendigen~~ **11.09.2026** — bei beiden Abos steht jetzt *AUTOMAT. VERLAENGERUNG AUS* und *Automatische Verlaengerung deaktiviert*. Sie laufen bis zum Ende des bezahlten Jahres und enden dann von selbst | |

### Domain-Uebersicht, gesehen am 11.09.2026

Werte von der Seite `Domains → Portfolio → Verwalten`:

    Status             Aktiv, mit Schloss-Zeichen (Transfersperre)
    Ablaufdatum        2027-10-01
    Automatische
    Verlaengerung      AN
    Namenserver        aurora.dns-parking.com
                       nebula.dns-parking.com
    Inhaber            Irfan Ayar, ayar@elektrotechnik-paulus.de

`dns-parking.com` ist Hostingers eigene Namenserver-Domain, kein Parken im
Sinne von "Domain liegt brach". Die Zone wird also bei Hostinger verwaltet --
so, wie es sein soll. **Kein Handlungsbedarf.**

**Zwei Fallen auf genau dieser Seite:**

1. In der *Domain-Checkliste* steht als offener dritter Punkt *"Richten Sie ein
   geschaeftliches @elektrotechnik-paulus.de E-Mail-Konto ein"* mit einem Knopf
   *Kostenlos testen*. **Nicht anklicken.** Die Geschaeftsmail laeuft ueber
   Google Workspace; ein Hostinger-Mailkonto wuerde die MX-Eintraege
   umschreiben. Das ist genau der Eintrag, der laut Uebergabe nie angefasst
   werden darf.
2. Rechts unten steht *Uebertragung → Autorisierungscode → Code abrufen*. Der
   Code gehoert **nie** in einen Chat und nie ins Repository. Es gibt derzeit
   keinen Grund, ihn abzurufen.

Der **Verlaengerungspreis** der `.de` steht auf dieser Seite **nicht**. Er
fehlt weiterhin fuer die Ersparnisrechnung.


### Paket `seite-10-09.zip` gebaut (10.09.2026)

246 Dateien, 3,44 MiB. Gebaut mit `python3 docs/werkzeuge/paket.py`, an Irfan
geschickt. **Hochgeladen ist es noch nicht** — das steht als Punkt 8 offen.

Inhalt gegenueber dem Live-Stand `04487d7`: genau zwei Aenderungen. Das
reparierte `marke-hager.png` und der aus `index.html` entfernte
Urlaubshinweis. Sonst nichts.

Gegengeprueft, ueber die Selbstpruefung des Werkzeugs hinaus:

| Pruefung | Ergebnis |
|---|---|
| Dateiverweise in HTML, CSS und JSON | **242 geprueft, null fehlend** |
| Markdown, `docs/`, `.github/` im Paket | keine |
| HTML-Seiten | 10 |
| Urlaubstext in `index.html` | nicht mehr enthalten |
| `marke-hager.png` | 21.961 Bytes, Pruefsumme stimmt mit der Arbeitskopie |

**Messfalle dabei, gleich beim ersten Versuch eingetreten:** Ein Test, der
`content="..."` als Dateiverweis wertet, meldet 70 Geisterbefunde — das sind
die `<meta>`-Beschreibungen, also Fliesstext. `content` zaehlt nur dann als
Pfad, wenn der Wert keine Leerzeichen hat und auf eine echte Dateiendung
endet. Erst mit dieser Einschraenkung kommt der Test auf dieselben 242 wie
die Messung vom 06.09. — **zwei unabhaengig geschriebene Tests, dieselbe
Zahl.** Der Test war falsch, nicht das Paket.

**Erwartete Groessen nach dem Upload** (zur Kontrolle im Dateimanager, weil
die Speicheranzeige unzuverlaessig ist):

    index.html        135.837 Bytes = 132,65 KiB
    marke-hager.png    21.961 Bytes =  21,45 KiB
    kontakt.php        10.774 Bytes =  10,52 KiB

Ablauf wie am 04.09.: ZIP nach `public_html`, Extract **mit** *Overwrite
existing files*, F5, Groessen vergleichen, ZIP loeschen, *Vorschau ohne Cache*,
dann *Cache leeren*.

### Sitemap eingereicht und erfolgreich gelesen (12.09.2026)

**Ergebnis zuerst: Status *Erfolgreich*, 10 erkannte Seiten, zuletzt
gelesen 12.09.2026, Typ *Sitemap*.** Alle vier Werte decken sich mit
unserer Datei. Offen-Punkt 2 ist damit erledigt.

Der Weg dahin ist trotzdem festgehalten, weil der Zwischenstand jede
kuenftige Sitzung in die Irre fuehren wuerde.

Eingereicht am 12.09. Die Zeile *Eingereichte Sitemaps* zeigt:

    Sitemap          /sitemap.xml
    Typ              Sitemap-Index
    Eingereicht      12.09.2026
    Zuletzt gelesen  31.08.2026
    Status           Konnte nicht abgerufen werden
    Erkannte Seiten  7

**Drei dieser Werte passen nicht zu unserer Datei -- und zwar unabhaengig
voneinander:**

| Anzeige | Unsere Datei | gemessen |
|---|---|---|
| Typ *Sitemap-Index* | `<urlset>`, **kein** `<sitemapindex>` | ja |
| 7 erkannte Seiten | **10** `<loc>`-Eintraege | ja |
| Zuletzt gelesen 31.08.2026 | existiert erst seit **11.09.2026** | ja |

**Schlussfolgerung: Google hat unsere Sitemap noch nie gelesen.** Die
angezeigten Werte stammen aus der letzten erfolgreichen Abholung am
31.08. -- da lieferte noch **Wix** die Domain. Wix erzeugt an dieser
Adresse typischerweise einen Sitemap-*Index*, der auf Unterdateien zeigt;
das erklaert sowohl den Typ als auch die 7.

Das ist kein Widerspruch zum roten Status, sondern seine Erklaerung:
Google zeigt die Kopfdaten der letzten **erfolgreichen** Abholung und
daneben den Ausgang des **aktuellen** Versuchs.

**Unsere Seite ist gemessen fehlerfrei.** Gegen den lokalen Apache mit
aktiver `.htaccess`:

    /sitemap.xml   HTTP 200   application/xml
    /robots.txt    HTTP 200   text/plain
    /              HTTP 200   text/html

`robots.txt` sperrt nichts und nennt die Sitemap ausdruecklich. Die
`.htaccess` fasst `/sitemap.xml` nicht an -- ihre Ausdruecke sind mit `^`
und `$` auf genau vier Adressen begrenzt.

**Warum der Abruf scheiterte, ist von hier aus nicht feststellbar.** Zwei
Erklaerungen kommen in Frage: blosses Timing (der Abruf ist eingereiht und
noch nicht ausgefuehrt) oder ein echtes Abrufproblem, etwa am CDN.

**Eine Zahl dazu gibt es nicht -- es fehlt die Messgrundlage fuer Googles
Verhalten.** Belegbar ist nur die andere Haelfte: **Auf unserer Seite ist
kein Fehler messbar**, dreifach geprueft, und Irfan hat die Adresse am
11.09. im Browser als lesbar bestaetigt.

**Browsertest am 12.09. -- Datei einwandfrei, aber die falsche
Adressform geprueft.** Der Screenshot zeigt die vollstaendige Datei: alle
zehn `<loc>`, das `<urlset>`, der Kommentarkopf. In der Adresszeile steht
jedoch

    elektrotechnik-paulus.de/sitemap.xml        <- OHNE www.

**Google holt aber die Form MIT `www.`**, denn die Property lautet
`https://www.elektrotechnik-paulus.de/` und eingereicht wurde der relative
Pfad `sitemap.xml`.

**Das ist kein Haarspalten: die beiden Formen nehmen gemessen
verschiedene Wege.** Stand 04.09.2026:

    elektrotechnik-paulus.de       A      89.116.213.50 , 91.108.127.221
    www.elektrotechnik-paulus.de   CNAME  www...cdn.hstgr.net

Ohne `www.` geht es direkt auf die A-Adressen, mit `www.` ueber Hostingers
CDN. Ein Fehler koennte also auf genau einem der beiden Wege sitzen -- und
geprueft ist bisher der, den Google **nicht** benutzt.

**Naechster Schritt, zehn Sekunden:** dieselbe Datei einmal mit `www.`
aufrufen.

    https://www.elektrotechnik-paulus.de/sitemap.xml

Kommt auch dort der XML-Text, ist unsere Seite auf **beiden** Wegen
belegt und die Ursache liegt sicher bei Google. Kommt eine Warnung oder
ein Fehler, haben wir sie gefunden -- und zugleich Offen-Punkt 6
beantwortet (Zertifikat seit dem CDN nie geprueft).

**Einschaetzung: eher unwahrscheinlich, dass es am `www.`-Weg liegt.**
Grundlage: Irfan hat am 11.09. bestaetigt, dass **beide** Adressformen
funktionieren. Dagegen steht, dass das die Startseite betraf, nicht die
Sitemap, und dass es vor der `.htaccess` war. Es ist die einzige
ungepruefte Stelle auf Googles Weg, deshalb wird sie geprueft.

**Aufgeloest noch am selben Tag: es war Timing.** Der Status sprang ohne
weiteres Zutun von *Konnte nicht abgerufen werden* auf *Erfolgreich*:

    vorher                         nachher
    Typ    Sitemap-Index           Typ    Sitemap
    gelesen 31.08.2026             gelesen 12.09.2026
    Seiten  7                      Seiten  10

**Die Lehre, die bleibt: Ein rotes *Konnte nicht abgerufen werden* direkt
nach dem Einreichen ist kein Befund.** Der verlaessliche Messwert ist
*Zuletzt gelesen*. Liegt dieses Datum **vor** dem Entstehen der Datei, hat
Google sie schlicht noch nicht geholt -- dann ist alles andere in der
Zeile Altbestand und sagt nichts ueber den heutigen Zustand. **Nicht
erneut einreichen, nicht suchen, abwarten.**

**Inhalt gegengeprueft.** Irfan hat den vom Server ausgelieferten Text
geschickt; Adressen und `lastmod` wurden gegen `sitemap.xml` im
Repository gehalten: **10 zu 10, gleiche Reihenfolge, keine Abweichung.**

**Nebenbefund, der Offen-Punkt 6 beantwortet:** Google hat die Datei
ueber `https://www.elektrotechnik-paulus.de/` erfolgreich geholt.
Googlebot klickt keine Zertifikatswarnung weg, sondern bricht ab. Der
erfolgreiche Abruf belegt damit **ein gueltiges Zertifikat auf dem
`www.`-Weg**, also hinter Hostingers CDN. Genau das war seit der
CDN-Umstellung am 04.09. offen.

Nebenbefund: Die Liste zeigt *1 bis 1 von 1*. Es haengen also **keine
alten Wix-Unterdateien** mehr als eigene Eintraege darin.

### Search Console am 12.09.2026 -- unveraendert, aber eine Spalte zaehlt

Screenshot der Seite *Warum Seiten nicht indexiert werden*. Die vier
Gruende stehen **unveraendert** wie am 11.09.:

    Nicht gefunden (404)                Website          4
    Seite mit Weiterleitung             Website          1
    Gefunden - zurzeit nicht indexiert  Google-Systeme   4
    Gecrawlt - zurzeit nicht indexiert  Google-Systeme   1

Das ist erwartbar: Die `.htaccess` ist erst seit heute aktiv, Google war
seither nicht wieder da. **Keine Sorge, wenn die Zahlen noch stehen.**

**Neu abgelesen: die Spalte *Validierung* steht bei allen vier Zeilen auf
*Nicht gestartet*.** Das ist der Hebel. Eine Validierung sagt Google, es
soll die betroffenen Adressen erneut pruefen, statt auf den naechsten
Besuch zu warten. Fuer die vier 404 ist genau das jetzt sinnvoll -- es
sind exakt die vier alten Wix-Adressen, die seit heute umleiten.

**Der Knopf, am 12.09. in der Detailansicht gesehen:** Hinter der Zeile
*Nicht gefunden (404)* steht oben *Fehlerbehebung fertig?* und daneben
**FEHLERBEHEBUNG UEBERPRUEFEN**. Das ist die Validierung. Darueber:
*Erstmals erkannt am: 12.05.24* -- diese vier 404 bestehen also seit ueber
zwei Jahren.

**Die vier Beispieladressen, abgelesen mit Datum des letzten Besuchs:**

    https://www.elektrotechnik-paulus.de/cookie-einstellungen/   27.05.2026
    https://www.elektrotechnik-paulus.de/unsere-leistungen/      13.05.2026
    https://www.elektrotechnik-paulus.de/kontakt/                12.05.2026
    https://www.elektrotechnik-paulus.de/ueber-uns/              28.04.2026

**Gegengeprueft: alle vier sind in der `.htaccess` abgedeckt**, jede mit
und ohne abschliessenden Schraegstrich. `/kontakt/` ist live bestaetigt,
die anderen drei sind lokal gegen Apache gemessen.

**Am 12.09.2026 gestartet.** Die Kopfzeile der Detailansicht lautet seither
nicht mehr *Fehlerbehebung fertig?*, sondern:

    Ueberpruefung gestartet    Startdatum: 12.09.26    [DETAILS ANZEIGEN]

Damit prueft Google die vier Adressen erneut, statt auf den naechsten
regulaeren Besuch zu warten. Das war noetig: Die letzten Besuche lagen
laut *Zuletzt gecrawlt* im **April und Mai 2026**, also vier Monate
zurueck.

**Erwartung, ungeprueft:** Sie sollte durchgehen, weil die vier Adressen
keine 404 mehr liefern, sondern 301. **Wie Google eine 301 bei diesem
Fehlertyp genau wertet, ist hier nicht gemessen** -- also keine Zahl dazu.
Scheitert sie, ist das folgenlos und wiederholbar.

**Was jetzt passiert:** Die Pruefung laeuft einige Tage. Google meldet das
Ergebnis per Mail an das Konto der Property. Danach wandern die vier
Adressen voraussichtlich aus *Nicht gefunden (404)* in *Seite mit
Weiterleitung* -- diese Zeile waechst also von 1 auf 5, und **das ist das
gewuenschte Ergebnis**, keine Verschlechterung.

**Nichts weiter tun, solange sie laeuft.** Ein zweiter Start bringt
nichts.

**Wichtige Erwartung, damit sie niemanden erschreckt:** Die vier Adressen
liefern jetzt **301**, nicht mehr 404. Google wird sie deshalb aus
*Nicht gefunden (404)* heraus- und in *Seite mit Weiterleitung*
hineinnehmen. Diese Zeile waechst also voraussichtlich **von 1 auf 5**.

**Das ist kein Fehler, sondern das gewuenschte Ergebnis.** *Seite mit
Weiterleitung* ist eine Zustandsmeldung, keine Beanstandung: Die alte
Adresse soll gar nicht im Index stehen, sondern auf die neue zeigen. Wer
die wachsende Zahl fuer eine Verschlechterung haelt, liegt falsch.

Das ist keine Vermutung ueber Googles Urteil, sondern die mechanische
Folge des geaenderten Antwortcodes. **Wann** es sich zeigt, ist dagegen
offen -- dafuer gibt es hier keine Messgrundlage, also auch keine Zahl.

### Untermenue-Ueberstand: Ursache und zwei erprobte Loesungen (12.09.2026)

**Nachgemessen ueber acht Breiten und beide Kopfzustaende.** Die Zahlen der
frueheren Sitzung sind bestaetigt, zwei Breiten kamen dazu:

    Breite   Ueberstand nach rechts
    1024      38 px        1366      12 px
    1100      32 px        1440      38 px
    1200      24 px        1600       0
    1280      18 px        1920       0

**Der Kopfzustand spielt keine Rolle** -- normal und geschrumpft liefern
dieselben Werte. Das unterscheidet diesen Fall vom Einzugs-Fehler, bei dem
genau das der Ausloeser war.

**Ursache, gemessen bei 1024 px:**

    Leistungen-Eintrag   760 .. 849     nur  89 px breit
    Untermenue           742 .. 1062        320 px breit
    Menueleiste endet bei 973, Fenster 1024

Das Untermenue haengt mit `left:-18px` am linken Rand des Eintrags und ist
mit **320 px dreieinhalbmal so breit wie der Eintrag selbst**. Da
*Leistungen* der zweite von vier Eintraegen ist (Start, Leistungen,
Ablauf, Kontakt), reicht es nach rechts weit ueber die Leiste hinaus. Die
`min-width:262px` im CSS ist nicht der wirksame Wert -- die tatsaechliche
Breite kommt aus dem laengsten Eintragstext plus `padding:10px 36px`.

**Zwei Loesungen, beide im Browser durchgemessen, keine davon eingebaut:**

| | Aenderung | Ergebnis |
|---|---|---|
| **A** | `left:auto; right:-18px` | Ueberstand ueberall weg. **Aber** das Menue rutscht 133-166 px nach links aus der Leiste heraus und haengt sichtbar neben dem Menue statt darunter |
| **B** | nur die eine Zahl: `left:-18px` → `left:-74px` | Ueberstand ueberall weg, **18 px Luft an der engsten Stelle** (1024 px). Das Menue steht 27 px weiter links als heute, bleibt aber unter dem Eintrag |

Sicherheitsabstand von B, je nach gewaehlter Zahl gemessen:

    left:-58px    2 px Luft     zu knapp
    left:-66px   10 px Luft
    left:-74px   18 px Luft     empfohlen
    left:-82px   26 px Luft

**Empfehlung: B mit `-74px`.** Es ist die kleinstmoegliche Aenderung --
eine einzige Zahl --, behaelt das heutige Aussehen weitgehend bei und hat
genug Reserve. A ist strukturell sauberer, sieht aber deutlich anders aus.

**Umfang: die Regel steht in allen zehn HTML-Dateien.** Eine Aenderung
muss also zehnmal hinein und danach als bytegleich nachgewiesen werden.

**Irfan hat B gewaehlt. Eingebaut am 12.09.2026.**

Geaendert wurde genau eine Zahl, `left:-18px` → `left:-74px`, dazu ein
vierzeiliger Kommentar darueber, damit sie niemand spaeter
"aufraeumt". Vorher gepruft: `-18px` kommt in jeder Datei **genau einmal**
vor und sonst nirgends, eine Verwechslung war also ausgeschlossen.

**Bytegleich in allen zehn Dateien nachgewiesen** mit dem Pruefgriff aus
Abschnitt 8: eine einzige Pruefsumme mit Zaehler 10.

**Gegenprobe: 320 Laeufe, null Befunde.** 10 Seiten x 8 Breiten x 2
Kopfzustaende x 2 Bewegungsmodi. Geprueft wurde der Ueberstand, die
Sichtbarkeit des Untermenues und JS-Fehler. **Engste Stelle: 18 px Luft**,
auf `index.html` bei 1024 px -- exakt der vorhergesagte Wert.

**Burger-Menue eigens geprueft**, weil die Regeln es verlangen: Unter
768 px steht das Untermenue auf `position:static`, die Zahl ist dort also
**wirkungslos**. Gemessen bei 390, 600 und 767 px -- der Kasten sitzt
unveraendert bei 24 px und passt.

**Folge fuer die Veroeffentlichung: Server und Branch sind nicht mehr
deckungsgleich.** Alle zehn HTML-Dateien haben sich geaendert. Fuer den
Live-Stand braucht es ein neues Paket.

### sitemap.xml vor dem Eintragen geprueft (12.09.2026)

Damit niemand sie erneut durchsieht -- **sieben Pruefungen, null Befunde:**

| Pruefung | Ergebnis |
|---|---|
| XML gueltig | ja, fehlerfrei geparst |
| Eintraege | 10 |
| Seiten im Projekt | 10 -- **deckungsgleich** |
| Eintrag ohne zugehoerige Datei | keiner |
| Seite ohne Eintrag | keine |
| Doppelte Adressen | keine |
| Alle mit `www.` | ja |

Dazu die `canonical`-Zeile **jeder** der zehn Seiten gegen ihren
Sitemap-Eintrag gehalten: **null Abweichungen.** Das ist der Punkt, an dem
Google sonst doppelten Inhalt sieht -- wenn Sitemap und canonical
verschiedene Adressformen nennen.

`lastmod` steht ueberall auf `2026-09-11`. Das stimmt: Der letzte Commit,
der eine HTML-Datei angefasst hat, ist `9420917` vom 11.09. Seither hat
sich an den Seiten nichts geaendert, nur die `.htaccess` kam dazu.

Die Datei auf dem Server ist nachweislich **diese**: 1.789 Bytes =
1,75 KiB, genau der Wert aus dem Screenshot vom 12.09.

**Einzutragen ist `sitemap.xml`** -- nur das, ohne Domain davor. Die
Property steht auf `https://www.elektrotechnik-paulus.de/`, die Adresse
ist im Feld also schon vorgegeben.

**`leistungvde.html` steht bewusst NICHT in der Sitemap** und soll auch
nicht hinein -- sie wird geloescht, siehe Offen-Punkt 8.

### Weiterleitungen sind live -- Server und Branch deckungsgleich (12.09.2026)

Zweiter Anlauf am Extract-Fenster, diesmal richtig eingestellt: Ziel
`/files/domains/elektrotechnik-paulus.de/`, Ordnername `public_html`,
Overwrite an. Der Screenshot davor wurde gegengelesen, bevor gedrueckt
wurde -- **das ist der Handgriff, der den Fehler verhindert hat.**

**Von Irfan gemeldet: die Kontaktseite funktioniert.** Damit leitet
`/kontakt/` um, die `.htaccess` liegt im Webverzeichnis und wird vom Server
gelesen.

Das ist beweiskraeftig, weil `/kontakt/` vorher **404** war -- so stand es
am 11.09. in der Search Console. Geaendert wurde seither nichts ausser
dieser einen Datei.

**Die uebrigen drei Adressen sind live noch nicht geprueft.** Lokal sind
alle vier am 11.09. gegen Apache gemessen worden, mit und ohne
Schraegstrich, acht von acht richtig -- dieselbe Datei, dieselbe Art
Anweisung. **Geschaetzt neunzehn von zwanzig, dass sie ebenfalls laufen.**
Die einzige denkbare Abweichung waere ein Tippfehler in einer der drei
Zeilen, und genau das schliesst die lokale Messung aus. Ein Nachsehen bei
Gelegenheit genuegt, es blockiert nichts:

    https://www.elektrotechnik-paulus.de/unsere-leistungen/
    https://www.elektrotechnik-paulus.de/cookie-einstellungen/
    https://www.elektrotechnik-paulus.de/ueber-uns/

**Der wichtigste Nebeneffekt: Server und Arbeitsbranch sind jetzt
deckungsgleich.** Gemessen:

    git diff --name-status dc9a801..HEAD   (ohne docs/, .github/, *.md, .gitignore)
    -> A  .htaccess     und sonst nichts

Der Live-Stand war `dc9a801`; die einzige ausgelieferte Datei, die seither
dazukam, ist die `.htaccess` -- und die liegt jetzt dort. **Es ist nichts
mehr offen, das hochgeladen werden muesste.** Zum ersten Mal seit dem
04.09. haengt kein unveroeffentlichter Stand mehr.

**Noch aufzuraeumen, alles im Dateimanager, nichts davon eilig:**

| Was | Wo | Warum |
|---|---|---|
| ~~`htaccess-12-09-e199422.zip` loeschen~~ | `public_html` | **Erledigt 12.09.2026**, von Irfan gemeldet |
| `public_html` loeschen | in `/files/public_html/` | Der Fehlversuch vom Vormittag, enthaelt nur die wirkungslose `.htaccess` |
| `leistungvde.html` loeschen | `public_html` | Offen-Punkt 8, veraltete Zweitfassung der VDE-Seite |

### Stand der Veroeffentlichung am Abend des 12.09.2026

**Irfan meldet: hochgeladen, entpackt, Cache geleert -- "erledigt".**

**Die Zahl von `index.html` wurde nicht durchgegeben.** Der Sollwert waere
**142,86 KiB** gewesen (146.293 Bytes). Dass sie nicht abgelesen wurde,
heisst nicht, dass etwas schiefging -- es heisst nur, dass der Nachweis
fehlt. **Als ungeprueft gefuehrt.**

**Die belastbarere Probe ist ohnehin funktional statt numerisch:** Seite
auf Laptop-Breite aufrufen, auf *Leistungen* gehen. Steht die Liste
vollstaendig im Fenster, sind Upload, Entpacken und Cache-Leeren in einem
Zug belegt -- eine Bytezahl kann das nicht, sie sagt nichts ueber den
Cache.

**Sichtpruefung am 12.09. erfolgt, Screenshot der Live-Seite mit offenem
Untermenue.** Abgelesen:

    Untermenue vollstaendig im Fenster, rechts nichts abgeschnitten
    Neun Eintraege -- passt zu den neun leistung-*.html
    Vorspann "ELEKTROFACHBETRIEB IN KOELN", nicht "Meisterbetrieb"

**Die Seite ist damit live und unversehrt.**

**Was der Screenshot NICHT belegt, ehrlich benannt:** Er zeigt ein sehr
breites Fenster, rund 1780 px. Bei dieser Breite hat das Untermenue
**auch vorher schon** gepasst -- der Ueberstand trat nur zwischen 1024 und
1440 px auf. Die Aufnahme prueft die Korrektur also nicht dort, wo sie
gebraucht wird.

Der sichtbare Abstand des Untermenues zum Wort *Leistungen* wirkt
allerdings eher nach den neuen 74 px als nach den alten 18 px. **Das ist
aus einem Bild abgelesen und damit schwach** -- in diesem Projekt ist das
Ablesen aus Screenshots ausdruecklich als unzuverlaessig vermerkt.

**Belastbar ist der lokale Befund: 320 Messungen, null Ueberstand.** Ob
die neue Fassung live ist, liesse sich mit einem einzigen Handgriff
schliessen -- Fenster auf Laptop-Breite ziehen und dasselbe nochmal
ansehen. **Offen, aber ohne Risiko:** Traefe die alte Fassung noch zu,
waere der Zustand genau der von gestern, also kein Schaden.

### Paket `seite-12-09-0372489.zip` gebaut (12.09.2026)

**249 Dateien, 3.618.502 Bytes = 3,45 MiB.** Gebaut mit
`docs/werkzeuge/paket.py`, Commit-Kurzhash von Hand angehaengt.

**Warum 249 und nicht mehr 246:** Genau drei Dateien sind seit dem
11.09.-Paket dazugekommen -- `.htaccess`, `robots.txt`, `sitemap.xml`.
Nachgerechnet: 246 + 3 = 249, stimmt.

Gegengeprueft, unabhaengig von der Selbstpruefung des Werkzeugs:

| Pruefung | Ergebnis |
|---|---|
| HTML-Seiten | 10 |
| `docs/`, `.github/`, `CLAUDE.md`, Markdown im Paket | keins |
| `index.html` gegen Arbeitskopie | bytegleich |
| `left:-74px` | in **allen 10** Seiten |
| `left:-18px` | **0** -- die alte Zahl ist ueberall weg |
| "Meisterbetrieb" | 0 Treffer |
| Dateiverweise | 73 geprueft, **null fehlend** |

**Vorher standen drei Geisterbefunde in der Liste. Alle drei waren Fehler
im Test, nicht im Paket** -- schon die dritte Wiederholung dieser Falle in
diesem Projekt:

    ' + e.dataset.bild + '    JavaScript-Verkettung, kein Pfad
    ' + icon.src + '          dasselbe
    og:image-Adresse          absolute https-Adresse; der content=-Zweig
                              des Tests hatte den http-Filter nicht

**Merke: Ein Verweis mit `' +` darin ist zusammengesetztes JavaScript, und
der `content=`-Zweig braucht denselben http-Filter wie alle anderen.**

**Der belastbarere Vollstaendigkeitsbeweis ist ohnehin ein anderer:** die
Standardpruefung im Browser, 60 Laeufe ueber 10 Seiten x 3 Breiten x 2
Bewegungsmodi, **null fehlgeschlagene Anfragen, null kaputte Bilder, null
fehlende Sprungziele, null JS-Fehler.** Wenn eine Datei fehlte, faende man
sie dort.

**Erwartete Groessen nach dem Upload** (zur Kontrolle im Dateimanager):

    index.html     146.293 Bytes = 142,86 KiB   <- vorher 142,57 KiB
    .htaccess        1.461 Bytes =   1,43 KiB
    sitemap.xml      1.789 Bytes =   1,75 KiB
    robots.txt         409 Bytes =   0,40 KiB

`index.html` waechst um 301 Bytes -- das ist der neue Kommentar ueber der
`.submenu`-Regel plus die geaenderte Zahl.

**Wichtig beim Nachmessen: nur die zehn HTML-Dateien aendern sich.**
`robots.txt`, `sitemap.xml`, `.htaccess`, `kontakt.php` und `marke.css`
sind gegenueber dem Live-Stand **unveraendert** und taugen deshalb
**nicht** als Nachweis -- sie zeigen vor und nach dem Upload denselben
Wert. Am 12.09. wurde genau das gemeldet ("robots.txt ist 409 B"): richtig
abgelesen, aber ohne Aussagekraft.

**Der Nachweis sind die zehn Seiten, jede waechst um rund 300 Bytes:**

    index.html                        142,57  ->  142,86 KiB
    leistung-elektroinstallation       62,38  ->   62,67
    leistung-netzwerk                  62,53  ->   62,82
    leistung-photovoltaik              62,80  ->   63,09
    leistung-planung                   61,80  ->   62,09
    leistung-smarthome                 62,43  ->   62,73
    leistung-tuersprechanlage          62,36  ->   62,66
    leistung-vde                       63,70  ->   64,00
    leistung-waermepumpe               63,44  ->   63,74
    leistung-wallbox                   62,68  ->   62,97

**Merkregel fuer kuenftige Uploads: als Kontrollwert immer eine Datei
waehlen, die sich tatsaechlich geaendert hat.** Sonst bestaetigt die
Messung nur, dass die alte Datei noch da ist.

Ablauf wie gehabt: ZIP nach `public_html`, Extract **mit** *Overwrite
existing files*, **Ziel `/files/domains/elektrotechnik-paulus.de/`,
Ordnername `public_html`** -- siehe die Falle mit den zwei gleichnamigen
Ordnern --, F5, Groessen vergleichen, ZIP loeschen, *Vorschau ohne Cache*,
dann *Cache leeren*.

### Telefonnummer geaendert und Datei-Upload eingebaut (15.09.2026)

**Zwei Auftraege von Irfan:** neue Telefonnummer, und Fotos bzw. Videos
sollen sich ans Kontaktformular anhaengen lassen.

#### Telefonnummer

    alt   0221 2989 4083   /   +4922129894083
    neu   0157 7544 0510   /   +4915775440510

**71 Vorkommen ersetzt**, gezaehlt und nachgeprueft: 40-mal die sichtbare
Schreibweise, 31-mal die `tel:`-Form. Verteilung: `index.html` 4 + 4 (die
zusaetzliche `tel:`-Form sind die strukturierten Daten, `"telephone"`),
jede Leistungsseite 4 + 3. Danach: **kein Treffer der alten Nummer mehr**
im ganzen ausgelieferten Stand.

**Die Pruefsummen-Gegenprobe aus Abschnitt 8 liefert hier zehn
verschiedene Werte -- das ist richtig, kein Befund.** Sie vergleicht
Diff-Bloecke; um die Nummer herum steht auf jeder Seite die eigene
Meta-Beschreibung, also unterscheiden sich die Bloecke zwangslaeufig. Der
Griff taugt nur fuer gemeinsame Bloecke wie Kopf und Fusszeile. Gezaehlt
wurde stattdessen pro Datei.

#### Datei-Upload am Kontaktformular

Neues Feld *Fotos oder Video (freiwillig)* mit Mehrfachauswahl, dazu ein
Hinweistext, der den Nutzen erklaert. Das Formular traegt jetzt
`enctype="multipart/form-data"`.

**Grenzen: nicht festgeschrieben, sondern beim Server erfragt**
(Stand 15.09.2026 abends -- die Zahlen haben sich an diesem Tag zweimal
geaendert, die Geschichte steht weiter unten).

    hoechstens 5 Dateien
    je Datei    upload_max_filesize des Servers, hoechstens 16 MiB
    zusammen    post_max_size minus 512 KB, hoechstens 16 MiB

`kontakt.php` liest die eigenen PHP-Einstellungen und rechnet daraus aus,
was wirklich durchgeht. `index.html` holt diese Zahlen beim Laden von
`kontakt.php?grenzen=1` und schreibt sie in den Hinweistext. Bleibt die
Antwort aus -- Vorschau ohne PHP, kein `fetch` --, gelten 2 MB je Datei
und 6 MB zusammen, also PHPs Werkseinstellungen.

**Warum 16 MiB und nicht 18, gemessen:**

    16 MiB Rohdaten -> Nachricht 21,90 MiB = 23,0 Millionen Bytes   passt
    18 MiB Rohdaten -> Nachricht 24,64 MiB = 25,8 Millionen Bytes   riskant

Googles Grenze heisst „25 MB". Ob damit 25 MiB (26.214.400 Bytes) oder
25 Millionen Bytes gemeint sind, ist von hier aus **nicht pruefbar**.
Deshalb die strengere Lesart: 16 MiB halten beide aus. Eine von Google
abgewiesene Mail waere eine verlorene Anfrage ohne jede Meldung.

**Angenommen werden** JPG, PNG, WebP, HEIC/HEIF, PDF sowie MP4 und MOV.
**Geprueft wird der Inhalt, nicht die Endung** -- eine HTML-Datei, die in
`.jpg` umbenannt wurde, wird abgewiesen (nachgestellt und bestaetigt).

**Zu Videos, ehrlich:** Ein Handyvideo in 1080p braucht rund 1,3 MB je
Sekunde. Bei 2 MB je Datei passen davon zwei Sekunden, bei 16 MiB rund
zwoelf. Was wirklich geht, haengt also allein daran, was der Server
durchlaesst -- und genau das steht jetzt im Hinweistext, statt geraten zu
werden. Fotos passen ohnehin immer, weil der Browser sie verkleinert.
Deshalb bekommt jede Abweisung einen eigenen Grund und eine eigene
Meldung. Eine
stumme Fehlermeldung waere schlimmer als gar kein Upload gewesen: Wer ein
zu grosses Video schickt, haette nur "konnte nicht gesendet werden"
gesehen, es erneut versucht und die Anfrage schliesslich aufgegeben.

    grund=gross    zu gross, mit Hinweis auf den Mailweg
    grund=anzahl   mehr als fuenf Dateien
    grund=typ      Format wird nicht angenommen
    grund=datei    Datei nicht lesbar
    (ohne grund)   wie bisher, z. B. fehlendes Pflichtfeld

**Ohne Anhang bleibt die Mail unveraendert eine schlichte Textmail.** Der
seit dem 02.09.2026 laufende Weg wird nicht angefasst; die mehrteilige
Nachricht entsteht nur, wenn wirklich Dateien dabei sind.

#### Wie geprueft wurde

PHP 8.4 liegt im Container -- der Ablauf liess sich also **echt testen**,
nicht nur lesen. Aufgebaut: ein Python-Auffangserver auf Port 2525, der
SMTP spricht und die Nachricht wegschreibt, dazu `php -S` und eine
Testkonfiguration (danach geloescht, sie steht ohnehin in `.gitignore`).

| Pruefung | Ergebnis |
|---|---|
| Zwei Fotos abgeschickt | HTTP 303 auf `?gesendet=1`, Mail kam an |
| Anhaenge nach dem ganzen Weg | **bytegleich** (sha256 gegen die Quelldateien) |
| Umlaut im Dateinamen | `Küche Verteilung.jpg` → `Kueche-Verteilung.jpg` |
| Textdatei als Anhang | abgewiesen, `grund=typ` |
| HTML mit `.jpg`-Endung | abgewiesen, `grund=typ` |
| 11 MB | abgewiesen, `grund=gross` |
| sechs Dateien | abgewiesen, `grund=anzahl` |
| ohne Anhang | `?gesendet=1`, unveraendert |
| ohne Nachnamen | `?fehler=1` ohne Grund, wie bisher |
| Normtreue | keine Zeile ueber 998, keine Base64-Zeile ueber 76 |
| Browser, 3 Breiten | Feld passt ins Fenster, alle fuenf Meldungen richtig |
| Standardpruefung | **60 Laeufe, null Befunde** |

**Messfalle, dreimal aufgetreten und jedes Mal mein Test, nicht der
Code:** ein `$`-Anker, der am `\r` scheiterte; eine erwartete Anzahl
Grenzvorkommen, die fuer zwei statt drei Anhaenge galt; ein Trennmuster,
das nach der Schlussgrenze einen Umbruch verlangte, den es dort nicht
gibt. Erst den Test pruefen, dann das Ergebnis.

#### Fotos werden im Browser verkleinert (15.09.2026, nachmittags)

**Das Problem:** Die PHP-Grenzen des Webhosters sind unbekannt. Liegen sie
unter dem, was der Hinweistext verspricht, weist **PHP** die Absendung ab,
bevor unser Code sie sieht -- `$_POST` und `$_FILES` sind dann leer.
Gemessen werden koennte das nur am Server selbst.

**Die Entscheidung:** Irfan wollte die einfachste Loesung, weil Hostinger
an diesem Tag haengt. Also wurde das Problem nicht gemessen, sondern
beseitigt: **Die Seite verkleinert Fotos schon im Browser**, bevor sie
abgeschickt werden. Was danach beim Server ankommt, ist so klein, dass
jede denkbare Grenze passt. Die Servergrenzen wurden gleichzeitig auf
PHPs Werkseinstellung gesenkt -- den unguenstigsten Fall, der ueberall
gilt.

**Wie es arbeitet** (neuer Skriptblock in `index.html`, unter dem
Formularskript):

    Bild auf eine Leinwand zeichnen, laengste Kante 1600 Pixel
    als JPEG mit Guete 0,82 ausgeben
    nur uebernehmen, wenn es wirklich kleiner geworden ist
    der Reihe nach, nicht gleichzeitig

Der Reihe nach deshalb, weil fuenf 12-Megapixel-Bilder gleichzeitig zu
entpacken aeltere Handys an die Speichergrenze bringt.

**Gemessen (Chromium, 15.09.2026):**

| Probe | vorher | nachher | Dauer |
|---|---|---|---|
| Handyfoto 4032x3024 | 11,80 MB | **0,68 MB** (1600x1200) | 268 ms |
| fuenf davon auf einmal | 59,0 MB | **3,40 MB** | 1225 ms |
| PNG 2000x1500 | 9,84 MB | **1,04 MB** | -- |
| Bild 400x300 | 47 KB | unveraendert | -- |

Die Proben waren **Rauschen**, der unguenstigste Fall fuer JPEG. Ein
echtes Foto komprimiert besser; 0,68 MB ist also eine Obergrenze, kein
Mittelwert. **Ungeprueft, geschaetzt: ein gewoehnliches Handyfoto landet
eher bei 0,2 bis 0,4 MB.** Grundlage dafuer sind die Hero-Bilder dieser
Seite (1600 px breit, 80 bis 250 KB). Groesste Unbekannte: wie stark das
Motiv strukturiert ist.

**Faellt das Verkleinern aus, bleibt die Originaldatei stehen.** Das gilt
fuer HEIC in einem Browser, der es nicht lesen kann, fuer fehlendes
`canvas.toBlob` und fuer alles, was laenger als 15 Sekunden braucht. Die
Auswahl geht nie verloren -- dann entscheidet der Server.

**Nichtbilder werden nicht angefasst.** PDF und Video gehen unveraendert
durch und stossen bei 2 MB an die Servergrenze. Genau das sagt der
Hinweistext.

**Neue Statuszeile unter dem Feld.** Sie meldet sofort, was ausgewaehlt
ist ("2 Dateien ausgewaehlt, zusammen 1,2 MB. Passt."), faerbt sich rot,
wenn es nicht durchgeht, nennt dann die Mailadresse und **unterbindet das
Abschicken**. Ohne sie wuerde jemand mit einem zu grossen Video erst nach
dem Hochladen erfahren, dass es nicht geht.

#### Wie das geprueft wurde

| Pruefung | Umfang | Ergebnis |
|---|---|---|
| Verkleinern im Browser | 24 Einzelpruefungen | alle bestanden |
| Ende zu Ende ueber `kontakt.php` | 9 Laeufe gegen eine SMTP-Senke | alle richtig |
| Anhang in der Mail | sha256 gegen die Browserausgabe | **bytegleich** |
| Statuszeile bei 390/768/1440 px | 15 Messungen | kein Ueberlauf |
| Standardpruefung | 60 Laeufe ueber 10 Seiten | keine Befunde |
| MIME- und Formularpruefung | aus der Vormittagssitzung | bestanden |

Die Ende-zu-Ende-Laeufe liefen **zweimal**: einmal mit einem
grosszuegigen Server (20M/25M), einmal mit PHPs Werkseinstellung
(2M/8M). In beiden Faellen kam das verkleinerte Foto an, und in beiden
Faellen wurde das Originalfoto mit `grund=gross` abgewiesen statt
kommentarlos zu verschwinden.

**Messfalle, wieder mein Test und nicht der Code:** Der erste Anlauf des
Ende-zu-Ende-Skripts meldete zwei Fehler. Ursache war das Skript selbst
-- eine SMTP-Senke, die zwischen den Faellen neu gestartet wurde und
dabei mit sich selbst kollidierte, und eine gemeinsam benutzte Kopfdatei.
Dazu: `pkill -f "php -S …"` trifft auch die Shell, in deren Befehlszeile
das Muster steht, und beendet damit den eigenen Testlauf. Mit einer
einmal gestarteten Senke und je einer Kopfdatei pro Fall waren alle neun
Faelle richtig. **Erst den Test pruefen, dann das Ergebnis.**

#### Kamera-Knoepfe am Handy (15.09.2026, abends)

**Auftrag von Irfan:** „in der handyversion ein butto zur kamera womit man
fotos und vodeos aufnehmen und hochladen kann waere super".

Zwei Knoepfe ueber dem Dateifeld: **Foto aufnehmen** und **Video
aufnehmen**. Dahinter steht je ein eigenes, verstecktes Dateifeld mit
`capture="environment"` -- das oeffnet auf dem Handy direkt die
Rueckkamera, statt in der Galerie suchen zu lassen.

**Drei Entscheidungen, die nicht offensichtlich sind:**

1. **Die Aufnahmefelder tragen kein `name`-Attribut.** Sonst wuerden sie
   selbst mitgeschickt und die Aufnahme kaeme doppelt an.
2. **Eine Aufnahme ersetzt die Auswahl nicht, sie kommt dazu.** Wer zwei
   Fotos macht, hat danach zwei -- nicht das zweite allein. Umgesetzt
   ueber `DataTransfer`, wie beim Verkleinern.
3. **Umbenannt auf `aufnahme-1`, `aufnahme-2`, …** Die Kamera liefert je
   nach Geraet `image.jpg` oder `IMG_0001.HEIC`; drei Anhaenge namens
   `image.jpg` sind im Postfach nicht auseinanderzuhalten.

**Sichtbar nur bei Fingerbedienung** (`(pointer: coarse)`). Am Rechner
oeffnet `capture` keine Kamera, dort waere der Knopf eine leere Zusage.

**Dabei gefunden und behoben -- genau der Fehler, vor dem CLAUDE.md
warnt:** `.kamera-reihe{display:flex}` schlaegt das `display:none`, das
der Browser dem `hidden`-Attribut mitgibt. Die Knoepfe standen damit
**auch am Rechner** da. Im ersten Zustand (Handy) sah alles richtig aus;
erst die Messung im zweiten Zustand hat es gezeigt. Behoben mit
`.kamera-reihe[hidden]{display:none}`.

#### Warum die Grenze jetzt vom Server kommt

Die Kamera hat das alte Problem zurueckgebracht: Ein aufgenommenes Video
ist schnell groesser als 2 MB. Mit einer festen Zahl in der Seite gaebe
es nur zwei Moeglichkeiten, und beide waren hier schon:

    zu klein  ->  die Seite weist ab, was durchginge
    zu gross  ->  die Seite verspricht mehr, als sie halten kann

**PHP kennt seine Einstellungen selbst.** `kontakt.php` liest sie
(`upload_max_filesize`, `post_max_size`, `max_file_uploads`), rechnet
daraus die wirkliche Grenze und gibt sie unter `?grenzen=1` als JSON
heraus. Die Seite holt sie beim Laden.

**Damit ist die Frage „was erlaubt Hostinger" endgueltig erledigt** --
sie beantwortet sich bei jedem Seitenaufruf von selbst. Wer sie von Hand
sehen will, ruft im Browser auf:

```
https://www.elektrotechnik-paulus.de/kontakt.php?grenzen=1
```

Antwort zum Beispiel: `{"einzel":2097152,"gesamt":7864320,"anzahl":5}`.
Kein Werkzeug hochladen, nichts wieder loeschen.

**`docs/werkzeuge/php-grenzen.php` bleibt trotzdem liegen.** Es zeigt
mehr als die drei Zahlen (`memory_limit`, `max_execution_time`) und kann
nuetzlich sein, wenn einmal etwas anderes klemmt. Gebraucht wird es fuer
die Upload-Grenze nicht mehr.

**Gemessen ueber zwoelf Servereinstellungen** -- in allen richtig:

| upload_max_filesize | post_max_size | je Datei | zusammen |
|---|---|---|---|
| 2M | 8M | 2,00 MiB | 7,50 MiB |
| 2M | 64M | 2,00 MiB | 16,00 MiB |
| 8M | 8M | 7,50 MiB | 7,50 MiB |
| 64M | 128M | 16,00 MiB | 16,00 MiB |
| 0 (ohne Grenze) | 8M | 7,50 MiB | 7,50 MiB |

Die 512 KB Abzug bei `gesamt` sind Platz fuer Textfelder, Kopfzeilen und
Trennzeilen: `post_max_size` deckt die ganze Absendung ab, nicht nur die
Dateien.

#### Wie das geprueft wurde (abends)

| Pruefung | Umfang | Ergebnis |
|---|---|---|
| Kamera-Knoepfe | 17 Einzelpruefungen | alle bestanden |
| Ende zu Ende ueber `kontakt.php` | 11 Laeufe, zwei Servereinstellungen | alle richtig |
| Rueckfaelle (HEIC, defektes JPEG, gemischt) | 9 Pruefungen | alle bestanden |
| Ohne JavaScript | 4 Pruefungen | Server faengt alles ab |
| Standardpruefung | 60 Laeufe ueber 10 Seiten | keine Befunde |

**Ohne JavaScript, gemessen und wichtig zu wissen:** Der Server weist
richtig ab und leitet richtig weiter -- aber **auf der Zielseite ist
weder die Erfolgs- noch die Fehlermeldung sichtbar**, beide Kaesten haengen
an JavaScript (`display:none`, eingeblendet per Klasse). Das ist seit dem
02.09.2026 so und wurde heute nicht verursacht. **Offen, nicht behoben** --
es war nicht Teil des Auftrags.

**Messfallen an diesem Abend, alle im eigenen Testskript:** Ein
`php -S`, das schon lief, blockierte den Port; der neu gestartete
scheiterte still am Binden, und der alte antwortete mit den alten
Einstellungen weiter. Zweimal fuehrte das zu einem Geisterbefund.
Behoben, indem das Skript wartet, bis der Port wirklich frei ist.
Dazu: Playwright laesst Pfade und Puffer nicht mischen. **Erst den Test
pruefen, dann das Ergebnis.**

#### Was noch nicht auf dem Server liegt (Stand 15.09.2026)

**Gemessen gegen den Live-Stand `0372489`** (das zuletzt hochgeladene
Paket), jede ausgelieferte Datei einzeln, nicht stichprobenartig:

    249 ausgelieferte Dateien
     11 geaendert
    238 bytegleich
      0 neu dazugekommen

Geaendert sind `index.html`, `kontakt.php` und die neun Leistungsseiten --
die Telefonnummer und das Kontaktformular. Alles andere ist unveraendert.

**Deshalb wieder ein Teilpaket statt eines Vollpakets:**

    seite-teil-15-09-4f62d82.zip    215,4 KiB    11 Dateien
    darin unkomprimiert            749,3 KiB

Ein Vollpaket waere 3,6 MiB und wuerde 238 bereits richtige Dateien neu
schreiben. Bei einem haengenden Dateimanager ist das der Unterschied
zwischen einer halben Minute und einer Viertelstunde.

Gegengeprueft: Archiv lesbar, genau elf Eintraege, nichts Fremdes darin,
jeder Eintrag bytegleich mit der Arbeitskopie.

**Entpackt wird nach `/files/domains/elektrotechnik-paulus.de/public_html/`**
-- dieselbe Stelle wie am 12.09. Es ueberschreibt die elf Dateien und
laesst die uebrigen 238 in Ruhe. **Danach den CDN-Cache leeren**, sonst
zeigt die Seite tagelang die alte Telefonnummer.

**Nicht vergessen: `kontakt-konfig.php` liegt nur auf dem Server** und ist
nicht im Paket (sie steht in `.gitignore`, weil das App-Passwort darin
steht). Das Entpacken fasst sie nicht an.

#### Teilpaket `seite-teil-19-09-ee8378d.zip` gebaut (19.09.2026, spaeter)

    seite-teil-19-09-ee8378d.zip    873,9 KiB    16 Dateien
    darin unkomprimiert           1.397,1 KiB

Dieselben sechzehn Dateien wie im Paket darunter, nur mit dem Stand nach den
Header- und Fusszeilenaenderungen. Die zehn HTML-Dateien sind dadurch je rund
1,5 KiB kleiner geworden, weil Logo, Menuepunkte und die Engstellen-Regeln aus
der Fusszeile entfallen sind. Gegengeprueft: Archiv lesbar, genau sechzehn
Eintraege, nichts Fremdes darin, jeder Eintrag per SHA-256 bytegleich mit der
Arbeitskopie, Arbeitsverzeichnis sauber.

**`seite-teil-19-09-dbaee4a.zip` ist damit ueberholt.**

#### Teilpaket `seite-teil-19-09-dbaee4a.zip` gebaut (19.09.2026)

    seite-teil-19-09-dbaee4a.zip    875,9 KiB    16 Dateien
    darin unkomprimiert           1.466,9 KiB

Zusammengestellt aus `git diff --name-only 0372489..HEAD`, also allem, was
sich seit dem letzten Vollpaket geaendert hat, abzueglich `docs/`,
`.github/`, `CLAUDE.md`, `AGENTS.md` und `.gitignore`. Das ist bewusst ein
Ueberschuss: liegt auf dem Server schon ein spaeterer Teilstand, schreibt das
Paket ein paar bereits richtige Dateien neu -- schaden kann es nicht,
vergessen kann es dagegen nichts.

    band-kabel.jpg                        22.640 B
    band-tiefenerder.jpg                  20.847 B
    hero-kabel.jpg                       305.924 B
    hero-montage.jpg                     135.156 B   <- neu
    hero-tiefenerder.jpg                 193.041 B   <- neue Fassung
    index.html                           165.090 B
    kontakt.php                           22.827 B
    leistung-elektroinstallation.html     64.173 B
    leistung-netzwerk.html                64.330 B
    leistung-photovoltaik.html            64.604 B
    leistung-planung.html                 63.580 B
    leistung-smarthome.html               64.232 B
    leistung-tuersprechanlage.html        64.160 B
    leistung-vde.html                     65.531 B
    leistung-waermepumpe.html             65.267 B
    leistung-wallbox.html                 64.483 B

Gegengeprueft: Archiv lesbar, genau sechzehn Eintraege, nichts Fremdes darin,
jeder Eintrag per SHA-256 bytegleich mit der Arbeitskopie. Geloescht werden
muss auf dem Server nichts -- seit `0372489` ist keine ausgelieferte Datei
weggefallen (`git diff --diff-filter=D` leer).

Entpackt wird nach `/files/domains/elektrotechnik-paulus.de/public_html/`,
danach den CDN-Cache leeren. `kontakt-konfig.php` liegt nur auf dem Server,
steht in `.gitignore` und ist nicht im Paket; das Entpacken fasst sie nicht an.

**Vorgaenger `seite-teil-19-09-bb3a940.zip` (15 Dateien, 702 KiB) ist damit
ueberholt** -- ihm fehlt `hero-montage.jpg`, und sein `hero-tiefenerder.jpg`
ist die alte Montage aus dem Hochformat.

#### BLOCKIERT: hPanel zeigt die Website nicht mehr an (15.09.2026, abends)

**Das Hochladen geht derzeit nicht** -- nicht weil etwas kaputt waere,
sondern weil Hostingers Verwaltungsoberflaeche die Website nicht mehr
auflistet. Der Dateimanager ist damit nicht erreichbar.

**Was auf Irfans Screenshots zu sehen war, in dieser Reihenfolge:**

| Seite | Was dort stand |
|---|---|
| Domain-Portfolio | `elektrotechnik-paulus.de` -- **Aktiv**, Ablauf 2027-10-01, automatische Verlaengerung an |
| Websites | *Nichts gefunden. Versuchen Sie, nach etwas anderem zu suchen.* |
| Websites, Plan-Karte | **Single**, *Plan laeuft am 2030-08-31 ab*, dazu nur *Website importieren* und *Website erstellen* |
| Menue der Plan-Karte | Verlaengern · Upgraden · Ressourcennutzung · Hosting-Details · Hosting umbenennen · Hosting boosten (grau) · Zugriff gewaehren |

**Gemessen bzw. von Irfan gemeldet:**

- *Hosting-Details* reagiert nicht -- nichts passiert beim Anklicken.
- Im privaten Fenster (frische Anmeldung, keine Erweiterungen): **dasselbe**.
- In **Firefox**: ebenfalls dasselbe. Damit drei Messungen ueber zwei
  Browser-Kerne und zwei Profile -- alle gleich.
- **Die Seite selbst laeuft normal.**

**Daraus folgt sicher:** Hosting und Dateien sind unversehrt. Eine
PHP-Seite kann nicht ausgeliefert werden, wenn das Hosting weg waere. Es
ist ein Fehler in der Oberflaeche, kein Datenverlust. Dass es im privaten
Fenster **und in einem zweiten Browser** genauso ist, schliesst Sitzung,
Zwischenspeicher, Erweiterungen und den Browser selbst als Ursache aus.
Auf Irfans Rechner bleibt damit nichts mehr uebrig, was es sein koennte.

**Warum das hier steht:** Damit die naechste Sitzung nicht wieder bei
null anfaengt zu suchen -- und vor allem, damit niemand auf *Website
erstellen* oder *Website importieren* klickt. Beides legt eine **neue**
Website an und koennte die laufende ueberschreiben. **Diese beiden
Knoepfe sind tabu, solange die Ursache nicht geklaert ist.**

**Hostinger bestaetigt eine Stoerung.** Irfan hat am 15.09.2026 den
*Hostinger Agent* im Panel gefragt. Antwort im Wortlaut:

> Hostinger untersucht derzeit **intermittierende Website- und
> File-Manager-Fehler auf einigen Hosting-Servern**; dabei koennen
> Websites voruebergehend nicht laden oder Fehler wie 508/503 anzeigen.
> **Du musst momentan nichts aendern** -- bitte versuche es spaeter
> erneut und pruefe die aktuellen Informationen auf
> statuspage.hostinger.com.

**Das ist eine Aussage einer KI, kein Ticketbescheid** -- unter dem
Eingabefeld steht ausdruecklich *„KI kann Fehler machen"*. Sie deckt sich
aber genau mit dem, was hier gemessen wurde: Dateimanager nicht
erreichbar, Website im Panel nicht gelistet. Als Bestaetigung
brauchbar, als Beweis nicht.

**Zu berichtigen ist die Annahme des Agenten:** Er ging davon aus, die
Website sei nicht erreichbar. Sie ist erreichbar. Nur das Panel zeigt
sie nicht.

**Amtlich bestaetigt auf `statuspage.hostinger.com`** (Screenshot vom
15.09.2026). Zwei Eintraege, beide passen:

**1. hPanel Accessibility Issues** -- laufende Stoerung:

    12:36 UTC  Investigating  "You may not be able to reach or see
               continuous loading on the hPanel. We have noticed an
               increased load in our backend infrastructure and are
               already working on a solution. Please note, that no data
               will be lost and Your websites will not be affected."
    13:13 UTC  Identified     "The problem has been identified and a fix
               is being deployed."
    13:52 UTC  Update         "We are continuing to work on implementing
               a fix ..."

**2. Realtime Register maintenance** -- geplante Wartung, 14:00 bis
16:00 UTC (16:00 bis 18:00 deutscher Sommerzeit). *„Affected TLDs: .de.
Domain management, registration and search services might be affected."*
Das erklaert, warum auch der Domain-Bereich sich seltsam verhaelt.

Alle *Core Services* stehen dabei auf **Operational** -- Client Portal,
Billing, Support Portal, Hostinger Websites, Payment.

**Der entscheidende Satz ist Hostingers eigener:** *„no data will be
lost and Your websites will not be affected."* Das deckt sich mit der
eigenen Messung und macht die Sache eindeutig.

**Damit ist der Support-Text hinfaellig.** Er war am 15.09.2026
geschrieben und Irfan zum Kopieren gegeben worden -- **bevor** die
Statusseite bekannt war. Ein Ticket fuer eine gemeldete Stoerung mit
laufendem Fix bringt nichts. **Neuer naechster Schritt: warten.**

**Aus dem Agentenchat mitgenommen (15.09.2026, 16:54 Ortszeit).** Irfan
hatte die Klarstellung abgeschickt, bevor die Statusseite bekannt war.
Umsonst war es nicht -- zwei brauchbare Ergebnisse:

1. Der Agent sagt ausdruecklich zu: *„Ich werde weder eine neue Website
   anlegen noch etwas importieren."* Die Schutzanweisung ist angekommen.
2. **Der Weg zum FTP-Zugang, fuer spaeter:** *Websites →
   elektrotechnik-paulus.de → FTP*, Zielverzeichnis
   `domains/elektrotechnik-paulus.de/public_html`. Einrichten geht
   derzeit nicht -- *„administrative Aenderungen sind momentan
   voruebergehend nicht verfuegbar"*. **Ungeprueft**, weil das Panel
   nicht erreichbar ist; als Wegbeschreibung fuer danach notiert, nicht
   als gemessener Befund.

**Auch der direkte Link scheitert.** Der Agent hat um 16:59 Ortszeit
einen Knopf *Dateimanager* erzeugt, der die kaputte Websites-Liste
umgehen sollte. Er funktioniert nicht. Damit ist jeder Weg zu den
Dateien zu, solange die Stoerung laeuft -- Panel, Liste, direkter Link
und FTP-Einrichtung gleichermassen. **Es gibt nichts mehr zu probieren.**

(Geschaetzt war das eins zu drei. Es war das Drittel, das nicht klappt.)

**Nach 16:00 UTC (18:00 deutscher Zeit)** noch einmal ins hPanel sehen.
Dann sind Registry-Wartung und, der Meldungslage nach, auch der
hPanel-Fix durch. Erscheint die Website wieder unter *Websites*, geht
es wie geplant weiter: Teilpaket in den Dateimanager, entpacken,
CDN-Cache leeren.

**Nichts davon ist eilig.** Die Seite laeuft mit dem Stand vom 12.09.
weiter -- mit der alten Telefonnummer und ohne Datei-Upload. Das
Teilpaket wartet, bis der Dateimanager wieder erreichbar ist.

### Mini-Paket statt Vollpaket (12.09.2026)

**Gemessen:** Zwischen dem Live-Stand `dc9a801` und dem Arbeitsbranch
unterscheidet sich **genau eine ausgelieferte Datei** -- die neue
`.htaccess`. Alle uebrigen 245 sind bytegleich, `index.html` eingeschlossen
(`sha256 455ce2fd...`). Geprueft wurde nicht stichprobenartig, sondern jede
vom Paket erfasste Datei einzeln gegen `dc9a801`: eine Abweichung, sonst
keine.

**Folge:** Ein Vollpaket wuerde 245 bereits richtige Dateien neu schreiben,
um eine neue zu liefern. Deshalb diesmal ein Mini-Paket:

    htaccess-12-09-e199422.zip    833 Bytes    Inhalt: nur .htaccess
    .htaccess selbst            1.461 Bytes    sha256 062d5ec2c4e9fe3e...

Gegengeprueft: Archiv lesbar, enthaelt genau einen Eintrag, und der ist
bytegleich mit der Arbeitskopie.

**Warum ueberhaupt ein ZIP fuer eine einzige Datei.** Zwei Gruende, beide
schon einmal teuer gewesen. Erstens verliert der Browser beim Herunterladen
einzelner Dateien Zeichen im Namen -- so wurde aus `leistung-vde.html`
einmal `leistungvde.html`. Zweitens ist `.htaccess` ein Name, der mit einem
Punkt beginnt; solche Dateien behandeln Browser und Windows uneinheitlich.
Im Archiv bleibt der Name unversehrt.

**Was das Mini-Paket NICHT loest:** Liegt auf dem Server schon eine
`.htaccess`, ueberschreibt auch dieses Paket sie. Die Frage bleibt also vor
dem Hochladen zu klaeren -- sie ist nur nicht mehr mit 245 weiteren Dateien
verknuepft.

**`.gitignore` erweitert.** Das Muster kannte nur `seite-*.zip`; ein
`htaccess-*.zip` waere als unversionierte Datei liegengeblieben und
irgendwann versehentlich mitcommittet worden. Jetzt greift es fuer beide.

### Screenshot public_html (12.09.2026) -- was er zeigt und was nicht

Screenshot vom Dateimanager, Pfadzeile
`domains > elektrotechnik-paulus.de > public_html`. Unten links steht
**File Browser v2.63.2-h2**; das ist die Kennung des Hostinger-Dateimanagers,
nicht irgendein fremdes Werkzeug.

**Belegt:**

| Beobachtung | Bedeutung |
|---|---|
| `htaccess-12-09-e199422.zip`, **833 B**, *in a few seconds* | Das Mini-Paket ist angekommen. Groesse stimmt auf das Byte mit dem gebauten Paket, **und der Name hat seine Bindestriche behalten** -- die Namensfalle ist diesmal nicht eingetreten |
| `index.html` **142,57 KiB** | Exakt der dokumentierte Sollwert (145.992 Bytes). Der Live-Stand `dc9a801` liegt unversehrt auf dem Server |
| Alle uebrigen Dateien *18 hours ago* | Passt zum Upload vom 11.09. Nichts wurde seither veraendert |
| Speicher 6,29 MiB / 10 GiB, Inodes 451 / 200000 | Nur zur Kenntnis. **Nicht als Beweis verwenden**, die Speicheranzeige hat sich hier schon als unzuverlaessig gezeigt, und der Inode-Zaehler enthaelt auch den Papierkorb |

**Nicht belegt -- und das war die eigentliche Frage:** Ob eine `.htaccess`
auf dem Server liegt. Die Liste im Bild ist **nach unten gescrollt**, sie
beginnt bei `bildmarke-farbe.svg`. Abgeschnitten ist damit genau der obere
Teil: die Ordner, die vierzehn `band-*.jpg`, die zwei uebrigen
`bildmarke-*` -- und die Dateien mit fuehrendem Punkt.

**Genau dort stuende sie.** Der Punkt wird im Zeichensatz vor allen
Buchstaben einsortiert, `.htaccess` und `.gitignore` stehen also **ganz
oben**. Ein Screenshot, der erst bei `b` beginnt, kann ueber sie nichts
aussagen -- weder dafuer noch dagegen.

**Nachgereicht am selben Tag: die vollstaendige Liste**, in vier Bildern
von den Ordnern ganz oben bis `waermepumpe-hero.jpg` ganz unten, sortiert
nach Name aufsteigend. Adresse aus dem vierten Bild:
`srv1689-files.hstgr.io/.../files/domains/elektrotechnik-paulus.de/public_html/`

**Keine einzige Datei mit fuehrendem Punkt** -- weder `.htaccess` noch
`.gitignore`. Die Liste beginnt mit den drei Ordnern `elektrosymbole`,
`png`, `schriften` (alle *11 days ago*) und geht dann direkt zu
`band-01-steckdose.jpg`.

**Sieben Groessen gegen das Projekt gerechnet, alle exakt:**

    index.html         142,57 KiB      marke.css            3,75 KiB
    leistung-vde.html   63,70 KiB      skyline-koeln.svg    7,05 KiB
    marke-hager.png     21,45 KiB      robots.txt            409 B
    sitemap.xml          1,75 KiB

Damit ist der Live-Stand nicht nur an einer Datei belegt, sondern an
sieben. Auch die 13 `band-*.jpg` stimmen genau -- die Luecken in der
Nummerierung (03, 04, 07, 12) sind normal, das Projekt hat genau diese
dreizehn.

**Zur `.htaccess`-Frage: geschaetzt grob neun von zehn, dass keine da
ist.** Grundlage: Am 11.09. wurde in derselben Ansicht eine `.gitignore`
**mit Groessenangabe (90 B)** abgelesen -- eine Datei mit fuehrendem
Punkt. Der Dateimanager zeigt solche Dateien also an. Heute zeigt die
vollstaendige Liste keine. Die verbleibende Unbekannte: ob sich zwischen
dem 11.09. und heute eine Anzeigeeinstellung geaendert hat. Das ist die
einzige Luecke, und sie laesst sich schliessen (siehe unten).

**Sackgasse, gemessen und damit erledigt: `/.htaccess` im Browser
aufrufen beweist nichts.** Gegen den lokalen Apache geprueft, einmal mit
und einmal ohne die Datei:

    .htaccess vorhanden     ->  HTTP 403
    .htaccess nicht da      ->  HTTP 403
    beliebige fehlende Datei->  HTTP 404

Beide Male 403. Ursache ist die Standardregel `<Files ".ht*">
Require all denied`, die greift, **bevor** der Server nachsieht, ob es die
Datei ueberhaupt gibt. Wer aus einer 403 auf "ist vorhanden" schliesst,
liegt falsch. **Diesen Test nicht vorschlagen.**

**Der Test, der stattdessen entscheidet:** Ueber *New file* in der linken
Leiste eine Datei mit fuehrendem Punkt anlegen, etwa `.testdatei`, und
sehen, ob sie in der Liste erscheint.

- **Erscheint sie** -> der Dateimanager zeigt Punkt-Dateien an -> da heute
  keine `.htaccess` in der Liste steht, gibt es auch keine. Frage
  beantwortet, entpacken ist gefahrlos.
- **Erscheint sie nicht** -> Punkt-Dateien sind ausgeblendet -> die neun
  von zehn faellt in sich zusammen, und es braucht einen anderen Weg.

Danach die Testdatei wieder loeschen. Der Versuch ist umkehrbar und
beruehrt keine echte Datei.

**Das ZIP ist hochgeladen, aber noch NICHT entpackt.** Hochladen ist
folgenlos und umkehrbar. Das Entpacken ist der Schritt, der eine
vorhandene `.htaccess` ueberschreiben wuerde.

**Zweiter Befund aus denselben Bildern: `leistungvde.html` liegt noch da**
-- ohne Bindestrich, 63,68 KiB, *9 days ago*. Der Arbeitsstand hat sie am
04.09. als "gegenstandslos" abgehakt; **das war falsch.** Ueberschrieben
wurde sie nie, denn sie kollidiert ja mit keinem Namen aus dem Paket --
genau das war der urspruengliche Fehler. Sie steht im Webverzeichnis und
ist unter `/leistungvde.html` oeffentlich abrufbar, als veraltete
Zweitfassung der VDE-Seite (die echte hat 63,70 KiB). Aufgenommen als
Offen-Punkt 8.

**Ob Google sie kennt, ist offen -- geschaetzt eher nicht, grob einer von
vier.** Sie steht nicht in der `sitemap.xml`, und verlinkt ist sie
nirgends; ohne Link oder Sitemap-Eintrag findet Google eine Adresse
selten. Dagegen spricht: `robots.txt` sperrt nichts (`Allow: /`), und in
der Search Console steht genau **eine** Seite unter *Gecrawlt - zurzeit
nicht indexiert* -- eine fast identische Zweitfassung waere dafuer eine
plausible Erklaerung. **Nicht geprueft.** Offen-Punkt 3 verlangt ohnehin,
diese eine Seite in der Search Console nachzuschlagen; dabei faellt die
Antwort mit ab.

### Entpackt am 12.09.2026 -- Ziel unklar, Ergebnis ungeprueft

Irfan hat das Mini-Paket entpackt. Aus dem Screenshot des *Extract*-Fensters
unmittelbar davor:

    Choose folder name        public_html
    Select the destination    public_html   (ausgewaehlt)
    Currently navigating on   /files/
    Overwrite existing files  angehakt

**Nach der am 02.09. gemessenen Regel** -- Ziel = *Select the destination*
+ *Choose folder name* -- ergibt das `/files/public_html/public_html/`.

Das Webverzeichnis liegt aber woanders. Belegt durch die Adresszeile aus
Irfans eigenem Screenshot:

    srv1689-files.hstgr.io/.../files/domains/elektrotechnik-paulus.de/public_html/

Richtig waere also gewesen: Ziel `/files/domains/elektrotechnik-paulus.de/`,
Ordnername `public_html`.

~~Geschaetzt grob drei von vier, dass die `.htaccess` nicht im
Webverzeichnis liegt.~~ **Von Irfan bestaetigt: sie liegt in
`/files/public_html/public_html/`.** Genau der vorausgesagte Pfad. Die
Regel von 02.09. gilt also unveraendert, und die Schaetzung ist
eingetreten.

**Folge: die Datei hat keine Wirkung.** Sie liegt nicht im
Webverzeichnis, die Weiterleitungen laufen nicht. Kaputt ist nichts.

**Nicht geklaert bleibt, was `/files/public_html` ueberhaupt ist** -- ein
eigenes, ungenutztes Verzeichnis oder ein Verweis auf das echte
Webverzeichnis. Der Unterschied zaehlt: im zweiten Fall waere der neue
Ordner **innerhalb** des Webverzeichnisses und unter
`elektrotechnik-paulus.de/public_html/` abrufbar -- dieselbe Sorte
Ballast wie am 11.09. Erkennbar daran, was in `/files/public_html/` sonst
noch liegt: die ganze Website oder fast nichts.

**Schaden ist unwahrscheinlich, grob einer von zwanzig.** Im ZIP ist
ausschliesslich die `.htaccess`, sie kann keine andere Datei
ueberschreiben; ihre Syntax ist am 11.09. gegen Apache gemessen. Offen
bleibt die nie gemessene Serversoftware von Hostinger.

**Was das klaert -- muss Irfan im Browser tun:**

| Aufruf | Bedeutung |
|---|---|
| `https://www.elektrotechnik-paulus.de/` | Zuerst, vor allem anderen. Kommt die Seite normal, ist nichts kaputt |
| `https://www.elektrotechnik-paulus.de/kontakt/` | Landet man beim Kontaktbereich, ist die Datei am richtigen Platz und aktiv. Fehlerseite: liegt woanders -- aber erst den CDN-Cache leeren, vorher ist das kein endgueltiges Nein |

Zur Kontrolle im Dateimanager: **`.htaccess` muss 1.461 Bytes = 1,43 KiB
zeigen.** Weicht die Zahl ab, ist beim Uebertragen etwas veraendert worden.

### Es gibt ZWEI Ordner namens `public_html` -- die Wurzel des Problems

Das ist die eigentliche Ursache der Verwechslung vom 12.09. und gehoert
vor jeden weiteren Handgriff im Dateimanager gelesen:

    /files/public_html/                              <- der FALSCHE
    /files/domains/elektrotechnik-paulus.de/public_html/   <- der ECHTE

Beide heissen gleich. Im Zielwaehler des Extract-Fensters stand der
falsche direkt sichtbar unter `/files/`, der echte liegt zwei Ebenen
tiefer. Wer den erstbesten nimmt, nimmt den falschen.

**Unterscheidungsmerkmal: der Weg, nicht der Name.** Der echte ist nur
ueber `domains` → `elektrotechnik-paulus.de` → `public_html` zu
erreichen. Der Name allein sagt nichts. Dieselbe Lehre wie am 11.09. beim
Punkt-Ordner: verlaesslich ist die **Position**, nicht die Beschriftung.

**Zweite Probe, unabhaengig vom Weg:** Im echten liegen rund 246 Dateien,
darunter `index.html` mit 142,57 KiB. Steht das nicht drin, ist es der
falsche Ordner.

### Kopieren oder verschieben statt neu tippen (12.09.2026)

Von Irfan vorgeschlagen und richtig: Die Datei liegt bereits
**bytegenau** auf dem Server. Sie von dort an die richtige Stelle zu
kopieren ist besser als den Inhalt neu einzufuegen -- beim Kopieren kann
am Inhalt nichts verlorengehen, kein Zeichensatz, keine Zeilenenden.

**Aber:** Ein Kopier- oder Verschiebe-Fenster hat ebenfalls einen
Zielwaehler, und genau der hat den Fehler verursacht. Der Unterschied:
Dort gibt es voraussichtlich **kein zusaetzliches Feld fuer einen
Ordnernamen**, das sich mit dem Ziel zusammensetzt -- das war die Falle
beim Extract. **Ungeprueft**, diese Sitzung hat das Fenster nie gesehen.

**Deshalb: vor dem Bestaetigen einen Screenshot des Zielwaehlers.**

**Konsequenz: das Extract-Fenster wird fuer diese eine Datei nicht noch
einmal benutzt.** Zweimal hat der Zielwaehler dieses Projekt Ballast
gekostet -- am 11.09. den Punkt-Ordner, am 12.09. den verschachtelten
`public_html`. Stattdessen die Datei ueber *New file* direkt im richtigen
Ordner anlegen und den Inhalt einfuegen. Das umgeht den Zielwaehler
vollstaendig.

**Einfuegen ist hier unkritisch, gemessen am 12.09.:** die Datei ist
reines ASCII (kein einziges Zeichen ausserhalb 0x20-0x7E), 26 Zeilen,
1.461 Bytes, reine Unix-Zeilenenden. Es gibt also keine Umlaute, an denen
sich eine Zeichensatz-Umwandlung stoeren koennte. Weicht die Groesse
hinterher leicht ab, sind es die Zeilenenden des Editors -- fuer die
Funktion egal, fuer den Groessenvergleich kuenftig mitzudenken.

**Netzsperre in diesem Container erneut gemessen (12.09.2026), sie gilt
weiter.** Nicht angenommen, sondern nachgeprueft, weil der Container jeder
Sitzung neu ist:

    https://www.elektrotechnik-paulus.de/    curl: (56) CONNECT tunnel failed, response 403
    https://elektrotechnik-paulus.de/        dasselbe

Der Agent-Proxy meldet dazu `connect_rejected`, "gateway answered 403 to
CONNECT (policy denial)". **Eine KI-Sitzung kann die Seite also weiterhin
nicht selbst aufrufen.** Nicht erneut versuchen; der Sichttest laeuft ueber
Irfans Browser.

### Paket `seite-11-09-9420917.zip` gebaut (11.09.2026)

246 Dateien, 3.615.507 Bytes = 3,45 MiB. Gebaut mit
`python3 docs/werkzeuge/paket.py`, Hash von Hand angehaengt, an Irfan
geschickt und am selben Tag von Irfan hochgeladen, siehe *Stand der
Veroeffentlichung*.

Enthaelt alles seit dem Live-Stand `04487d7`, darunter die Arbeit dieser
Sitzung: Kontaktseite mit Band, Baender am Seitenende, enge Bandhoehen,
Anliegen-Feld leer, Standort Koeln Nippes, Einleitungssatz aus dem Hero
raus, schnellere und hellere Hero-Animation, grosser Kopf beim Klick auf
Start, hoeherer Hero-Text am Handy.

Gegengeprueft, unabhaengig von der Selbstpruefung des Werkzeugs:

| Pruefung | Ergebnis |
|---|---|
| Dateien | 246, davon 10 HTML-Seiten |
| Markdown, `docs/`, `.github/`, `CLAUDE.md` im Paket | keins |
| `index.html` im Paket gegen Arbeitskopie | bytegleich, 145.992 Bytes |
| Dateiverweise in HTML, CSS und JSON | 459 geprueft, null fehlend |
| "Meisterbetrieb" | nicht enthalten |

**Erwartete Groessen nach dem Upload** (zur Kontrolle im Dateimanager, weil
die Speicheranzeige unzuverlaessig ist):

    index.html        145.992 Bytes = 142,57 KiB
    marke-hager.png    21.961 Bytes =  21,45 KiB
    kontakt.php        10.774 Bytes =  10,52 KiB

Ablauf wie am 04.09.: ZIP nach `public_html`, Extract **mit** *Overwrite
existing files*, F5, Groessen vergleichen, ZIP loeschen, *Vorschau ohne Cache*,
dann *Cache leeren*.

### Paket mit Commit-Hash im Namen (11.09.2026)

Die Lehre vom 10.09. umgesetzt: Der Paketname traegt jetzt den Commit-Kurzhash,
`seite-10-09-95c6103.zip` statt `seite-10-09.zip`. Ein Name nur aus dem Datum
kollidiert zwangslaeufig, sobald zwei Sitzungen am selben Tag bauen.

**Achtung:** `docs/werkzeuge/paket.py` bildet den Namen weiterhin allein aus dem
Datum. Der Hash wurde nach dem Bauen von Hand angehaengt. Wer das vergisst, hat
wieder einen kollidierenden Namen.

Gegenprobe gegen die am 10.09. hinterlegten Erkennungsmerkmale, alle drei
stimmen:

    ZIP gesamt        3.612.227 Bytes   = der als richtig dokumentierte Wert
    index.html          135.837 Bytes   Urlaubshinweis ist raus
    marke-hager.png      21.961 Bytes   repariertes Logo ist drin

Damit belegt: Ein aus `95c6103` frisch gebautes Paket ist inhaltlich identisch
mit dem korrekten Paket vom 10.09. Wer eines von beiden hochlaedt, bekommt
denselben Stand.

### Hager-Logo repariert (06.09.2026)

Gemeldet als "beim Hager-Logo fehlt das r". Die Messung fand **drei** Fehler,
nicht einen. Die Datei `marke-hager.png` (235 x 120) war ein Fehlausschnitt:

| Befund | Messwert |
|---|---|
| "r" fehlt, rechts mitten im Strich abgeschnitten | Inhalt lief bis Spalte x=234 von 235 |
| orange Fremdfragmente links, Rest eines Nachbarlogos | Farbe 236,118,15 ab x=0 |
| undurchsichtiger weisser Kasten statt Transparenz | Alpha 255 im ganzen Band y=16..104 |

`git log --follow` zeigte: einmal hinzugefuegt in `1b988d1`, es gibt also keine
heile Vorgaengerfassung. Reparieren war unmoeglich, die Pixel fehlen schlicht.
Ein Herstellerlogo nachzeichnen kommt nicht in Frage.

**Wie die Vorlage doch noch ankam.** Der Kunde fuegte das richtige Logo dreimal
in den Chat ein, aber ein eingefuegtes Bild ist keine Datei auf der Maschine --
`/mnt/user-data/working/` blieb leer. Der Ausweg: Eingefuegte Bilder liegen als
base64 im Gespraechsprotokoll unter `/root/.claude/projects/`. Dort waren 84
Bilder, die letzten zwei mit gleicher Pruefsumme -- die beiden Einfuegungen.

Fuer kuenftige Faelle: **Bilder aus dem Protokoll holen, wenn der Anhang
fehlschlaegt.** Das spart dem Kunden den zweiten Anlauf.

**Warum das Freistellen ueber die Buntheit lief.** Die Vorlage war ein
Vorschaubild einer Logo-Sammelseite: 360 x 360, Palettenmodus, **nur fuenf
Farben**, und das Karomuster war als echte Pixel eingebrannt statt als
Transparenz. Alpha war ueberall 255. Ueber die Helligkeit liess sich der Grund
also nicht trennen, wohl aber ueber die Buntheit:

    Karopixel sind grau       -> Rot = Gruen = Blau -> Buntheit 0
    Logopixel sind blau       -> 206 - 86           -> Buntheit 120
    Deckung = Buntheit / 120

Mischpixel am Rand wurden auf die reine Logofarbe zurueckgerechnet. Auch die
durchsichtigen Pixel tragen die Logofarbe, sonst zieht das Verkleinern einen
weissen Saum in die Kanten. Gegen die groben Treppenstufen der Fuenf-Farben-
Vorlage erst glatt vervierfacht, dann auf Zielgroesse herunter.

**Warum 120 Pixel Hoehe die richtige Zielgroesse ist.** Alle zwanzig
Markenlogos sind exakt 120 Pixel hoch, die Breite variiert. `.brand-logo` setzt
`height:34px`. Die Datei liefert also die 3,5-fache Anzeigegroesse -- reichlich
auch fuer scharfe Bildschirme, und die grobe Vorlage faellt bei 34 Pixel nicht
auf. Im Browser gegengeprueft: natuerlich 303 x 120, angezeigt 86 x 34.

**Sackgassen, die nichts gebracht haben.** Das Logo aus dem Netz zu holen
scheitert an der Ausgangssperre: `hager.de` und `commons.wikimedia.org` liefern
beide `CONNECT tunnel failed, 403`. Paketquellen wie PyPI sind erlaubt, normale
Webseiten nicht. Ein frueherer Test auf "laeuft der Inhalt bis zum Bildrand"
war ebenfalls wertlos: **alle** Logos sind randlos zugeschnitten, das ist
normal und beweist nichts.

### Paket bauen: `docs/werkzeuge/paket.py` (06.09.2026)

Bis hierher wurden die Pakete von Hand gepackt. Jetzt gibt es ein Werkzeug:

    python3 docs/werkzeuge/paket.py     ->  seite-TT-MM.zip

Aufnahme-Regel: **alles, was Git kennt, minus `docs/`, `.github/`, `CLAUDE.md`,
`AGENTS.md`, `.gitignore`.** So kann nichts vergessen werden und nichts
Fremdes hineinrutschen. Das Werkzeug prueft sich selbst: Archiv lesbar, und
jede vorgesehene Datei wirklich enthalten.

Stand 06.09.2026: 246 Dateien, 3,45 MiB, alle zehn HTML-Seiten drin,
Entwicklungsdateien draussen. Zusaetzlich gegengeprueft: 242 Dateiverweise in
den HTML-Seiten und in `marke.css`, **242 davon im Paket, null fehlend**.

### Schritt 6 — Transfer eingeleitet am 03.09.2026, 20:44 Uhr

Wix: Domains → ... → *Von Wix wegtransferieren* → *Domain transferieren*. Das
entsperrt die Domain und schickt den AuthInfo-Code per Mail an die
**Eigentuemer-Adresse** `ayar@elektrotechnik-paulus.de` — nicht an die
Login-Adresse. Der Code wird nirgends am Bildschirm angezeigt.

Hostinger: Domains → *Uebertragen*. Die Domain wurde sofort als **„Bereit zur
Uebertragung"** erkannt, die Wix-Entsperrung hatte also gegriffen.
**Preis 4,99 €**, eine einjaehrige Verlaengerung inbegriffen. Das Ablaufdatum
wird auf ein Jahr ab Transfertag gesetzt — vorher 08.04.2027, danach also etwa
September 2027. Kein Laufzeitverlust, rund fuenf Monate Gewinn.

**Der wichtigste Moment lief besser als geplant:** Hostinger liest die
bestehende Zone selbst aus und legt sie unter *DNS-Eintraege Ihrer Domain
verwalten* zur Bestaetigung vor. Alle vier Eintraege stimmten auf die Stelle
mit der Messung von 13:15 Uhr ueberein:

    A      @      92.113.18.111
    CNAME  www    elektrotechnik-paulus.de.
    MX     @      Prio 10  aspmx.l.google.com.
    TXT    @      v=spf1 include:_spf.google.com ~all

**„Bestaetigen" behaelt sie. „Standardeintraege verwenden" waere der Knopf, der
den Google-MX ersetzt** — der ist der gefaehrliche, nicht die Nameserver-Frage.

**Messung direkt nach dem Absenden (20:44 Uhr): nichts veraendert.** A, MX, TXT
und die Nameserver stehen unveraendert, die Zone wird weiter von Wix bedient.

**Noch zu pruefen, sobald die Nameserver auf Hostinger zeigen:** In der
MX-Zeile stand die `10` doppelt — einmal in der Spalte *Prioritaet*, einmal am
Anfang von *Inhalte*. Vermutlich nur eine Anzeigeform. Waere sie echt doppelt
gespeichert, waere der MX ungueltig und die Mail tot. Also nach dem
Nameserver-Wechsel sofort `dnsfrage.py` laufen lassen.

**Laufzeit laut Hostinger: bis zu 5-7 Werktage.** Bei `.de` oft schneller.

**Bestaetigungsschritt erledigt am 03.09.2026:** Hostinger schickt eine Mail an
`ayar@elektrotechnik-paulus.de`, deren Link die Kontaktadresse verifiziert
(„Your email is verified — verified for all domain(s) linked to it"). Ohne
diesen Klick laeuft der Antrag in eine Frist. Ist angeklickt.

### Google Workspace laeuft NICHT ueber Wix — geprueft am 03.09.2026

Wix warnt beim Wegtransferieren: „Verknuepfte E-Mail-Konten werden
deaktiviert." Weil Wix Google Workspace auch als Wiederverkaeufer anbietet,
musste das geklaert werden, bevor der Transfer startet.

**Ergebnis: Wix verwaltet null Postfaecher.** Unter *Kontoeinstellungen →
Geschaeftliche E-Mail-Adresse* steht in allen vier Reitern eine 0 (Alle
Abonnements, Aktiv, Handlung erforderlich, Abgelaufen), und Wix bietet
darunter an, fuer beide Domains erst eine einzurichten. Auch in den vier
Premium-Abos taucht kein Mail-Produkt auf: Brand Maker, Premiumpaket und zwei
Domain-Abos.

**`info@elektrotechnik-paulus.de` laeuft also direkt bei Google.** Die Warnung
ist fuer dieses Konto gegenstandslos. Bitte nicht nochmal nachforschen.

Nebenbefund: Die beiden Domains sind **eigene, bezahlte Abos**, nicht
kostenlose Paketbestandteile wie frueher notiert. Die Ersparnisrechnung weiter
unten ist damit zu niedrig angesetzt und muss nachgerechnet werden.

Anzeigefehler bei Wix, nicht erschrecken: Auf der leeren Mail-Seite steht
`cairo.emptyState.additem.title` statt einer Ueberschrift. Ein
Uebersetzungsplatzhalter, keine Kontostoerung.

### Restrisiko beim Transfer: die DNS-Zone bleibt bei Wix

Der MX-Eintrag liegt in der Wix-Zone. Ob Wix diese Zone nach dem Transfer
weiter bedient, ist ungeklaert. Faellt sie weg, ist Mail **verzoegert, nicht
verloren** — sendende Server versuchen es ueber Stunden und Tage erneut.
Reparatur: Nameserver auf Hostinger, MX anlegen, rund ein bis zwei Stunden.
Deshalb direkt nach dem Transfer den MX messen (Skript `dnsfrage.py`).

### Schritte 6 und 7 — die Reihenfolge, an der die Mail haengt (03.09.2026)

**Der Denkfehler, den ich zuerst hatte:** Ich wollte MX und SPF bei Hostinger
anlegen, *bevor* die Domain uebertragen wird. Das geht nicht. Solange die
Domain bei Wix registriert ist und die Nameserver auf Wix zeigen, hat Hostinger
fuer sie **gar keine DNS-Zone** — die Seite „DNS / Nameserver" im hPanel zeigt
nur die Knoepfe *Uebertragen* und *Leitfaden ansehen*.

**Der Grund, warum die Reihenfolge trotzdem lebenswichtig ist**, im Wortlaut
der Hostinger-Anleitung: „Changing nameservers to Hostinger removes existing
custom DNS records, such as TXT verification records, and email records will be
set to Hostinger Mail values." Der Nameserver-Wechsel **loescht MX und TXT** und
setzt Hostingers eigene Mail-Werte ein. Ohne Vorbereitung waere die
Google-Workspace-Mail in diesem Moment tot.

**Die Rettung** steht in derselben Quelle: Beim Transfer bietet Hostinger eine
Nameserver-Option an, die „keeps your current nameservers and all existing DNS
records unchanged". Diese Option waehlen. Waehrend des Transfers sind die
Nameserver gesperrt, die Wahl muss also gleich sitzen.

**Verbindliche Reihenfolge:**

1. AuthInfo-Code bei Wix holen, Domainsperre aus
2. Transfer bei Hostinger starten, dabei **bestehende Nameserver behalten**
3. Transfer abwarten (Nameserver sind gesperrt)
4. DNS-Zone bei Hostinger fuellen: A, CNAME, **MX, TXT**
5. Erst jetzt Nameserver auf Hostinger umstellen
6. **Testmail an `info@elektrotechnik-paulus.de`** — der eigentliche Beweis
7. Erst danach Wix kuendigen

**Die Werte fuer Schritt 4**, am 03.09.2026 aus der laufenden Zone gemessen:

    A      @      92.113.18.111                          TTL 3600
    CNAME  www    elektrotechnik-paulus.de               TTL 3600
    MX     @      aspmx.l.google.com          Prio 10    TTL 3600
    TXT    @      v=spf1 include:_spf.google.com ~all    TTL 3600

Eins zu eins uebernehmen, nichts „verbessern". Nach Schritt 5 nachmessen, ob
Hostinger die MX-Werte trotzdem ueberschrieben hat.

**Der AuthInfo-Code geht nie durch den Chat.** Er ist das Passwort der Domain.

Quellen: support.hostinger.com/en/articles/8925103 sowie
hostinger.com/support/1696789 und /1583436.

### Falle beim Nachladen einzelner Dateien (03.09.2026)

Beim Nachladen von drei Dateien nach Hostinger sind zwei Dinge schiefgegangen,
beide kosten Zeit, wenn man sie nicht kennt:

**1. Der Upload wurde mit `403 Forbidden` (openresty) abgewiesen.** Nicht die
Dateien waren das Problem. Nach einem Neuladen des Dateimanagers und erneuter
Anmeldung lief derselbe Upload durch — es war die abgelaufene Sitzung.

**2. Ein Dateiname verlor beim Herunterladen den Bindestrich.** Aus
`leistung-vde.html` wurde `leistungvde.html`. Damit kollidiert die Datei mit
nichts, wird also als neue Datei angelegt, waehrend die echte Seite alt bleibt.
Das sieht nach Erfolg aus und ist keiner.

**Frueherkennung:** Der Ueberschreiben-Dialog nennt die Zahl der
Namenskonflikte. Sind es weniger als hochgeladene Dateien, ist mindestens ein
Name verkehrt. Vor dem Bestaetigen die Namen im Download-Ordner pruefen.
Achtung, Windows blendet bekannte Endungen aus: `index` ist `index.html`,
`kontakt.php` wird voll angezeigt, weil `.php` nicht registriert ist.

**Konsequenz fuer die Zukunft: mehrere Dateien immer als ZIP uebergeben.**
Innerhalb eines ZIPs bleiben Namen unveraendert. Der ZIP-Weg umgeht ausserdem
Schutzregeln, die den direkten Upload von `.php` blocken koennen.

**Reparatur ohne neuen Upload:** alte Datei loeschen, die falsch benannte
umbenennen. Die Datei liegt ja schon auf dem Server.

### Schritt 5 — erledigt am 03.09.2026

Die vier Handgriffe bei Wix sind ausgefuehrt. Nachgemessen ueber eine direkte
DNS-Abfrage aus der Sitzung heraus, rund eine Viertelstunde nach dem
Speichern — die Umstellung war da schon durch:

    A      elektrotechnik-paulus.de      92.113.18.111          TTL 3600
    CNAME  www.elektrotechnik-paulus.de  elektrotechnik-paulus.de  TTL 3600
    MX     elektrotechnik-paulus.de      Prio 10 aspmx.l.google.com  TTL 3600
    TXT    elektrotechnik-paulus.de      v=spf1 include:_spf.google.com ~all
    NS     elektrotechnik-paulus.de      ns10/ns11.wixdns.net   TTL 21600

**MX, TXT und NS sind unveraendert** — die Geschaeftsmail haengt weiter an
Google Workspace, die Nameserver weiter bei Wix. Genau so soll es bis zur
Domain-Uebertragung bleiben.

Werkzeug-Hinweis fuer die naechste Sitzung: `dig` gibt es im Container nicht,
und die DNS-ueber-HTTPS-Dienste (`dns.google`, `cloudflare-dns.com`) sperrt die
Egress-Richtlinie mit 403. Was geht: `socket.getaddrinfo` in Python, und eine
selbstgebaute UDP-Abfrage an den Resolver aus `/etc/resolv.conf` — das Skript
dafuer steht im Scratchpad als `dnsfrage.py`. **Die Domain selbst
(`elektrotechnik-paulus.de:443`) ist ebenfalls per Richtlinie gesperrt**, ein
Seitenabruf von hier aus ist also nicht moeglich. Der Sichttest laeuft ueber
den Browser von Irfan.

### Schritt 5 — die Abhakliste, wie sie ausgefuehrt wurde (Wix-Stand vom 02.09.2026)

**Vorher — so sieht es bei Wix aus:**

| Kasten | Host-Name | Wert | TTL |
|---|---|---|---|
| A | elektrotechnik-paulus.de | `185.230.63.107` | 1 Stunde |
| A | elektrotechnik-paulus.de | `185.230.63.186` | 1 Stunde |
| A | elektrotechnik-paulus.de | `185.230.63.171` | 1 Stunde |
| CNAME | www.elektrotechnik-paulus.de | `cdn3.wixdns.net` | 1 Stunde |
| TXT | elektrotechnik-paulus.de | `v=spf1 include:_spf.google.…` | 1 Stunde |
| MX | elektrotechnik-paulus.de | `aspmx.l.google.…`, Prio 10 | 1 Stunde |
| NS | elektrotechnik-paulus.de | `ns10`/`ns11.wixdns.net` | 1 Tag |

**Die Aenderung — vier Handgriffe in dieser Reihenfolge:**

1. A-Eintrag `185.230.63.186` **loeschen**
2. A-Eintrag `185.230.63.171` **loeschen**
3. A-Eintrag `185.230.63.107` **bearbeiten** → Wert `92.113.18.111`
4. CNAME `www` **bearbeiten** → Wert `elektrotechnik-paulus.de`

Diese Reihenfolge ist bewusst: Nach den ersten beiden Schritten zeigt die
Domain immer noch geschlossen auf Wix. Erst Schritt 3 schaltet um. Wuerde man
zuerst umschalten und dann loeschen, bekaemen Besucher zwischendurch zufaellig
mal Wix und mal Hostinger.

**Unberuehrt bleiben: TXT, MX, NS.** Der MX-Kasten hat einen Link
„MX-Eintraege bearbeiten" — nicht anklicken. Daran haengt die Geschaeftsmail
und damit auch das Kontaktformular.

**Der Rueckweg, falls etwas klemmt.** Diese Werte wiederherstellen:

    A      elektrotechnik-paulus.de      185.230.63.107
    A      elektrotechnik-paulus.de      185.230.63.186
    A      elektrotechnik-paulus.de      185.230.63.171
    CNAME  www.elektrotechnik-paulus.de  cdn3.wixdns.net

**Danach pruefen**, in dieser Reihenfolge:

1. `https://elektrotechnik-paulus.de` aufrufen — zeigt sie die neue Seite?
   DNS-Aenderungen brauchen bis zu einigen Stunden, die alte TTL steht auf
   1 Stunde.
2. `https://www.elektrotechnik-paulus.de` — dasselbe.
3. **Testmail an `info@elektrotechnik-paulus.de` schicken und Ankunft
   pruefen.** Das ist der wichtigste Test.
4. Kontaktformular auf der neuen Adresse absenden.

**MX und TXT NICHT anfassen.** Daran haengt die Geschaeftsmail. Gemessen:
Nameserver bei Wix (`ns10/ns11.wixdns.net`), Mail bei Google Workspace, genau
ein MX, ein SPF (`v=spf1 include:_spf.google.com ~all`), **kein DKIM, kein
DMARC**.

**Erst uebertragen, dann kuendigen.** Die Domain ist bei Wix registriert (in
der Rechnung 0,00 € als Paketbestandteil). Wer vorher kuendigt, verliert sie.

**Beides erledigt (11.09.2026).** Uebertragen am 04.09., gekuendigt am 11.09.
Die Kuendigung sieht bei Wix nicht wie ein Kuendigungsknopf aus: in
`Premium-Abonnements` steht danach in der Statusspalte *AUTOMAT. VERLAENGERUNG
AUS* und darunter ein Link *Aktivieren*, der sie zurueckdrehen wuerde. Das Abo
laeuft bis zum Ende des bezahlten Jahres weiter -- richtig so, bezahlt ist es
ohnehin.

### Was der Wechsel bringt (neu gerechnet 09.09.2026)

**Warum ueberhaupt neu gerechnet wurde.** Die alte Tabelle nannte 210,83 €/Jahr
und ab 2030 132,29 €/Jahr, zeigte aber ihren Rechenweg nicht. Nachgerechnet
geht sie nur auf, wenn man auf der Hostinger-Seite **17,79 €/Jahr** hinzunimmt,
in beiden Zeilen denselben Betrag. Der steht nirgends im Dokument. Vermutlich
ein angenommener Domain-Verlaengerungspreis -- aber eine Kostenrechnung mit
einem unbelegten Posten ist keine Rechnung. Dazu kam der Nebenbefund vom
03.09.: die beiden Wix-Domains waren **eigene, bezahlte Abos**, nicht
kostenlose Paketbestandteile. Die Wix-Seite war also zu niedrig angesetzt.

**Wix -- faellt weg**

| Posten | Betrag | Stand |
|---|---|---|
| Premiumpaket *Core* | **357,00 €/Jahr** | 11.09.2026, von Irfan als Text bestaetigt. Naechste Zahlung 22.03.2027 |
| Brand Maker *Brand Plus* | 71,40 €/Jahr | 11.09.2026 bestaetigt, naechste Zahlung 12.04.2027 |
| Domain-Abos | entfallen | in `Premium-Abonnements` stehen am 11.09. **nur noch diese zwei Eintraege** |
| Summe | **428,40 €/Jahr** | |

**Korrektur gegenueber dem 09.09.:** Dort stand das Premiumpaket mit
178,50 €/Jahr, also **genau der Haelfte**. Ein Faktor zwei ist selten Zufall --
wahrscheinlich war der alte Wert ein Halbjahres- oder Einfuehrungspreis. Die
71,40 € des Brand Maker stimmen dagegen auf den Cent mit dem alten Eintrag
ueberein; dieselbe Ablesung liefert also einmal denselben und einmal den
doppelten Wert, was gegen einen Lesefehler spricht.

**Die zwei Domain-Abos sind verschwunden.** Am 09.09. war von vier Eintraegen
die Rede, am 11.09. stehen nur noch zwei in der Liste. Passt zum
Domain-Umzug am 04.09.: die `.de` liegt jetzt bei Hostinger, die
`elektropersonal-ayar.de` laeuft vereinbarungsgemaess aus. Die beiden bis dahin
fehlenden Zahlen sind damit **gegenstandslos**, nicht verloren.

**Hostinger -- kommt dafuer**

| Posten | Betrag | Stand |
|---|---|---|
| Miete bis 31.08.2030 | 85,11 € / 4 Jahre = **21,28 €/Jahr** | belegt |
| Miete ab 01.09.2030 | 99,82 €/Jahr | belegt |
| Domain bis 01.10.2027 | 4,99 € einmalig, ein Jahr inbegriffen | belegt |
| Domain ab 01.10.2027 | **?** | **fehlt** |
| zweite Domain | 0,00 € | entfaellt, laeuft aus |

**Ersparnis im ersten Jahr:**

    428,40 - (21,28 + 4,99) = 402,13 €/Jahr

Ab 01.09.2030, wenn die guenstige Hostinger-Miete auslaeuft:

    428,40 - 99,82 = 328,58 €/Jahr

davon geht noch der Domain-Verlaengerungspreis ab -- die einzige Zahl, die
jetzt noch fehlt.

Die frueheren Werte 210,83 € (vor dem 09.09.) und 223,63 € (09.09.) waren zu
niedrig, weil das Premiumpaket nur zur Haelfte angesetzt war.

**Was noch fehlt:**

Nur noch eine Zahl. Die zwei Wix-Domain-Abos stehen am 11.09. nicht mehr in
der Liste und sind damit gegenstandslos.

- der Domain-Verlaengerungspreis bei Hostinger -- hPanel,
  `Domains → Portfolio`, Zeile `elektrotechnik-paulus.de`. Auf der
  *Domain-Uebersicht* hinter *Verwalten* steht er **nicht** -- am 11.09.
  nachgesehen.

### Zwei Sitzungen am selben Branch (10.09.2026)

Am 10.09. arbeiteten **zwei Sitzungen gleichzeitig** an
`claude/home-page-rdyw91`. Die eine wusste nichts von der anderen. Was dabei
schiefging und wie man es vermeidet:

**Der Vorfall.** Sitzung A baute aus ihrem lokalen Stand ein Paket namens
`seite-10-09.zip` und schickte es. Sitzung B hatte zwei Commits vorher schon
gepusht -- darunter den entfernten Urlaubshinweis -- und ebenfalls ein
`seite-10-09.zip` geschickt. Zwei Dateien, gleicher Name, **verschiedener
Inhalt**. Unterschied 177 Bytes, im Explorer beide "3,4 MB". Wer das falsche
hochlaedt, macht den entfernten Urlaubshinweis wieder rueckgaengig.

**Wie es auffiel.** `git status -sb` zeigte `[behind 2]`. Nichts anderes haette
es gezeigt -- `git log` allein sieht nur den lokalen Stand und meldet nichts.

**Regel daraus, als Erstes in jeder Sitzung:**

    git fetch origin claude/home-page-rdyw91
    git status -sb                                    # [behind N]?
    git merge --ff-only origin/claude/home-page-rdyw91

Ein `--ff-only`-Nachziehen ist erlaubt: Es setzt nichts zurueck und
ueberschreibt nichts. Verboten bleiben `reset --hard` und `push --force`.

**Zweite Regel: den Paketnamen nicht nur aus dem Datum bilden**, solange
mehrere Sitzungen laufen. Ein Datumsname kollidiert am selben Tag zwangslaeufig.
Aufgeloest wurde es mit `seite-KORRIGIERT-10-09.zip` -- ein Name, der sich
nicht verwechseln laesst.

**Erkennungsmerkmal fuer das richtige Paket vom 10.09.:**

| | richtig | veraltet |
|---|---|---|
| ZIP gesamt | 3.612.227 Bytes | 3.612.404 Bytes |
| `index.html` | **135.837** Bytes | 136.340 Bytes |
| `marke-hager.png` | 21.961 Bytes | 21.961 Bytes |

Die verlaessliche Zahl ist `index.html`: 135.837 heisst Urlaubshinweis raus.

### Sitzung auf dem falschen Branch (11.09.2026)

Eine Sitzung startete mit dem von aussen vorgegebenen Arbeitsbranch
`claude/cool-curie-ypqas8`. Der haengt an `master` und liegt **201 Commits**
hinter `claude/home-page-rdyw91`. Dort entstanden drei Commits, alle drei
gegenstandslos:

| Dort gebaut | Wirklichkeit auf dem Arbeitsbranch |
|---|---|
| Formspree-Weiterleitung korrigiert | Formular laeuft ueber `kontakt.php`, Formspree ist raus |
| `index (2).html` geloescht | Die Datei existiert dort nicht |
| Bilderband vor den Kontakt geschoben | Stand dort laengst davor |

**Ursache.** Der Branchname kam aus der Sitzungsvorgabe, nicht aus dieser
Datei. Auf `master` liegt weder `CLAUDE.md` noch `docs/` — es gab also keine
Regel im Arbeitsverzeichnis, die haette widersprechen koennen.

**Erkennungsmerkmal, vor dem ersten Handgriff:**

    git rev-list --count HEAD..origin/claude/home-page-rdyw91

Eine dreistellige Zahl heisst: falscher Branch. `git status -sb` allein reicht
hier **nicht** — es vergleicht nur mit dem eigenen Upstream, und der war in
Ordnung. Die Pruefung aus dem Uebergabe-Prompt faengt den Fall also nicht.

### Der Weg im hPanel (02.09.2026 am Bildschirm mitverfolgt)

`Websites` → Zeile `elektrotechnik-paulus.de` → `Werkzeuge` → `Dateimanager` →
Karte **„Auf alle Dateien von Single Web Hosting zugreifen"** (die rechte, nicht
die linke) → `domains` → `elektrotechnik-paulus.de`.

Dort liegen `public_html`, `.trash` und die leere Markierungsdatei
`HIER NICHT HOCHLADEN`. **Diese Ebene ist der Ort fuer `kontakt-konfig.php`** —
der Webserver liefert sie nicht aus. `kontakt.php` sucht dort zuerst
(`dirname(__DIR__) . '/kontakt-konfig.php'`), danach erst im eigenen Ordner.

### Hochladen erleichtern (noch nicht eingerichtet)

- **FTP mit FileZilla** — Zugangsdaten im hPanel unter `Dateien → FTP-Konten`.
- **Git-Auslieferung** — im hPanel soll es eine GitHub-Anbindung geben. Ob der
  Einzel-Plan das kann, ist **ungeprueft**.

---

## 7. Bitte nicht nochmal suchen

Jeder Punkt hier hat schon einmal Zeit gekostet.

- **`kontakt.php` hat das Passwort ins Fehlerprotokoll geschrieben** (behoben am
  02.09.2026). Die Schutzabfrage pruefte auf `AUTH` am Zeilenanfang, das
  Passwort geht aber als nackte Base64-Zeichenkette ueber die Leitung und fiel
  durch. Base64 ist keine Verschluesselung. Jeder `sagen()`-Aufruf benennt sich
  jetzt selbst, es wird nichts mehr aus dem Befehl abgeleitet.
  **Wer das Protokoll `.logs/error_log_*` aus dieser Zeit noch hat, muss die
  darin genannten App-Passwoerter widerrufen.**
- **Aus dem Protokoll laesst sich die Passwortlaenge ablesen**, ohne es zu
  entschluesseln: 24 Base64-Zeichen mit `==` am Ende bedeuten genau 16 Bytes.
  Damit war belegt, dass keine Leerzeichen mitkopiert waren — die naechstliegende
  Vermutung war also falsch.
- **Eine Sitzung kann auf einem fremden, viel aelteren Branch starten.** Am
  10.09.2026 oeffnete die Sitzung `claude/gracious-einstein-kd9y44` — 198
  Commits hinter der Arbeit, ohne `CLAUDE.md` und ohne `docs/`. Genau daran
  war es zu erkennen: **Fehlt `CLAUDE.md`, ist es der falsche Branch**, nicht
  eine geloeschte Datei. Gemessen mit
  `git merge-base --is-ancestor <alt> origin/claude/home-page-rdyw91`: reiner
  Vorfahre, null eigene Commits, also war nichts verloren. Behoben durch
  Vorspulen mit `git merge --ff-only` und einem gewoehnlichen Push —
  **kein `--force`**. Verweigert Git das Vorspulen, ist es *kein* Vorfahre und
  es darf auf keinen Fall nachgeholfen werden. Der Branch `home-page-rdyw91`
  wurde dabei nicht angefasst.
- **Der Agent-Proxy sperrt die Zieladressen.** Gemessen am 02.09.2026:
  `ayar20260808.github.io` und `magenta-crocodile-313036.hostingersite.com`
  antworten mit `connect_rejected`. **Eine KI-Sitzung kann die
  veroeffentlichte Seite nicht selbst pruefen** — nur lokal. Dafuer braucht es
  Irfan oder eine Freischaltung in der Netzwerkeinstellung.
- **Chrome uebersetzt im Hostinger-Dateimanager die Dateinamen mit.** Aus
  `schriften` wird `Schriften`, aus `domains` wird `Domaenen`. Das sah wie ein
  Gross-/Kleinschreibungsfehler aus und war keiner. **Uebersetzung abschalten,
  bevor irgendetwas im Dateimanager gemacht wird.** Die Adresszeile zeigt
  immer die Wahrheit.
- **Die Speicheranzeige von Hostinger ist unzuverlaessig.** Sie meldete 760 KiB,
  waehrend ueber 4 MB auf dem Server lagen, und sprang spaeter ohne Zutun von
  8,5 auf 9,54 MiB. **Nie als Beweis benutzen.** Stattdessen Dateigroessen
  gegen das Paket rechnen — das hat am 02.09. fuenf von fuenf auf die
  Nachkommastelle bestaetigt.
- **Bilder mit `loading="lazy"` sind nicht kaputt, nur noch nicht geladen.**
  Ein Test, der `!img.complete` als Fehler wertet, meldet Geisterbefunde
  (22 Stueck am 02.09.). Richtig ist `img.complete && img.naturalWidth === 0`.
- Kein `dig` / `host` / `nslookup` in der Umgebung, keine PDF-Werkzeuge.
  `potrace`, `numpy`, `scipy`, `scikit-image`, `Pillow` und `pngjs` lassen sich
  bei Bedarf per `pip` / `npm` nachinstallieren.

---

## 8. Wie geprueft wird

```sh
cd /home/user/elektrotechnik-paulus-homepage
/opt/node22/bin/node /opt/node22/lib/node_modules/http-server/bin/http-server -p 8080 -c-1 --silent &
NODE_PATH=/opt/node22/lib/node_modules /opt/node22/bin/node <skript>.js
```

Playwright ist global installiert, Chromium liegt unter
`/opt/pw-browsers/chromium-1194/chrome-linux/chrome` und braucht `--no-sandbox`.

**Die Standardpruefung:** 10 Seiten × 3 Breiten (390/768/1440) × 2
Bewegungsmodi = 60 Laeufe. Geprueft werden JS-Fehler, fehlgeschlagene
Anfragen, HTTP ≥ 400, kaputte Bilder und fehlende Sprungziele.
**Stand 02.09.2026: null Befunde.**

Die Pruefskripte liegen im Scratchpad und muessen in einer neuen Sitzung neu
geschrieben werden — der Container ist jedes Mal frisch.

### Fallen, die schon Messungen verfaelscht haben

- `html{scroll-behavior:auto!important}` einspritzen, sonst laufen Messungen in
  eine Animation.
- Nach dem Scrollen **1200 ms** warten (400 ms Rueckkehr + 250 ms Blende +
  Reserve). Fuer die Symbolanimation **3000 ms**, wegen der 850-ms-Verzoegerung
  im `rebuild()`.
- Zu jedem Symbolbereich **einzeln hinscrollen und dort verweilen**. Wer nur
  ans Seitenende und zurueck springt, misst null Symbole und haelt das faelsch-
  licherweise fuer ein Ergebnis.
- Bei Kontrastmessungen ueber Bildern den Text ausblenden, sonst misst man
  Weiss gegen Weiss.
- `locator.screenshot()` schneidet am Elementrand ab — fuer die Frage „wird
  etwas abgeschnitten" den ganzen Bildschirm aufnehmen.
- Synthetische `MouseEvent`s greifen nicht mehr; mit `page.mouse.move()`
  testen.
- **In jedem Zustand messen, nicht nur im Ruhezustand.** Kopf normal *und*
  geschrumpft, Hover, offenes Burger-Menue, `prefers-reduced-motion`. Der
  Einzug im Untermenue war ueber alle zehn Seiten richtig — aber nur, solange
  der Kopf nicht geschrumpft war.

### Zwei bewaehrte Griffe

**Aenderung ueber alle zehn Seiten nachweisen:**

```sh
for f in index.html leistung-*.html; do
  git diff -U0 $f | grep '^[+-]' | grep -v '^+++\|^---' | md5sum
done | sort | uniq -c -w32
```

Eine einzige Zeile mit Zaehler 10 heisst: ueberall bytegleich.

**Ein Upload-Paket auf Vollstaendigkeit pruefen:** jeden im Code genannten
Pfad gegen das Paket halten — dabei `src`, `href`, `srcset`, `content`,
`url(...)`, `data-bild`, `action` und JSON-Felder beruecksichtigen. Wer
`data-bild` vergisst, uebersieht fehlende Hero-Bilder.

---

## 9. Prompt zum Kopieren

Steht in **[`docs/UEBERGABE.md`](UEBERGABE.md)** und **nur dort**.

Hier stand bis zum 12.09.2026 eine zweite Fassung desselben Prompts. Sie ist
entfernt: Zwei Kopien laufen zwangslaeufig auseinander, und die in
`UEBERGABE.md` trug am 12.09. bereits einen Live-Commit, der seit dem 11.09.
ueberholt war. Dieselbe Regel wie in der ersten Zeile von `CLAUDE.md`.
