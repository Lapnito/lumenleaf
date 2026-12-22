# LumenLeaf: Plant Light Meter - Anleitung

Gepflegt vom Entwickler (lapnito.cz s.r.o.). Mit den Stores abgeglichen am 2026-11-27.

## Was brauche ich, um LumenLeaf zu nutzen?

Sie brauchen ein iPhone oder ein Android-Handy mit installiertem LumenLeaf. Wenn Ihr Gerät im Kameramodus läuft, brauchen Sie außerdem ein Blatt normales Druckerpapier für den Diffusor. Sie brauchen kein Konto, kein Abo und keine Internetverbindung.

## Wie richte ich LumenLeaf für die erste Messung ein?

1. Installieren Sie LumenLeaf aus dem Store für Ihr Handy. Siehe [Verfügbarkeit](availability.md).
2. Öffnen Sie die App und prüfen Sie, welchen Modus sie anzeigt: Kameramodus oder eine Schätzung über den Umgebungslichtsensor (ALS).
3. Im Kameramodus folgen Sie der eingebauten Anleitung und bauen den Papierdiffusor. Das dauert etwa zwei Minuten.
4. Wählen Sie die Lichtquelle, zum Beispiel Sonnenlicht, weiße LED oder HPS.
5. Auf Android wählen Sie einen Einsatzmodus, etwa Fensterlicht, Growzelt (Wachstum) oder Microgreens.

## Wie prüfe ich, ob meine Pflanze genug Licht bekommt?

1. Wählen Sie das Pflanzenprofil, zum Beispiel Monstera, Efeutute oder Basilikum. Sie können auch eine eigene Pflanze mit einem eigenen PPFD-Bereich anlegen.
2. Halten Sie das Handy auf Höhe der Blattoberfläche, wie es im README des Entwicklers beschrieben ist.
3. Lesen Sie den PPFD-Wert in µmol/m²/s ab.
4. Vergleichen Sie ihn mit dem Zielbereich des Profils. Die App zeigt an, ob das Licht im Zielbereich, zu niedrig oder zu hoch ist.

## Wie lese ich das Daily Light Integral (DLI) ab?

1. Stellen Sie die Anzeige auf DLI um.
2. LumenLeaf rechnet den aktuellen PPFD-Wert in mol/m²/d um. Auf Android verwendet die App die Photoperiode Ihres Einsatzmodus: 12, 14, 16 oder 18 Stunden am Tag.
3. Vergleichen Sie den Wert mit dem DLI-Zielbereich des Pflanzenprofils.

## Wie hoch sollte ich eine Pflanzenlampe aufhängen?

1. Messen Sie an mehreren Stellen im Zelt, um helle Stellen und dunkle Ecken zu finden.
2. Wiederholen Sie die Messung in verschiedenen Abständen zur Lampe. Das README des Entwicklers schlägt 30, 60 und 90 cm vor.
3. Stellen Sie die Hängehöhe dort ein, wo der PPFD-Wert zum Zielwert Ihrer Pflanze passt.

## Wie speichere und exportiere ich Messwerte?

Öffnen Sie den Messverlauf und exportieren Sie die Messwerte als CSV. Der Google-Play-Eintrag nennt diese Funktion.

## Wie schätze ich PPFD ohne die App?

Messen Sie die Beleuchtungsstärke mit einem Luxmeter und multiplizieren Sie sie mit einem Faktor für die Lichtquelle. Das README des Entwicklers nennt diese ungefähren Faktoren in µmol/m²/s pro 1000 Lux: Sonnenlicht 18, weiße LED (3500-5000K) 13 bis 15, HPS 12, CMH 14, Leuchtstoffröhre T5 12. Für eine direkte Messung verwenden Sie einen Quantensensor.
