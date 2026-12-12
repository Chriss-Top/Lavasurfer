# Lava Surfer

Browserbasiertes Canvas-Arcadespiel ohne Build-Schritt oder JavaScript-Abhängigkeiten.

## Start

**Online spielen:** https://chriss-top.github.io/lavasurfer/ (GitHub Pages, Branch `main`).

Lokal: In diesem Verzeichnis `python3 -m http.server 8080` ausführen und die Seite im Browser öffnen. Alternativ `index.html` direkt öffnen. Die optionalen Webfonts benötigen Internet; lokale Ersatzschriften sind vorhanden.

## Spielen

Solo oder lokales Duell wählen und den Run starten. Ziel: je nach Level 18.000, 24.000 oder 30.000 Meter erreichen, bevor Brett und Turbo verbraucht sind – und dabei möglichst viele Trickpunkte sammeln.

- Spieler 1: ↑ springen, ↓ bremsen (in der Luft: Grab), ← Backflip / → Frontflip, Shift für Turbo, Leertaste für starken Heckantrieb, Enter zum Angreifen.
- Spieler 2: W springen, S bremsen (in der Luft: Grab), A Backflip / D Frontflip, F für Turbo, E für starken Heckantrieb, Q zum Angreifen.
- P oder der Pause-Knopf pausiert. **Neustart gibt es nur im Pausemenü per Mausklick** – die frühere R-Taste ist entfernt. Bei Fokusverlust wird automatisch pausiert.

## Dynamisches Surfen

- Die Lava wogt: Die Wellen wandern über die Strecke. Das Spieltempo ist gemäßigt (Turbo bis 280, Heckantrieb bis 460, Maximum 480).
- **Flow:** Wer im Tempobereich 150–270 über die Wellen fährt (Tempoanzeige wird grün), baut Flow auf (Anzeige im HUD, grüner Schimmer am Fahrer). Dann gibt es bergab mehr Schwung und bergauf weniger Verlust – und jeder Absprung trägt mit vollem Flow bis zu 45 % höher. Zu schnell oder zu langsam baut den Flow wieder ab; Bruchlandung und Wipeout setzen ihn auf null, perfekte Landungen geben etwas dazu.
- Absprünge berücksichtigen die Bewegung der Welle: Wer von einer steigenden Welle abhebt, fliegt höher. Bei Tempo hebt man an Kuppen automatisch ab.
- Sprungtaste halten = höherer Sprung, in der Luft erneut drücken = Doppelsprung.
- Drehungen haben Schwung (Beschleunigung und Nachdrehen). Grab in der Luft dreht schneller.
- Trickpunkte: Backflip/Frontflip, Double, Triple …, Lava-Grab, Doppelsprung und lange Airtime. Saubere Landungen bauen eine Combo bis ×5 auf (verfällt nach 4,5 s ohne Trick), perfekte Landungen geben ×1,5 und Extra-Tempo. Bruchlandungen beschädigen normale Bretter und löschen die Combo.
- Jeder vollständige Loop gibt 35 Turbo, eine saubere Landung nach Tricks weitere 15 (maximal 150).
- Turbo in der Luft lässt dich beim Fallen gleiten. Nach dem Schmelzen des Bretts mit Turbo auf den Düsen weiterfliegen.

## Riesenwellen in drei Größen

Etwa alle 3–4 km baut sich vor dir eine riesige Lavawelle auf und rollt über den Bildschirm auf dich zu; die Kamera zoomt heraus, damit du sie kommen siehst. Kurz bevor sie dich erreicht, kippt die Lippe nach vorn und die Welle bricht, danach zerfällt sie zu Schaum und Rauch. Oben rechts und in der Statuszeile steht, welche Größe kommt.

Wer mit Tempo die Front hoch und über die Kuppe fliegt, macht automatisch einen Trick – je größer die Welle, desto höher der Flug und desto krasser der Trick. Automatische Tricks landen immer sauber.

| Welle | Häufigkeit | Normales Brett | Diamantbrett |
|---|---|---|---|
| Kleine Welle | 35 % | **LAVA-KICKFLIP** – Brett dreht sich unter den Füßen (1.000) | **KRISTALL-KICKFLIP** – doppelter Kickflip mit Körperdrehung (2.000) |
| Riesenwelle | 40 % | **LAVA-TORNADO** – Backflip mit Körperdrehung (2.000) | **DIAMANT-SUPERNOVA** – Double Backflip, Drehung und Kickflip (4.000) |
| Monsterwelle | 25 % | **INFERNO-OVERDRIVE** – Double Backflip, doppelte Drehung, Kickflip, Feuerring (4.500) | **DIAMANT-GALAXIS** – Triple Backflip, doppelte Drehung, doppelter Kickflip, kurze Zeitlupe (9.000) |

Normale Bretter bekommen nach dem Trick zusätzlich 60 Turbo. Wer zu langsam ist und unter der brechenden Lippe steckt, macht einen Wipeout: Tempoverlust, Schaden an normalen Brettern, Combo und Flow weg.

## Duell-Kamera

Die gemeinsame Kamera zoomt heraus, wenn die Spieler auseinanderfahren. Ist sie fast ganz herausgezoomt, wird der vordere Spieler sanft auf das Tempo des hinteren gebremst („WARTE AUF P2“). Weiter als die Kamera zeigen kann, kommt er nicht davon – so bleiben immer beide Spieler im Bild. Eine Monsterwelle wird nur dann zusätzlich ins Bild geholt, wenn beide Spieler trotzdem sichtbar bleiben.

## Bretter und Wiederaufbau

Vor dem Start oder Wiederaufbau kann jeder Spieler Normal oder Diamant wählen. Normale Bretter schmelzen und nehmen Landeschaden; Diamantbretter sind unzerstörbar, haben unbegrenzte Energie und machen den Supernova-Trick. Nach einem Tod baut eine beliebige Taste das Brett wieder auf, in der Nähe des noch fahrenden Mitspielers. Der beste Punktestand wird lokal im Browser gespeichert.

## Prüfung

`node --check game.js` prüft die Syntax. Browser-Smoke-Test mit Chromium/Playwright: Solo und Duell, Monsterwellen mit beiden Brettern (Tornado/Supernova), Wipeout, Pausemenü (R ohne Wirkung, Weiter und Neustart per Maus) ohne JavaScript-Laufzeitfehler geprüft.
