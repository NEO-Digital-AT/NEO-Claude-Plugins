# NEO-Claude-Plugins

Projektübergreifende Arbeitsregeln der NEO Digital als
Claude-Code-Plugin-Marketplace. Ziel: in jedem Projekt derselbe
Qualitätsstandard — unabhängig von Sprache und Technik.

## Inhalt

| Plugin | Zweck | Wirkung |
| --- | --- | --- |
| `neo-grundregeln` | Arbeitsprozess, Entscheidungshoheit, Belegpflicht, Selbstkontrolle, Debugging, Tests, Oberflächendurchlauf, Git, Projektstart | Kernregeln laufen über einen SessionStart-Hook in JEDE Sitzung, der zugleich die Plugins auf dem Stand des Marktplatzes hält; Skill mit zwölf Referenzdateien, vier Werkzeugen; Befehle `/neo-grundregeln:neo-selbstkontrolle` und `/neo-grundregeln:neo-projektstart` |
| `neo-code` | Codeaufbau nach den Vorgaben von .NET 10, Vue 3 und Flutter; Schichten, Benennung, Werkzeuge, Querschnitt, **Lesbarkeit vor Abstraktion**, **Sprache im System: englisch** | Skill mit sieben Referenzdateien, lädt beim Anlegen von Dateien, Klassen, Modulen |
| `neo-dotnet` | ASP.NET Core: **strenger, zentraler Bau** (Warnungen als Fehler, zentrale Paketverwaltung, Sperrdatei, **Architekturtest** für die Schichtgrenze), dünne Endpunkte, Options-Muster mit Startprüfung, EF Core ohne N+1, Mandantentrennung im Datenzugriff, Migrationen gegen eine Bestandskopie, async durchgehend, **Zeitbudget je Endpunkt und Lasttest**, **deny-by-default über die Rückfallregel**, Ratenbegrenzung, Grenzen für Rumpf und Uploads, Zeit über `TimeProvider` | Skill mit fünf Referenzdateien (Bau, Leistung, Härtung, EF Core, Abnahmeliste), lädt bei Backend-Arbeit |
| `neo-php` | PHP und Laravel: API nachschlagen statt erinnern (Laravel Boost), strict_types und volle Typisierung, Enums, Laravel wie gemeint verwendet, kein N+1, Migrationen ohne Datenverlust, statische Analyse als Blocker | Skill mit drei Referenzdateien, lädt bei PHP-Arbeit |
| `neo-vue` | Vue 3, Nuxt, Nuxt UI, Vuetify, Pinia: llms.txt vor dem Schreiben lesen, script setup mit TypeScript, Reaktivität ohne Überraschung, Server-Browser-Grenze in Nuxt, genau eine UI-Bibliothek hinter den Wrappern | Skill mit drei Referenzdateien, lädt bei Vue- und Nuxt-Arbeit |
| `neo-angular` | Angular, Angular Material, Material Design 3: standalone und inject(), Signals gegen RxJS, OnPush, typisierte reaktive Formulare, Theme aus Tokens statt `::ng-deep`, MD3 als System | Skill mit zwei Referenzdateien, lädt bei Angular-Arbeit |
| `neo-mobil` | Flutter und Material 3: kleine Widgets, Ressourcen freigeben, eine Zustandsverwaltung, Größen auf Telefon und Tablet bei jeder Systemschrift, keine Geheimnisse im Paket, Flutter oder nativ als Entscheidung des Inhabers; lokale Daten mit Schemaversion, Migrationstest und unveränderlichen Aufzeichnungen; Betriebsgeräte: Vollbild/Kiosk, Scanner als Tastatur, Drucker und Lade, Offline als Normalfall | Skill mit vier Referenzdateien (Material 3 in Flutter, lokale Daten und Migrationen, Geräte und Peripherie, Abnahmeliste), lädt bei App-Arbeit |
| `neo-design` | Gestaltung und Bedienung in zwei Betriebsarten (Anwendung/Portal, Webseite): Entwurf vor Bau, Bauen nach Claude Design, Abgleich mit dem Designsystem, Eingabeführung, Farbe und Layout, Zustände, Barrierefreiheit, responsive Anwendungen von 320 px bis 4K, Text im Layout, Übersetzungen, Messwerte, Prüfstand | Skill mit fünfzehn Referenzdateien, elf Werkzeugen, Befehle `/neo-design:neo-designumsetzung`, `/neo-design:neo-designabgleich`, `/neo-design:neo-responsivpruefung` und `/neo-design:neo-oberflaechenpruefung` |
| `neo-komponenten` | Komponenten-Grundsatz (Neo*, LeoFlex*), Benennung, Pflichtkatalog, Komponentenvertrag, Größenskala, Wächter-Test, Bestandsbibliotheken | Skill mit fünf Referenzdateien, lädt bei Oberflächenarbeit |
| `neo-api` | Swagger und OpenAPI als Pflicht, Dokumentschnitt, Versionierung, Fehlerhülle, Autorisierung, Betrieb, sechs Pflichttestfälle je Endpunkt | Skill mit drei Referenzdateien, lädt bei Endpoint-, Vertrags- und Betriebsarbeit |
| `neo-cors` | Herkunftsgrenzen im Browser: die Freigabe **vor** dem Bauen geklärt, Wirkungsrichtung je Fehlerbild, Rangfolge (gleiche Herkunft schlägt jede Freigabe), verbotene Abkürzungen, Serverseite mit Vorabfrage und `Vary`, Prüfstand und Entwicklung | Skill mit vier Referenzdateien, zwei Werkzeugen, Befehl `/neo-cors:neo-corspruefung` |
| `neo-doku` | Doku-Struktur, Zielgruppen, Bedienungsdoku mit markierten Screenshots, Entscheidungsakten, Sprache, Vorlagen, Agentenlesbarkeit | Skill mit sieben Referenzdateien und der Markierungsebene für Screenshots |
| `neo-technologiewahl` | Systementscheidungen: erst die sechs Fragen stellen, deren Antworten nicht im Repository stehen (Zielplattformen in 24 Monaten, Verbindlichkeit des Designsystems, Hardware, Lebensdauer, wer wartet es, was ist entschieden), dann Kriterien in fester Reihenfolge, Belege mit Fundstelle und Datum, **gezählte** Wechselkosten, der günstigste Schnitt vor der teuersten Strecke, und ein **Nachbau statt einer Debatte** | Skill mit drei Referenzdateien, Befehl `/neo-technologiewahl:neo-technologiewahl`, lädt bei jeder Technologie- oder Rahmenwerksfrage |
| `neo-recht` | Impressum, Datenschutz, Barrierefreiheitserklärung, Consent, CRA-Dokumentenpaket | Skill mit fünf Referenzdateien, lädt bei Pflichtseiten- und Consent-Arbeit |
| `neo-ki` | KI im Produkt: EU-KI-Verordnung, Offenlegung, Kennzeichnung, Datenweitergabe, Prüfung der Ausgaben | Skill mit zwei Referenzdateien, lädt bei jeder KI-Funktion |
| `neo-assistent` | Bau von KI-Assistenten: Modell, Werkzeuge und Skills — sonst nichts; kein Router, kein Prüfagent, keine Absicherung um das Modell; Zugriff nach Art des Assistenten, Mandantentrennung, Nachweis durch das Modell nach dem Skill, Grenze im eigenen Werkzeug; Katalog zuerst, Skills und Werkzeuge auf Abruf; je Fachbereich ein kleiner Skill; Kunde entscheidet je Werkzeug, Administrator sperrt; nie still abschalten, Kontext komprimieren; Modellzugang über Requesty; Abnahme ohne Prüfskripte | Skill mit acht Referenzdateien, lädt bei jeder Arbeit an einem Assistenten |
| `neo-deployment` | Zweigmodell dev/main, Schutzregeln, Pflichtprüfungen, Ausrollung | Skill mit GitHub-Einstellungen und Workflow-Gerüsten |
| `neo-betrieb` | Sicherung und Wiederherstellung, Notfall, E-Mail-Zustellbarkeit, Umzug und Weiterleitungen | Skill mit vier Referenzdateien, lädt bei Betriebs- und Umzugsarbeit |
| `neo-contao` | Contao-Websites: alles in Contao verwaltbar, Bordmittel, Erweiterungsbau als eigenes Bundle, Themes mit `.cto`-Export, Migrationen ohne Schaden, Betrieb, Ladezeit nach dem Referenzaufbau `ergotherapie-schumann.at` | Skill mit neun Referenzdateien, lädt bei Contao-Arbeit |
| `neo-contao-erweiterung` | Eigene Contao-Erweiterungen zum Weitergeben und Verkaufen: **vollständig neutral** (keine Personen-, Firmen-, Kunden- oder Ortsnamen, kein Hausdesign — nur der Erweiterungsname trägt die Marke), Aufbau nach den bestehenden Erweiterungen, Einstellungen und Schlüssel im Backend, **elf Sprachen**, **Dokumentation im öffentlichen Repository, nicht im installierten Paket** (kurzes README erst Englisch, dann Deutsch; `docs/en` und `docs/de` mit Installation, Einrichtung, Rechten, Bedienungsanleitung, Fehlersuche), **Veröffentlichung** aus dem privaten Entwicklungs-Repository in das öffentliche `contao-<name>-bundle` | Skill mit sieben Referenzdateien und den Werkzeugen `bundle-check.py` (Abnahme), `release-bundle.py` (Veröffentlichung ins öffentliche Repository, ZIP für den Contao Manager) und `module-logo.py` (einheitliches Logo für den Contao Manager), lädt bei jeder Arbeit an einer eigenen Erweiterung |
| `neo-sicherheit` | Zehn harte Verbote, Autorisierung und Mandantentrennung, Secrets und Protokolle, hochsensible Daten, Härtung, Lieferkette, Release-Evidenz, Paritätsbetrieb | Skill mit sechs Referenzdateien, lädt bei Sicherheits-, API-, Release-Arbeit |

Google Ads liegt **nicht** hier, sondern in einem eigenen Marktplatz:
[NEO-Claude-GoogleAds-Plugin](https://github.com/NEO-Digital-AT/NEO-Claude-GoogleAds-Plugin).
Die Plugins hier beschreiben Arbeitsregeln; jenes führt Änderungen an
Werbekonten aus, und das ist eine andere Entscheidung beim Installieren.

## Was wo geregelt ist

- **Bevor eine Oberfläche entsteht:** `neo-design` — mehrere Vorschläge,
  Skizze, Änderungsrunden, Freigabe. Erst dann bauen.
- **Beim Bauen der Oberfläche:** `neo-komponenten` — jede Ansicht ruft
  nur `Neo*`- bzw. `LeoFlex*`-Komponenten auf und kennt das
  Designframework nicht.
- **Bevor ein Feld ein Textfeld wird:** `neo-design`,
  `references/eingaben.md` — was nicht eingegeben werden kann, kann nicht
  falsch sein.
- **Wenn ein Entwurf aus Claude Design vorliegt:**
  `/neo-design:neo-designumsetzung` — der Entwurf gibt vor, der Agent
  setzt um und gestaltet nicht. Keine eigene Gestaltungsentscheidung,
  jede Abweichung ist eine Rückfrage mit zwei Bildern nebeneinander.
  Gebaut wird nach Inventar, Element für Element, nach jedem Element
  gemessen. Welche Felder ein Formular hat und welche Werte in einer
  Auswahl stehen, bestimmt dagegen die Fachlichkeit.
- **Wenn eine bestehende Ansicht zu prüfen ist:**
  `/neo-design:neo-designabgleich` — fertig heißt gemessen, nicht
  behauptet. Verglichen wird das Aussehen und das Verhalten, nicht der
  Inhalt: null Abweichungen im Layoutabgleich, null erfundene Werte im
  Stilabgleich.
- **Bevor eine Abstraktion entsteht:** `neo-code`,
  `references/lesbarkeit.md` — der häufigste Fehler in maschinell
  geschriebenem Code ist Überbau. Eine Funktion ab der dritten
  Wiederholung, kein Interface für eine Umsetzung, und von der
  Fehlermeldung in drei Sprüngen zur Ursache.
- **Sobald etwas benannt wird:** `neo-code`, `references/sprache.md` —
  das System spricht englisch, der Mensch deutsch. Eine englische
  Fehlermeldung ist besser als eine deutsche, die es nur auf Deutsch gibt.
- **Sobald es mehr als eine Sprache gibt:** `neo-design`,
  `references/uebersetzungen.md` — jeder Text in jeder Sprache, gemessen
  mit `translations.py`. Ein Schlüssel mitten in der Oberfläche ist der
  sichtbarste Mangel, den ein Produkt haben kann.
- **Bevor Code gegen eine Bibliothek entsteht:** ihre `llms.txt` lesen,
  nicht die Signatur erinnern — Nuxt, Nuxt UI, Vue, Vuetify, Angular und
  Flutter liefern eine; Laravel liefert stattdessen Laravel Boost. Die
  Liste mit Prüfdatum steht in `neo-grundregeln`,
  `references/belegpflicht.md`.
- **Bevor für Contao etwas gebaut wird:** `neo-contao` — die Rangfolge
  Bordmittel → fremde Erweiterung → bestehende NEO-Erweiterung →
  bestehende ergänzen → neu, jede Stufe belegt. Zwei Erweiterungen für
  dieselbe Aufgabe sind ein Regelverstoß.
- **Bevor eine Oberfläche als fertig gilt:**
  `/neo-design:neo-responsivpruefung` — acht Breiten, null Befunde. Kein
  waagrechtes Scrollen, nichts ragt hinaus, Tabellen füllen, keine Löcher
  beim Umbrechen, Bedienziele groß genug. Gilt für Anwendungen wie für
  Webseiten.
- **Und weil der Überlauf nur die Hälfte ist:** derselbe Befehl misst mit
  `text-fit.js`, was **innen** nicht passt — abgeschnittener Text,
  Spalten mit zwei Zeichen je Zeile, Umbrüche mitten im Wort. Nichts
  davon erzeugt einen Scrollbalken; alles davon sieht falsch aus.
- **Bevor etwas von einer fremden Adresse geladen wird:** `neo-cors` —
  Bild, Video, Schrift, Textur, Modul, API-Aufruf. Die Freigabe wird
  geklärt, **bevor** gebaut wird. Sonst kommt der Fehler spät und sieht
  nach etwas anderem aus: Das Bild ist sichtbar und `toDataURL` wirft,
  die Schrift fällt stumm auf die Ersatzschrift zurück, der Aufruf geht
  mit curl und im Browser nicht, `GET` geht und `POST` mit JSON nicht.
  Gemessen mit `cors-check.py` gegen die laufende Quelle und
  `cors-scan.py` im Quelltext — nicht vermutet.
- **Wenn ein Knopf an zwei Stellen vorkommt:** `neo-grundregeln`,
  `references/durchlauf.md` — er wird an **beiden** geprüft. Ein Element,
  das auf Seite A getestet ist und auf Seite B nicht, bricht auf Seite B.
- **Bevor ein KI-Assistent entsteht, wächst oder repariert wird:**
  `neo-assistent` — Modell, Werkzeuge und Skills, sonst nichts. Fachliche
  Regeln stehen in den Skills des Assistenten, Grenzen im Werkzeug. Kein
  Router, kein Prüfagent, keine Absicherung um das Modell — auch nicht,
  „damit es nicht wieder passiert".
- **Bevor ein Assistent abgenommen wird:** `neo-assistent`,
  `references/abnahme.md` — Tests der Werkzeuggrenzen und ein Lauf im
  Staging, getrennt berichtet; keine Prüfskripte um das Modell. Ein grüner
  Test beweist die Anwendung, nicht das Modell.
- **Bevor eine Farbe gesetzt wird:** Kontrast rechnen, nicht schätzen:

  ```
  python3 plugins/neo-design/scripts/contrast.py "#5A6273" "#FFFFFF"
  python3 plugins/neo-design/scripts/contrast.py --pairs design/contrast-pairs.json
  ```

- **Beim Dokumentieren:** `neo-doku` — feste Struktur
  `docs/[frontend|backend]/<sprache>/…`, `README.md` als
  Inhaltsverzeichnis je Ordner, Screenshots mit Markierungen im
  Repository.
- **Beim Zweig- und Ausrollen:** `neo-deployment` — nie direkt auf `dev`
  oder `main`, `main` nimmt nur `dev`, nur Grünes wird ausgerollt.
- **Bevor eine Datei, Klasse oder Komponente entsteht:** `neo-code` —
  es gilt, was der Stack offiziell vorgibt, damit ein fremder Entwickler
  sich sofort zurechtfindet.
- **Bevor ein Endpoint entsteht:** `neo-api` — OpenAPI ist Pflicht, eine
  Fehlerhülle für alles, Autorisierung deny-by-default.
- **Bei Contao:** `neo-contao` — die Seite muss wirken, als wäre sie rein
  in Contao entstanden; Styles ausnahmslos SCSS, im Layout gewählt;
  Ladezeit nach dem Referenzaufbau `ergotherapie-schumann.at`
  (`references/ladezeit.md`).
- **Vor jeder Fertigmeldung einer Webseite:** `neo-recht` — Impressum,
  Datenschutz, Barrierefreiheitserklärung, und im Netzwerkmitschnitt
  kein fremder Host vor der Einwilligung.
- **Bevor ein Repo entsteht:** `/neo-grundregeln:neo-projektstart` — was
  am ersten Tag fehlt, fehlt in zwei Jahren immer noch.
- **Bei jeder KI-Funktion:** `neo-ki` — der Assistent gibt sich zu
  erkennen, seit 02.08.2026 verbindlich.
- **Vor dem Livegang:** `neo-betrieb` — eine Sicherung gilt erst, wenn
  eine Wiederherstellung protokolliert ist.
- **Vor jeder Neuauflage einer Website:** `neo-betrieb`,
  `references/relaunch.md` — alte Adressen erheben, bevor umgebaut wird.
- **Vor der Abnahme:** mobil messen. Best Practices und SEO 100,
  agentisches Browsen 3/3, Leistung und Barrierefreiheit mindestens 95.

## Installation

### Global — gilt in jedem Projekt

Der übliche Fall. Zwei Befehle im Terminal, gleich in welchem
Verzeichnis:

```
claude plugin marketplace add NEO-Digital-AT/NEO-Claude-Plugins
claude plugin install neo-grundregeln@neo-claude-plugins
```

Ohne `--scope` schreiben beide in die **Benutzerkonfiguration**, und das
ist die globale. Für jedes weitere Plugin denselben `install`-Befehl mit
anderem Namen.

Schneller geht es, die Datei direkt zu schreiben —
`%USERPROFILE%\.claude\settings.json` unter Windows,
`~/.claude/settings.json` unter macOS und Linux:

```json
{
  "extraKnownMarketplaces": {
    "neo-claude-plugins": {
      "source": { "source": "github", "repo": "NEO-Digital-AT/NEO-Claude-Plugins" }
    }
  },
  "enabledPlugins": {
    "neo-grundregeln@neo-claude-plugins": true,
    "neo-technologiewahl@neo-claude-plugins": true,
    "neo-code@neo-claude-plugins": true,
    "neo-dotnet@neo-claude-plugins": true,
    "neo-php@neo-claude-plugins": true,
    "neo-vue@neo-claude-plugins": true,
    "neo-angular@neo-claude-plugins": true,
    "neo-mobil@neo-claude-plugins": true,
    "neo-design@neo-claude-plugins": true,
    "neo-komponenten@neo-claude-plugins": true,
    "neo-api@neo-claude-plugins": true,
    "neo-cors@neo-claude-plugins": true,
    "neo-doku@neo-claude-plugins": true,
    "neo-recht@neo-claude-plugins": true,
    "neo-ki@neo-claude-plugins": true,
    "neo-assistent@neo-claude-plugins": true,
    "neo-deployment@neo-claude-plugins": true,
    "neo-betrieb@neo-claude-plugins": true,
    "neo-contao@neo-claude-plugins": true,
    "neo-sicherheit@neo-claude-plugins": true
  }
}
```

Danach Claude Code neu starten. Beim ersten Start wird der Marktplatz von
GitHub geklont; das Repo darf privat sein, der Klon nutzt die vorhandene
GitHub-Anmeldung.

Statt der GitHub-Quelle geht auch ein lokaler Klon
(`claude plugin marketplace add C:\Entwicklung\neo-digital-at\NEO-Claude-Plugins`).
Das bindet die Plugins allerdings an diesen einen Rechner und an diesen
Pfad.

### Je Projekt — wenn das Team es über das Repo bekommen soll

Derselbe Inhalt, aber in `<Projekt>/.claude/settings.json` statt in der
Benutzerkonfiguration. Wird mitcommittet und gilt **nur in diesem
Projekt**. Wer es hier einträgt und sich wundert, warum die Regeln
anderswo fehlen, hat genau diesen Unterschied erwischt.

Beides gleichzeitig einzutragen ist nicht falsch, aber unnötig.

### Aktualisieren

**Automatisch.** `neo-grundregeln` bringt einen SessionStart-Hook mit, der
den Marktplatz auffrischt und für jedes veraltete Plugin
`claude plugin update` ausführt. Er meldet sich nur, wenn es etwas zu
melden gab:

```
NEO rules updated - active from the next session
    neo-grundregeln  2.4.0 -> 2.5.0
    neo-design       1.8.0 -> 1.9.0
```

**Es wirkt ab der nächsten Sitzung, nicht in der laufenden.** Der Hook
steckt im Plugin — damit er läuft, ist das Plugin schon geladen.
`claude plugin update` sagt dasselbe: „restart required to apply".

Er benutzt ausschließlich die Befehle, die Claude selbst anbietet, und
fasst dessen Buchführung nie direkt an: Eine von Hand gesetzte
Fassungsnummer ohne die zugehörigen Dateien führt dazu, dass das Plugin
stillschweigend gar nicht mehr lädt.

Der Hook braucht **Python 3** auf dem Rechner. Fehlt es, tut er nichts und
sagt nichts; dann bleiben die Wege von Hand. Er ruft höchstens alle zehn
Minuten das Netz (`NEO_RULES_INTERVAL` in Minuten, `0` schaltet die
Drosselung ab) und lässt sich mit `NEO_RULES_UPDATE=off` ganz abschalten.
Fremde Plugins aus anderen Marktplätzen rührt er nicht an.

Wer nur wissen will, ob etwas offen ist, ohne dass sich etwas ändert:

```
python3 <plugin>/scripts/rules-update.py --check
```

**Von Hand, Weg A** — kürzer als neunzehn Befehle:

```
claude plugin marketplace update
del "%USERPROFILE%\.claude\plugins\installed_plugins.json"
```

Danach neu starten; die nächste Sitzung installiert alles auf dem frischen
Stand. Verloren geht dabei nichts — in der Datei steht nur, welche Fassung
angeheftet ist. Was installiert sein soll, steht in `settings.json`.

**Von Hand, Weg B** — je Plugin ein Befehl. `claude plugin update` kennt
kein `--all`, also eine Schleife (Git Bash):

```bash
for p in neo-grundregeln neo-technologiewahl neo-code neo-doku neo-design \
         neo-komponenten \
         neo-api neo-cors neo-dotnet neo-php neo-vue neo-angular neo-mobil neo-contao \
         neo-assistent neo-ki neo-recht neo-sicherheit neo-deployment neo-betrieb; do
  claude plugin update $p@neo-claude-plugins -y
done
```

Das dauert rund 17 Sekunden. Ein Plugin, das schon aktuell ist, meldet das
und tut nichts — es schadet also nicht, immer alle durchlaufen zu lassen.

**Beim allerersten Mal braucht es zwei Starts.** Der erste klont den
Marktplatz, der zweite installiert die Plugins. Erst danach greifen die
Regeln. Solange das nicht geschehen ist, meldet `claude plugin list`
„No plugins installed", obwohl in `settings.json` alles richtig steht.

Die **Kernregeln** kommen über den SessionStart-Hook und werden bei jedem
Sitzungsstart frisch gelesen — aber aus der installierten Kopie. Eine neue
Sitzung allein holt nichts von GitHub.

Deshalb hebt jede Regeländerung die Fassung des betroffenen Plugins in
dessen `.claude-plugin/plugin.json`. Ohne neue Nummer sieht weder der Hook
noch `claude plugin update`, dass etwas nachzuziehen ist.

### Global heißt verfügbar, nicht verbindlich

Alle neunzehn global zu aktivieren heißt nur, dass sie **geladen werden
können**. Welche in einem Projekt **gelten**, sagt dessen `CLAUDE.md`,
namentlich und als Vorgabe (Kernregel 4). Ein Contao-Projekt schleppt so
die Flutter-Regeln nicht mit, ohne dass jemand am globalen Schalter
drehen muss.

`neo-recht` und `neo-betrieb` gehören in jede `CLAUDE.md`, sobald etwas
veröffentlicht oder betrieben wird.

## Cloud-Sitzungen (claude.ai/code)

**In einer Cloud-Sitzung fehlen die NEO-Plugins, und die Konfiguration des
Repositorys ändert daran nichts.** Das ist keine Fehlfunktion, sondern so
gebaut — aus zwei voneinander unabhängigen Gründen:

1. **Der Marktplatz wird nicht hinzugefügt.** Die Doku zu Plugins
   (`plugins/loading`, Abschnitt „Plugins shared through a repository",
   geprüft 25.09.2026): *„A cloud session doesn't add the marketplaces a
   repository lists under `extraKnownMarketplaces`, because that requires
   the workspace trust dialog, which a cloud session never shows."*
2. **Ein Plugin, das nur das Projekt einschaltet, wird nie geholt.**
   Dieselbe Seite, Abschnitt „Enabled in project settings but not
   installed": Geholt wird nur, was **Benutzereinstellungen**,
   `settings.local.json`, `--settings` oder Managed Settings auf `true`
   setzen. Ein `enabledPlugins` in der `.claude/settings.json` des
   Repositorys schaltet ein, lädt aber nichts herunter.

Damit greift auch der SessionStart-Hook nicht, und **die Kernregeln sind
in der Sitzung nicht geladen**.

### Die Lösung: ein Setup-Skript der Umgebung

`plugins/neo-grundregeln/scripts/cloud-setup.sh` registriert die
Marktplätze und installiert jedes Plugin im **Benutzerbereich** — also in
genau der Quelle, die geholt und geladen wird. Es läuft **vor** dem Start
von Claude Code, gilt für jede Sitzung dieser Umgebung und für jedes
Repository.

**Eintragen:** Cloud-Umgebung → **Bearbeiten** → **Setup-Skript**, den
Inhalt der Datei hineinkopieren. In **jeder** Umgebung, die benutzt wird —
die Einstellung hängt an der Umgebung, nicht am Repository.

**Es greift erst in neuen Sitzungen.** Die Umgebung wird
zwischengespeichert; die laufende Sitzung bekommt die Plugins nicht
nachträglich.

Das Skript beendet sich **nie mit einem Fehlercode**. Ein fehlgeschlagenes
Setup-Skript nimmt die ganze Sitzung mit, und dafür ist kein Plugin
wichtig genug.

### Was daran gemessen ist, und was nicht

**Gemessen** (in einer Cloud-Maschine, 25.09.2026):

| Prüfung | Ergebnis |
| --- | --- |
| Zustand ohne Setup-Skript | `~/.claude/plugins/` enthält nur `synced/`, keine `settings.json`, keine NEO-Plugins, keine NEO-Skills |
| Skript mit leerem Home | 21 Plugins installiert, 16 s, Rückgabe 0 |
| Wohin es schreibt | `enabledPlugins` **und** `extraKnownMarketplaces` in die Benutzereinstellungen |
| Ohne `claude` im Pfad | Meldung, Rückgabe 0 |
| Defekter Marktplatz-Katalog | übersprungen, Rückgabe 0 |

**Noch zu bestätigen:** Dass eine **neue** Cloud-Sitzung diese Plugins
samt Hooks, Befehlen und Fachagenten lädt und dass der SessionStart-Hook
mit den Kernregeln und `rules-update.py` dort laufen. Nach der Doku ist es
zu erwarten — Plugins laden beim Sitzungsstart aus
`installed_plugins.json` und dem Zwischenspeicher, ohne Netz, und
Plugins im Benutzerbereich tragen keine der Einschränkungen, die für
Projekt-Plugins gelten. **Gemessen ist es nicht**, und das geht erst in
einer frischen Sitzung, nachdem das Skript in der Umgebung eingetragen
ist.

### Der Weg über das claude.ai-Konto hilft hier nicht

Geprüft, weil er einfacher wäre: Plugins, die für das claude.ai-Konto
eingeschaltet sind, kommen ohne Setup-Skript auf jede Maschine. Laut Doku
gilt das aber für **Terminal- und Cowork-Sitzungen**, nicht für
Cloud-Sitzungen; der Tab „Cloud session" in `plugins/install` sagt
ausdrücklich, dass eine Cloud-Sitzung weder die eigenen Plugins noch die
des Repositorys lädt. Auch `claude plugin marketplace add --claudeai` ist
auf Terminal-Sitzungen beschränkt. Das Verzeichnis
`~/.claude/plugins/synced/` gibt es in einer Cloud-Sitzung, es war aber
leer. **Das Setup-Skript bleibt der Weg.**

## Werkzeuge in den Plugins

**Die Regeln sind deutsch, die Werkzeuge sind englisch.** Kommentare,
Bezeichner, Meldungen, Dateinamen und Schalter jedes Skripts sind
englisch — es ist Code, und Code ist bei NEO englisch (Skill `neo-code`,
`references/sprache.md`). Alle laufen ohne Abhängigkeiten und taugen als
Tor in der CI.

| Werkzeug | Wo | Wofür |
| --- | --- | --- |
| `surface-edge.js` | `plugins/neo-design/scripts/` | Prüft, ob eine deckende Fläche, unter der Inhalt durchläuft, bis an beide Fensterränder reicht — angeheftet, fixiert oder markiert. Nennt die Größe des Spalts, das Elternelement, dessen `padding-inline` oder `max-width` ihn verursacht, und was darunter durchläuft. Erkennt die Vollbreite über `border-image` mit `outset`, die kein Layout erzeugt. Am DOM gemessen, also ohne Aufnahme und mit Ursache statt nur mit Symptom. |
| `cloud-setup.sh` | `plugins/neo-grundregeln/scripts/` | Registriert die NEO-Marktplätze und installiert alle Plugins im Benutzerbereich. Für das Setup-Skript einer Cloud-Umgebung, weil eine Cloud-Sitzung keine Plugins aus der Repository-Konfiguration installiert. Liest die Marktplatz-Kataloge, statt Plugin-Namen zu führen, und beendet sich **nie** mit einem Fehlercode. |
| `branch-check.py` | `plugins/neo-grundregeln/scripts/` | Nennt die Zweige, die geöffnet und nie gemergt wurden, ihr Alter und die, die schon gemergt sind und nur noch gelöscht gehören. Ein Auftrag, ein Zweig: Wer neue Zweige auf halbfertigen stapelt, endet bei Cherry-Picks. Ohne Abhängigkeiten außer git. |
| `repo-hygiene.py` | `plugins/neo-grundregeln/scripts/` | Sieht die verfolgten Dateien eines Repositories durch und meldet vier Gruppen: Geheimnisse, Reste (Protokolle, Bau-Ausgaben, Zwischenspeicher, Screenshots aus einer Sitzung), nirgends Erwähntes und liegen gebliebene Planungen. **Löscht nichts** — die letzten beiden Gruppen sind Vorschläge, keine Urteile. Kennt die Ausnahmen: Sperrdateien der Abhängigkeiten, Dokumentation fremder Schnittstellen und Entscheidungsakten bleiben. Ohne Abhängigkeiten außer git. |
| `contrast.py` | `plugins/neo-design/scripts/` | Kontrastverhältnis nach WCAG 2.2 rechnen und prüfen, einzeln oder als Paardatei in der CI. Kennt durchsichtige Farben und rechnet sie über ihren Grund zusammen. Ohne Abhängigkeiten. |
| `layout-diff.js` | `plugins/neo-design/scripts/` | Misst Geometrie und Aussehen jedes markierten Elements — Breite, Höhe, Position, Polster, Randstärken, Lücken, Radien, Schriftmaße — und vergleicht Entwurf gegen gebaute Ansicht. **Liest den Inhalt der Felder nicht**, ist also blind für dynamische Werte. Statische Texte auf Ansage zuschaltbar. |
| `overflow.js` | `plugins/neo-design/scripts/` | Misst je Prüfbreite, was nicht in den Bildschirm passt: waagrechtes Scrollen, Elemente über dem Rand, Inhalt breiter als sein Platz, Tabellen unter der Inhaltsbreite, zu kleine Bedienziele, **Löcher in umgebrochenen Reihen** — drei Kacheln, die auf zwei Spalten umbrechen und eine halbe Reihe frei lassen — und **Überlagerungen, die in die falsche Richtung aufklappen**: eine Auswahl am unteren Rand, die nach unten aufgeht und ihre eigenen Einträge verdeckt, eine von der Karte abgeschnittene, eine höhere als der Bildschirm. Framework-unabhängig am fertigen DOM. |
| `translations.py` | `plugins/neo-design/scripts/` | Vergleicht die Sprachdateien gegen die Leitsprache und meldet fehlende Schlüssel, leere Werte, **abweichende Platzhalter** (der gefährlichste Fall: die Meldung bricht oder lässt eine Lücke im Satz), fehlende Pluralformen, unübersetzt Gebliebenes, verwaiste und tote Schlüssel. Liest JSON, ARB, PHP-Rückgabe-Arrays und flaches YAML; was es nicht sicher lesen kann, meldet es. Ohne Abhängigkeiten. |
| `text-fit.js` | `plugins/neo-design/scripts/` | Prüft, ob der Text in seinen Bereich passt — der Gegenspieler zum Überlauf, denn nichts davon erzeugt einen Scrollbalken: waagrecht und senkrecht abgeschnittener Text, Kürzung ohne erreichbaren Volltext, überlappende Texte, Bereiche unter acht Zeichen je Zeile, Umbruch mitten im Wort, `hyphens: auto` ohne `lang` und zu kleine Schrift. |
| `image-diff.py` | `plugins/neo-design/scripts/` | Vergleicht zwei PNG-Aufnahmen — Entwurf gegen gebaute Oberfläche — nennt die Abweichung in Prozent und schreibt ein Unterschiedsbild, das jede abweichende Stelle magenta markiert. Bereiche mit veränderlichem Inhalt lassen sich ausnehmen. Ohne Abhängigkeiten. |
| `style-audit.js` | `plugins/neo-design/scripts/` | Liest die berechneten Stile der laufenden Oberfläche und meldet jede Farbe, jeden Radius, jede Schriftgröße und jeden Schatten, der nicht aus den Tokens stammt. Arbeitet am fertigen DOM und damit unabhängig vom Framework. |
| `md3-token-check.py` | `plugins/neo-design/scripts/` | Vergleicht die Tokens eines Projekts mit den **Originalwerten von Material 3** — Eckenradien, Höhenstufen und Zustandsdeckschichten — und meldet jede Abweichung als Zahl. Deckt den Fall ab, dass ein Entwurfswerkzeug das Designsystem nur nachzeichnet: 24 dp statt 28, Stufe 2 statt Stufe 1. Liest JSON, CSS, SCSS, Dart und Kotlin; bewusste Abweichungen brauchen einen Grund. Ohne Abhängigkeiten. |
| `ui-text-check.py` | `plugins/neo-design/scripts/` | Prüft, woher die Texte einer Oberfläche kommen: Jeder sichtbare Text muss im Entwurf, in einer freigegebenen Textliste oder in einer Anweisung stehen — was keine Herkunft hat, ist erfunden. Meldet zusätzlich die Sätze, die etwas über das Verhalten zusagen (erreichbar unter, wird automatisch, innerhalb von, Sie können wählen), damit sie am Code belegt werden statt geglaubt. Liest JSON, ARB, PHP, YAML und den HTML-Export des Entwurfs; erkennt Platzhalter. Ohne Abhängigkeiten. |
| `comparison.js` | `plugins/neo-design/scripts/` | Stellt für eine Rückfrage zwei Aufnahmen nebeneinander — links die Vorgabe aus dem Designsystem, rechts der Vorschlag — mit Titeln, Maßen und Hinweisfeld. Meldet ein nicht geladenes Bild sichtbar, statt eine leere Gegenüberstellung auszuliefern. |
| `rules-update.py` | `plugins/neo-grundregeln/scripts/` | Hält die installierten Regel-Plugins auf dem Stand des Marktplatzes. Läuft aus dem SessionStart-Hook, frischt den Marktplatz auf und führt für jedes veraltete Plugin `claude plugin update` aus. Meldet sich nur, wenn sich etwas geändert hat; ohne Python, ohne Netz und bei unlesbarer Registrierung tut es nichts. Fremde Marktplätze bleiben unangetastet. |
| `cors-check.py` | `plugins/neo-cors/scripts/` | Misst, ob ein Browser unter einer bestimmten Herkunft eine Quelle tatsächlich benutzen darf: stellt die Vorabfrage und die echte Anfrage, liest jede Freigabekopfzeile und meldet, was der Browser abweisen wird — fehlende Freigabe, Stern neben Anmeldedaten, gespiegelte Herkunft ohne `Vary`, eine Vorabfrage mit 401 aus der Anmeldeprüfung, nicht freigegebene Antwortkopfzeilen, blockierende Ressourcenrichtlinie bei Medien. Schickt von sich aus keine schreibende Anfrage ab. Rückgabewert ungleich null bei einem Blocker, also als Tor in der CI verwendbar. Ohne Abhängigkeiten. |
| `cors-scan.py` | `plugins/neo-cors/scripts/` | Liest den Quelltext, bevor etwas läuft, und trennt zwei Gruppen: **sichere Befunde** (abgeschaltete Browsersicherheit, öffentlicher Weiterleitungsdienst, Stern neben Anmeldedaten, jede Herkunft gespiegelt, fremdes Worker-Skript, `file://`) und **was nachzusehen ist** (Canvas ohne `crossorigin`, fremde Schrift, fremdes Modul, Anmeldedaten). Die zweite Gruppe ist ausdrücklich kein Mangel — ein Prüfer, der Falsches meldet, wird ignoriert, und mit ihm der echte Befund. Nennt, was er nicht sehen kann. Ohne Abhängigkeiten. |
| `annotate.js` | `plugins/neo-doku/scripts/` | Markierungsebene für Doku-Screenshots: Rahmen, Pfeile, Nummern, Infokästen, Textmarker, Scheinwerfer. Wird vor der Aufnahme in die Seite eingeblendet und mitfotografiert. |

## Wie die Regeln wirken

- Der SessionStart-Hook lädt die Kernregeln
  (`plugins/neo-grundregeln/rules/kernregeln.md`) beim Sitzungsstart in
  den Kontext — sie gelten immer. Der Hook nutzt `cat` mit dem
  Platzhalter `${CLAUDE_PLUGIN_ROOT}`; Claude Code ersetzt den
  Platzhalter vor der Ausführung und führt Hooks unter Windows über Git
  Bash aus (ohne Git Bash über PowerShell, wo `cat` als Alias für
  Get-Content vorhanden ist).
- Die Skills laden ihre Vollfassung, wenn die Aufgabe passt
  (Oberflächenarbeit, Doku-Arbeit, Zweigarbeit, Contao-Arbeit,
  Sicherheitsarbeit). Die Referenzdateien unter `references/` liest der
  Agent erst, wenn er sie braucht — so bleibt die Kernfassung kurz.
- **Jedes Projekt hat eine `CLAUDE.md`**, die die geltenden Skills
  namentlich aufzählt (Kernregel 4). Was dort steht, ist Vorgabe, keine
  Empfehlung — der Agent entscheidet nicht, ob ein Skill „passt".
- Projektspezifische Regelwerke (z. B. NEOcash CLAUDE.md, LeoFlex
  AGENTS.md) bleiben führend, wo sie konkreter
  sind. Diese Plugins liefern den gemeinsamen Unterbau.

## Herkunft

Destilliert aus den Vorgaben von Erich Nigg sowie den Regelwerken der
NEOcash-, LeoFlex-, Website- und weiterer Anwendungs-Repos (CLAUDE.md, AGENTS.md,
Security-/CRA-Doku, UI- und Design-System-Regeln, ADRs, Wächter-Tests,
Standardprompt Contao). Aufbau nach dem Standardmuster für
Claude-Code-Marketplaces: ein Repo, ein Marketplace-Manifest, je Plugin
ein eigener Ordner.

## Ausnahmen für dieses Repo

Die Regeln dieses Repos gelten auch für dieses Repo — mit einer
festgehaltenen Ausnahme:

- **Zweigmodell `main` mit Arbeitszweig**, kein `dev` (Kernregel 20,
  Skill `neo-deployment`). Dieses Repo rollt nichts aus und hält nur
  Regeltexte; ein Integrationszweig ohne Ausrollung brächte einen Schritt
  ohne Nutzen. Entschieden vom Projektinhaber am 26.08.2026. Arbeit läuft
  weiterhin über Zweige gegen `main`, nicht direkt auf `main`. Das ist
  keine Ausnahme mehr, sondern eines der drei Modelle — welches gilt,
  legt jedes Projekt in seiner `CLAUDE.md` fest.

## Die Weiche und die Fachagenten

Ein Agent, der alle Regeln gleichzeitig tragen soll, trägt keine davon
zuverlässig. Je mehr Regeln in einem Kontext liegen, desto weniger Gewicht
hat jede einzelne — man merkt es daran, dass eine frisch geschärfte Regel
greift und gleichzeitig eine alte durchrutscht. Nachschärfen macht das
schlimmer.

Deshalb liefert jedes Plugin neben seinem Skill einen **Fachagenten**
unter `agents/`:

- **Die Hauptsitzung ist die Weiche.** Sie trägt die Kernregeln, die
  Auftragsliste, die Freigaben und Git — und leitet die fachliche Arbeit
  weiter.
- **Der Fachagent trägt genau einen Skill**, vollständig. Er läuft in
  einem **eigenen Kontextfenster**; sein Skill wird über `skills:` beim
  Start geladen. Damit sind seine Regeln nicht ein Zwanzigstel des
  Kontexts, sondern der Kontext.

| Aufgabe | Fachagent |
| --- | --- |
| Oberfläche, Zustände, Barrierefreiheit, Oberflächentexte | `neo-design:oberflaeche` |
| Komponenten der Produktfamilie | `neo-komponenten:komponenten` |
| Vue, Angular, PHP, .NET, Flutter | `neo-vue:vue`, `neo-angular:angular`, `neo-php:php`, `neo-dotnet:dotnet`, `neo-mobil:mobil` |
| API, Contao, Sicherheit, Ausrollung, Betrieb | `neo-api:api`, `neo-contao:contao`, `neo-sicherheit:sicherheit`, `neo-deployment:deployment`, `neo-betrieb:betrieb` |
| Doku, Recht, Daten und KI, Assistenten | `neo-doku:doku`, `neo-recht:recht`, `neo-ki:ki`, `neo-assistent:assistent` |
| Systementscheidungen | `neo-technologiewahl:technologiewahl` |

Die vollständige Weiche, was die Hauptsitzung **nicht** tut, und die
Grenzen des Verfahrens: Skill `neo-grundregeln`,
`references/orchestrierung.md`.

## Aufbau der Plugins

Alle neunzehn folgen demselben Muster:

- **`SKILL.md`** — Wegweiser: die Lesekonvention, die harten Regeln, eine
  Tabelle der Bereiche. 100 bis 180 Zeilen, damit sie ganz gelesen wird.
- **`references/*.md`** — die Tiefe, erst bei Bedarf gelesen. Je Plugin
  zwei bis neun Dateien.
- **`references/pruefliste.md`** — die Abnahmeliste, wo es eine gibt.
  Abhakbar, mit dem Satz „Nicht Geprüftes gilt als nicht erfüllt".
- **`scripts/`** — Werkzeuge, wo eine Regel messbar ist.
- **`commands/`** — Befehle, wo eine Prüfung wiederkehrt.

**Die Beispiele sind projektneutral.** Wo ein Beispiel einen fachlichen
Gegenstand braucht, steht ein Platzhalter — `Auftrag`, `Account`,
`Invoice`, dazu ein Platzhaltersatz Farben. Kein Beispiel beschreibt ein
bestimmtes NEO-Projekt, und keines ist als Vorgabe für ein Datenmodell,
eine Farbe oder eine Fachlichkeit zu lesen. Übernommen wird die **Form**,
nicht der Inhalt.

Die Lesekonvention ist in allen Skills dieselbe:

| Wort | Bedeutung |
| --- | --- |
| **Nie**, **immer**, **muss** | Verbindlich. Ein Verstoß ist ein Blocker. |
| **Ausnahme** | Nur mit dokumentierter Freigabe, mit Grund und Datum. Ohne Vermerk gibt es keine. |
| **Sollte** | Begründet abweichbar, die Abweichung wird gemeldet. |

## Pflege

- Regeländerung = Textänderung hier + Versionssprung im betroffenen
  `plugin.json` + Commit. Die Regeln dieses Repos gelten auch für dieses
  Repo selbst (echte Umlaute, IST-Zustand, keine Marketingsprache).
- **Nach dem Push nachziehen**, sonst arbeitet jeder weiter mit der alten
  Fassung: `claude plugin marketplace update`, dann
  `claude plugin update <plugin>`, dann Claude Code neu starten
  (Abschnitt „Aktualisieren").
- Neue Plugins in `.claude-plugin/marketplace.json` registrieren.
- Eine Regel gehört in genau ein Plugin. Wo zwei Plugins dieselbe Sache
  berühren, verweist das eine auf das andere, statt sie zu wiederholen.
