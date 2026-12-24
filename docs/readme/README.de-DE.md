# KSA Babel · 喵语塔

Der Releasekandidat 0.2.7 unterstützt KSA 2026.12.16.6121 unter Windows x64 mit StarMap 0.5.4. Die veröffentlichte Version 0.2.6 ist für Build 5949 bestimmt. [6067](../../reports/0.2.8-6121适配与验证.md)

[English](../../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja-JP.md) · [Русский](README.ru-RU.md) · [Deutsch](README.de-DE.md) · [Français](README.fr-FR.md) · [Italiano](README.it-IT.md) · [Español](README.es-ES.md) · [Português (Brasil)](README.pt-BR.md)

<p align="center"><img src="../branding/ksa-babel-cover-preview-v3.png" alt="KSA Babel · 喵语塔" width="512"></p>

Ein Framework zur mehrsprachigen Lokalisierung von **Kitten Space Agency**, das über StarMap geladen wird. KSA Babel bietet Sprachpakete, eine Sprachauswahl im Spiel, Anpassungen der Textdarstellung und einen gemeinsamen reduzierten Schriftzeichensatz. Die ausführbare Datei und die Ressourcen des Spiels werden nicht ersetzt.

KSA Babel ist ein eigenständiges mehrsprachiges Projekt, das aus [KSA-CHINESE](https://github.com/kuxiaowo/KSA-CHINESE) hervorgegangen ist. Die aktuelle Version ist die **stabile Version 0.2.6**. Sie unterstützt ausschließlich **KSA 2026.11.25.5949** unter Windows x64 mit den geprüften Datei-Hashes. Als Loader wird **StarMap 0.5.4** verwendet.

**Übersetzungsprüfung und Englischmodus:** Der Autor hat persönlich nur die vereinfachte chinesische Übersetzung bestätigt. Japanisch, Russisch, Deutsch, Französisch, Italienisch, Spanisch und brasilianisches Portugiesisch wurden von GPT im KSA-Kontext mit KSP-Fachbegriffen als Referenz übersetzt und geprüft; eine unabhängige muttersprachliche Prüfung steht aus. Erste japanische Texte stammen teilweise aus dem unter MIT lizenzierten KsaUiLanguages; die Urheberangaben bleiben erhalten. Im Englischmodus erscheinen die ursprünglichen KSA-Texte und das vom Mod ergänzte Menü `Language`. Die 11 dynamischen Vorlagen dienen der mehrsprachigen Ausgabe und dem Rückgriff auf das Original, sie bedeuten keine 11 umgeschriebenen englischen Spieltexte.

**Chinesische Ausgabe:** [KSA Chinese / KSA-CHINESE](https://github.com/kuxiaowo/KSA-CHINESE), ID `KsaChinese`, bietet Englisch und vereinfachtes Chinesisch. Aktuell ist [v0.1.10](https://github.com/kuxiaowo/KSA-CHINESE/releases/tag/v0.1.10), Standardarchiv `KsaChinese-0.1.10.zip`, für die geprüften Windows-x64-Dateien von KSA 2026.11.25.5949 und StarMap 0.5.4. Es gibt einen eigenen [Borea-Eintrag](https://github.com/KSAModding/content-index/blob/main/listings/KsaChinese.toml). Babel ist die eigenständige Mod mit neun Sprachen und ID `KsaBabel`. Beide Mods nicht im selben Profil aktivieren.

0.2.4 ergänzt 265 Einträge für KSA 5801: Weltraumwetter und CME, HDR, Besatzungsdosis, Erholung und Ruhestand, Abschirmung und Druck sowie 156 Änderungsnotizen. Alle neuen Übersetzungen einschließlich Chinesisch wurden im Kontext durch KI geprüft; eine persönliche Bestätigung des Autors oder unabhängige muttersprachliche Prüfung liegt nicht vor. Die frühere Bestätigung gilt nur für den älteren chinesischen Umfang. Laufzeitnachweise und Grenzen stehen im Bericht zu 0.2.4. [0.2.4](../../reports/0.2.4-5801适配与验证.md)

## Sprachen und Umfang

English · 简体中文 · 日本語 · Русский · Deutsch · Français · Italiano · Español · Português (Brasil)

Die sieben zusätzlichen Sprachen enthalten jeweils **5.051 Einträge** aus dem bereits geprüften Umfang der chinesischen Übersetzung sowie **11 dynamische Vorlagen**. Für Englisch wird der Originaltext des Spiels verwendet. Ein vollständiger Satz dieser Einträge bedeutet **keine vollständige Übersetzung des gesamten Spiels**. Die neuen Übersetzungen wurden mithilfe von KI im Kontext geprüft, **aber nicht unabhängig von Muttersprachlern abgenommen**. Ältere Änderungsprotokolle, Texte nativer Bibliotheken und Fehlermeldungen, Schrift auf Texturen und einige Zustände der Benutzeroberfläche liegen weiterhin außerhalb des geprüften Umfangs. Schmale Bedienelemente und andere Auflösungen benötigen weitere Sichtprüfungen.

Der aktuelle Umfang umfasst die Benutzeroberfläche, Hinweise, Bauteile, Stoffe und ihre Phasen, Instrumente sowie einen Teil der Aktualisierungstexte. Modellbezeichnungen, Einheiten, Platzhalter, Ressourcen-, Bedien- und Spielstand-IDs, Enum-Werte und selbst vergebene Namen bleiben erhalten. Unbekannte Spielversionen werden aus Sicherheitsgründen abgelehnt; bei fehlender Übersetzung erscheint der Originaltext. Die Teilmenge von Noto Sans SC enthält die erfassten Zeichen, garantiert jedoch weder beliebige selbst vergebene Namen noch sämtliche regionalen japanischen Glyphenformen.

## Installation

Lade das Paket unter [KSA Babel Releases](https://github.com/kuxiaowo/KSA-Babel/releases) herunter. Die Pakete der Version 0.2.6 sind stabile Veröffentlichungen.

- **StarMap/Borea bereits vorhanden:** Verwende `KsaBabel-0.2.8.zip`. Lege den darin enthaltenen Ordner `KsaBabel` im Verzeichnis `mods` des gewählten Profils ab und aktiviere den Mod. Siehe [Standardinstallation](../../README-生态安装.md).
- **Paket mit Launcher:** Entpacke `KsaBabel-0.2.8-6121-Portable.zip` in den Ordner mit `KSA.exe` und starte anschließend `KsaBabel/KsaBabelLauncher.exe`. Siehe [Installation des portablen Pakets](../../README-便携Mod.md). Benötigt wird die .NET 10 x64 Runtime.

Ab 0.2.1 lauten Mod-ID, Installationsverzeichnisse und Archivpräfix **`KsaBabel`**. Die Plugin-Assembly heißt `KsaBabel.dll`, der portable Launcher liegt unter `KsaBabel/KsaBabelLauncher.exe`. Die Spracheinstellung wird in `KsaBabel/settings.json` des aktuellen Profils gespeichert. Beim ersten Start wird nur dann ein gültiger `locale`-Wert aus der alten Datei `KsaChinese/settings.json` desselben Profils übernommen, wenn die neue Einstellungsdatei noch nicht existiert. Vorhandene neue Einstellungen werden nicht überschrieben und die alte Datei bleibt unverändert.

**Deaktiviere zuerst den alten Mod:** Babel verweigert die Aktivierung, solange `KsaChinese` aktiviert ist. Aktiviere nur eine Babel-Kopie und behalte nicht gleichzeitig `Content/KsaBabel` und `mods/KsaBabel` im Profil. Sichere vorhandene Profile vor dem Umstieg. Persönliche Spielstände sind nicht enthalten und werden nicht automatisch verschoben; beim Einstellungsimport werden keine anderen Profile durchsucht.

Die [Ankündigung auf Ahwoo](https://forums.ahwoo.com/forums/kitten-space-agency/mod-releases/ksa-babel-0-2-1-nine-language-localization-preview-for-ksa-5638.1454/) ist veröffentlicht; [Borea-Katalog-PR #227](https://github.com/KSAModding/content-index/pull/227) wurde zusammengeführt. Den Stand der Release-Verarbeitung und der Prüfung des öffentlichen Snapshots dokumentiert der [Veröffentlichungsbericht](../../reports/community-publication-20261024.md). Der bestehende KsaChinese-Eintrag und die Version v0.1.8 gehören zum separaten Projekt für Chinesisch. KSA Babel 0.2.4 ist eine stabile Veröffentlichung im Standardkanal stable. Die sieben zusätzlichen Übersetzungen benötigen weiterhin eine unabhängige muttersprachliche Prüfung.

Beim Wechsel über Borea zuerst das Profil sichern und den alten Mod KsaChinese aus der Instanz entfernen, dann Babel installieren. Der Katalogkonflikt blockiert die Installation auch bei deaktiviertem altem Mod. Die Profildaten dabei behalten.

## Bauen und prüfen

Verwende das .NET 10 SDK, eine rechtmäßig installierte Kopie der exakt unterstützten Spielversion und [StarMap 0.5.4](https://github.com/StarMapLoader/StarMap/releases/tag/0.5.4). Lege die Loaderdateien unter `.tools/StarMap-0.5.4` ab oder übergib ihren Pfad mit `-LoaderDir`. Die Skripte benötigen Python 3; bevorzugt wird conda.

```powershell
python scripts/build_multilingual.py --check
.\scripts\build.ps1 -GameDir 'D:\Games\Kitten Space Agency' -Validate
python scripts/package_mod.py
python scripts/package_portable.py
```

Statt mit `-GameDir` lässt sich der lokale Spielpfad auch über `KSA_GAME_DIR` festlegen. Spielbinärdateien, `.tools`, lokale Profile und Buildausgaben werden von Git ignoriert. Ein frischer Klon enthält weder das Spiel noch den Loader, den Decompiler, die Eingabedaten für Audits oder KSP-Referenzwörterbücher. Optionale historische Auditskripte benötigen separat vorbereitete lokale Eingabedaten.

Die Übersetzungsentscheidungen stehen in `translations/multilingual/<locale>/*.jsonl`. `build_multilingual.py` prüft IDs, Herkunft, Prüfstatus, Platzhalter und Markup anhand der geprüften Ausgangsdaten; unvollständige oder veraltete Pakete werden abgelehnt. Auch das Erstellen eines Veröffentlichungspakets setzt eine passende, erfolgreiche lokale Buildprüfung und seither unveränderte Quellen und Ressourcen voraus. Die CI prüft Daten und Schriften ohne installierte Spielkopie. Sie kann weder die Kompilierung mit dem lizenzierten Spiel noch eine Abnahme im Spiel durchführen.

Die erzeugte Schrift ist bereits enthalten. Zum erneuten Erstellen werden fontTools und `.tools/NotoSansSC-variable.ttf` benötigt. Dessen SHA-256 muss mit der Angabe in [FONT-SOURCE](../../assets/KsaBabel/FONT-SOURCE.txt) übereinstimmen. Änderungen an der Ausgangsschrift müssen geprüft werden. Angaben zur eindeutigen Identifizierung des StarMap-Downloads und die Lizenzen der Drittanbieter stehen in [THIRD_PARTY](../../THIRD_PARTY.md).

## Nachweise und Mitarbeit

- [Umfang und Prüfung der neun Sprachen](../../reports/0.2.0-九语种翻译与验证.md)
- [Projektherkunft und Fingerabdrücke importierter Dateien](../../reports/project-origin.json)
- [Hinweise zur Projektmigration und Veröffentlichung](../../reports/KSA-Babel-项目迁移与公开验证.md)
- [ID- und Managerprüfung für 0.2.1](../../reports/0.2.1-独立ID与管理器验证.md)

Die Berichte zu 0.1.x beschreiben das ursprüngliche Projekt KSA Chinese und dessen frühere Builds. Sie bleiben als Herkunftsnachweise erhalten und belegen nicht, dass Babel bereits früher veröffentlicht oder in einen Katalog aufgenommen wurde. Die GUI-Nachweise beschränken sich auf die dokumentierte Testszene, Sprachwechsel, Screenshots der Einstellungen und des HUD sowie festgelegte Bildbereiche mit Zahlenanzeigen. Sie sind keine umfassende visuelle Abnahme.

Gib bei Übersetzungsvorschlägen die Sprache, den englischen Ausgangstext, den Kontext im Spiel und die vorgeschlagene Formulierung an. Eine Prüfung durch Muttersprachler ist besonders hilfreich. Entwicklung und Commits folgen dem Ablauf **`developing → pull request → main`**.

## Lizenz

Code und selbst verfasste Übersetzungen: **MIT**, unter Beibehaltung der Urheberrechtshinweise von KSA Chinese und KsaUiLanguages. Schrift: **SIL OFL 1.1**. Das portable Paket enthält StarMap und Harmony unter deren MIT-Lizenzen. Siehe [LICENSE](../../LICENSE), [LICENSES](../../LICENSES) und [THIRD_PARTY](../../THIRD_PARTY.md).

Spielinhalte von KSA und KSP, Originalwörterbücher, dekompilierte Quellen und persönliche Daten werden nicht weitergegeben. KSP diente lokal als Terminologiereferenz; sein vollständiges Wörterbuch ist weder Eingabedatensatz des Produkts noch Bestandteil der Veröffentlichung.
