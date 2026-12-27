# Constrúyelo

Todas las piezas están en [`stl/`](stl/), en milímetros. El cableado y la instalación están en el [README principal](../README.md) y el proceso, con fotos, en [el blog](https://continuousdisintegration.com/posts/sampler-raspberry-pi/).

| Pieza | Cantidad | Coste orientativo |
| --- | --- | --- |
| Raspberry Pi 3B | 1 | 35 $ nueva; menos de segunda mano |
| Placa compatible con Arduino UNO R3 | 1 | 3–5 $ |
| LCD1602 (HD44780) | 1 | 2–3 $ |
| Interruptores mecánicos de teclado | 11 | 2–4 $ |
| Potenciómetros 10K | 3 | 1–2 $ |
| LEDs de 5 mm y resistencias | 16 | 1 $ |
| PLA | menos de 250 g | 3–5 $ |

La placa es casi todo el presupuesto: con una de segunda mano o que ya tengas, baja de 50 $ con margen. Con todo nuevo ronda los 50 $. No incluye impresora 3D, fuente, tarjeta microSD, cable ni soldador. Los precios de la Raspberry Pi y de la placa UNO se consultaron en diciembre de 2026; el resto son estimaciones.

| STL | Uso |
| --- | --- |
| `carcasa-superior`, `carcasa-base` | Caja principal. La tapa conserva dos agujeros de perilla que no se usan |
| `pcb-botones`, `pcb-leds` | Soportes de las 9 teclas y los 16 LEDs, con canales para los cables |
| `modulo-expansion-base`, `-tapa`, `-regleta` | Caja del Arduino, los potenciómetros, OK y FN |
| `perilla` | Imprime 3 |
