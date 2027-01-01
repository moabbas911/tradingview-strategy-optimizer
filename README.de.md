# Trading Strategy Optimizer: Strategie-Optimierer für TradingView

[English](README.md) · **Deutsch**

**Backtesten und optimieren Sie die Pine-Script-Strategie auf Ihrem TradingView-Chart, und prüfen Sie dann, ob die besten Einstellungen halten oder nur Glück hatten.** Eine kostenlose Browser-Erweiterung für Chrome, Edge und Firefox, auch auf Deutsch.

### [➜ Kostenlos zu Chrome hinzufügen](https://chromewebstore.google.com/detail/pjgikffklocmefghdipdiidfebgbklon?hl=de) · [Version für Firefox](https://addons.mozilla.org/firefox/addon/trading-strategy-optimizer/)

[Website](https://moabbas911.github.io/de/) · [Schnellstart](https://moabbas911.github.io/de/start) · [Video](https://youtu.be/-gUqxCZSI7I)

<img src="images/result-de.png" width="720" alt="Die Ergebniskarte des Trading Strategy Optimizer: empfohlene Einstellungen, drei Prüfungen und die Warnung, dass das Ergebnis wahrscheinlich Glück ist">

*Ein Lauf mit erfundenen Daten. Die schönsten Einstellungen sind durch eine Prüfung gefallen. Das Panel sagt das, statt Ihnen nur die Zahl zu zeigen.*

## Was die Erweiterung macht

Sie haben eine Strategie auf dem Chart und einige Einstellungen: Längen, Schwellen, Stops. Alle Kombinationen von Hand zu testen, kostet einen Abend. Diese Erweiterung übernimmt das:

1. Sie liest die Strategie, die schon auf Ihrem Chart liegt, und findet ihre Einstellungen. Sie müssen nichts beschreiben.
2. Sie haken an, was getestet werden soll, und legen für jede Einstellung einen Bereich fest.
3. Sie führt die Backtests auf TradingView aus und ordnet jedes Ergebnis ein.
4. Ihr Chart ist danach genau wie vorher. Es ändert sich nichts, bis Sie **Auf Chart anwenden** drücken.

Sortieren können Sie nach jeder Zahl im Strategiebericht von TradingView (Nettogewinn, Profitfaktor, maximaler Drawdown, Sharpe, Sortino, Gewinnquote und mehr, für alle Trades, nur Long oder nur Short) oder nach einer eigenen Formel. Filter schließen Ergebnisse aus, die Sie nie handeln würden, zum Beispiel „mindestens 40 Trades“ oder „höchstens 25 % Drawdown“.

<img src="images/setup-de.png" width="720" alt="Auswahl der Kennzahl und der Bereiche für jede Einstellung der Strategie">

## Ist der Sieger echt oder nur Glück?

Wer genug Einstellungen testet, findet immer eine, die zufällig glänzt. Vier Prüfungen suchen genau danach:

- **Out-of-Sample-Test.** Das letzte Viertel Ihrer Daten bleibt aus der Suche heraus. Danach wird der Sieger darauf getestet.
- **Plateau-Prüfung.** Sie testet die Einstellungen direkt neben dem Sieger noch einmal. Wenn 17 funktioniert, 16 und 18 aber einbrechen, ist das ein Ausreißer und kein Vorteil.
- **Monte Carlo.** Die Trades werden 400-mal neu gemischt. So sehen Sie, wie schlimm der Drawdown hätte werden können.
- **Overfitting-Prüfung.** Über alles hinweg, was getestet wurde: Haben die gut platzierten Einstellungen auch auf den Daten überzeugt, die sie nie gesehen haben?

Das Ergebnis bekommen Sie als einen Satz pro Prüfung und als Urteil in klaren Worten. Die ersten drei Prüfungen gehören zu Pro; die vierte gibt es in einfacherer Form auch kostenlos.

## Der erste Lauf

1. [Fügen Sie die Erweiterung hinzu](https://chromewebstore.google.com/detail/pjgikffklocmefghdipdiidfebgbklon?hl=de) und laden Sie TradingView-Tabs neu, die schon offen waren.
2. Öffnen Sie einen Chart mit einer **Strategie**. Ein Indikator reicht nicht: TradingView muss einen Strategiebericht anzeigen (früher hieß er Strategietester).
3. Klicken Sie unten rechts im Chart auf **Optimizer**.
4. Haken Sie zwei oder drei Einstellungen an, prüfen Sie die Bereiche und drücken Sie **Optimierung starten**.

Der [Schnellstart](https://moabbas911.github.io/de/start) zeigt dieselben Schritte ausführlicher.

## Kostenlos und Pro

| | Kostenlos | Pro |
| --- | --- | --- |
| Zahlen zum Sortieren | alle | alle |
| Backtests pro Lauf | 100 | unbegrenzt |
| Backtests gleichzeitig | 1 | bis zu 16, soweit Ihr TradingView-Tarif es erlaubt |
| Suchmethoden | Bayes (TPE), Zufall, Brute Force | diese und vier weitere |
| Ergebnisfilter | 1 | 12 |
| Out-of-Sample-, Plateau- und Monte-Carlo-Prüfung | – | ja |
| Export als CSV und JSON, Excel-Vorlagen | – | ja |
| Preis | kostenlos, ohne Konto | 10,89 US$ im Monat oder 108,92 US$ im Jahr, 7 Tage gratis testen |

## Anleitungen

- [So machen Sie einen Backtest auf TradingView](https://moabbas911.github.io/de/backtest-tradingview), und was Sie prüfen sollten, bevor Sie dem Ergebnis trauen
- [Eine Pine-Script-Strategie optimieren, ohne sie zu überanpassen](https://moabbas911.github.io/de/optimize-without-overfitting)

## Bitte lesen

- **Die Regeln von TradingView.** Laut Hilfecenter erlaubt TradingView das Optimieren über Erweiterungen nicht und kann dafür Konten sperren. Das Risiko trägt das TradingView-Konto, das Sie benutzen. Das Panel weist vor jedem Lauf darauf hin.
- **Datenschutz.** Die kostenlose Version sendet nichts über Sie. Wenn Sie Pro aktivieren, wird Ihr Lizenzschlüssel bei Gumroad geprüft, dem Shop, der ihn verkauft hat. [Datenschutzerklärung](https://moabbas911.github.io/privacy/de)
- **Keine Anlageberatung.** Backtests beschreiben die Vergangenheit. Sie sagen nicht voraus, was kommt.
- **Unabhängig.** Die Erweiterung stammt nicht von TradingView und ist weder mit TradingView verbunden noch von TradingView empfohlen.

## Fragen und Fehlermeldungen

[Eröffnen Sie ein Issue](../../issues), auf Deutsch oder Englisch, und schreiben Sie, welchen Browser Sie benutzen und was Sie gesehen haben. Ihren Lizenzschlüssel lassen Sie bitte weg.

Diese Seite dient der Information und Hilfe. Der Quellcode der Erweiterung ist hier nicht veröffentlicht.

© 2026 Ai.Contento
