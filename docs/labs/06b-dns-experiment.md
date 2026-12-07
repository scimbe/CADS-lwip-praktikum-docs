# 06b · DNS-Engineering-Experiment

<a class="md-button" href="../../pdf/06b-dns-experiment.pdf">:material-file-pdf-box: Als PDF herunterladen</a>

!!! info "Termin T07 · Anschluss an Versuch 06 · Setup S2"
    Dieses Experiment setzt [Versuch 06](06-dns-nat.md) fort und läuft im
    Netz-Setup **S2 – Internetfreigabe**
    (siehe [Netz-Setup](../reference/netz-setup.md#s2-internetfreigabe)).
    Für 06b schreibt ihr **keinen eigenen Code**: Ihr messt das
    ausgelieferte System und verbessert es nur über Parameter. Die TTL der
    Antworten liest die Referenz-Auswertung der Vorlage, unabhängig davon,
    ob euer Parser aus Versuch 06 fertig ist.

!!! warning "Spoiler-Warnung"
    Die Vorlage enthält ab jetzt die Referenz-Implementierung des Parsers aus Versuch 06
    (`rnlab_l06b_ref_parse()` in `l06b_dns_experiment_logic.c`). Wer
    Versuch 06 noch selbst lösen will, schaut dort nicht hinein. Für 06b
    braucht ihr keinen eigenen Code. Die Referenz der optionalen
    LRU-Vertiefung ist **nicht** enthalten.

--8<-- "konventionen.md"

Das Board aus Versuch 06 **funktioniert**: Jeder Name wird aufgelöst, jede
Anfrage bekommt ihre Antwort. Trotzdem ist es schlecht gebaut. Eine typische
IoT-Anwendung fragt in ihrer Hauptschleife immer wieder dieselben fünf Namen
ab, und lwIP merkt sich auf dieser Firmware genau **einen**. Ihr bekommt das
System so, wie es ausgeliefert wird, messt es, stellt Hypothesen auf und
verbessert es Schritt für Schritt, jede Änderung mit Messung belegt. Am
Ende steht eine Zahl, die zeigt, was Engineering bringt, und eine zweite,
die zeigt, was es kostet.

Eine grüne Lampe macht den Unterschied auch ohne Zahlen sichtbar: **D23**
leuchtet, solange eine DNS-Anfrage des Boards unterwegs ist.

## Lernziele

Nach dem Experiment könnt ihr …

- ein Experiment mit Hypothese, unabhängiger und abhängiger Variable,
  Kontrollvariablen und Wiederholungen planen, durchführen und auswerten,
- die Wirkung eines Caches mit Trefferquote, Paketzahl und Wartezeit
  quantifizieren und den Knick bei der Größe der **Arbeitsmenge** erklären,
- negatives Caching (RFC 2308) und eine TTL-Untergrenze einsetzen und ihre
  Nebenwirkungen benennen (Platzbedarf, veraltete Antworten),
- FIFO und LRU als Verdrängungsstrategien vergleichen (Vertiefung, optional:
  LRU selbst implementieren),
- Nutzen gegen Kosten abwägen: Millisekunden und Pakete gegen Bytes RAM.

## Theorie-Bezug (Skript 5.23)

- **Stub-Resolver und Cache:** Jeder Resolver darf eine Antwort so lange
  verwenden, wie ihre **TTL** es erlaubt. lwIP hat dafür eine Tabelle mit
  `DNS_TABLE_SIZE` Einträgen. Auf dieser Firmware ist das **1**, weil jeder
  Eintrag einen Namenspuffer von 256 B mitbringt und der Arbeitsspeicher
  knapp ist (Kommentar in `modules/net/include/lwipopts.h`).
- **Negatives Caching** (RFC 2308): Auch „diesen Namen gibt es nicht“
  (NXDOMAIN) ist eine Antwort, die man sich merken darf. Wie lange, sagt in
  echten Antworten der SOA-Eintrag; hier stellt ihr es mit `neg` ein.
- **Arbeitsmenge** (*working set*): die Menge der Namen, die eine Anwendung
  in einem Zeitfenster braucht. Passt sie nicht in den Cache, verdrängt jeder
  neue Name einen, der gleich wieder gebraucht wird.
- **Verdrängung:** FIFO wirft den ältesten Eintrag hinaus, LRU den, der am
  längsten nicht benutzt wurde.

## Versuchsaufbau

```text
 Lastprofil (50 Anfragen je Lauf)
     │
     ▼
 Board-Cache  (ausgeliefert: 0 Einträge)    ── Treffer ──> Adresse, 0 ms, kein Paket
     │ Fehlschlag
     ▼
 lwIP dns_gethostbyname()  (DNS_TABLE_SIZE 1)  ── Treffer ──> Adresse, kein Paket
     │ Fehlschlag
     ▼
 Anfrage ── Ethernet ──> NAT des Rechners ── WLAN ──> Referenz-Resolver (1.1.1.1)
```

Das Experiment fragt einen **festen öffentlichen Resolver**, nicht euren
Rechner. Der Weiterleiter der Internetfreigabe ist auf jedem Betriebssystem
anders gebaut (unter macOS beantwortet er das Board gar nicht, unter Windows
liefert er jede Antwort mit TTL 0). Er wäre deshalb keine Kontrollvariable.
Über die NAT des Rechners sehen alle denselben Resolver mit denselben TTLs,
egal ob unter macOS, Linux oder Windows.

Ein Zyklus der Anwendung besteht aus zehn Anfragen, ein Lauf aus fünf Zyklen
(`lab 06 exp names`):

| Schritt | Name | Rolle |
|---|---|---|
| 0, 2, 4, 6, 8 | `api.open-meteo.com` | Wetterdaten, jeder zweite Schritt |
| 1 | `pool.ntp.org` | Zeitserver |
| 3 | `geocoding-api.open-meteo.com` | Ort zu Koordinaten |
| 5 | `www.github.com` | Update-Prüfung (CNAME, kurze TTL) |
| 7, 9 | `telemetry.cads-lab.invalid` | Telemetrie, gibt es nicht (`.invalid`, RFC 6761) |

Firmware-Dateien in eurem Fork (Branch `praktikum/start`; die Links zeigen
auf die Vorlage):

- [`apps/rnlab/src/l06b_dns_experiment_logic.c`](https://github.com/scimbe/cads-zero-firmware/blob/praktikum/start/apps/rnlab/src/l06b_dns_experiment_logic.c)
  mit [`.h`](https://github.com/scimbe/cads-zero-firmware/blob/praktikum/start/apps/rnlab/src/l06b_dns_experiment_logic.h):
  Board-Cache, Lastprofil, Perzentile und die Referenz-Auswertung der
  Antworten. Fertig bis auf die optionale Vertiefung
  `rnlab_l06b_victim_lru()` (`TODO(L06b)`).
- [`apps/rnlab/src/l06b_dns_experiment.c`](https://github.com/scimbe/cads-zero-firmware/blob/praktikum/start/apps/rnlab/src/l06b_dns_experiment.c):
  die Befehle `lab 06 exp …`, Messung und Lampe, fertig.
- [`tests/unit/test_rnlab_l06b.c`](https://github.com/scimbe/cads-zero-firmware/blob/praktikum/start/tests/unit/test_rnlab_l06b.c):
  Host-Tests des Caches.

!!! info "So kommt ihr auf die voll funktionsfähige Fassung"
    Normalerweise mischt der Start der Sitzung den Stand der Vorlage
    automatisch in euren Branch. **Prüft es:**

    ```bash
    grep -n rnlab_l06b_ref_parse apps/rnlab/src/l06b_dns_experiment_logic.c
    ```

    Die Funktion muss gefunden werden, und in `apps/rnlab/src/l06_dns_nat.c`
    muss der Empfangs-Haken so lauten: `rnlab_l06b_note_rx(now, msg, n);`

    **Fehlt das?** Dann holt die Vorlage von Hand, wie unter
    [Korrekturen der Vorlage holen](../reference/firmware-lab-image.md#korrekturen-der-vorlage-holen)
    beschrieben:

    ```bash
    git fetch vorlage
    git merge --no-edit vorlage/praktikum/start
    ```

    Danach **CaDS: Build + Flash**.

    **Konflikt in `l06_dns_nat.c`?** Das passiert nur, wenn ihr die Datei
    selbst geändert habt. Behaltet eure eigenen Zeilen, übernehmt aber die
    Zeile der Vorlage `rnlab_l06b_note_rx(now, msg, n);` (sie ersetzt die
    alte Zeile `rnlab_l06b_note_rx(now, l06_rx.status, &l06_last);`). Dann:

    ```bash
    git add apps/rnlab/src/l06_dns_nat.c && git commit --no-edit
    ```

    und wieder **CaDS: Build + Flash**. Eure eigene Lösung aus Lab 06 in
    `l06_dns_nat_logic.c` fasst der Merge nicht an.

    **Erfolgskontrolle am Board:** Nach `lab 06 exp run` darf die
    Zusammenfassung **nicht** den Hinweis „TTL nicht gelesen (Parser L06
    offen?), 60 s angenommen“ enthalten. Lasst euch vom Wortlaut nicht
    irritieren: Die Meldung fragt noch nach dem Parser aus Versuch 06, hat
    mit eurem eigenen Parser aber nichts mehr zu tun, denn das Experiment
    benutzt ihn nicht. Sie bedeutet nur, dass für eine Antwort keine TTL
    gelesen wurde und das Experiment deshalb 60 s angenommen hat. Mit der
    aktuellen Vorlage kommt das praktisch nicht vor. Seht ihr die Meldung,
    fehlt in eurem Stand fast immer die Vorlage: holt sie wie oben und
    flasht neu. Euren Parser aus Versuch 06 müsst ihr dafür **nicht**
    fertigstellen.

    **Auf dem Board:** Das Experiment ist in der Firmware enthalten, aber
    ausgeschaltet. Über die [serielle Konsole](../reference/serielle-konsole.md)
    schaltet ihr es ein:

    ```text
    lab 06 exp on
    ```

    Das gilt bis zum nächsten Reset. `on` stellt den DNS-Server des Boards
    auf den Referenz-Resolver 1.1.1.1 um, `off` stellt den vorherigen wieder
    her. Ist 1.1.1.1 in eurem Netz gesperrt, wählt ihr einen anderen
    (Abschnitt [DNS-Server wählen und prüfen](#dns-server-wahlen-und-prufen)).
    Danach listet `lab 06 help` auch
    `lab 06 exp`, und `lab 06 exp help` zeigt alle Befehle. Nehmt für die
    Läufe die serielle Konsole: Ein Lauf dauert mehrere Sekunden, und
    `rnlab.py lab` beendet einen Befehl nach 0,5 s Stille.

!!! info "Werkzeug: `lab 06 exp`"
    | Befehl | Wirkung |
    |---|---|
    | `lab 06 exp on` / `off` | Experiment ein- bzw. ausschalten (nur im RAM) |
    | `lab 06 exp` | aktuelle Einstellungen und DNS-Server |
    | `lab 06 exp run [n]` | Lastprofil n-mal (1–10, Standard 3), jeder Lauf mit leerem Board-Cache; je Lauf eine CSV-Zeile, am Ende die Mediane |
    | `lab 06 exp set cache <n>` | Plätze im Board-Cache, 0–8 (0 = nur lwIP) |
    | `lab 06 exp set policy fifo\|lru` | Verdrängungsstrategie (LRU nur mit der optionalen Vertiefung, sonst FIFO) |
    | `lab 06 exp set minttl <s>` | TTL-Untergrenze, 0 = TTL wie geliefert |
    | `lab 06 exp set neg <s>` | NXDOMAIN so lange merken, 0 = aus |
    | `lab 06 exp set gap <ms>` | Pause zwischen zwei Anfragen, 0–400 (Standard 200) |
    | `lab 06 exp names` | die fünf Namen des Lastprofils |
    | `lab 06 exp cache` | Inhalt des Board-Caches nach dem letzten Lauf |
    | `lab 06 exp set server <ip>\|dhcp` | DNS-Server des Experiments (Standard 1.1.1.1; `dhcp` = der Server von vor `on`) |
    | `lab 06 exp reset` | zurück zum Ausgangszustand; der gewählte Server bleibt |

    Die Fortschrittszeile erklärt der Abschnitt
    [Legende der Fortschrittszeile](#legende-der-fortschrittszeile). Die CSV-Spalten:

    | Spalte | Bedeutung |
    |---|---|
    | `lauf` | Nummer des Laufs (1–n) |
    | `treffer` | Antworten aus dem Board-Cache |
    | `lwip` | Antworten aus lwIPs einem Tabelleneintrag |
    | `pakete` | DNS-Anfragen, die das Board gesendet hat (mit Wiederholungen) |
    | `nx` | NXDOMAIN-Antworten übers Netz |
    | `fehler` | Anfragen ohne Antwort (Zeitüberschreitung, `x`) |
    | `warte_ms` | Summe der Wartezeit der Anwendung auf DNS (ohne `gap`) |
    | `p50_ms`, `p95_ms`, `max_ms` | Median, 95. Perzentil und Maximum der 50 Einzelzeiten |

## Legende der Fortschrittszeile

`lab 06 exp run` schreibt je Lauf eine Zeile aus **50 Zeichen**, eines je
Anfrage. Sie beginnt etwa so (die ersten 10 Zeichen, Beispiel unten):

```text
Lauf 1: ..+...+n+n…
```

Das Lastprofil ist ein Zyklus aus 10 Anfragen, fünfmal wiederholt. Zeichen
Nr. *i* (ab 0 gezählt) gehört zum Namen Nr. *i* mod 10 aus
`lab 06 exp names`.

| Zeichen | Antwort kam aus … | Paket übers Netz? | zählt in Spalte |
|:---:|---|:---:|---|
| `+` | Board-Cache (eure Optimierung) | nein | `treffer` |
| `o` | Board-Cache, gemerktes NXDOMAIN (`neg`) | nein | `treffer` |
| `~` | lwIP-Tabelle (ein Eintrag: der zuletzt aufgelöste Name) | nein | `lwip` |
| `.` | Netz: Anfrage an den DNS-Server, Adresse erhalten | ja | `pakete` |
| `n` | Netz: der Server antwortet NXDOMAIN (Name existiert nicht) | ja | `nx`, `pakete` |
| `x` | keine Antwort (Zeitüberschreitung) oder lwIP belegt | ggf. | `fehler` |

Ziel der Optimierung: möglichst viele `+` und `o`, wenige `.` und `n`.

**Beispiel:** erster Zyklus mit `cache 2`, `fifo`, `neg 0` ergibt `..+...+n+n`.

| Position | Name | Zeichen | warum |
|:---:|---|:---:|---|
| 0, 1 | `api`, `pool` | `.` `.` | übers Netz, danach ist der Cache voll |
| 2 | `api` | `+` | aus dem Board-Cache |
| 3 | `geocoding` | `.` | übers Netz; verdrängt per FIFO den ältesten Eintrag `api` |
| 4 | `api` | `.` | deshalb wieder übers Netz |
| 5 | `github` | `.` | übers Netz |
| 6, 8 | `api` | `+` `+` | aus dem Board-Cache |
| 7, 9 | `telemetry` | `n` `n` | NXDOMAIN; ohne `neg` jedes Mal neu gefragt |

## Methode

Ihr arbeitet wie in einer Laborstudie. Für **jede** Änderung gilt:

1. **Hypothese** aufschreiben: „Wenn wir *X* ändern, dann sinkt/steigt *Y*,
   weil …“. Mit Zahl, so genau ihr könnt.
2. **Eine** unabhängige Variable ändern (`cache`, `neg`, `minttl` oder
   `policy`), alle anderen festhalten.
3. **Messen:** `lab 06 exp run 5`. Fünf Läufe, damit ihr Median und
   Streuung seht. Ein einzelner Lauf ist eine Anekdote.
4. **Vergleichen:** Hypothese bestätigt, widerlegt oder anders als gedacht?
   Abweichungen erklären, nicht wegdiskutieren.

**Abhängige Variablen:** `pakete` und `warte_ms` (Mediane), dazu `p95_ms`.
**Kontrollvariablen:** `gap`, DNS-Server, Rechner, Netz. Wechselt ihr
während der Messreihe das WLAN oder den Server, ist die Reihe nicht mehr
vergleichbar.

## DNS-Server wählen und prüfen

Bevor ihr messt, prüft ihr **vom eigenen Rechner aus**, ob der
Referenz-Resolver antwortet. `nslookup` gibt es auf allen drei Systemen:

```bash
nslookup api.open-meteo.com 1.1.1.1
```

Kommt eine Adresse zurück, ist 1.1.1.1 aus eurem Netz erreichbar, und die
NAT der Internetfreigabe bringt auch das Board dorthin. Meldet `nslookup`
`timed out` oder `no servers could be reached`, ist der Resolver gesperrt.
Probiert dann der Reihe nach andere öffentliche Resolver:

| Resolver | Adresse |
|---|---|
| Cloudflare (Standard) | `1.1.1.1` |
| Quad9 | `9.9.9.9` |
| Google | `8.8.8.8` |
| DNS4EU | `86.54.11.100` |

Sperrt das Netz alle öffentlichen Resolver (in Firmen- und manchen
Hochschulnetzen üblich), nehmt den **DNS-Server eures Netzes**, also den,
den euer Rechner selbst im WLAN benutzt:

| System | Befehl | Was ihr sucht |
|---|---|---|
| Windows | `ipconfig /all` | Zeile `DNS-Server` beim WLAN-Adapter |
| Windows (PowerShell) | `Get-DnsClientServerAddress -AddressFamily IPv4` | Eintrag bei `WLAN` |
| macOS | `scutil --dns \| grep nameserver` | erster `nameserver[0]` |
| Linux | `resolvectl status` | `Current DNS Server` beim WLAN-Gerät |

Unter Linux zeigt `/etc/resolv.conf` oft nur `127.0.0.53`: Das ist der
lokale Stub von systemd-resolved, nicht der Server dahinter. Adressen aus
`127.0.0.0/8` und die Adresse eures Rechners auf der Board-Seite sind
**keine** geeigneten Server. Prüft den gefundenen Server wie oben mit
`nslookup api.open-meteo.com <adresse>`, dann auf dem Board:

```text
lab 06 exp set server <adresse>
lab 06 resolve api.open-meteo.com
```

`resolve` muss eine Adresse zeigen. (Die Zeile `Parser: …` gehört zu eurem
Parser aus Versuch 06; für 06b ist sie nicht nötig.) Notiert den Server im Protokoll: Er ist eine Kontrollvariable.
Euer Ergebnis ist nur mit Messungen vergleichbar, die denselben Server
benutzt haben.

Protokolliert jede Konfiguration in einer Tabelle:

| # | cache | policy | neg | minttl | Hypothese (pakete) | pakete (Median) | warte_ms (Median) | p95_ms |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | fifo | 0 | 0 | | | | |
| … | | | | | | | | |

## Experiment (Firmware-Aufgabe)

Die Aufgabe besteht aus Messen, Auswerten und Optimieren: Ihr verändert das
System **nur** über die Stellgrößen von `lab 06 exp` und belegt jede Änderung
mit einer Messung. Programmiert wird nicht; die einzige Programmierstelle ist
die optionale Vertiefung LRU (Teil E).

!!! info "Was ist Pflicht, was optional?"
    | Teil | Was ihr tut |
    |---|---|
    | A Ausgangszustand | messen, kein Code |
    | B Größe des Caches, `neg` | messen, kein Code |
    | C Erklären | auswerten, kein Code |
    | D TTL-Untergrenze | messen mit `minttl`, kein Code. Die TTL liest die Referenz-Auswertung der Vorlage (`rnlab_l06b_ref_parse()`), unabhängig von eurem Parser aus Versuch 06. |
    | E Vertiefung LRU (**optional**) | `rnlab_l06b_victim_lru()` selbst schreiben. Nicht nötig für die volle Punktzahl der Hauptaufgabe. Ohne sie läuft `policy lru` als FIFO, und `run` endet mit „rnlab_l06b_victim_lru() fehlt noch - es lief FIFO“. |
    | F Ergebnis | Konfiguration wählen und messen, kein Code (mit LRU, falls E gelöst) |

**Vertiefung LRU (optional).** In
`apps/rnlab/src/l06b_dns_experiment_logic.c` steht `rnlab_l06b_victim_lru()`
als `TODO(L06b, Vertiefung)`: Liefert den Index des Eintrags, dessen letzte
Nutzung (`t_used_ms`) am längsten zurückliegt, wenige Zeilen nach dem Vorbild
von `rnlab_l06b_victim_fifo()` direkt darüber. Host-Tests:

```bash
cmake --preset host && cmake --build build/host && ctest --test-dir build/host -L '^rnlab-L06-vertiefung$' --output-on-failure
```

## Versuchsablauf

1. S2 herstellen, `lab net dhcp`, `lab info` zeigt unter `dns:` euren
   Rechner. Dann `lab 06 exp on`, `lab 06 exp names`.
   **Erwartungswerte** notieren (nächster Abschnitt), bevor ihr messt.
2. **A – Ausgangszustand.** `lab 06 exp run 5`. Beobachtet D23 während des
   Laufs. Notiert die Mediane. Das ist eure Referenz für alles Weitere.
3. **B – Größe des Caches.** Messreihe `cache` = 1, 2, 3, 4, 5, 6, 8 mit
   `neg 0`, dann dieselbe Reihe mit `neg 60`. Tragt `pakete` über `cache`
   auf, beide Reihen in ein Diagramm.
4. **C – Erklären.** Sucht in eurem Diagramm jeden Knick und jede Stelle, an
   der eine Kurve **steigt**, obwohl der Cache wächst. Erklärt sie mit der
   Fortschrittszeile (`+`, `o`, `.`, `n`) eines Laufs. Prüft eure Erklärung,
   indem ihr den Ablauf für `cache 4, neg 60` von Hand durchspielt.
5. **D – TTL-Untergrenze.** Mit eurer besten Konfiguration aus B:
   `lab 06 exp cache` nach einem Lauf zeigt die Restzeiten. Stellt
   `gap 400` ein und vergleicht `minttl 0` mit `minttl 60`. Welcher Name
   profitiert, und was riskiert ihr damit?
6. **E – Vertiefung LRU (optional).** Nur wenn ihr Lust habt:
   `rnlab_l06b_victim_lru()` umsetzen (Abschnitt
   [Experiment](#experiment-firmware-aufgabe)), flashen, dann für `cache` = 2,
   3, 4 mit `neg 60` jeweils `policy fifo` gegen `policy lru` messen. Ohne die
   Funktion läuft `policy lru` als FIFO, und der Lauf endet mit einem Hinweis.
   Für die volle Punktzahl der Hauptaufgabe ist E nicht nötig.

7. **F – Ergebnis.** Wählt die Konfiguration, die ihr ausliefern würdet,
   und messt sie gegen den Ausgangszustand mit `run 10`.

## Erwartungswert (vor der Messung notieren!)

**1. Ausgangszustand.** Wie viele DNS-Pakete schickt das Board in einem Lauf
mit `cache 0`? Hilft lwIPs eine Tabellenzeile überhaupt? (Schaut, ob im
Lastprofil derselbe Name zweimal hintereinander vorkommt.) Wie lange wartet
die Anwendung insgesamt, wenn eine Anfrage übers Netz so lange dauert wie in
Versuch 06 gemessen?

**2. Ein großer Cache.** Wie viele Pakete bleiben mit `cache 8`, wenn ihr
sonst nichts ändert? Welche Namen gehen weiter übers Netz, und warum?

**3. Die Arbeitsmenge.** Wie groß ist die Arbeitsmenge des Lastprofils? Ab
welcher Cache-Größe erwartet ihr nur noch die Pflichtanfragen beim ersten
Auftreten jedes Namens, und wie viele sind das?

**4. Negatives Caching bei knappem Platz.** Sagt voraus, ob `neg 60` bei
`cache 4` die Paketzahl senkt oder erhöht. Begründet es mit dem Platz, den
ein negativer Eintrag belegt.

## Auswertung

1. Tabelle aller Konfigurationen und das Diagramm aus B. Um welchen Faktor
   sinken `pakete` und `warte_ms` von A bis zu eurer Konfiguration aus F?
2. Warum hilft lwIPs eine Tabellenzeile in diesem Lastprofil nie? Unter
   welchem Lastprofil würde sie helfen?
3. Erklärt, warum ohne `neg` keine Cache-Größe unter einen bestimmten Wert
   kommt, und warum mit `neg` die Kurve bei kleinem Cache zunächst
   **schlechter** ist.
4. Wo liegt der Knick, und was hat er mit der Arbeitsmenge zu tun? Was
   passiert, wenn die Anwendung einen sechsten Namen dazubekommt?
5. Kosten: Ein Eintrag im Board-Cache belegt etwa 80 B (Name bis 63 Zeichen,
   Adresse, drei Zeitstempel). Was kostet eure Konfiguration aus F an RAM?
   Vergleicht mit `DNS_TABLE_SIZE` 5 in lwIP (`struct dns_table_entry` in
   `src/core/dns.c`, `DNS_MAX_NAME_LENGTH` 256). Was davon würdet ihr bei
   knappem Speicher wählen?
6. `minttl`: Ein Server zieht für einen Namen auf eine neue Adresse um und
   setzt dafür vorher die TTL auf 30 s. Was passiert mit eurem Board bei
   `minttl 3600`? Wo liegt eine vertretbare Grenze?
7. (Optional) LRU gegen FIFO (Vertiefung): Bei welcher Cache-Größe ist der Unterschied
   am größten, und warum verschwindet er ab der Größe der Arbeitsmenge?

??? example "Vertiefung (optional): Prefetch und Serve-Stale"
    Ein Cache-Treffer kostet 0 ms, ein Fehlschlag die volle Rundreise. Zwei
    Ideen aus großen Resolvern verlagern die Rundreise aus dem Pfad der
    Anwendung: **Prefetch** (kurz vor Ablauf der TTL im Hintergrund neu
    fragen) und **Serve-Stale** (RFC 8767: eine abgelaufene Antwort weiter
    benutzen, wenn der Server nicht antwortet). Skizziert, wo das in
    `l06b_dns_experiment.c` hineinpasst und welche Messgröße es verbessert.
    Warum hilft keine der beiden Ideen beim ersten Auftreten eines Namens?

--8<-- "issue-feedback.md"

## Potenzielle Herausforderungen

- **`DNS-Experiment ist aus`:** Nach jedem Reset und nach jedem Flashen
  `lab 06 exp on`.
- **`kein DNS-Server`:** `lab 06 exp set server <ip>`.
- **Viele `x` in der Fortschrittszeile:** Der Server antwortet nicht. Ist
  die Freigabe an (`lab info` zeigt eine Adresse aus S2)? Antwortet der
  Server vom Rechner aus (`nslookup api.open-meteo.com <server>`)? Sonst
  einen anderen wählen, siehe
  [DNS-Server wählen und prüfen](#dns-server-wahlen-und-prufen).
- **`TTL 0 s` bei `lab 06 resolve`, der Cache bringt nichts:** Ihr fragt
  einen Weiterleiter, der TTL 0 liefert (zum Beispiel den eures Rechners
  unter Windows). Nehmt einen der Resolver aus der Tabelle.
- **`pakete` größer als die Zahl der `.` und `n`:** lwIP hat Anfragen
  wiederholt, weil Antworten ausblieben. Die Messreihe ist dann gestört,
  wiederholt sie.
- **`Hinweis: TTL nicht gelesen (Parser L06 offen?), 60 s angenommen`:**
  Der Wortlaut stammt aus der Fassung, in der euer Parser aus
  Versuch 06 die TTL lieferte. Heute liest das Experiment die TTL selbst; die
  Meldung heißt nur: Für mindestens eine Antwort lag keine TTL vor, es wurden
  60 s angenommen, und die Messwerte für `minttl` und die Trefferquote sind
  dann nicht belastbar. Ursache ist fast immer, dass euer Stand die Vorlage
  nicht enthält: Prüft mit dem `grep` aus dem Kasten „So kommt ihr auf
  die voll funktionsfähige Fassung“ (oben), holt die Vorlage und flasht neu.
  Euren eigenen Parser müsst ihr dafür nicht anfassen. Erscheint die Meldung
  trotz aktueller Vorlage nur in einzelnen Läufen, wiederholt diese Läufe und
  vermerkt es im Protokoll.
- **Werte springen zwischen den Läufen stark:** Das WLAN schwankt, oder der
  Resolver hat manche Namen im eigenen Cache und andere nicht. Deshalb fünf
  Läufe und der Median, nicht der Mittelwert.
- **Telnet bricht mitten im Lauf ab:** `rnlab.py lab` hört nach 0,5 s Stille
  auf. Nehmt die serielle Konsole.

## Quellen

- RN-Skript, Kap. 5.23 (DNS).
- RFC 1035 – Domain Names: Implementation and Specification (§7.4 Caching).
- RFC 2308 – Negative Caching of DNS Queries (DNS NCACHE).
- RFC 6761 – Special-Use Domain Names (`.invalid`).
- RFC 8767 – Serving Stale Data to Improve DNS Resiliency.
- P. J. Denning: *The Working Set Model for Program Behavior*, CACM 11(5), 1968.
- lwIP: `src/core/dns.c` (`dns_gethostbyname`, `DNS_TABLE_SIZE`),
  `modules/net/include/lwipopts.h` der Firmware.
