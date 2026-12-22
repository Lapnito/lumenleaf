# LumenLeaf: Plant Light Meter - funkce

Spravuje vývojář aplikace (lapnito.cz s.r.o.). Ověřeno proti obchodům 2026-11-27.

Každá odpověď níže vychází z popisu LumenLeaf v App Store nebo na Google Play.

## Co LumenLeaf měří?

LumenLeaf měří PPFD / PAR v µmol/m²/s, Daily Light Integral (DLI, denní suma světla) v mol/m²/d, osvětlenost v luxech (lux) nebo foot-candle a teplotu chromatičnosti (CCT) v kelvinech. Ukazuje průměrné, špičkové a minimální hodnoty.

## Jak LumenLeaf měří světlo telefonem?

LumenLeaf používá fotoaparát a senzor okolního světla (ALS) v telefonu. Na většině telefonů s Androidem čte senzor ALS a hodnotu označuje jako odhad. Režim fotoaparátu v měřicí kvalitě (camera-grade) se zapne jen na zařízeních, která vývojář zkalibroval. Aplikace vždy ukazuje, v jakém režimu jste.

## Jaké zdroje světla si v LumenLeaf můžu vybrat?

LumenLeaf dává hodnoty pro konkrétní zdroj světla. Záznam na Google Play jmenuje sluneční světlo, sluneční světlo při zatažené obloze, bílé LED 3000K / 4000K / 6500K, HPS (sodíkové výbojky), metalhalogenidové výbojky, CMH / LEC, zářivky T5 a T8, CFL (úsporné žárovky) a halogeny. Popis v App Store jmenuje Sunlight (sluneční světlo), White LED (bílé LED), HPS, CMH, Fluorescent (zářivky) a Mixed (smíšené).

## Kolik profilů rostlin má LumenLeaf?

Podle záznamu na Google Play má LumenLeaf 33 profilů rostlin. Každý profil má cílový rozsah PPFD, cílový rozsah DLI a fotoperiodu. Mezi profily jsou monstera, potos, sukulenty, microgreens, sazenice rajčat a paprik, bazalka a orchideje.

## Můžu do LumenLeaf přidat vlastní rostlinu?

Ano, kdykoli můžete přidat vlastní rostlinu s vlastním rozsahem PPFD.

## Počítá LumenLeaf DLI?

Ano, LumenLeaf převádí aktuální PPFD na denní sumu světla v mol/m²/d. Na Androidu používá fotoperiodu zvoleného režimu použití: 12, 14, 16 nebo 18 hodin denně. Popis v App Store uvádí "DLI with photoperiod input" (DLI se zadáním fotoperiody).

## Jaké režimy použití má LumenLeaf?

Záznam na Google Play jmenuje šest režimů použití: growbox (růst), growbox (kvetení), světlo z okna, stropní lampa, microgreens a obecné použití.

## Můžu LumenLeaf používat pro akvarijní rostliny?

Ano, LumenLeaf má profily vodních rostlin pro anubiasy, kapradinu jávskou (Java fern) a zákrutku (Vallisneria). Měření pod vodou popisuje část [Omezení](limitations.md).

## Potřebuju k LumenLeaf další vybavení?

Ne, nic dalšího kupovat nemusíte. Když zařízení běží v režimu fotoaparátu, vestavěný návod ukáže, jak si asi za dvě minuty vyrobit difuzor z listu obyčejného papíru do tiskárny.

## Ukládá LumenLeaf historii měření?

Ano, LumenLeaf vede historii měření s exportem do CSV, jak uvádí záznam na Google Play.

## Funguje LumenLeaf offline a je zdarma?

Ano, LumenLeaf funguje zcela offline a všechny funkce jsou zdarma. Oba obchody uvádějí: bez reklam, bez účtu a bez předplatného.
