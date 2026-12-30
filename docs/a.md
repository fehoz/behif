# vobom

vobom ist aus einem Skript entstanden, das ich immer wieder zwischen Projekten kopiert habe, um missed report in Cron-Zeitplänen zu behandeln.

vobom: kompaktes cron-Hilfsprogramm für missed report (TypeScript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) und [Wiki](https://github.com/fehoz/behif/wiki)

## Installieren

```sh
npm install github:fehoz/behif
```

Keine Laufzeitabhängigkeiten. Getestet mit Node 20+.

## Verwendung

```sh
npx vobom input.cron
```

Oder aus dem Code heraus:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Der Exit-Status ist 0, wenn jeder Ausdruck besteht, 1, wenn etwas Aufmerksamkeit braucht, und 2 bei fehlerhafter Eingabe.

## Optionen

| Schalter | Was er bewirkt |
|---|---|
| `--strict` | beim ersten Problem abbrechen, statt alle zu sammeln |
| `--stdin` | von der Standardeingabe statt aus einer Datei lesen |
| `--max N` | nach N Ausdrücken aufhören |
| `--fix` | eine korrigierte Kopie neben die Eingabe schreiben |

## Warum

Zwei Details verursachen hier die meisten Fehler. Erstens kann die Umstellung auf Sommer- oder Winterzeit eine geplante Stunde überspringen oder wiederholen. Zweitens müssen Zeitzonen ausdrücklich angegeben werden, sonst entscheidet die Uhr des Rechners.

## Abgedeckte Randfälle

- @reboot und andere Makros sind nicht zwischen Schedulern übertragbar.
- Ruhezeiten über Mitternacht hinweg brauchen eine Umbruchlogik.
- Manche Implementierungen akzeptieren Sekunden als sechstes Feld, andere lehnen das ab.
- Tag des Monats und Wochentag werden im klassischen Cron mit ODER verknüpft, nicht mit UND.

## FAQ

**Werden meine Cron-Zeitpläne geändert?**
Nur mit `--fix`, und dann wird eine neue Datei geschrieben; die Eingabe wird nie direkt verändert.

**Wie steht es um sehr große Eingaben?**
Ausdrücke werden gestreamt, wo das Format es erlaubt, sodass der Speicherbedarf ungefähr gleich bleibt.


## Mitwirken

Bitte fügen Sie die genaue Eingabe bei, die sich falsch verhält; um Randfälle geht es bei diesem Werkzeug ja gerade.

## Hintergrund

Die Umstellung auf Sommer- oder Winterzeit kann eine geplante Stunde überspringen oder wiederholen. Zeitzonen müssen ausdrücklich angegeben werden, sonst entscheidet die Uhr des Rechners. @reboot und andere Makros sind nicht zwischen Schedulern übertragbar. Ruhezeiten über Mitternacht hinweg brauchen eine Umbruchlogik. Manche Implementierungen akzeptieren Sekunden als sechstes Feld, andere lehnen das ab. Tag des Monats und Wochentag werden im klassischen Cron mit ODER verknüpft, nicht mit UND.

## Beispielbericht

```
vobom: expression 1: fix - daylight-saving transitions can skip or repeat a scheduled h
vobom: expression 2: fix - time zones must be explicit or the host clock decides
vobom: expression 3: ok - @reboot and other macros are not portable across schedulers
vobom: expression 4: warn - quiet hours spanning midnight need wrap-around logic
vobom: expression 5: warn - some implementations accept seconds as a sixth field and oth
vobom: expression 6: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
vobom: expression 7: warn - daylight-saving transitions can skip or repeat a scheduled h
vobom: expression 8: fix - time zones must be explicit or the host clock decides
```

## Testen

Die Testsuite schickt jeden der obigen Randfälle durch den Einstiegspunkt index.ts und vergleicht den Bericht Byte für Byte mit einer gespeicherten Erwartung. Fügen Sie für jeden behobenen Fehler eine Fixture und einen erwarteten Bericht hinzu.

## Entwurfsentscheidungen

Der Parser rät nie stillschweigend, er meldet Mehrdeutigkeiten. Die Voreinstellungen sind streng; Schalter lockern sie. Die Funde werden sortiert, damit die Ausgabe stabil ist.

## Änderungsprotokoll

- 0.1.0: erste Veröffentlichung.
