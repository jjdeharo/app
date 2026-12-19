# 2. La Calculadora de pan calcula los tiempos de forma gradual

Fecha: 2026-12-19 · Estado: aceptado

## Contexto

Las cantidades de `varios/calculadora_pan.html` eran correctas, pero los tiempos iban a saltos y fallaban en los extremos:
un panecillo de 150 g salía con 45 minutos de horno, 12 °C daba lo mismo que 19 °C, la harina integral alargaba la
fermentación y un consejo daba el orden de ingredientes de una panificadora. Juanjo pidió corregirla.

## Decisión

- **Fermentación**: 90 y 60 minutos a 22 °C, que se doblan o se reducen a la mitad cada 9 °C. Por encima de 35 °C ya no
  bajan. La harina integral los acorta hasta un 10, 15 o 20 % (T80, T110, T150), según su proporción. Los factores por
  proteína se mantienen, porque compensan la distinta cantidad de levadura.
- **Horno**: `33 × (masa en gramos / 500)^0,6` minutos, para una sola pieza; un 10 % menos con aire o en un horno potente, un
  10 % más en uno lento, y entre un 10 y un 20 % más si más de la mitad de la harina es integral.
- Los tiempos se redondean a 5 minutos. El total dice que solo suma fermentación y horno.
- Las cantidades y la temperatura del horno no cambian.

## Alternativas descartadas

- **Un campo con el número de panes**: un consejo explica cómo calcularlo, y no añade un control más.

## Evidencia

- Fermentación: distintas fuentes de panadería la doblan cada 5 °C
  ([Weekend Bakery](https://www.weekendbakery.com/posts/the-temperature-equation-timing-your-fermentation/)) o cada 8-10 °C
  ([The Fresh Loaf](https://www.thefreshloaf.com/comment/553914), un comentario del foro). Se toma 9 °C. La misma fuente da de
  1,5 a 2 h con un 0,8 % de levadura seca a 24 °C y 1 h con un 1,5 %, en línea con los 90 minutos con un 1,2 % a 22 °C.
- La mayor actividad de la levadura está hacia los 35 °C
  ([Baking Sense](https://www.baking-sense.com/baking-school/baking-techniques/bread-dough-fermentation/)).
- La harina integral suele fermentar antes ([King Arthur](https://kingarthurbaking.com/comment/reply/node/26481/field_comments/363621)).
- Horno: guías de pan casero dan 12-20 minutos para panecillos de 60-100 g, 30-40 para 500 g, 38-50 para 800-1000 g y 45-55
  para 1 kg ([Handy Chefdom](https://handychefdom.com/bread-baking-time-calculator/),
  [Miss Vickie](https://missvickie.com/bread-baking-time-calculator/),
  [Eat Healthy 365](https://eathealthy365.com/the-definitive-guide-to-bread-baking-times-doneness/)). No se ha encontrado una tabla profesional por pesos.

## Riesgos y limitaciones

- Son estimaciones: no se han contrastado horneando. Las rebajas de la harina integral y los ajustes del 10 % son una
  elección nuestra, sin una fuente que dé la cifra.
- Una pieza alargada, como una barra, se hace antes que una redonda del mismo peso.

## Validación

Se han comparado los resultados con las cifras de arriba y se ha probado la página en castellano y en catalán.
