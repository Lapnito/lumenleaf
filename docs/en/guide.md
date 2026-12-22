# LumenLeaf: Plant Light Meter - guide

Maintained by the developer (lapnito.cz s.r.o.). Verified against the stores on 2026-11-27.

## What do I need to use LumenLeaf?

You need an iPhone or an Android phone with LumenLeaf installed. If your device runs in camera mode, you also need one sheet of ordinary printer paper for the diffuser. You do not need an account, a subscription or an internet connection.

## How do I set up LumenLeaf for the first reading?

1. Install LumenLeaf from the store for your phone. See [Availability](availability.md).
2. Open the app and check which mode it shows: camera mode or an ambient light sensor (ALS) estimate.
3. In camera mode, follow the built-in guide and build the paper diffuser. It takes about two minutes.
4. Choose the light source, for example sunlight, white LED or HPS.
5. On Android, choose a use-case mode such as window light, grow tent (veg) or microgreens.

## How do I check whether my plant gets enough light?

1. Choose the plant preset, for example monstera, pothos or basil. You can also add your own plant with a custom PPFD range.
2. Hold the phone at the leaf surface, as the developer's README describes.
3. Read the PPFD in µmol/m²/s.
4. Compare it with the target range of the preset. The app shows whether the light is on target, too low or too high.

## How do I read the Daily Light Integral (DLI)?

1. Switch the readout to DLI.
2. LumenLeaf converts the live PPFD into mol/m²/d. On Android it uses the photoperiod of your use-case mode: 12, 14, 16 or 18 hours a day.
3. Compare the value with the target DLI range of the plant preset.

## How do I set the height of a grow light?

1. Measure at several points across the tent to find hot spots and dim corners.
2. Repeat at different distances from the lamp. The developer's README suggests 30, 60 and 90 cm.
3. Set the hanging height where the PPFD matches the target of your plant.

## How do I save and export readings?

Open the measurement history and export the readings as CSV. The Google Play listing states this feature.

## How do I estimate PPFD without the app?

Measure illuminance with a lux meter and multiply by a factor for the light source. The developer's README gives these approximate factors in µmol/m²/s per 1000 lux: sunlight 18, white LED (3500-5000K) 13 to 15, HPS 12, CMH 14, fluorescent T5 12. For a direct reading, use a quantum sensor.
