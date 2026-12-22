# LumenLeaf: Plant Light Meter - guía

Mantenido por el desarrollador (lapnito.cz s.r.o.). Verificado con las tiendas el 2026-11-27.

## ¿Qué necesito para usar LumenLeaf?

Necesitas un iPhone o un teléfono Android con LumenLeaf instalada. Si tu dispositivo funciona en modo cámara, también necesitas una hoja de papel de impresora normal para el difusor. No necesitas cuenta, suscripción ni conexión a internet.

## ¿Cómo configuro LumenLeaf para la primera medición?

1. Instala LumenLeaf desde la tienda de tu teléfono. Consulta [Disponibilidad](availability.md).
2. Abre la app y mira qué modo muestra: modo cámara o una estimación del sensor de luz ambiental (ALS).
3. En modo cámara, sigue la guía integrada y haz el difusor de papel. Tarda unos dos minutos.
4. Elige la fuente de luz, por ejemplo luz solar, LED blanco o HPS.
5. En Android, elige un modo de uso, como luz de ventana, armario de cultivo (crecimiento) o microgreens.

## ¿Cómo sé si mi planta recibe suficiente luz?

1. Elige el perfil de la planta, por ejemplo monstera, pothos o albahaca. También puedes añadir tu propia planta con un rango de PPFD personalizado.
2. Coloca el teléfono a la altura de la superficie de la hoja, como describe el README del desarrollador.
3. Lee el PPFD en µmol/m²/s.
4. Compáralo con el rango objetivo del perfil. La app muestra si la luz está en el objetivo, por debajo o por encima.

## ¿Cómo leo la integral de luz diaria (DLI)?

1. Cambia la lectura a DLI.
2. LumenLeaf convierte el PPFD en directo en mol/m²/d. En Android usa el fotoperiodo de tu modo de uso: 12, 14, 16 o 18 horas al día.
3. Compara el valor con el rango objetivo de DLI del perfil de la planta.

## ¿A qué altura cuelgo una lámpara de cultivo?

1. Mide en varios puntos del armario para encontrar puntos calientes y rincones oscuros.
2. Repite a distintas distancias de la lámpara. El README del desarrollador sugiere 30, 60 y 90 cm.
3. Fija la altura de la lámpara donde el PPFD coincida con el objetivo de tu planta.

## ¿Cómo guardo y exporto las mediciones?

Abre el historial de mediciones y exporta las mediciones como CSV. La ficha de Google Play indica esta función.

## ¿Cómo calculo el PPFD sin la app?

Mide la iluminancia con un luxómetro y multiplícala por un factor según la fuente de luz. El README del desarrollador da estos factores aproximados en µmol/m²/s por cada 1000 lux: luz solar 18, LED blanco (3500-5000K) de 13 a 15, HPS 12, CMH 14, fluorescente T5 12. Para una medición directa, usa un sensor cuántico.
