### Ruido de medicao do detector

| situacao | desvio x (px) | desvio y (px) | n quadros |
|---|---|---|---|
| bola parada | 0.07 | 0.05 | 392 |
| bola em movimento (residuo) | 0.99 | 1.01 | 81 |

Referencia em movimento: marcada a mao.

Valor adotado: sigma_m = 2.0 px (Sm = sigma_m^2 * I).

A bola parada da o limite inferior. Em movimento o residuo e medido contra a referencia marcada a mao e ja inclui a imprecisao do clique (~1 px). Adotamos ~2x o residuo. O comportamento do filtro depende da razao Sd/Sm, que e variada no experimento 3.
