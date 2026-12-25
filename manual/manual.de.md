# Shopp-y Bedienungsanleitung

Shopp-y verwaltet deine Produkte, die Geschäfte, in denen es sie gibt, und eine Einkaufsliste. Die App meldet sich, wenn du in der Nähe eines Geschäfts bist, in dem du etwas kaufen kannst. Alles bleibt auf deinem Handy und an den Sicherungsorten, die du wählst.

Andere Sprachen: [English](manual.en.md) · [Français](manual.fr.md) · [Italiano](manual.it.md) · [Lëtzebuergesch](manual.lb.md)

## Erste Schritte

### Installieren und aktualisieren

Shopp-y ist nicht im Play Store. Installiere die APK der neuesten Version von der [Release-Seite](https://github.com/yank555-lu/shopp-y-releases/releases/latest). Android fragt einmal, ob Apps aus dieser Quelle installiert werden dürfen.

Danach aktualisiert sich die App selbst. Sie sucht beim Öffnen nach einer neuen Version (höchstens alle 3 Stunden) und einmal am Tag. Pro neuer Version erscheint einmal eine Benachrichtigung; ein Tipp darauf öffnet **Einstellungen > Updates & Info**, wo du sie herunterlädst und installierst. Dort kannst du auch selbst suchen oder die Suche ausschalten.

### Vom alten Shopp-y zum neuen wechseln

Shopp-y hat einen neuen internen Namen bekommen und ist für Android deshalb eine andere App. Ein altes Shopp-y kann sich nicht auf das neue aktualisieren: Das Update endet mit einem Fehler. Der Wechsel ist einmal pro Gerät nötig:

1. Im alten Shopp-y eine Sicherung machen (**Einstellungen > Sicherungen > Jetzt sichern**) und prüfen, dass dort „geprüft ✓" steht.
2. Das neue von der [Release-Seite](https://github.com/yank555-lu/shopp-y-releases/releases/latest) installieren. Jetzt sind beide Apps auf dem Handy; die neue ist am Anfang leer.
3. In der neuen diese Sicherung mit **Einer Datei...** wiederherstellen und prüfen, ob alles da ist.
4. Das alte Shopp-y deinstallieren. Bis dahin melden sich beide bei Geschäften.
5. In der neuen die Speicherorte mit ihren Passwörtern neu einrichten und Standort und Benachrichtigungen erlauben.

Gehen deine Sicherungen nur auf einen Server, dann kopiere zuerst die neueste Datei aufs Handy, oder richte diesen Speicherort in der neuen App ein und stelle von dort wieder her.

### Erster Start

Ein kurzer Rundgang (9 Seiten) erklärt das Wichtigste: Geschäfte, Produkte, die Liste, automatisches Kaufen, Gesundheits-Check, Benachrichtigungen, Einstellungen und Sicherungen. Auf der Seite über Benachrichtigungen sind zwei Knöpfe, um den Standort immer und Benachrichtigungen zu erlauben. Du kannst ihn jederzeit über **Einstellungen > Updates & Info > Rundgang anzeigen** wiederholen. Diese Anleitung öffnet sich über **Einstellungen > Updates & Info > Bedienungsanleitung**.

### Die vier Tabs

| Tab | Wofür |
| --- | --- |
| Liste | Was du kaufen musst, abgehakt beim Einkaufen |
| Produkte | Alles, was du kaufst, mit Foto, Einheit, Kategorie, Geschäften, Barcode und automatischem Kauf |
| Geschäfte | Wo du einkaufst, mit Standort und Benachrichtigungsbereich |
| Einstellungen | Aussehen, Verhalten der Liste, Benachrichtigungen, Katalog, Sicherungen, Updates |

Wische auf einem Tab nach links oder rechts, um zum nächsten oder vorherigen zu wechseln.

### Berechtigungen

| Berechtigung | Wofür | Ohne sie |
| --- | --- | --- |
| Standort (bei Nutzung) | Das Geschäft erkennen, in dem du bist, Entfernungen, „Geschäfte in der Nähe" | Listen zeigen alle Geschäfte, keine Entfernungen |
| Standort (immer) | Geschäfts-Benachrichtigungen und Entfernen beim Verlassen | Keine Geschäfts-Benachrichtigungen |
| Benachrichtigungen | Geschäfts-Benachrichtigungen, Update-Hinweise | Keine Benachrichtigungen |
| Unbekannte Apps installieren | Updates direkt aus der App installieren | Neue Versionen von Hand installieren |

Fotos aufnehmen und Barcodes scannen braucht keine Kamera-Berechtigung: Deine Kamera-App und die Google-Play-Dienste erledigen das und geben nur das Ergebnis zurück.

## Einkaufsliste

Der Tab Liste zeigt nur Produkte, die du als benötigt markiert hast, jeweils mit der gewünschten Menge. Was noch zu kaufen ist, steht oben; genommene Artikel rutschen blass in einen Bereich darunter, bis sie entfernt werden.

### Geschäft wählen

Das Feld **Geschäft** oben filtert die Liste:

- **Alle Geschäfte** zeigt alles.
- **Geschäfte im Umkreis von xx km** zeigt nur Artikel aus Geschäften innerhalb der Entfernung aus den Einstellungen (1 bis 200 km, Standard 10). Nur sichtbar, wenn das Handy seinen Standort kennt.
- **Ein einzelnes Geschäft** (nächstes zuerst, mit Entfernung) zeigt nur, was es dort gibt.

Beim Öffnen wählt die Liste das Geschäft, in dessen Bereich du gerade bist. Sonst wählt sie „Geschäfte im Umkreis von xx km", wenn dein Standort bekannt ist, und „Alle Geschäfte", wenn nicht. Öffnest du die Liste über eine Geschäfts-Benachrichtigung, zeigt sie dieses Geschäft. Betrittst du den Bereich eines Geschäfts oder kehrst dort in die App zurück, wechselt die Liste zu diesem Geschäft. Ein Geschäft bleibt in der Auswahl, solange es Artikel auf der Liste hat, auch schon genommene: Es verschwindet also nicht, wenn du den letzten Artikel nimmst. Produkte ohne Geschäft erscheinen nur unter „Alle Geschäfte".

### Abhaken

- **Tippe** auf einen Artikel, um ihn als genommen zu markieren. Sind noch mehrere übrig, fragt Shopp-y, wie viele du genommen hast, mit dem Kästchen „Die restlichen auf der Liste lassen" (standardmäßig an).
- **Tippe auf einen genommenen Artikel**, um ihn wieder auf „zu kaufen" zu setzen. Shopp-y fragt vorher nach, damit ein versehentliches Tippen nichts rückgängig macht; hast du mehrere genommen, wählst du auch, wie viele zurückgehen.
- **Lange drücken** öffnet das Produkt.
- Ein Produkt, das du in einem Geschäft nimmst, ist überall genommen.
- Jede Zeile zeigt das Foto, den Namen mit der Kategorie grau darunter (fehlt bei „Nach Kategorie gruppiert“, da die Überschrift sie schon nennt) und rechts die Menge mit dem Kurznamen der Einheit („1,5 kg") in einem abgerundeten Feld. Der Weblink ist auf der Produktseite (lange drücken).

### Scannen zum Abhaken

Der Scan-Knopf (unten rechts) liest einen Barcode mit der Kamera. Er durchsucht die ganze Liste, egal welches Geschäft gewählt ist.

| Du scannst | Was passiert |
| --- | --- |
| Ein Produkt auf der Liste | Abgehakt, wie beim Antippen |
| Ein schon genommenes Produkt | Ein kurzer Hinweis sagt es |
| Ein bekanntes Produkt, nicht auf der Liste | Ein Fenster fragt, wie viele du genommen hast, und fügt es schon abgehakt hinzu. Bist du im Bereich eines Geschäfts, das es noch nicht führt, wird „Auch erhältlich bei (Geschäft)" angeboten (angehakt) |
| Ein unbekannter Barcode | Bietet an, ein neues Produkt anzulegen: Barcode eingetragen, in Open Food Facts nachgeschlagen und das Geschäft, in dem du bist, schon angehakt |

### Sortieren und gruppieren

Der Sortier-Knopf bietet **Kategorie**, **Nach Kategorie gruppiert** und **Name**. Gruppiert zeigt einklappbare Kategorie-Überschriften mit Anzahl; in diesem Modus erscheint oben der Knopf „Alle zuklappen / aufklappen". Die Start-Sortierung stellst du unter **Einstellungen > Ansicht > Standard-Sortierung** ein; eine Wahl im Tab gilt, bis die App geschlossen wird. Gruppierte Ansichten können mit allen Kategorien aufgeklappt oder zugeklappt starten.

### Genommene Artikel entfernen

Genommene Artikel verschwinden von der Liste (die Produkte bleiben im Katalog):

- jeden Tag zu einer festen Zeit (Einstellungen, Standard 04:00),
- wenn du den Bereich eines Geschäfts verlässt (Einstellungen, braucht Standort immer),
- oder sofort mit dem Entfernen-Knopf oben.

## Produkte

Der Tab Produkte ist dein Katalog: alles, was du je kaufst, ob es auf der Liste steht oder nicht.

### Die Produktliste

- Jede Zeile zeigt das Foto (oder das Kategorie-Symbol), die Einheit („pro Packung", oder „je 300 g", wenn das Produkt eine übliche Menge hat) und, wenn automatisch kaufen an ist, den Plan („1 Packung alle 15 Tage").
- Der Filter **Geschäft** oben zeigt nur die Produkte eines Geschäfts, der Geschäfte in der Nähe („Geschäfte im Umkreis von xx km", Standard) oder **Alle Geschäfte**. Er startet auf dem Geschäft, in dem du bist, wie der Tab Liste. Die Suche durchsucht immer alle Produkte.
- Der Einkaufswagen-Knopf rechts setzt die **übliche Menge** des Produkts auf die Einkaufsliste (1, außer du stellst eine andere ein, z. B. 300 g), und **+ / -** geben so viel dazu oder nehmen es weg. Darunter verschwindet das Produkt von der Liste. Tippe auf die Zahl, um sie einzugeben. Bis 9999; Einheiten mit „Mengen mit Nachkommastellen" erlauben auch 1,5 oder 0,25. Bei Einheiten mit „Mengen nur eintippen" (z. B. Gramm) öffnet der Einkaufswagen direkt das Eingabefenster, und es wird nur die Zahl angezeigt, ohne + / -; tippe darauf, um sie zu ändern.
- Eine rote Zeile **Fehlt: ...** markiert Produkte ohne Geschäft, Einheit oder Kategorie.
- **Sortieren** nach Kategorie (einklappbare Überschriften mit Anzahl, plus „Alle zuklappen / aufklappen") oder nach Name.
- **Suchen** (Lupe) findet Name, Barcode, Kategorie, Einheit und Geschäftsnamen, ohne auf Groß- und Kleinschreibung oder Akzente zu achten. Mehrere Wörter grenzen ein: „cactus milch" findet Milch, die es bei Cactus gibt.

### Die Produktseite

Ein Tipp auf ein Produkt öffnet seine Seite zum Lesen: Foto, ein Zähler „Auf der Einkaufsliste", Kategorie, Einheit, übliche Menge, der automatische Kaufplan mit dem nächsten Datum, Barcode, die Geschäfte, in denen es das gibt, der Bereich **Gesundheit** (siehe Gesundheits-Check) und ein Knopf **Link öffnen**. Der Stift öffnet die Bearbeitung. Tippe auf das Foto, um es im Vollbild zu sehen: mit zwei Fingern zoomen, doppelt tippen, um eine Stelle zu vergrößern (und noch einmal, um zurückzugehen), und mit dem runden Zurück-Knopf oder durch Herunterziehen des Fotos schließen. Nach unten wischen schließt auch die Seite, aber nur, wenn sie zu Beginn schon ganz oben war; nach oben scrollen hält oben einfach an.

### Anlegen und bearbeiten

Mit **+** legst du ein Produkt an. Felder:

| Feld | Hinweise |
| --- | --- |
| Barcode (EAN) | Scannen oder eintippen, dann **Nachschlagen** in Open Food Facts (und den Schwester-Datenbanken für Kosmetik, Tierfutter und andere Produkte) |
| Foto | **Foto aufnehmen** mit der Kamera oder eins vom Handy auswählen |
| Name | Pflichtfeld |
| Kategorie | Deine eigenen Kategorien, jede mit Symbol |
| Einheit | Flasche, Packung, kg ... deine eigene Liste. Unter Einstellungen > Katalog > Einheiten „Mengen mit Nachkommastellen (z. B. 1,5)" für kg oder l ankreuzen; andere bleiben ganze Zahlen. Der **Kurzname** einer Einheit (bis 3 Zeichen, z. B. kg, St.) steht auf der Liste neben der Menge. „Mengen nur eintippen" ankreuzen, wo + / - wenig Sinn haben (z. B. Gramm) |
| Übliche Menge | Was der Einkaufswagen-Knopf auf die Liste setzt und + / - dazugeben oder wegnehmen, z. B. 300 g Fleisch. Standard 1 |
| Automatisch kaufen | Siehe unten |
| Weblink | Für Produkte, die du online kaufst |
| Erhältlich bei | Ein Geschäft im Auswahlfeld wählen (nächstes zuerst) und **+** tippen; für jedes Geschäft wiederholen, das es führt. Der Mülleimer entfernt ein Geschäft |
| Gesundheit | Zucker, Salz, Fett, gesättigte Fettsäuren, Getränk, Allergene, Spuren, Zusatzstoffe. Vom Nachschlagen ausgefüllt; von Hand ergänzen oder korrigieren (siehe Gesundheits-Check) |

Bei einem neuen Produkt füllt das Nachschlagen leere Felder sofort, und ein Fenster listet die Felder auf, in denen schon etwas anderes steht. Bei einem vorhandenen Produkt listet das Fenster jede Änderung auf, auch die Gesundheitsdaten, mit altem und neuem Wert (leere Felder zeigen „–“). Von Hand geänderte Felder sind zunächst nicht angehakt, die anderen schon. Abbrechen behält deine Werte; der Barcode selbst bleibt immer erhalten. Bei Produkten mit Barcode erscheinen von Hand geänderte Werte in der Akzentfarbe mit einem kleinen Kritzel-Stift (Fotos bekommen einen dünnen Rahmen), auf der Bearbeiten-Seite und der Produktseite; ein Hinweis „manuell eingegeben“ unten erklärt das Zeichen. Produkte, deren Barcode Open Food Facts nicht kennt, bekommen keine Markierungen; ihre Seite zeigt „Nicht in Open Food Facts“ unter dem Barcode, und die wöchentliche Aktualisierung prüft weiter. Übernimmst du einen Wert wieder aus Open Food Facts, verschwindet die Markierung.

Fotos werden auf höchstens 1024 Pixel verkleinert und als JPEG gespeichert, damit sie wenig Platz brauchen. Gespeichert wird erst mit dem Häkchen; gehst du mit ungespeicherten Änderungen zurück, fragt die App, ob sie verworfen werden sollen (auch bei Geschäften, Kundenkarten und Backup-Zielen). Der Mülleimer löscht das Produkt und bringt dich zur Liste zurück.

### Automatisch kaufen

Automatisch kaufen setzt ein Produkt nach Plan auf die Liste, zum Beispiel einen Sensor alle 15 Tage.

- Stelle **Alle** (eine Zahl), den **Zeitraum** (Tage, Wochen, Monate, Jahre), die **Menge pro Mal** und den **nächsten Kauf** ein.
- An diesem Tag kommt das Produkt auf die Liste. Das nächste Datum ist das vorige plus der Zeitraum, egal wann du es wirklich gekauft hast.
- Steht es am nächsten Datum noch auf der Liste, wird die Menge addiert.
- Ändere das nächste Datum, um den Plan neu auszurichten, zum Beispiel wenn du etwas früher ersetzt hast.

## Geschäfte

Ein Geschäft hat einen Namen, eine Adresse, einen Punkt auf der Karte und einen Bereich darum. Der Bereich steuert die Benachrichtigungen, das Erkennen des Geschäfts, in dem du bist, und das Entfernen beim Verlassen.

### Die Geschäftsliste

- Jede Zeile zeigt die Adresse und wie weit das Geschäft entfernt ist (Luftlinie). Eine durchgestrichene Nadel heißt: noch kein Standort.
- **Sortieren** nach Entfernung (Standard), Name oder Adresse.
- **Suchen** findet Name und Adresse.

### Ein Geschäft anlegen und bearbeiten

1. Tippe auf **+** (oder auf den Stift auf der Seite eines Geschäfts).
2. Nutze **Geschäft finden** auf OpenStreetMap: Tippe einen Namen ein, um in deiner Umgebung zu suchen, oder tippe auf den Standort-Knopf für Geschäfte in deiner Nähe. Ein Treffer füllt Name, Adresse und Position aus.
3. Oder trage alles von Hand ein: Adresse eintippen oder auf der Karte an die Stelle des Geschäfts tippen (sie öffnet an deiner Position oder am Standard-Kartenbereich aus den Einstellungen), dann den Mittelpunkt zum Eingang ziehen.
4. Bereich einstellen: den Radius-Griff auf der Karte ziehen oder den Schieberegler nutzen (30 bis 2000 m, Standard 150 m).
5. Optional eine **Notiz** schreiben, etwa Öffnungszeiten oder eine Telefonnummer. Ist dieses Geschäft in der Liste gewählt, zeigt ein (i)-Knopf oben die Notiz.
6. Optional die **Kundenkarte** des Geschäfts wählen. **Karte anzeigen, wenn ich hier bin** schaltet sich dabei von selbst ein; schalte es aus, wenn du es nicht willst (siehe Kundenkarten).
7. Optional ein Foto hinzufügen (aufnehmen oder auswählen) und **Benachrichtigungen** ausschalten, wenn du von diesem Geschäft keine willst.
8. Mit dem Häkchen speichern.

Die Karten zeigen deinen Standort als blauen Punkt in einem hellblauen Kreis, so groß wie die Genauigkeit des Standorts. Der Knopf unten rechts bringt die Karte zu deinem Standort.

Die Karte hat einen Vollbild-Knopf. Der Mülleimer löscht das Geschäft und bringt dich zur Liste zurück; die Produkte bleiben, sie verlieren nur dieses Geschäft.

### Die Seite eines Geschäfts

Ein Tipp auf ein Geschäft öffnet seine Seite: Foto, die Notiz, Adresse, Entfernung, eine Karte (antippen, um mit einer beliebigen Karten-App hinzunavigieren) und ob Benachrichtigungen an sind, mit der Größe des Bereichs. Tippe auf das Foto, um es im Vollbild zu sehen: mit zwei Fingern zoomen, doppelt tippen, um eine Stelle zu vergrößern (und noch einmal, um zurückzugehen), und mit dem runden Zurück-Knopf oder durch Herunterziehen des Fotos schließen. Nach unten wischen schließt auch die Seite, aber nur, wenn sie zu Beginn schon ganz oben war; nach oben scrollen hält oben einfach an.

Hat das Geschäft eine Kundenkarte, zeigt die Seite sie mit Barcode und Nummer (antippen für Vollbild) und ob die Karte im Bereich angezeigt wird.

**Produkte in diesem Geschäft** öffnet den Tab Produkte, gefiltert auf dieses Geschäft, mit seinen + / - Knöpfen. So füllst du die Liste schon zu Hause.

## Geschäfts-Benachrichtigungen

Betrittst du den Bereich eines Geschäfts, das etwas von deiner Liste führt, zeigt Shopp-y „x Artikel zu kaufen". Ein Tipp darauf öffnet die Liste für dieses Geschäft.

- Benachrichtigungen brauchen Standort **immer** und erlaubte Benachrichtigungen. **Einstellungen > Einkaufen** zeigt beides und führt zur passenden Android-Seite. Fehlt etwas, steht in den Einstellungen unter **Einkaufen** „Geschäfts-Benachrichtigungen funktionieren nicht“, und die Liste zeigt eine Zeile: Tippe darauf, um es zu beheben, oder schließe sie, wenn du keine Benachrichtigungen willst. Dasselbe passiert, wenn der Standort am Handy ausgeschaltet ist.
- Jedes Geschäft hat einen eigenen Benachrichtigungskanal, so kannst du Ton und Wichtigkeit in Android einstellen (**Einstellungen > Einkaufen > Geschäfts-Benachrichtigungen > Ton und Wichtigkeit pro Geschäft**).
- Ein Geschäft mit ausgeschalteten **Benachrichtigungen** meldet sich nie.
- **Hinweis nur im Bereich anzeigen** (standardmäßig an) entfernt die Benachrichtigung, wenn du gehst oder dort nichts mehr zu kaufen ist. Aus: Sie bleibt, bis du sie wegwischst.
- **Benachrichtigung zurückholen, wenn weggewischt** (an, nur mit der Einstellung darüber) und **Kundenkarte zurückholen, wenn weggewischt** (an): Neuere Android-Versionen lassen jede Benachrichtigung wegwischen. Damit erscheint eine versehentlich weggewischte Benachrichtigung oder Karte sofort wieder, solange du im Geschäft bist. Die App prüft vorher deinen Standort: Bist du schon weg, verschwinden Benachrichtigung und Karte, als hättest du den Bereich verlassen. Änderst du Standort oder Bereich eines Geschäfts, prüft die App ebenfalls, wo du bist: außerhalb des neuen Bereichs verschwinden Benachrichtigung und Karte, innerhalb erscheinen sie. Im Bereich öffnet ein Tippen auf die Benachrichtigung die Liste und lässt sie stehen.
- **Beim Verlassen eines Geschäfts entfernen** entfernt beim Hinausgehen die genommenen Artikel dieses Geschäfts.

Benachrichtigungen sind nur so genau wie der Standort des Handys: Gib einem Geschäft einen Bereich von mindestens 100 bis 150 m.

## Kundenkarten

Bewahre deine Kundenkarten in Shopp-y auf und zeige sie an der Kasse, ohne im Portemonnaie zu suchen.

### Eine Karte hinzufügen

1. Öffne **Einstellungen > Katalog > Kundenkarten** und tippe auf **+**.
2. Gib der Karte einen Namen (zum Beispiel die Ladenkette).
3. Tippe auf den Scan-Knopf im Feld **Kartennummer** und richte die Kamera auf den Barcode der Karte. Nummer und Barcode-Typ werden ausgefüllt. Du kannst die Nummer auch eintippen und den **Barcode-Typ** wählen, der auf der Karte steht (im Zweifel EAN-13); eine Vorschau zeigt den Barcode so, wie er erscheinen wird.
4. Optional ein Foto der Karte hinzufügen und ihre **Farbe** wählen (eine fertige Farbe oder **Eigene…**). Zeigt das Foto den Barcode, liest die App ihn: Eine leere Kartennummer wird ausgefüllt, eine andere Nummer wird mit **Übernehmen** angeboten.
5. Mit dem Häkchen speichern.

### Karten in Geschäften benutzen

Wähle auf der Bearbeiten-Seite eines Geschäfts die Karte unter **Kundenkarte**. Mehrere Geschäfte können dieselbe Karte teilen, so benutzen alle Filialen einer Kette eine Karte.

- **Auf der Liste:** Ist im Auswahlfeld ein einzelnes Geschäft mit Karte gewählt, erscheint oben ein Karten-Knopf. Er zeigt die Karte im Vollbild, gezeichnet wie eine echte Karte in ihrer Farbe auf schwarzem Hintergrund, immer im Querformat (in beide Richtungen). Barcode und Nummer stehen auf einem weißen Feld. Tippe auf die Karte, um sie zu ihrem Foto umzudrehen, falls sie eins hat. Zieh sie zum runden Zurück-Knopf hin, um sie zu schließen. Der Bildschirm geht auf volle Helligkeit und bleibt an, damit der Scanner an der Kasse ihn lesen kann.
- **Karte anzeigen, wenn ich hier bin:** Eine Benachrichtigung mit dem Barcode der Karte bleibt, solange du im Bereich des Geschäfts bist, und verschwindet, wenn du gehst. Tippe darauf, um die Karte im Vollbild zu öffnen. Das klappt auch, wenn die Produkt-Benachrichtigungen des Geschäfts aus sind. Es braucht dieselben Berechtigungen wie die Geschäfts-Benachrichtigungen und erscheint nur beim Betreten des Bereichs.
- Alle Karten-Benachrichtigungen teilen sich einen Kanal, **Kundenkarten**, den du in Android an einer Stelle einstellst.

Wird eine Karte gelöscht, verschwindet sie aus allen Geschäften, die sie benutzt haben. Karten und ihre Fotos sind Teil der Sicherungen.

## Gesundheits-Check

Der Gesundheits-Check warnt dich, wenn ein Produkt etwas enthält, das du meiden willst: zu viel Zucker oder Salz, ein Allergen oder einen Zusatzstoff. Er ist für Menschen mit Diabetes, Allergien oder anderen Ernährungsbedürfnissen gedacht. Alles ist aus, bis du es unter **Einstellungen > Gesundheits-Check** einschaltest.

> **Wichtig:** Der Gesundheits-Check ist eine Hilfe, kein Sicherheitswerkzeug. Alle Gesundheitsdaten (Nährwerte, Allergene, Spuren und Zusatzstoffe) stammen von Open Food Facts, einer offenen Datenbank, die Freiwillige pflegen. Sie können fehlen, veraltet oder falsch sein, und jede Warnung der App beruht darauf. Fehlt eine Warnung, heißt das nie, dass ein Produkt unbedenklich ist. Shopp-y ist keine medizinische Beratung und ersetzt weder das Etikett noch deinen Arzt oder deine Ernährungsberatung. Die App wird ohne jede Gewähr bereitgestellt, und ihre Autoren übernehmen keine Haftung für Entscheidungen, die damit getroffen werden.

Wenn du die erste Option einschaltest (auch nachdem alles aus war), zeigt Shopp-y diesen Text und bittet dich, auf **Verstanden** zu tippen.

### Was er prüfen kann

| Was | Möglichkeiten |
| --- | --- |
| Zucker, Salz, Fett, gesättigte Fettsäuren | Einschalten, dann **Warnen, wenn** wählen: Enthält etwas, Mittel oder hoch, Hoch (Standard) oder Mehr als eine Anzahl Gramm pro 100 g |
| Allergene | Hake beliebige der 14 Allergene an, die auf Etiketten in der EU stehen müssen. **Auch bei Spuren warnen** (standardmäßig an) warnt auch, wenn ein angehaktes Allergen nur unter „Kann Spuren enthalten von" steht |
| Zusatzstoffe | Hake häufige an (Farbstoffe, Konservierungsstoffe, Süßstoffe ...) oder tippe weitere E-Nummern ein, wie E330. E150 deckt E150a bis E150d ab |

Niedrig, mittel und hoch folgen den britischen „Ampel"-Werten, die auch Open Food Facts nutzt. Für Zucker: niedrig bis 5 g, hoch über 22,5 g pro 100 g. Für Getränke gilt die Hälfte, pro 100 ml.

### Wann er warnt

- Wenn du ein Produkt auf die Liste setzt (von 0 mit dem Knopf **+**) und wenn du es im Geschäft abhakst oder scannst. Ein Fenster zeigt die Warnungen: **Trotzdem weiter** macht weiter, **Abbrechen** hält an.
- **Warnen, wenn** legt fest, wo das passiert: beim Speichern eines neuen Produkts, beim Setzen auf die Liste und beim Einpacken (Tippen oder Scannen). Alle drei sind standardmäßig an.
- Produkte mit einer Warnung zeigen ein kleines rotes Warnzeichen in den Tabs Liste und Produkte.
- Die Produktseite hat einen Bereich **Gesundheit** mit dem, was bekannt ist: Nährwerte mit ihrer Einstufung, Allergene, Spuren und Zusatzstoffe. Was du prüfst, steht zuerst, in Rot.

### Woher die Daten kommen

Die Gesundheitsdaten kommen von Open Food Facts, wenn du einen Barcode nachschlägst. Freiwillige tragen sie ein, sie können also fehlen oder falsch sein. „Unbekannt" heißt, dass niemand sie eingetragen hat, nicht dass das Produkt unbedenklich ist. Shopp-y ist keine medizinische Beratung: prüf immer das Etikett.

Kennt Open Food Facts ein Produkt nicht, öffne **Gesundheit** unten auf seiner Bearbeiten-Seite und trag die Werte oder Allergene selbst ein.

### Auf dem neuesten Stand bleiben

**Produktdaten aktualisieren** (standardmäßig wöchentlich, täglich oder aus) aktualisiert Produkte mit Barcode über Open Food Facts, nur im WLAN. Name, Foto, Link und Gesundheitsdaten werden aktualisiert, aber nie ein Feld, das du von Hand geändert hast. **Jetzt aktualisieren** macht das sofort, über jede Verbindung, und zeigt, wie weit es ist.

Wähle den **Tag** (bei wöchentlich) und die **Uhrzeit**, standardmäßig Sonntag um 02:00. Ist das Handy dann nicht im WLAN, läuft es, sobald es das ist. Darunter stehen Datum und Uhrzeit der letzten Aktualisierung. Mit **Synchronisierung** auf „Auch über mobile Daten“ wartet sie nicht auf WLAN (es können Kosten anfallen).

Um ein Produkt sofort zu aktualisieren, tippe auf der Bearbeiten-Seite auf die Lupe neben seinem Barcode. Jede Änderung wird mit altem und neuem Wert aufgelistet; von Hand geänderte Felder sind zunächst nicht angehakt.

Namen, Fotos und Links von Produkten, die vor dem Gesundheits-Check angelegt wurden, gelten als von Hand geändert.

Ist im Gesundheits-Check nichts eingeschaltet, sind die Bereiche Gesundheit auf der Produkt- und der Bearbeiten-Seite ausgeblendet. Die Gesundheitsdaten bleiben gespeichert und werden weiter aktualisiert, sodass alles wieder da ist, sobald du etwas einschaltest.

## Einstellungen

Der Tab Einstellungen ist ein kurzes Menü. Jeder Eintrag zeigt, was eingestellt ist, und öffnet seine eigene Seite:

| Seite | Einstellung | Standard |
| --- | --- | --- |
| Ansicht | Hell, dunkel, schwarz oder System folgen | System folgen |
| Ansicht | Wenn das System dunkel ist, verwende: dunkel oder schwarz (nur bei System folgen) | Dunkel |
| Ansicht | Ausrichtung: automatisch drehen, Hochformat, Querformat 90°, Querformat 270° | Automatisch drehen |
| Ansicht | Datumsformat: automatisch (nach Sprache; Luxemburgisch nutzt TT/MM/JJJJ), TT/MM/JJJJ, TT.MM.JJJJ, JJJJ-MM-TT, MM/TT/JJJJ | Automatisch |
| Ansicht | Farben vom Hintergrundbild (ab Android 12) | Aus |
| Ansicht | Akzentfarbe: eine fertige Farbe oder **Eigene…** (ausgeblendet, solange die Farben vom Hintergrundbild an sind) | Orange |
| Ansicht | Englisch, Französisch, Deutsch, Luxemburgisch, Italienisch oder System folgen | System folgen |
| Ansicht | Start-Sortierung der Tabs Liste, Produkte und Geschäfte; gruppierte Ansichten starten auf- oder zugeklappt | Kategorie, Gruppiert (aufgeklappt), Entfernung |
| Gesundheits-Check | Wovor gewarnt werden soll, und wie oft Produktdaten aktualisiert werden (siehe Gesundheits-Check) | Alles aus, wöchentlich aktualisieren |
| Katalog | Kategorien (Name + Symbol), Einheiten und Kundenkarten | |
| Einkaufen | Durchgestrichene Artikel täglich entfernen, zu einer Zeit deiner Wahl (Zeile antippen) | An, 04:00 |
| Einkaufen | Beim Verlassen eines Geschäfts entfernen | An |
| Einkaufen | Geschäfte in der Nähe: die Entfernung für „Geschäfte im Umkreis von xx km" | 10 km |
| Einkaufen | Standort- und Benachrichtigungs-Berechtigungen, Ton und Wichtigkeit pro Geschäft | |
| Einkaufen | Hinweis nur im Bereich anzeigen | An |
| Einkaufen | Benachrichtigung / Kundenkarte zurückholen, wenn weggewischt | An |
| Einkaufen | Standard-Kartenbereich: wo Karten öffnen, wenn deine Position unbekannt ist (verschieben und zoomen, dann Speichern) | Nicht festgelegt (ganze Welt) |
| App-Sperre | Nach Finger, Gesicht oder der PIN des Handys fragen, und wie schnell wieder gesperrt wird (siehe App-Sperre) | Aus |
| Sicherungen | Speicherorte, Zeitplan, Wiederherstellen (siehe Sicherungen) | |
| Updates & Info | Täglich nach Updates suchen, Jetzt suchen, Installieren | An |
| Updates & Info | Rundgang anzeigen, Bedienungsanleitung, Über Shopp-y | |

Alle Einstellungen werden mitgesichert, auch die Speicherorte der Sicherungen, ihre Passwörter aber nur, wenn du die Sicherungen verschlüsselst.

### App-Sperre

Mit **App sperren** öffnet sich Shopp-y nur mit deinem Finger, deinem Gesicht oder der PIN des Handys, so wie Android danach fragt. Wenn du die App verlässt, sperrt sie sich nach der gewählten Zeit wieder, am Anfang 1 Minute. Was du gerade eingegeben hast, ist nach dem Entsperren noch da. Auch die Liste der letzten Apps zeigt kein Bild davon (vor Android 13 sind dann auch keine Screenshots möglich). Das Handy braucht dafür eine eigene Bildschirmsperre. Geschäfts-Benachrichtigungen und die Kundenkarte in den Benachrichtigungen funktionieren weiter, ohne zu entsperren, auch der Barcode der Karte. Ein Tipp darauf öffnet die App, die dann zuerst fragt.

## Sicherungen und Wiederherstellen

Jede Sicherung ist eine ZIP-Datei namens `shoppy-JJJJMMTT-HHMMSS.zip` (`shoppy-auto-JJJJMMTT-HHMMSS.zip`, wenn sie nach einer Änderung entsteht). Sie enthält eine lesbare YAML-Datei (`shoppy.yaml`) mit allen Produkten, Geschäften, Kategorien, Einheiten, dem Stand der Liste, automatischen Käufen, Einstellungen (auch Sprache und Update-Schalter) und deinen Speicherorten, dazu einen Ordner `images/` mit allen Fotos.

### Speicherorte

Füge unter **Einstellungen > Sicherungen > Speicherort hinzufügen** so viele hinzu, wie du willst; jede Sicherung geht an alle.

| Art | Was du einträgst |
| --- | --- |
| Ordner auf diesem Handy | Einen Ordner wählen (Handy, SD-Karte oder ein Ordner, den eine andere App synchronisiert, z. B. Syncthing) |
| Nextcloud / WebDAV | Serveradresse, Benutzername, ein App-Passwort (Nextcloud: Einstellungen > Sicherheit), optional ein Pfad (z. B. `/backups/Shopp-y`) |
| Netzwerkfreigabe (SMB) | Servername oder IP, Freigabe, optional Pfad (z. B. `/backups/Shopp-y`), Benutzername, Passwort, optional Domäne |
| SFTP-Server | Server, Port (22), optional Pfad (z. B. `/backups/Shopp-y`), Benutzername, Passwort. Der Fingerabdruck des Servers wird beim ersten Mal übernommen und danach geprüft |

**Verbindung testen** prüft einen Speicherort, bevor du dich darauf verlässt. Passwörter sind mit dem sicheren Speicher des Handys verschlüsselt und nur Teil einer Sicherung, wenn du sie verschlüsselst (siehe unten). In einer unverschlüsselten kann jeder, der sie öffnet, Serveradresse und Benutzernamen eines Speicherorts lesen.

### Verschlüsselung

Normalerweise kann jeder, der eine Sicherungsdatei bekommt, sie lesen. Schalte **Einstellungen > Sicherungen > Sicherungen verschlüsseln** ein und lege ein Passwort fest (mindestens 8 Zeichen, zweimal eingeben), dann lassen sich neue Sicherungen nur damit öffnen. Ihre Namen enden auf `.zip.age`. Die Passwörter deiner Speicherorte sind dann auch enthalten, sodass du auf einem neuen Handy nur dieses eine brauchst.

**Schreib das Passwort an einem sicheren Ort auf.** Ohne es kann niemand deine Sicherungen öffnen, auch du nicht. Wenn du es änderst, behalten ältere Sicherungen das Passwort, mit dem sie gemacht wurden. Sicherungen von vor dem Einschalten bleiben unverschlüsselt, bis neuere sie verdrängen.

Eine verschlüsselte Sicherung lässt sich auch am Computer öffnen, ohne Shopp-y, mit dem kostenlosen Programm [age](https://age-encryption.org): `age -d -o backup.zip shoppy-….zip.age`.

### Wann gesichert wird

- **Tägliche Sicherung** zu einer Zeit deiner Wahl (Standard 03:00).
- **Nach Änderungen sichern**: ein paar Minuten nachdem du etwas änderst (standardmäßig an).
- **Jetzt sichern** jederzeit.
- **Tägliche Sicherungen behalten** (Standard 10) und **Sicherungen nach Änderungen behalten** (Standard 5): jede Art wird für sich gezählt, ein Tag mit vielen Änderungen verdrängt also nie deine täglichen Sicherungen. Ältere werden an jedem Speicherort gelöscht. „Jetzt sichern" zählt als tägliche Sicherung.

Ist ein Server nicht erreichbar, versucht es die App noch 3-mal über etwa 2 Stunden. Klappt eine automatische Sicherung dann immer noch nicht, sagt dir eine Benachrichtigung, wo und warum; tippe darauf, um die Sicherungen zu öffnen. Die Übersicht der Einstellungen zeigt dann „Fehlgeschlagen" mit dem Speicherort, bis dort wieder eine Sicherung klappt.

In der Liste zum Wiederherstellen sind Sicherungen nach einer Änderung mit „(nach einer Änderung)" markiert.

Jede Sicherung wird geprüft wie beim Wiederherstellen, ohne etwas zu ändern: Alles in der App muss in der Sicherung sein, nicht mehr, und jedes Produkt, Geschäft, jede Einstellung und jedes Foto muss gleich sein. Danach holt die App die Datei aus jedem Ziel zurück: Sie muss genau dieselbe sein. Passt alles, zeigt das Ziel „geprüft ✓" neben der Uhrzeit (auch in der Übersicht der Einstellungen). Sonst gilt die Sicherung als fehlgeschlagen und nennt den Unterschied, z. B. „Prüfung fehlgeschlagen: Produkte: 2 fehlen".

Das Feld **Ziel** oben in einem Speicherort zeigt den vollständigen Pfad, wohin seine Sicherungen gehen. Jeder Speicherort zeigt, wann die letzte tägliche Sicherung und die letzte Sicherung nach Änderungen geklappt haben, oder warum die letzte fehlschlug. In einem Speicherort kannst du ankreuzen, welche automatischen Sicherungen dorthin gehen: **Tägliche Sicherung** und/oder **Nach Änderungen sichern** (beide standardmäßig an), zum Beispiel nur nächtliche Sicherungen für einen Server zu Hause, der tagsüber nicht erreichbar ist. **Jetzt sichern** geht dorthin, wo die täglichen Sicherungen hingehen (an alle aktiven Speicherorte, wenn bei keinem die tägliche Sicherung angehakt ist).

Bei Netzwerk-Speicherorten (Nextcloud, SMB, SFTP) hat jede angehakte Art eine Auswahl **Verbindung**: **Mobile Daten, auch beim Roaming**, **Mobile Daten, außer beim Roaming** (Standard) oder **Nur im WLAN**. Zum Beispiel nächtliche Sicherungen auch beim Roaming, aber Sicherungen nach Änderungen nur ohne Roaming. Ist eine Sicherung fällig und die Verbindung nicht erlaubt, wartet dieser Speicherort und sichert von selbst, sobald sie es ist, mit den neuesten Daten; nur die neueste wartet. Solange zeigt der Speicherort „wartet auf WLAN“ o. Ä. Lokale Ordner werden sofort gesichert. **Jetzt sichern** beachtet diese Auswahl nicht.

### Wiederherstellen

**Wiederherstellen** zeigt die Sicherungen an einem Speicherort oder lässt dich **Einer Datei...** irgendwo auf dem Handy wählen. Verschlüsselte Sicherungen haben in der Liste ein Schloss; bei ihnen nimmt die App dein aktuelles Passwort oder fragt nach dem, mit dem sie gemacht wurden. Die Sicherung wird zuerst geprüft; dann ersetzt sie alle aktuellen Produkte, Geschäfte, Kategorien, Einheiten, Fotos und Einstellungen. Speicherorte, die auf dem Gerät schon eingerichtet sind, bleiben, wie sie sind; fehlende kommen ausgeschaltet dazu. Aus einer verschlüsselten Sicherung bringen sie ihr Passwort mit, dann schalte sie einfach ein. Sonst tippe einen an, um sein Passwort einzugeben; lokale Ordner müssen immer neu gewählt werden. Schalte sie auf einem zweiten Gerät nur ein, wenn es auch dort sichern soll: Geräte mit einem gemeinsamen Ordner löschen auch die älteren Sicherungen der anderen. Die Berechtigungen von Android sind nicht in der Sicherung: Nutzen deine Geschäfte Benachrichtigungen und fehlt auf diesem Gerät etwas, sagt Shopp-y das nach dem Wiederherstellen und führt dich zur richtigen Seite.

## Tipps

- **Liste zu Hause füllen** über die Seite eines Geschäfts (**Produkte in diesem Geschäft**) oder im Tab Produkte mit den + Knöpfen.
- **Weit entfernte Geschäfte** (zum Beispiel im Ausland) stören im Alltag nicht: Die Liste startet mit „Geschäfte im Umkreis von xx km". Wähle **Alle Geschäfte**, um sie trotzdem zu sehen.
- **Neues Produkt im Geschäft:** im Tab Liste scannen. Shopp-y legt es mit Barcode, Angaben von Open Food Facts und dem Geschäft, in dem du bist, an.
- **Ungeplanter Kauf:** im Tab Liste scannen; es wird schon abgehakt hinzugefügt, mit dem Angebot, das Geschäft zu verknüpfen, in dem du bist.
- **Unvollständige Produkte finden** an der roten Zeile **Fehlt** im Tab Produkte, oder danach suchen.
- **Neues Handy:** Shopp-y installieren, die letzte Sicherung mit **Einer Datei...** wiederherstellen, dann die Speicherorte wieder einschalten (siehe Wiederherstellen).
- **Nach einem Absturz:** beim nächsten Start zeigt Shopp-y, was schiefgelaufen ist. Tippe auf **Kopieren** und schick die Angaben weiter, damit der Fehler behoben werden kann. Von selbst wird nichts gesendet.
