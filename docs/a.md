# xurus

xurus prüft Markdown-Dateien auf Probleme bei callout diff und gibt einen kurzen, stabilen Bericht aus, den Sie in der CI per Diff vergleichen können.

xurus: kompaktes md-Hilfsprogramm für callout diff (TypeScript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) und [Wiki](https://github.com/fehoz/behif/wiki)

## Installieren

```sh
npm install github:fehoz/behif
```

Keine Laufzeitabhängigkeiten. Getestet mit Node 20+.

## Verwendung

```sh
npx xurus input.md
```

Oder aus dem Code heraus:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Der Exit-Status ist 0, wenn jede Datei besteht, 1, wenn etwas Aufmerksamkeit braucht, und 2 bei fehlerhafter Eingabe.

## Optionen

| Schalter | Was er bewirkt |
|---|---|
| `--strict` | beim ersten Problem abbrechen, statt alle zu sammeln |
| `--quiet` | nichts ausgeben, nur den Exit-Code setzen |
| `--report json` | Funde als je ein JSON-Objekt pro Zeile ausgeben |

## Warum

Das Werkzeug gibt es, weil man Setext-Überschriften (mit === oder --- unterstrichen) mit einem regulären Ausdruck leicht übersieht. Eine verwandte Falle ist, dass zwei Leerzeichen am Zeilenende harte Umbrüche erzeugen, die Editoren oft entfernen.

## Abgedeckte Randfälle

- Umzäunte Codeblöcke können Backticks oder Tilden verwenden, und die Länge des Zauns spielt eine Rolle.
- HTML-Blöcke innerhalb von Markdown schalten den Parser in einen anderen Modus.
- Überschriften-Anker unterscheiden sich je nach Renderer, wenn Titel Satzzeichen oder Emoji enthalten.

## FAQ

**Kann es in der CI laufen?**
Ja. Die Exit-Codes sind die verbindliche Zusage; `--report json` liefert maschinenlesbare Details.

**Warum keine größere Bibliothek verwenden?**
Nehmen Sie eine, wenn Sie ohnehin schon davon abhängen. Dieses Werkzeug ist für Skripte und CI-Jobs gedacht, bei denen sich eine einzelne Datei leichter prüfen lässt.


## Mitwirken

Kleine Pull Requests mit einem Testfall sind willkommen.

## Hintergrund

Setext-Überschriften (mit === oder --- unterstrichen) übersieht man mit einem regulären Ausdruck leicht. Zwei Leerzeichen am Zeilenende erzeugen harte Umbrüche, die Editoren oft entfernen. Umzäunte Codeblöcke können Backticks oder Tilden verwenden, und die Länge des Zauns spielt eine Rolle. HTML-Blöcke innerhalb von Markdown schalten den Parser in einen anderen Modus. Überschriften-Anker unterscheiden sich je nach Renderer, wenn Titel Satzzeichen oder Emoji enthalten. CommonMark und GitHub Flavored Markdown sind sich bei manchen Randfällen von Listen und Tabellen uneinig.

## Beispielbericht

```
xurus: file 1: warn - setext headings (underlined with === or ---) are easy to mis
xurus: file 2: ok - trailing double spaces create hard line breaks that editors 
xurus: file 3: fix - fenced code blocks can use backticks or tildes, and the fenc
xurus: file 4: fix - HTML blocks inside Markdown switch the parser into a differe
xurus: file 5: fix - heading anchors differ between renderers when titles contain
xurus: file 6: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
xurus: file 7: fix - setext headings (underlined with === or ---) are easy to mis
xurus: file 8: fix - trailing double spaces create hard line breaks that editors 
```

## Testen

Die Testsuite schickt jeden der obigen Randfälle durch den Einstiegspunkt index.ts und vergleicht den Bericht Byte für Byte mit einer gespeicherten Erwartung. Fügen Sie für jeden behobenen Fehler eine Fixture und einen erwarteten Bericht hinzu.

## Entwurfsentscheidungen

Fehler gehen nach stderr und Funde nach stdout. Die Funde werden sortiert, damit die Ausgabe stabil ist. Die Voreinstellungen sind streng; Schalter lockern sie.

## Änderungsprotokoll

- 0.1.0: erste Veröffentlichung.
