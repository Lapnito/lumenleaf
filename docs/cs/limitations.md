# LumenLeaf: Plant Light Meter - omezení

Spravuje vývojář aplikace (lapnito.cz s.r.o.). Ověřeno proti obchodům 2026-11-27.

LumenLeaf odhaduje světlo pro rostliny pomocí senzorů telefonu. Není to kalibrovaný výzkumný přístroj.

## Jak přesný je LumenLeaf?

Přesnost LumenLeaf závisí na režimu měření vašeho zařízení. Na většině telefonů s Androidem čte aplikace senzor okolního světla (ALS) a hodnotu označuje jako odhad. Záznam na Google Play říká: "An ALS estimate is not a lab-grade reading and we will not pretend otherwise." (odhad ze senzoru okolního světla není měření v laboratorní kvalitě a nebudeme předstírat opak). Záznamy v obchodech neuvádějí přesnost v procentech.

## Na kterých telefonech funguje režim fotoaparátu?

Režim fotoaparátu v měřicí kvalitě (camera-grade) se zapne jen na zařízeních, která vývojář zkalibroval. Záznam na Google Play to označuje jako "a short list today" (zatím krátký seznam). Záznamy tato zařízení nejmenují. Aplikace vždy ukazuje, v jakém režimu jste.

## Můžu LumenLeaf použít pro vědeckou nebo komerční práci?

Ne. Upozornění v README vývojáře zní: "LumenLeaf provides PPFD estimates suitable for hobbyist plant care decisions. It is not a calibrated research instrument. For scientific or commercial applications, use a certified quantum sensor (Apogee, LI-COR). Cultivation laws vary by jurisdiction - comply with local regulations." (LumenLeaf poskytuje odhady PPFD vhodné pro rozhodování při hobby péči o rostliny; není to kalibrovaný výzkumný přístroj; pro vědecké nebo komerční účely použijte certifikovaný kvantový senzor od Apogee nebo LI-COR; zákony o pěstování se v jednotlivých zemích liší, dodržujte místní předpisy).

README uvádí tři případy, kdy LumenLeaf nestačí: vědecká publikace, reporty o souladu s předpisy při komerčním pěstování konopí a ladění návrhu zahradnického osvětlení s přesností na 1 až 2 procenta.

## Měří LumenLeaf světlo pod vodou?

Ne. README vývojáře uvádí, že měření funguje přes vzduch a že PAR ve vodě vyžaduje ponorný senzor, který žádný telefon nenabízí.

## Měří LumenLeaf UV nebo infračervené světlo?

Ne. README vývojáře uvádí, že fotoaparáty telefonů UV nevidí a infračervené světlo ořezávají blízko hranice viditelného světla. PAR je definováno jako 400 až 700 nm, tedy viditelné světlo.

## Co se stane, když vynechám papírový difuzor?

V režimu fotoaparátu bude měření směrové. README vývojáře vysvětluje, že holý objektiv míří jedním směrem a světlo ze strany nezachytí.

## Popisují oba obchody stejné funkce?

Ne ve všech podrobnostech. Záznam na Google Play jmenuje 33 profilů rostlin, fotoperiody 12 až 18 hodin a delší seznam zdrojů světla. Popis v App Store jmenuje šest možností zdroje světla a "photoperiod input" (zadání fotoperiody).

## Kdy je lepší sáhnout po jiném nástroji?

Pro vědecké nebo komerční účely zvolte certifikovaný kvantový senzor a pro PAR ve vodě ponorný senzor.
