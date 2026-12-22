# LumenLeaf: Plant Light Meter - guida

Curato dallo sviluppatore (lapnito.cz s.r.o.). Verificato sugli store il 2026-11-27.

## Cosa mi serve per usare LumenLeaf?

Ti serve un iPhone o un telefono Android con LumenLeaf installata. Se il tuo dispositivo funziona in modalità fotocamera, ti serve anche un normale foglio di carta da stampante per il diffusore. Non ti servono account, abbonamenti né connessione a internet.

## Come configuro LumenLeaf per la prima misurazione?

1. Installa LumenLeaf dallo store del tuo telefono. Vedi [Disponibilità](availability.md).
2. Apri l'app e controlla quale modalità mostra: modalità fotocamera o una stima del sensore di luce ambientale (ALS).
3. In modalità fotocamera, segui la guida integrata e costruisci il diffusore di carta. Ci vogliono circa due minuti.
4. Scegli la sorgente di luce, per esempio luce solare, LED bianco o HPS.
5. Su Android, scegli una modalità d'uso, come luce da finestra, grow box (crescita) o microgreens.

## Come capisco se la mia pianta riceve abbastanza luce?

1. Scegli il profilo della pianta, per esempio monstera, pothos o basilico. Puoi anche aggiungere una tua pianta con un intervallo di PPFD personalizzato.
2. Tieni il telefono all'altezza della superficie della foglia, come descrive il README dello sviluppatore.
3. Leggi il PPFD in µmol/m²/s.
4. Confrontalo con l'intervallo obiettivo del profilo. L'app mostra se la luce è nell'obiettivo, troppo bassa o troppo alta.

## Come leggo l'integrale di luce giornaliero (DLI)?

1. Passa la lettura a DLI.
2. LumenLeaf converte il PPFD in tempo reale in mol/m²/d. Su Android usa il fotoperiodo della tua modalità d'uso: 12, 14, 16 o 18 ore al giorno.
3. Confronta il valore con l'intervallo obiettivo di DLI del profilo della pianta.

## A che altezza devo appendere una lampada per piante?

1. Misura in più punti della grow box per trovare i punti caldi e gli angoli in ombra.
2. Ripeti a diverse distanze dalla lampada. Il README dello sviluppatore suggerisce 30, 60 e 90 cm.
3. Regola l'altezza della lampada dove il PPFD corrisponde all'obiettivo della tua pianta.

## Come salvo ed esporto le misurazioni?

Apri la cronologia delle misurazioni ed esporta le misurazioni in CSV. La scheda di Google Play indica questa funzione.

## Come stimo il PPFD senza l'app?

Misura l'illuminamento con un luxmetro e moltiplicalo per un fattore che dipende dalla sorgente di luce. Il README dello sviluppatore indica questi fattori approssimativi in µmol/m²/s per 1000 lux: luce solare 18, LED bianco (3500-5000K) da 13 a 15, HPS 12, CMH 14, fluorescente T5 12. Per una misurazione diretta, usa un sensore quantico.
