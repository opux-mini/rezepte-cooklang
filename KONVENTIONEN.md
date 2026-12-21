# Schreibkonventionen für .cook-Dateien

Gegenstück zur `mealie-json-konvention.md`. Entstanden bei der Konvertierung der ersten Mealie-Rezepte (15.09.2026) — jede Regel geht auf einen echten Fall zurück, nicht auf Theorie.

## Mengen

**Dezimaltrennzeichen ist der Punkt, nie das Komma.** `@Knoblauchpulver{0.5%TL}`, nicht `{0,5%TL}`. Cooklang kennt Punkt-Dezimalzahlen und Brüche (`1/2`); das deutsche Komma ist nicht spezifiziert und würde beim Portionen-Skalieren vermutlich als Text durchgereicht. Gemischte Brüche (`1 1/4`) sind inzwischen spezifiziert, trotzdem bleibt es bei durchgängig Punkt, eine Regel ohne Sonderfälle (`1.25`, `0.75`).

**Bereiche als echter Bereich (seit 21.12.2026).** `~{30-40%Minuten} simmern lassen`, `@Knoblauch{2-3%Zehen}`. Bindestrich ohne Leerzeichen. Bereiche sind seit der aktuellen Spezifikation Zahlen: sie skalieren an beiden Enden und werden auf der Einkaufsliste addiert; Timer starten beim unteren Wert. Vorher stand der untere Wert im Timer und die Spanne als Klartext dahinter.

**Einkaufsmenge an die Zutat, Teilmenge in den Text.** Wenn im Schritt weniger verbraucht wird als eingekauft: `von der @Gemüsebrühe{500%ml} 320 bis 380 ml angießen`. Sonst stimmt die Einkaufsliste nicht.

**Menge unbekannt: leere Klammern.** `@schwarzer Pfeffer{}` statt eine Zahl zu erfinden.

## Zutatennamen

**Singular und kanonisch.** Cooklang hat keine Pluralbehandlung — `@Ei{4}` und `@Karotte{1}`, nicht mal „Ei" und mal „Eier", sonst stehen zwei Einträge auf der Einkaufsliste.

**Keine Modifikatoren im Namen.** Zubereitungs- und Sortenhinweise in Klammern direkt ohne Leerzeichen hinter der Zutat: `@Kreuzkümmel{1%TL}(gemahlen)` statt `@gemahlener Kreuzkümmel{1%TL}`; `@Kartoffel{1%kg}(vorwiegend festkochend)`. Deklinierte Formen im Namen erzeugen sonst drei Varianten derselben Zutat. Ohne Leerzeichen ist das die Kurzform der Spezifikation (Short-hand preparation): der Hinweis erscheint dann auch in der Zutatenliste. Bis 21.12.2026 stand er als Klartext mit Leerzeichen oder Komma dahinter.

**Optional mit `@?`, Alternativen als Hinweis.** `@?Chiliflocken{1%Prise}`, `@Panko{70%g}(ersatzweise Semmelbrösel)`. Optionale Zutaten werden in der Zutatenliste markiert und stehen nicht automatisch auf der Einkaufsliste; optionales Gerät entsprechend `#?Spritzschutz{}`. Bis 21.12.2026 stand `(optional)` als Klartext.

**Gleiche Zutat mehrfach einfach an jeder Stelle nennen.** `@Mehl{400%g}` im Spätzleteig und `@Mehl{30%g}` in der Einbrenne: Cooklang summiert das für die Einkaufsliste auf 430 g. In Mealie standen dafür zwei getrennte Zeilen mit Notiz.

## Struktur

**Abschnitte mit `== Name ==`.** Ersetzt den Mealie-Workaround, Zwischenüberschriften mit Doppelpunkt in den Schritt-Text zu schreiben. Auch dort anwenden, wo Mealie die Überschrift als eigenen leeren Schritt geführt hat (Plov).

**Ein Absatz = ein Schritt.** Leerzeile trennt.

**Notizen mit `>`** für alles, was kein Arbeitsschritt ist: Warnungen, Richtwerte, Tipps. Die Rezeptbeschreibung steht seit 21.12.2026 als `description` im Frontmatter. In Notizen ist sparsames Markdown erlaubt (`**fett**`, `*kursiv*`, `[Text](URL)`); CookCLI 0.42 zeigt es noch als Rohtext.

**Kochgeschirr mit `#`**, mehrteilige Namen immer mit `{}`: `#weiten Topf{}`. Mealies Tools-Feature bleibt weiter ungenutzt — in Cooklang steht das Gerät ohne Zusatzaufwand im Fließtext.

**Temperaturen, Ofeneinstellungen, Maße** haben kein eigenes Element: Klartext (`auf 200 °C Umluft vorheizen`, `4 cm große Stücke`).

## Metadaten (YAML-Frontmatter)

Belegt sind `title`, `servings`, `prep time`, `cook time`, `description`, `source`, `tags` (kanonische Schlüssel der Cooklang-Konventionen; bis 21.12.2026 `prep_time`/`cook_time` und die Beschreibung als Notiz). Zeiten im Format `HhMm`: `20m`, `1h30m`. Die Mealie-Kategorie wandert als **erster Tag** mit (`tags: [Hauptgericht, Lamm, Usbekisch]`), da Cooklang Kategorie und Tag nicht trennt.

**Dateiname = Rezepttitel**, da die Apps danach sortieren und suchen.

## Was beim Wechsel verloren geht

Kein Cooklang-Gegenstück haben: **Bewertung** (`rating`, z. B. 5 bei den Nuggets), **lastMade** sowie die **Trennung von Kategorie und Tag**. Bilder gehen über die Konvention `Titel.jpg` neben `Titel.cook`. Wenn sich diese Felder im Alltag als wichtig erweisen, ist das ein Argument für Mealie — bitte während der Testphase bewusst beobachten.

## Beobachtung aus der Migration

Der Plov-Export zeigt Mealie-Parserschaden: Bei Kreuzkümmel (`1.25`) und Koriander (`0.75`) fehlt die Einheit komplett, die Anzeige liest sich als „1 ¹/₄ Kreuzkümmel". Beim Konvertieren als `%TL` ergänzt — **bitte gegenprüfen**. Bei Chiliflocken war die Menge ebenfalls einheitenlos (`1`), dort steht jetzt bewusst nichts. Solche Fälle können in Cooklang nicht entstehen, weil es keinen Import-Parser gibt: Was dasteht, ist was geschrieben wurde.

## Struktur: Vorbereiten zuerst (seit 08.11.2026)

**Erster Abschnitt ist immer `== Vorbereiten ==`.** Alles, was vor dem ersten Erhitzen passiert — waschen, schälen, schneiden, abmessen, Teig oder Panade anrühren, Ofen vorheizen — steht dort; erst danach folgen die Kochabschnitte. Bei vielen Zutaten nach Komponenten in mehrere Absätze gruppieren (Gemüse, Fleisch, Teig), aber alles innerhalb des Abschnitts. Timer gehören nicht ins Vorbereiten, außer für Wartezeiten ohne Hitze (Teig ruhen, einweichen, marinieren).

**Zutaten dort taggen, wo sie zuerst in die Hand genommen werden** — meist im Vorbereiten. Danach Klartext („die Zwiebelwürfel", „das Fleisch"). Was direkt aus der Packung in den Topf geht (Öl, Salz, Gewürze, Brühe, Sahne), wird im Kochschritt getaggt. Jede Zutat insgesamt genau einmal mit der Einkaufsmenge; Teilmengen wie bisher.

## Kanonische Namen (Stand der Konvertierung vom 08.11.2026)

Festgelegt, damit die Einkaufsliste über alle Rezepte einen Eintrag pro Zutat zeigt:

- Zählbares im Singular, auch bei Gewichtsangabe: `@Kartoffel{1%kg}`, `@Karotte{250%g}`, `@Tomate{400%g}`, `@Kirschtomate{200%g}`, `@Champignon{400%g}`, `@Zwiebel{2}`. Sammelbegriffe im üblichen Plural: `@Erbsen`, `@Rosinen`, `@Pinienkerne`, `@Tellerlinsen`, `@Cornflakes`.
- `@Karotte` statt Möhre, `@Muskatnuss` statt Muskat, `@Mehl` statt Weizenmehl, `@Hähnchenbrustfilet` statt Hähnchenbrust, `@Hähnchenschenkel` statt Hähnchenschlegel, `@Öl` statt Pflanzenöl, `@passierte Tomaten` statt Tomatenpassata, `@Pfeffer{}(schwarz)` statt `@schwarzer Pfeffer`, `@Paprika{1}(rot)` statt `@rote Paprika`, `@Petersilie{}(glatt)`, `@Paprikapulver{1%TL}(edelsüß)`.
- Knoblauch durchgängig `@Knoblauch{N%Zehen}`, auch bei einer Zehe. Gerät: `#Heißluftfritteuse{}`.

## Kennzeichnung ergänzter Mengen

Rezepte, die aus Prosa ohne feste Mengen übernommen wurden, tragen direkt unter dem Frontmatter die Notiz `> Mengen ergänzt, noch nicht gekocht — beim ersten Mal prüfen.` Nach dem ersten Kochen die Notiz entfernen oder die Mengen korrigieren.

## Zeitangaben im Frontmatter

CookCLI 0.40 meldete bei `prep_time: 30 Minuten` „Unsupported value" und behielt den Text nur als Zeichenkette. Seit 21.12.2026 stehen die Zeiten als `prep time: 30m` / `cook time: 1h30m`; CookCLI 0.42 erkennt sie als Dauer und zeigt die Gesamtzeit an.

## Anpassung an die Cooklang-Spezifikation (21.12.2026)

Alle Rezepte wurden auf die aktuelle Spezifikation (github.com/cooklang/spec) umgestellt: kanonische Zeitschlüssel, `description`, Hinweise als Kurzform, `@?` für Optionales, echte Timer-Bereiche. Zutaten und Mengen sind dabei unverändert geblieben (mit CookCLI 0.42 vorher/nachher verglichen).

**Feste Mengen mit `=`**, wenn eine Menge beim Skalieren nicht mitwachsen soll, etwa pro Packung oder pro Form: `@Trockenhefe{=1%Packung}`, `@Lorbeerblatt{=2}`. Nicht für normal mitwachsende Gewürze.
