# janok

janok ist ein kleines TypeScript-Werkzeug für dotenv count in Umgebungsdateien: Es liest die Eingabe, meldet seine Funde und beendet sich mit einem klaren Statuscode.

janok: kompaktes env-Hilfsprogramm für dotenv count (TypeScript)


## Links

- [Releases](https://github.com/fehoz/behif/releases) und [Wiki](https://github.com/fehoz/behif/wiki)

## Verwendung

```sh
npx janok input.env
```

Oder aus dem Code heraus:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Der Exit-Status ist 0, wenn jede Variable besteht, 1, wenn etwas Aufmerksamkeit braucht, und 2 bei fehlerhafter Eingabe.

## Warum

Die meisten Projekte stoßen nur an den Rändern auf dieses Problem, und deshalb macht man es leicht falsch: Variablenersetzung wie ${VAR} hängt vom jeweiligen Loader ab, und für .env-Dateien gibt es keinen einheitlichen Standard zum Quoten oder Escapen.

## Installieren

```sh
npm install github:fehoz/behif
```

Keine Laufzeitabhängigkeiten. Getestet mit Node 20+.

## Abgedeckte Randfälle

- Geheimnisse landen in .env-Dateien, die dann eingecheckt werden.
- Mehrzeilige Werte brauchen Anführungszeichen und werden oft falsch behandelt.
- Export-Präfixe werden von manchen Loadern akzeptiert und von anderen nicht.

## Optionen

| Schalter | Was er bewirkt |
|---|---|
| `--stdin` | von der Standardeingabe statt aus einer Datei lesen |
| `--max N` | nach N Variablen aufhören |
| `--report json` | Funde als je ein JSON-Objekt pro Zeile ausgeben |

## Einschränkungen

Gebietsspezifische Formate werden erkannt, aber nicht umgewandelt.

## FAQ

**Ist die Ausgabe stabil?**
Ja. Die Funde werden sortiert, sodass zwei Läufe über dieselbe Eingabe identische Ausgaben erzeugen.

**Werden meine Umgebungsdateien geändert?**
Nur mit `--fix`, und dann wird eine neue Datei geschrieben; die Eingabe wird nie direkt verändert.


## Mitwirken

Kleine Pull Requests mit einem Testfall sind willkommen.

## Hintergrund

Variablenersetzung wie ${VAR} hängt vom jeweiligen Loader ab. Für .env-Dateien gibt es keinen einheitlichen Standard zum Quoten oder Escapen. Geheimnisse landen in .env-Dateien, die dann eingecheckt werden. Mehrzeilige Werte brauchen Anführungszeichen und werden oft falsch behandelt. Export-Präfixe werden von manchen Loadern akzeptiert und von anderen nicht. Doppelte Schlüssel überschreiben frühere stillschweigend.

## Beispielbericht

```
janok: variable 1: warn - variable expansion like ${VAR} is loader-specific
janok: variable 2: ok - .env files have no single standard for quoting or escaping
janok: variable 3: warn - secrets end up in .env files that get committed
janok: variable 4: warn - multi-line values need quotes and are often mishandled
janok: variable 5: fix - export prefixes are accepted by some loaders and not others
janok: variable 6: fix - duplicate keys silently override earlier ones
janok: variable 7: fix - variable expansion like ${VAR} is loader-specific
janok: variable 8: warn - .env files have no single standard for quoting or escaping
janok: variable 9: warn - secrets end up in .env files that get committed
```

## Testen

Die Testsuite schickt jeden der obigen Randfälle durch den Einstiegspunkt index.ts und vergleicht den Bericht Byte für Byte mit einer gespeicherten Erwartung. Fügen Sie für jeden behobenen Fehler eine Fixture und einen erwarteten Bericht hinzu.

## Entwurfsentscheidungen

Fehler gehen nach stderr und Funde nach stdout. Die Voreinstellungen sind streng; Schalter lockern sie. Der Parser rät nie stillschweigend, er meldet Mehrdeutigkeiten.

## Änderungsprotokoll

- 0.1.0: erste Veröffentlichung.
