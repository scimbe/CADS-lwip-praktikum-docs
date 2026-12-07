# Firmware-Labor-Image

Gebaut wird die Firmware nicht auf eurem Rechner, sondern in einer
browserbasierten Entwicklungsumgebung: dem Image **CADS Firmware-Lab**
(code-server mit ARM-Toolchain, CMake und Host-Tests). Gestartet wird es über
[rn-praktikum.bunsenbrenner.org](https://rn-praktikum.bunsenbrenner.org).
Board und Ethernet bleiben dabei an **eurem eigenen Rechner**; geflasht wird
per WebUSB direkt aus dem Browser.

--8<-- "issue-feedback.md"

## Anmelden und Umgebung starten

1. Am Praktikumsportal
   [rn-praktikum.bunsenbrenner.org](https://rn-praktikum.bunsenbrenner.org)
   mit dem eigenen Konto anmelden.
2. Nach der Anmeldung zeigt das Portal die Seite **Umgebung wählen**. Dort
   den Eintrag **CADS Firmware-Lab** wählen.
3. Das Firmware-Lab öffnet VS Code im Browser; ein weiteres Passwort ist
   nicht nötig.

Pro Person läuft **genau eine Umgebung**. Die Seite „Umgebung wählen“
erscheint, wenn keine läuft; läuft eine, öffnet das Portal diese direkt, und
die Wahl gilt bis zum Abmelden.

## Abmelden und Umgebung wechseln

Im Firmware-Lab steht unten rechts in der Statusleiste der rote Knopf
**Abmelden** (auch *F1* → **CaDS: Abmelden**). Es erscheint die Rückfrage
„Vom Firmware-Labor abmelden? Offene Dateien werden vorher gespeichert, die
Verbindung zum Board wird getrennt.“ mit **Abmelden** und **Cancel**. Nach
der nächsten Anmeldung zeigt das Portal wieder die Seite „Umgebung wählen“.

Der Wechsel geht in beide Richtungen, zwischen **CADS Firmware-Lab** und
**Rechnernetze-Praktikum**: abmelden, neu anmelden, wählen. Im Desktop des
Rechnernetze-Praktikums ist das der Knopf **Logout** oben rechts.

Das Abmelden übersteht nur der Ordner `~/workspace`, also der Arbeitsbereich
`cads-zero` mit Branches, Commits und den Dateien, die Git nicht verfolgt.
Alles andere im Home-Verzeichnis und in `/tmp` bleibt nicht erhalten. Daraus
folgt:

- Name und E-Mail-Adresse für Commits gehören ins Repository, nicht nach
  `~/.gitconfig` (das liegt außerhalb von `~/workspace`). Das Firmware-Lab
  trägt sie beim Start aus der Anmeldung am Portal dort ein;
  `git config user.name` und `git config user.email` im Ordner `cads-zero`
  zeigen sie. Wer sie ändert, setzt sie **ohne** `--global`
  ([Onboarding, Schritt 2](../labs/00-onboarding.md#2-arbeitsbereich-und-eigener-fork)).
- Regelmäßig committen und in den eigenen Fork pushen.

## Eigener Fork

Ihr arbeitet in eurem eigenen Fork **`cads-zero-firmware`** in eurem
GitLab-Namespace (gleicher Name wie die Vorlage), Grundlage ist der Branch
**`praktikum/start`**. Denselben Stand könnt ihr öffentlich im Repository
[scimbe/cads-zero-firmware](https://github.com/scimbe/cads-zero-firmware/tree/praktikum/start)
lesen; die Links in den Versuchsbeschreibungen zeigen dorthin.

1. Im GitLab ein Projekt `cads-zero-firmware` per *Import project →
   Repository by URL* aus der Vorlage anlegen und ein Zugangstoken für git
   erzeugen (einmalig, beides wie in
   [Onboarding, Schritt 2](../labs/00-onboarding.md#2-arbeitsbereich-und-eigener-fork)).
2. Der Arbeitsbereich `cads-zero` (Ordner `/home/coder/workspace/cads-zero`)
   enthält die Firmware auf `praktikum/start` (samt Submodulen und Tasks),
   klonen ist nicht nötig. `origin` zeigt dort auf die öffentliche Vorlage;
   mit eurem Fork verbindet ihr den Arbeitsbereich wie in
   [Onboarding, Schritt 2](../labs/00-onboarding.md#2-arbeitsbereich-und-eigener-fork)
   beschrieben.
3. Je Versuch committen und pushen; die Stellen, an denen ihr Code ergänzt,
   sind im Quelltext mit `TODO(LNN)` markiert (z. B. `TODO(L03)`).

## Korrekturen der Vorlage holen

Der Start der Umgebung mischt den Stand der Vorlage
([scimbe/cads-zero-firmware](https://github.com/scimbe/cads-zero-firmware/tree/praktikum/start),
Branch `praktikum/start`) automatisch in euren Branch, sofern das gefahrlos
geht. Er lässt es aus und zeigt einen Hinweis, wenn ihr nicht eingecheckte
Änderungen habt, ein Merge oder Rebase gerade läuft oder ein Konflikt
entstünde; euer Arbeitsbereich bleibt dann unverändert. In diesen Fällen, in
einer Umgebung, die schon vor der Korrektur lief, oder auf dem eigenen
Rechner holt ihr die Vorlage selbst in euren Branch:

1. Prüfen, dass `git config user.name` und `git config user.email` im
   Ordner `cads-zero` Name und Adresse zeigen. Bleibt eine Ausgabe leer,
   scheitert der Merge mit `Author identity unknown` und
   `fatal: unable to auto-detect email address`; gesetzt werden die Werte wie
   in [Onboarding, Schritt 2](../labs/00-onboarding.md#2-arbeitsbereich-und-eigener-fork).

2. Eigene Änderungen committen (`git status` zeigt, ob etwas offen ist).
3. `git remote -v` zeigt, welches Remote auf
   `github.com/scimbe/cads-zero-firmware` zeigt. Nach dem
   [Fork-Schritt](../labs/00-onboarding.md#2-arbeitsbereich-und-eigener-fork)
   heißt es `vorlage`, ohne ihn `origin`.
4. Stand der Vorlage holen und in den eigenen Branch übernehmen:

    ```bash
    git fetch vorlage
    git merge --no-edit vorlage/praktikum/start
    ```

    Heißt das Remote `origin`, lauten die Befehle `git fetch origin` und
    `git merge --no-edit origin/praktikum/start`.

5. Zur Kontrolle die Tasks **CaDS: Build** und **CaDS: Host tests (Rahmen)**
   ausführen, dann in den eigenen Fork pushen.

Meldet `git merge` einen Konflikt, haben die Vorlage und ihr dieselbe Stelle
einer Datei geändert. Git markiert die Stelle in der Datei mit `<<<<<<<`,
`=======` und `>>>>>>>`: oben steht eure Fassung, unten die der Vorlage. In
den Funktionen, die ihr selbst ausgefüllt habt (`TODO(LNN)`), behaltet ihr
eure Lösung; alles andere übernehmt ihr von der Vorlage. Danach die
Markierungen entfernen, mit `git add <Datei>` und `git commit --no-edit`
abschließen und Schritt 5 ausführen.

## Bauen, testen, flashen

Über *☰ → Terminal → Run Task…* stehen die Tasks bereit: **CaDS: Build**
baut die Firmware, **CaDS: Flash** und **CaDS: Build + Flash** bringen sie
auf das Board, **CaDS: Host tests (Rahmen)** führt die Tests des Rahmens aus
und **CaDS: Lektionstests** die Tests eines Versuchs (fragt nach der Nummer).
Die Tests gibt es auch im Terminal des code-servers:

```bash
# Host-Tests eines Versuchs (reine Logik, ohne Board); --preset legt
# build/host an und ist nach einem frischen Start oder git clean noetig
cmake --preset host && cmake --build build/host
ctest --test-dir build/host -L '^rnlab-L03$' --output-on-failure
```

Die Lektions-Tests sind auf `praktikum/start` absichtlich **rot**: sie werden
grün, sobald eure Implementierung stimmt. Grün sein müssen jeweils die Tests
des Versuchs, an dem ihr arbeitet; die der anderen Versuche bleiben rot, bis
ihr dort angekommen seid.

Gebaut und geflasht wird mit den Tasks **CaDS: Build** und **CaDS: Flash**
(oder **CaDS: Build + Flash**). Vorher das Board in der Statusleiste unten
verbinden: Klick auf **Board: getrennt** → *Board verbinden (USB/Serial
freigeben)*; beim ersten Mal fragt der Browser nach dem ST-Link.

Zum **Flashen** braucht ihr **Chrome oder Chromium**: Flashen (WebUSB) und
serielle Konsole (WebSerial) sind dort erprobt; Firefox und Safari unterstützen
beides nicht. Das Board
hängt per USB an eurem Rechner; der Browser fragt beim ersten Flashen, ob er
auf das Gerät zugreifen darf.

Unter Linux braucht der Browser Schreibrechte auf das USB-Gerät des
ST-LINK-Programmers; ohne passende udev-Regel erscheint das Board zwar in der
Geräteauswahl, der Zugriff schlägt aber fehl.

Die serielle Konsole des Boards öffnet ihr ebenfalls im Image, siehe
[Serielle Konsole](serielle-konsole.md).

## Messen

Gemessen wird auf eurem eigenen Rechner, nicht im Image: mit Wireshark auf
der Board-Schnittstelle und mit [`rnlab.py`](rnlab-tool.md). Das Image sieht
euer lokales Netz nicht – es läuft auf einem Server, das Board steckt bei
euch.

--8<-- "issue-feedback.md"
