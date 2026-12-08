### A - compromisso suavidade x atraso (sem gating)

| video | sensor | filtro | sigma_d | erro medio (px) | rugosidade (px/q^2) | atraso (quadros) |
|---|---|---|---|---|---|---|
| movimento_mao | real | bruta (detector) | - | 1.78 | 1.63 | -2.11e-03 |
| movimento_mao | real | teimoso | 0.30 | 4.87 | 1.62 | 0.35 |
| movimento_mao | real | intermediario | 2.00 | 1.89 | 1.61 | 8.79e-03 |
| movimento_mao | real | nervoso | 10.00 | 1.78 | 1.62 | -5.24e-04 |
| movimento_mao | +3px | bruta (detector) | - | 3.73 | 10.48 | -0.02 |
| movimento_mao | +3px | teimoso | 0.30 | 7.60 | 2.93 | 0.46 |
| movimento_mao | +3px | intermediario | 2.00 | 3.10 | 5.49 | 8.34e-03 |
| movimento_mao | +3px | nervoso | 10.00 | 3.47 | 8.50 | -0.02 |
| oclusao_pequeno_1 | real | bruta (detector) | - | 2.91 | 1.45 | 0.31 |
| oclusao_pequeno_1 | real | teimoso | 0.30 | 2.55 | 1.33 | 0.26 |
| oclusao_pequeno_1 | real | intermediario | 2.00 | 3.74 | 3.86 | 0.51 |
| oclusao_pequeno_1 | real | nervoso | 10.00 | 4.50 | 6.53 | 0.61 |
| oclusao_pequeno_1 | +3px | bruta (detector) | - | 3.65 | 9.30 | 0.03 |
| oclusao_pequeno_1 | +3px | teimoso | 0.30 | 3.19 | 2.69 | -0.11 |
| oclusao_pequeno_1 | +3px | intermediario | 2.00 | 3.79 | 6.57 | 0.11 |
| oclusao_pequeno_1 | +3px | nervoso | 10.00 | 4.36 | 8.84 | 0.14 |

### B - robustez do gating (regiao de busca 99% + raio minimo 20 px)

| video | sensor | filtro | sigma_d | bola rejeitada (quadros) | trilhas perdidas |
|---|---|---|---|---|---|
| movimento_mao | real | teimoso | 0.30 | 195 | 6 |
| movimento_mao | real | intermediario | 2.00 | 1 | 1 |
| movimento_mao | real | nervoso | 10.00 | 1 | 1 |
| movimento_mao | +3px | teimoso | 0.30 | 258 | 4 |
| movimento_mao | +3px | intermediario | 2.00 | 38 | 2 |
| movimento_mao | +3px | nervoso | 10.00 | 1 | 1 |
| oclusao_pequeno_1 | real | teimoso | 0.30 | 8 | 1 |
| oclusao_pequeno_1 | real | intermediario | 2.00 | 8 | 1 |
| oclusao_pequeno_1 | real | nervoso | 10.00 | 8 | 1 |
| oclusao_pequeno_1 | +3px | teimoso | 0.30 | 8 | 1 |
| oclusao_pequeno_1 | +3px | intermediario | 2.00 | 8 | 1 |
| oclusao_pequeno_1 | +3px | nervoso | 10.00 | 8 | 1 |

