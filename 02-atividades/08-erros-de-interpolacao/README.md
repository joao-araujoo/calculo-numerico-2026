<div align="center">

# Tarefa investigativa · Erros em métodos de interpolação

![entrega](https://img.shields.io/badge/entrega-18%2F11%2F2026-0e7c86)
![dupla](https://img.shields.io/badge/dupla-Jo%C3%A3o%20%2B%20Rafael-7aa2ff)
![tema](https://img.shields.io/badge/tema-Lagrange%20x%20splines-c2410c)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/08-erros-de-interpolacao/erros-de-interpolacao.ipynb)

<img src="img/problema-fisico-barra.png" width="80%" alt="Barra aquecida e sensores">

</div>

Reconstrução da temperatura numa **barra aquecida** (*L* = 6 m, extremidades a 18 °C e 20,4 °C, fonte interna de calor) a partir de sensores, comparando **Lagrange global** (forma baricêntrica) e **splines** linear, quadrática e cúbica natural. O enunciado é a [aula 13](../../01-aulas/13_2026-11-18_tarefa-erros-de-interpolacao.ipynb).

| Etapa | O que investigamos | Resultado |
|:-:|---|---|
| 1 | 7 sensores, dados exatos | Lagrange: Emax = 8,5·10⁻⁵ °C · spline cúbica: 5,1·10⁻⁴ °C · quadrática: 0,024 °C · linear: 0,082 °C |
| 2 | Nós equiespaçados x Chebyshev | Chebyshev venceu sempre. Com N = 13: 3,6·10⁻¹² x 5,9·10⁻¹¹ °C |
| 3 | N de 4 a 40, erro e tempo | Chebyshev chega a ~10⁻¹⁴ (limite da máquina). O equiespaçado volta a piorar depois de N ≈ 15 |
| 4 | Sensores com ruído (σ = 0,1 °C, 300 repetições) | Lagrange equiespaçado inutilizável (Emax > 30 °C com N = 17). Só a spline de suavização melhora com mais sensores |

<img src="img/erro-vs-numero-de-nos.png" width="49%" alt="Erro x número de nós"> <img src="img/sensores-com-ruido.png" width="49%" alt="Sensores com ruído">

**Recomendação da dupla:** com poucos sensores e dados exatos, usar Lagrange de grau baixo nas posições de Chebyshev. Com mais sensores, usar spline cúbica. Com ruído, usar um ajuste suavizado em vez de interpolação exata. Fora do intervalo medido nenhum método é confiável: com sensores só até 4,5 m, a spline errou 1,12 °C em x = 6 m, mesmo sem ruído.

---
<sub>[← Interpolação polinomial](../07-interpolacao-polinomial/README.md) · [🏠 Início](../../README.md)</sub>
