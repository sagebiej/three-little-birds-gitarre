# Three Little Birds für Gitarre

Kleine Übungs-App im Browser für die Akkorde des Lieds von Bob Marley. Eine Akkordspur läuft an einem Spielstrich vorbei, Griffbilder zeigen A, D und E.

**Zur App:** https://sagebiej.github.io/three-little-birds-gitarre/

- 3 Akkorde in A-Dur, mit Hinweis, welcher Finger beim Wechsel liegen bleibt oder rutscht
- Wechsel einzeln üben (A–D, A–E, E–D), dann Refrain, Strophe oder das ganze Lied
- Anschlag 1×, 2×, 4× pro Takt, ab-auf oder Reggae auf „und“
- Tempo 30 bis 90, Einzähler, Metronom, Bass und Schlagzeug
- Übungsmodus mit Mikrofon: Die App wartet, bis der richtige Akkord klingt

Alles steckt in einer Datei, `index.html`, ohne Build-Schritt.

## Melodie

Melodie und Liedtext sind urheberrechtlich geschützt und deshalb nicht enthalten. Wer eine eigene MIDI-Datei des Lieds besitzt, lädt sie in der App über „MIDI-Datei laden“. Die App sucht die Gesangsstimme, gleicht sie mit dem Akkordablauf ab und zeigt sie als Noten und Tab. Die Datei bleibt im Browser und wird nicht hochgeladen.

Für den eigenen Rechner kann neben `index.html` eine Datei `melodie.local.js` liegen, die `window.MELODIE = {name, midi}` setzt (`midi` als Base64). Sie wird automatisch geladen und steht in `.gitignore`.
