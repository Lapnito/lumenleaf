# LumenLeaf: Plant Light Meter - návod

Spravuje vývojář aplikace (lapnito.cz s.r.o.). Ověřeno proti obchodům 2026-11-27.

## Co potřebuju k používání LumenLeaf?

Potřebujete iPhone nebo telefon s Androidem s nainstalovanou aplikací LumenLeaf. Pokud zařízení běží v režimu fotoaparátu, budete potřebovat ještě jeden list obyčejného papíru do tiskárny na difuzor. Nepotřebujete účet, předplatné ani připojení k internetu.

## Jak LumenLeaf nastavit pro první měření?

1. Nainstalujte LumenLeaf z obchodu pro svůj telefon. Viz [Dostupnost](availability.md).
2. Otevřete aplikaci a podívejte se, jaký režim ukazuje: režim fotoaparátu, nebo odhad ze senzoru okolního světla (ALS).
3. V režimu fotoaparátu postupujte podle vestavěného návodu a vyrobte papírový difuzor. Zabere to asi dvě minuty.
4. Vyberte zdroj světla, například sluneční světlo, bílé LED nebo HPS.
5. Na Androidu vyberte režim použití, například světlo z okna, growbox (růst) nebo microgreens.

## Jak zjistím, jestli má moje rostlina dost světla?

1. Vyberte profil rostliny, například monstera, potos nebo bazalka. Můžete také přidat vlastní rostlinu s vlastním rozsahem PPFD.
2. Držte telefon u povrchu listu, jak popisuje README vývojáře.
3. Odečtěte PPFD v µmol/m²/s.
4. Porovnejte hodnotu s cílovým rozsahem profilu. Aplikace ukáže, jestli je světla akorát, málo, nebo moc.

## Jak zjistím denní sumu světla (DLI)?

1. Přepněte zobrazení na DLI.
2. LumenLeaf převede aktuální PPFD na mol/m²/d. Na Androidu používá fotoperiodu vašeho režimu použití: 12, 14, 16 nebo 18 hodin denně.
3. Porovnejte hodnotu s cílovým rozsahem DLI v profilu rostliny.

## Jak vysoko pověsit lampu na pěstování?

1. Změřte světlo na několika místech v growboxu a najděte přesvětlená místa a tmavé rohy.
2. Měření opakujte v různých vzdálenostech od lampy. README vývojáře navrhuje 30, 60 a 90 cm.
3. Nastavte výšku zavěšení tam, kde PPFD odpovídá cílové hodnotě vaší rostliny.

## Jak uložit a exportovat naměřené hodnoty?

Otevřete historii měření a exportujte hodnoty do CSV. Tuto funkci uvádí záznam na Google Play.

## Jak odhadnout PPFD bez aplikace?

Změřte osvětlenost luxmetrem a vynásobte ji koeficientem pro daný zdroj světla. README vývojáře uvádí tyto přibližné koeficienty v µmol/m²/s na 1000 lux: sluneční světlo 18, bílé LED (3500-5000K) 13 až 15, HPS 12, CMH 14, zářivka T5 12. Pro přímé měření použijte kvantový senzor.
