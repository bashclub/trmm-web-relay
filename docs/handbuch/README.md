# Handbuch TRMM Web-Relay: Regeln für Autoren

Das Handbuch entsteht hier im Repo und erscheint öffentlich, ohne Login, auf https://man.bashclub.org/trmm-web-relay/
(Workflow `man`, siehe Veröffentlichen). Die alten Adressen auf docs.bashclub.org leiten dorthin weiter.

**Git ist die Quelle.** Jede Seite endet mit einem Link auf ihre Datei hier.

## Aufbau
- Ein Ordner je Bereich (`01-schnellstart`, `02-konzept`, …), die Nummer bestimmt die Reihenfolge.
- `_index.md` im Ordner ist die Seite des Bereichs, die Artikel des Ordners hängen darunter.
- Artikel heißen `NN-name.md`, die Nummer bestimmt die Reihenfolge im Bereich.
- `_collection.md` ist die Startseite des Handbuchs mit der Liste der Kapitel. Ein neuer
  Bereich kommt dort dazu.

Jede Datei beginnt mit einem Kopf:
```
---
title: Architektur und Ablauf eines Laufs
audience: Admin
---
```
- `title`: Titel der Seite. Der Text beginnt ohne Überschrift erster Ebene (`#`), die Seite zeigt den Titel selbst.
- `audience`: `Anwender`, `Admin` oder `Anwender, Admin`.

## Versionen
Das Handbuch beschreibt die aktuelle Version (siehe `_collection.md`). Neue Funktionen nennen ab der ersten veröffentlichten Version danach die Version, mit der sie kamen, im ersten Satz des Abschnitts: „Ab 0.3 …“. Geänderter Betrieb steht in einer Hinweisbox mit altem und neuem Verhalten und was der Admin tun muss:
```
:::info
**Geändert in 0.3:** Bis 0.2 … Ab 0.3 … Bestehende Installationen …
:::
```

## Befehle
- **Copy & Paste-fest:** keine Platzhalter wie `<pool>` und kein „ersetze X“. Werte, die das System liefert,
  ermittelt der Befehl selbst (z. B. der Mountpoint eines Volumes per `podman volume inspect`). Wo der Admin einen Wert wählen muss, steht er als Variable in der ersten Zeile des Blocks.
- Codeblöcke mit Sprache (`bash`), ein Befehl pro Zeile, Ausgaben getrennt davon.
- Befehle, die etwas löschen, nennen vorher, was bleibt.
- Beispiele ohne echte Kunden, Hostnamen oder Adressen: `example.com`, Dokumentationsnetze (`192.0.2.0/24`,
  `198.51.100.0/24`, `203.0.113.0/24`), private Netze wie `192.168.1.0/24`.
- Snippets werden vor dem Veröffentlichen in einem Container oder auf der Test-VM ausgeführt.

## Sprache und Stil
- Deutsch zuerst; die englische Fassung folgt, wenn die deutschen Artikel stehen.
- Kurze Sätze, eine Aussage pro Satz, Fachbegriffe beim ersten Auftreten erklären (siehe Glossar).
- Programme, Parameter, Dateien und Properties in `Code`.

## Links
- Auf andere Artikel relativ verlinken: `[Sicherheitsmodell](../02-konzept/03-sicherheitsmodell.md)`, auch mit Anker
  (`…md#abschnitt`). Beim Bauen werden daraus die Adressen auf man.bashclub.org.
- Auf Tickets mit voller Adresse, nur wenn sie dem Leser weiterhelfen.

## Veröffentlichen
Das Handbuch erscheint auf `https://man.bashclub.org/trmm-web-relay/` (Workflow `.forgejo/workflows/man.yml`, Baustein `man`
aus `bashclub/ci-tools`, MkDocs + Material). Jeder PR baut und prüft es (`mkdocs build --strict`: Links und Anker;
CSP) und legt die Seite als Artefakt `man-trmm-web-relay` am Lauf ab. Jeder Push auf `main` liefert sie aus, ein manueller
Start des Workflows rollt neu aus. Neue, verschobene oder umbenannte Artikel brauchen nichts weiter: Navigation,
„Weiter“-Links, Ko-fi-Block und der Hinweis auf die Quelle entstehen beim Bauen.

Die Adressen lassen die Nummern weg (`01-bereich/02-artikel.md` → `/trmm-web-relay/bereich/artikel/`). Wer einen Artikel
umbenennt oder verschiebt, ändert seine Adresse: Links von außen auf die alte Adresse gehen dann ins Leere. Die alten
Adressen auf docs.bashclub.org (Outline, abgeschaltet) leitet der Webserver weiter.

Die Bilder des Ko-fi-Blocks (`kofi-block.png`, `kofi-button.png`, englisch `kofi-button-en.png` für die README)
zeichnet `kofi-button.py` im Stil des Ko-fi-Widgets, mit Text, Farbe und Frage als Argumenten.

Lokal prüfen:
```bash
tests/handbuch.sh
docs/handbuch/check.py list
```

## Prüfung
`tests/handbuch.sh` prüft ohne Netz und ohne TRMM: Jeder Befehl von `trmm-web-relay` hat einen Abschnitt
`` ## `name` `` in der Kommandozeile (`06-referenz/01-kommandozeile.md`), jede Einstellung der Konfiguration einen
Abschnitt `` ### `name` `` und eine Zeile in der Übersicht (`02-konfiguration.md`), jede Variable des Containers eine
Zeile in `04-umgebung-sprunghost.md` und jede Variable des Installers eine Zeile in `05-installer-sprunghost.md`. Dazu
braucht jeder Artikel einen Kopf mit Titel und Links auf vorhandene Dateien (`docs/handbuch/check.py`). Die Referenz wird von Hand gepflegt; die Prüfung fällt auf, wenn etwas
Neues fehlt.

## Definition of Done
Eine Änderung an Verhalten, Einstellungen, Befehlen oder Meldungen aktualisiert die betroffenen Artikel (Konzept,
Anleitung, Referenz, Fehlerbehebung) im selben PR, mit Versionsvermerk.
