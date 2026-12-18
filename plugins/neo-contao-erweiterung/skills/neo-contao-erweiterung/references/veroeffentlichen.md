# Veröffentlichen

Eine Erweiterung lebt in zwei Repositories (Vorgabe des Inhabers vom
12.11.2026):

| Repository | Zweck | Inhalt |
| --- | --- | --- |
| `NEO-Contao-<Name>` (privat) | Entwicklung | alles, was beim Bauen gebraucht wird: `CLAUDE.md`, Entwürfe (`plan/`), Prüfstand (`dev/`), Werkzeuge (`tools/`) |
| `contao-<name>-bundle` (öffentlich) | Auslieferung, Quelle für Packagist | das Paket, dazu Doku und Tests, die beim Kunden nicht ankommen; je Fassung ein Commit `Release <Fassung>` mit Tag `v<Fassung>` |

Gearbeitet wird nur im Entwicklungs-Repository. Das öffentliche wird nie von
Hand geändert, sondern nur mit `release-bundle.py` befüllt.

## Was ins Paket gehört

Was nicht ausgeliefert wird, steht in der `.gitattributes` des
Entwicklungs-Repositorys mit `export-ignore`, zum Beispiel:

```
/CLAUDE.md export-ignore
/.claude export-ignore
/dev export-ignore
/plan export-ignore
/tools export-ignore
/.gitattributes export-ignore
```

`docs/` und die Tests stehen dort **nicht**: Beide kommen ins öffentliche
Repository und bleiben aus dem installierten Paket heraus (Abschnitte
„Dokumentation im öffentlichen Repository“ und „Tests im öffentlichen
Repository“).

Im öffentlichen Repository steht nichts, das auf das Werkzeug zeigt, mit dem
gebaut wurde: keine Notizen für Agenten, keine Sitzungslinks, keine
Mitautor-Zeilen, keine Entwicklungsgeschichte. Die Release-Commits tragen den
Hersteller als Autor (`NEO Digital <noreply@neo-digital.at>`), keinen
Personennamen und keinen Vermerk eines Werkzeugs.

## `composer.json`

- `name` wie in `aufbau.md` (`neo-digital/contao-<name>-bundle`). Den Namen
  legt `composer.json` fest, nicht das Konto bei Packagist. Den vorderen Teil
  (`neo-digital`) bekommt das Konto, das als Erstes ein Paket damit einreicht.
- **Keine `version`.** Packagist liest die Fassung aus dem Tag. Die ZIP für
  den Contao Manager bekommt sie vom Werkzeug.
- `contao/manager-plugin` unter `require-dev` (`^2.0`), dazu `"conflict":
  {"contao/manager-plugin": "<2.0 || >=3.0"}` (Contao-Doku, Manager Plugin).
- `homepage`, `support.source` und `support.issues` zeigen auf das
  öffentliche Repository, `support.docs` auf dessen Dokumentation
  (`<Repository>/tree/main/docs`). Packagist zeigt die Adresse als Link
  „Documentation“; eine Hilfe in der Oberfläche liest sie von dort.
- Zugesagt wird nur, was getestet ist: keine Contao-Hauptfassung im
  `require`, die es noch nicht gibt.

## `CHANGELOG.md`

Je Fassung ein Abschnitt `## [1.0.0] - JJJJ-MM-TT`. Vor dem Veröffentlichen
ist der Abschnitt „Unreleased“ leer oder fehlt. Die erste öffentliche Fassung
fasst zusammen, was die Erweiterung kann; die Zwischenstände der Entwicklung
gehören nicht hinein.

## Fassungen

Semantische Versionierung: `1.0.0` ist die erste öffentliche Fassung.
Fehlerkorrektur hebt die letzte Stelle, neue Funktionen ohne Bruch die
mittlere, ein Bruch (umbenannte Schalter, entfernte Felder) die erste.

## Ablauf

1. Im Entwicklungs-Repository: Abnahme nach `pruefliste.md`, `CHANGELOG.md`
   mit Datum, Merge nach `main`. **Der Prüflauf auf GitHub ist auf allen
   PHP-Fassungen der Matrix grün**, nicht nur die Tests auf dem eigenen
   Rechner: Jede PHP-Fassung bekommt eine andere Contao-Fassung (8.2 → 5.x,
   8.4 → 6.0), und erst dort zeigt sich, ob eine Abhängigkeit oder ein Test
   nur mit einer Fassung geht (Befund 13.11.2026: Frontend Editor auf Contao
   5.3 nicht installierbar, SuperAgent-Tests unter Contao 6 gescheitert).
   Hat Basic noch keinen Tag, läuft die Prüfung einmal auf dem Arbeitszweig
   mit `composer config minimum-stability dev && composer config
   prefer-stable true` im Basic-Schritt; der Commit wird danach im selben
   Zweig zurückgenommen.
2. Öffentliches Repository lokal klonen, dann:

   ```
   python3 plugins/neo-contao-erweiterung/scripts/release-bundle.py \
     ../NEO-Contao-<Name> --version 1.0.0 --ref origin/main \
     --repo-url https://github.com/<organisation>/contao-<name>-bundle \
     --out ../dist --target ../contao-<name>-bundle \
     --author "NEO Digital <noreply@neo-digital.at>" \
     --forbid "<Vorname>" --forbid "<Nachname>" …
   ```

   Das Werkzeug exportiert den Stand (`git archive`, also ohne nicht
   eingecheckte Änderungen und ohne `export-ignore`), prüft Hinweise,
   `composer.json`, `CHANGELOG.md` und `bundle-check.py`, dazu zwei Dinge,
   die erst im öffentlichen Repository auffallen (Befund 13.11.2026):
   - **Prüfdateien ohne Secrets.** Ein Workflow unter `.github/workflows/`,
     der ein Secret braucht (außer dem eingebauten `GITHUB_TOKEN`),
     scheitert dort am Release-Commit. Basic kommt in den Tests aus dem
     öffentlichen Repository `contao-basic-bundle` bzw. von Packagist, nie
     aus dem Entwicklungs-Repository.
   - **Kopf der Doku in der Sprache der Seite.** Eine englische Seite hat
     `title`, `summary`, `audience`, `language`, `updated`, keine deutschen
     Feldnamen (Skill `neo-doku`, `agentenlesbarkeit.md`).

   Dann schreibt es die ZIP und legt im öffentlichen Klon Commit und Tag an.
   Es lädt nichts hoch. Bei einem Befund entsteht nichts.
3. Hochladen erst nach Freigabe des Inhabers: `git push origin HEAD` und
   `git push origin v<Fassung>` im öffentlichen Klon.
4. Packagist: Der Inhaber reicht das öffentliche Repository einmal ein
   (packagist.org, „Submit“). Ist sein Konto mit GitHub verbunden, kommt
   jede neue Fassung mit ihrem Tag von selbst.

## ZIP für den Contao Manager

Die ZIP enthält nur das Paket, mit `composer.json` im obersten Ordner und
der Fassung darin. Abhängigkeiten, auch Basic, lädt der Contao Manager bei
der Installation von Packagist nach. Darum wird Basic zuerst veröffentlicht.
Vorschläge (`suggest`) wie ein Sprachwechsler kommen nie in die ZIP.

## Im Contao Manager sichtbar

Der Contao Manager findet ein Paket von selbst, sobald es auf Packagist mit
einem Tag liegt, vom Typ `contao-bundle` ist und ein Manager-Plugin nennt.
Titel, Beschreibung je Sprache und Logo kommen über einen Pull Request an
`contao/package-metadata` (`meta/neo-digital/<paket>/<sprache>.yml`,
`logo.svg`).

**Basic steht nicht im Contao Manager** (Projektinhaber 15.11.2026): Es hat
`"type": "library"`, nicht `contao-bundle`. Die Paketliste von Contao nimmt
nur Pakete vom Typ `contao-bundle` auf; Basic kommt als Abhängigkeit der
anderen Erweiterungen mit. Contao lädt es trotzdem, weil das Manager-Plugin
über `extra.contao-manager-plugin` gefunden wird, nicht über den Typ. Basic
bekommt darum keinen Eintrag in `contao/package-metadata` und kein Logo.
Geprüft mit `bundle-check.py … --dependency`.

Die Einträge liegen in der Erweiterung unter `tools/contao-manager/`
(`de.yml`, `en.yml`, `icon.svg`, `logo.svg`), also nicht im Paket. Titel
englisch mit „NEO“ davor. Das Logo erzeugt `module-logo.py` aus dem Icon,
für alle Erweiterungen gleich aufgebaut: `logo.md`.

Der Pull Request an `contao/package-metadata` kommt erst, wenn das Paket
auf Packagist liegt. Dessen Prüfung liest die Texte mit `aspell`; Namen
(NEO, Produktnamen) und richtige deutsche Zusammensetzungen, die das
Wörterbuch nicht kennt, kommen im selben Pull Request in
`linter/allowlists/default.txt` bzw. `linter/allowlists/de.txt`.

## Dokumentation im öffentlichen Repository, nicht beim Kunden

Die Dokumentation liegt im öffentlichen Repository, nicht im installierten
Paket (Projektinhaber 17.12.2026: „bei Contao-Erweiterung docs nicht drin“).
Ihre Bildschirmfotos machten das Paket groß (Frontend Editor: 23 MB statt
2,5 MB), und auf der Website liest sie niemand im Ordner `vendor/`.

- `release-bundle.py` trägt `/docs export-ignore` in die `.gitattributes`
  des Pakets ein: Das Archiv, das Composer beim Kunden lädt, enthält `docs/`
  nicht, die ZIP für den Contao Manager auch nicht. Im öffentlichen
  Repository bleibt `docs/` stehen; GitHub zeigt sie dort an.
- Im Entwicklungs-Repository steht `docs/` deshalb **nicht** auf
  `export-ignore`, sonst fehlt sie im Export und `bundle-check.py` meldet
  sie als fehlend. Wird eine Erweiterung direkt im öffentlichen Repository
  entwickelt, steht die Zeile dort von Hand.
- Das README sagt in beiden Teilen, dass die Dokumentation im Repository
  steht und nicht im installierten Paket, und verlinkt sie (`doku.md`).
- Hat die Erweiterung eine Hilfe in der Oberfläche (Hilfe-Symbol,
  Kurzanleitung), verlinkt sie die Seite der Dokumentation zur gerade
  offenen Ansicht, in der Sprache der Oberfläche (Deutsch, sonst
  Englisch), in einem neuen Tab. Die Adresse kommt aus `support.docs` in
  `composer.json`, nicht als zweite Angabe im Code.

## Tests im öffentlichen Repository, nicht beim Kunden

PHPUnit und die Tests braucht nur die Entwicklung. Das öffentliche Repository behält
`tests/`, `phpunit.xml.dist` und `.github/` (dort läuft die CI). `release-bundle.py` trägt
dafür `export-ignore` in die `.gitattributes` des Pakets ein: Das Archiv, das Composer beim
Kunden aus dem öffentlichen Repository lädt, enthält sie nicht, die ZIP für den Contao
Manager auch nicht. PHPUnit steht in `require-dev` und wird beim Kunden nie installiert.
Im Entwicklungs-Repository stehen die Tests deshalb nicht auf `export-ignore`.
