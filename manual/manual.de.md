# Shopp-y Bedienungsanleitung

Shopp-y verwaltet deine Produkte, die Geschäfte, in denen es sie gibt, und eine Einkaufsliste. Die App meldet sich, wenn du in der Nähe eines Geschäfts bist, in dem du etwas kaufen kannst. Alles bleibt auf deinem Handy und an den Sicherungsorten, die du wählst.

Andere Sprachen: [English](manual.en.md) · [Français](manual.fr.md) · [Italiano](manual.it.md) · [Lëtzebuergesch](manual.lb.md)

## Erste Schritte

### Installieren und aktualisieren

Shopp-y ist nicht im Play Store. Installiere die APK der neuesten Version von der [Release-Seite](https://github.com/yank555-lu/shopp-y-releases/releases/latest). Android fragt einmal, ob Apps aus dieser Quelle installiert werden dürfen.

Danach aktualisiert sich die App selbst. Sie sucht beim Öffnen nach einer neuen Version (höchstens alle 3 Stunden) und einmal am Tag. Pro neuer Version erscheint einmal eine Benachrichtigung; ein Tipp darauf öffnet **Einstellungen > Updates**, wo du sie herunterlädst und installierst. Dort kannst du auch selbst suchen oder die Suche ausschalten.

### Erster Start

Ein kurzer Rundgang (7 Seiten) erklärt das Wichtigste: Geschäfte, Produkte, die Liste, automatisches Kaufen, Benachrichtigungen und Sicherungen. Du kannst ihn jederzeit über **Einstellungen > Über > Rundgang anzeigen** wiederholen. Diese Anleitung öffnet sich über **Einstellungen > Über > Bedienungsanleitung**.

### Die vier Tabs

| Tab | Wofür |
| --- | --- |
| Liste | Was du kaufen musst, abgehakt beim Einkaufen |
| Produkte | Alles, was du kaufst, mit Foto, Einheit, Kategorie, Geschäften, Barcode und automatischem Kauf |
| Geschäfte | Wo du einkaufst, mit Standort und Benachrichtigungsbereich |
| Einstellungen | Aussehen, Verhalten der Liste, Benachrichtigungen, Katalog, Sicherungen, Updates |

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

Beim Öffnen wählt die Liste das Geschäft, in dessen Bereich du gerade bist. Sonst wählt sie „Geschäfte im Umkreis von xx km", wenn dein Standort bekannt ist, und „Alle Geschäfte", wenn nicht. Öffnest du die Liste über eine Geschäfts-Benachrichtigung, zeigt sie dieses Geschäft. Produkte ohne Geschäft erscheinen nur unter „Alle Geschäfte".

### Abhaken

- **Tippe** auf einen Artikel (oder sein Kästchen), um ihn als genommen zu markieren. Sind noch mehrere übrig, fragt Shopp-y, wie viele du genommen hast, mit dem Kästchen „Die restlichen auf der Liste lassen" (standardmäßig an).
- **Tippe auf einen genommenen Artikel**, um ihn wieder auf „zu kaufen" zu setzen.
- **Lange drücken** öffnet das Produkt.
- Ein Produkt, das du in einem Geschäft nimmst, ist überall genommen.
- Der Link-Knopf rechts öffnet den Weblink des Produkts, falls es einen hat.

### Scannen zum Abhaken

Der Scan-Knopf (unten rechts) liest einen Barcode mit der Kamera. Er durchsucht die ganze Liste, egal welches Geschäft gewählt ist.

| Du scannst | Was passiert |
| --- | --- |
| Ein Produkt auf der Liste | Abgehakt, wie beim Antippen |
| Ein schon genommenes Produkt | Ein kurzer Hinweis sagt es |
| Ein bekanntes Produkt, nicht auf der Liste | Ein Fenster fragt, wie viele du genommen hast, und fügt es schon abgehakt hinzu. Bist du im Bereich eines Geschäfts, das es noch nicht führt, wird „Auch erhältlich bei (Geschäft)" angeboten (angehakt) |
| Ein unbekannter Barcode | Bietet an, ein neues Produkt anzulegen: Barcode eingetragen, in Open Food Facts nachgeschlagen und das Geschäft, in dem du bist, schon angehakt |

### Sortieren und gruppieren

Der Sortier-Knopf bietet **Kategorie**, **Nach Kategorie gruppiert** und **Name**. Gruppiert zeigt einklappbare Kategorie-Überschriften mit Anzahl; in diesem Modus erscheint oben der Knopf „Alle zuklappen / aufklappen". Die Start-Sortierung stellst du unter **Einstellungen > Standard-Sortierung** ein; eine Wahl im Tab gilt, bis die App geschlossen wird.

### Genommene Artikel entfernen

Genommene Artikel verschwinden von der Liste (die Produkte bleiben im Katalog):

- jeden Tag zu einer festen Zeit (Einstellungen, Standard 04:00),
- wenn du den Bereich eines Geschäfts verlässt (Einstellungen, braucht Standort immer),
- oder sofort mit dem Entfernen-Knopf oben.

## Produkte

Der Tab Produkte ist dein Katalog: alles, was du je kaufst, ob es auf der Liste steht oder nicht.

### Die Produktliste

- Jede Zeile zeigt das Foto (oder das Kategorie-Symbol), die Einheit („pro Packung") und, wenn automatisch kaufen an ist, den Plan („1 Packung alle 15 Tage").
- Mit **+ / -** rechts setzt du ein Produkt auf die Einkaufsliste und bestimmst die Menge.
- Eine rote Zeile **Fehlt: ...** markiert Produkte ohne Geschäft, Einheit oder Kategorie.
- **Sortieren** nach Kategorie (einklappbare Überschriften mit Anzahl, plus „Alle zuklappen / aufklappen") oder nach Name.
- **Suchen** (Lupe) findet Name, Barcode, Kategorie, Einheit und Geschäftsnamen, ohne auf Groß- und Kleinschreibung oder Akzente zu achten. Mehrere Wörter grenzen ein: „cactus milch" findet Milch, die es bei Cactus gibt.

### Die Produktseite

Ein Tipp auf ein Produkt öffnet seine Seite zum Lesen: Foto, ein Zähler „Auf der Einkaufsliste", Kategorie, Einheit, Barcode, die Geschäfte, in denen es das gibt, der automatische Kaufplan mit dem nächsten Datum und ein Knopf **Link öffnen**. Der Stift öffnet die Bearbeitung.

### Anlegen und bearbeiten

Mit **+** legst du ein Produkt an. Felder:

| Feld | Hinweise |
| --- | --- |
| Barcode (EAN) | Scannen oder eintippen, dann **Nachschlagen** in Open Food Facts (und den Schwester-Datenbanken für Kosmetik, Tierfutter und andere Produkte) |
| Foto | **Foto aufnehmen** mit der Kamera oder eins vom Handy auswählen |
| Name | Pflichtfeld |
| Kategorie | Deine eigenen Kategorien, jede mit Symbol |
| Einheit | Flasche, Packung, kg ... deine eigene Liste |
| Weblink | Für Produkte, die du online kaufst |
| Erhältlich bei | Jedes Geschäft anhaken, das es führt |
| Automatisch kaufen | Siehe unten |

Das Nachschlagen füllt leere Felder sofort. Stehen in Name, Foto oder Link schon Werte, fragt ein Fenster, was überschrieben werden soll (alles standardmäßig angehakt). Abbrechen behält deine Werte; der Barcode selbst bleibt immer erhalten.

Fotos werden auf höchstens 1024 Pixel verkleinert und als JPEG gespeichert, damit sie wenig Platz brauchen. Gespeichert wird erst mit dem Häkchen. Der Mülleimer löscht das Produkt und bringt dich zur Liste zurück.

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
3. Oder trage alles von Hand ein: Adresse eintippen, dann den Mittelpunkt auf der Karte zum Eingang ziehen.
4. Bereich einstellen: den Radius-Griff auf der Karte ziehen oder den Schieberegler nutzen (30 bis 2000 m, Standard 150 m).
5. Optional ein Foto hinzufügen (aufnehmen oder auswählen) und **Benachrichtigungen** ausschalten, wenn du von diesem Geschäft keine willst.
6. Mit dem Häkchen speichern.

Die Karte hat einen Vollbild-Knopf. Der Mülleimer löscht das Geschäft und bringt dich zur Liste zurück; die Produkte bleiben, sie verlieren nur dieses Geschäft.

### Die Seite eines Geschäfts

Ein Tipp auf ein Geschäft öffnet seine Seite: Foto, Adresse, Entfernung, eine Karte (antippen, um mit einer beliebigen Karten-App hinzunavigieren) und ob Benachrichtigungen an sind, mit der Größe des Bereichs.

**Produkte in diesem Geschäft** zeigt alles, was es dort gibt, nach Kategorie gruppiert wie im Tab Produkte, mit + / - Knöpfen. So füllst du die Liste schon zu Hause.

## Geschäfts-Benachrichtigungen

Betrittst du den Bereich eines Geschäfts, das etwas von deiner Liste führt, zeigt Shopp-y „x Artikel zu kaufen". Ein Tipp darauf öffnet die Liste für dieses Geschäft.

- Benachrichtigungen brauchen Standort **immer** und erlaubte Benachrichtigungen. **Einstellungen > Geschäfts-Benachrichtigungen** zeigt beides und führt zur passenden Android-Seite.
- Jedes Geschäft hat einen eigenen Benachrichtigungskanal, so kannst du Ton und Wichtigkeit in Android einstellen (**Einstellungen > Geschäfts-Benachrichtigungen > Ton und Wichtigkeit pro Geschäft**).
- Ein Geschäft mit ausgeschalteten **Benachrichtigungen** meldet sich nie.
- **Hinweis nur im Bereich anzeigen** (standardmäßig an) entfernt die Benachrichtigung, wenn du gehst oder dort nichts mehr zu kaufen ist. Aus: Sie bleibt, bis du sie wegwischst.
- **Beim Verlassen eines Geschäfts entfernen** entfernt beim Hinausgehen die genommenen Artikel dieses Geschäfts.

Benachrichtigungen sind nur so genau wie der Standort des Handys: Gib einem Geschäft einen Bereich von mindestens 100 bis 150 m.

## Einstellungen

| Bereich | Einstellung | Standard |
| --- | --- | --- |
| Design | Hell, dunkel, schwarz oder System folgen | System folgen |
| Design | Wenn das System dunkel ist, verwende: dunkel oder schwarz (nur bei System folgen) | Dunkel |
| Design | Ausrichtung: automatisch drehen, Hochformat, Querformat 90°, Querformat 270° | Automatisch drehen |
| Design | Farben vom Hintergrundbild (ab Android 12) | Aus |
| Sprache | Englisch, Französisch, Deutsch, Luxemburgisch, Italienisch oder System folgen (ab Android 13) | System folgen |
| Einkaufsliste | Durchgestrichene Artikel täglich entfernen, zu einer Zeit deiner Wahl (Zeile antippen) | An, 04:00 |
| Einkaufsliste | Beim Verlassen eines Geschäfts entfernen | An |
| Einkaufsliste | Geschäfte in der Nähe: die Entfernung für „Geschäfte im Umkreis von xx km" | 10 km |
| Standard-Sortierung | Start-Sortierung der Tabs Liste, Produkte und Geschäfte | Kategorie, Kategorie, Entfernung |
| Geschäfts-Benachrichtigungen | Standort- und Benachrichtigungs-Berechtigungen, Ton und Wichtigkeit pro Geschäft | |
| Geschäfts-Benachrichtigungen | Hinweis nur im Bereich anzeigen | An |
| Katalog | Kategorien (Name + Symbol) und Einheiten | |
| Sicherungen | Speicherorte, Zeitplan, Wiederherstellen (siehe Sicherungen) | |
| Updates | Täglich nach Updates suchen, Jetzt suchen, Installieren | An |
| Über | Rundgang anzeigen, Bedienungsanleitung, Über Shopp-y | |

Alle Einstellungen werden mitgesichert, außer den Speicherorten der Sicherungen selbst.

## Sicherungen und Wiederherstellen

Jede Sicherung ist eine ZIP-Datei namens `shoppy-JJJJMMTT-HHMMSS.zip`. Sie enthält eine lesbare YAML-Datei (`shoppy.yaml`) mit allen Produkten, Geschäften, Kategorien, Einheiten, dem Stand der Liste, automatischen Käufen und Einstellungen (auch Sprache und Update-Schalter), dazu einen Ordner `images/` mit allen Fotos.

### Speicherorte

Füge unter **Einstellungen > Sicherungen > Speicherort hinzufügen** so viele hinzu, wie du willst; jede Sicherung geht an alle.

| Art | Was du einträgst |
| --- | --- |
| Ordner auf diesem Handy | Einen Ordner wählen (Handy, SD-Karte oder ein Ordner, den eine andere App synchronisiert, z. B. Syncthing) |
| Nextcloud / WebDAV | Serveradresse, Benutzername, ein App-Passwort (Nextcloud: Einstellungen > Sicherheit), optional ein Ordner |
| Netzwerkfreigabe (SMB) | Servername oder IP, Freigabe, optional Ordner, Benutzername, Passwort, optional Domäne |
| SFTP-Server | Server, Port (22), optional Ordner, Benutzername, Passwort. Der Fingerabdruck des Servers wird beim ersten Mal übernommen und danach geprüft |

**Verbindung testen** prüft einen Speicherort, bevor du dich darauf verlässt. Passwörter sind mit dem sicheren Speicher des Handys verschlüsselt und nicht Teil der Sicherung; auf einem neuen Handy richtest du die Speicherorte neu ein.

### Wann gesichert wird

- **Tägliche Sicherung** zu einer Zeit deiner Wahl (Standard 03:00).
- **Nach Änderungen sichern**: ein paar Minuten nachdem du etwas änderst (standardmäßig an).
- **Jetzt sichern** jederzeit.
- **Aufzubewahrende Sicherungen** (Standard 10): ältere werden an jedem Speicherort gelöscht.

Jeder Speicherort zeigt, wann die letzte Sicherung geklappt hat oder warum sie fehlschlug.

### Wiederherstellen

**Wiederherstellen** zeigt die Sicherungen an einem Speicherort oder lässt dich **Einer Datei...** irgendwo auf dem Handy wählen. Die Sicherung wird zuerst geprüft; dann ersetzt sie alle aktuellen Produkte, Geschäfte, Kategorien, Einheiten, Fotos und Einstellungen. Die Speicherorte bleiben, wie sie sind.

## Tipps

- **Liste zu Hause füllen** über die Seite eines Geschäfts (**Produkte in diesem Geschäft**) oder im Tab Produkte mit den + Knöpfen.
- **Weit entfernte Geschäfte** (zum Beispiel im Ausland) stören im Alltag nicht: Die Liste startet mit „Geschäfte im Umkreis von xx km". Wähle **Alle Geschäfte**, um sie trotzdem zu sehen.
- **Neues Produkt im Geschäft:** im Tab Liste scannen. Shopp-y legt es mit Barcode, Angaben von Open Food Facts und dem Geschäft, in dem du bist, an.
- **Ungeplanter Kauf:** im Tab Liste scannen; es wird schon abgehakt hinzugefügt, mit dem Angebot, das Geschäft zu verknüpfen, in dem du bist.
- **Unvollständige Produkte finden** an der roten Zeile **Fehlt** im Tab Produkte, oder danach suchen.
- **Neues Handy:** Shopp-y installieren, die letzte Sicherung mit **Einer Datei...** wiederherstellen, dann die Speicherorte neu einrichten.
