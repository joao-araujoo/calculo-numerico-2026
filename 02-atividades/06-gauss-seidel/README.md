<div align="center">

# Atividade · Método de Gauss–Seidel

![entrega](https://img.shields.io/badge/entrega-19%2F10%2F2026-0e7c86)
![individual](https://img.shields.io/badge/individual-Jo%C3%A3o-7aa2ff)
![tema](https://img.shields.io/badge/tema-m%C3%A9todos%20iterativos-c2410c)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/06-gauss-seidel/gauss-seidel.ipynb)

</div>

Resolução do sistema

$$\begin{cases} 10x - y + 2z = 6 \\ -x + 11y - z = 22 \\ 2x - y + 10z = -10 \end{cases}$$

com $\mathbf{x}^{(0)} = (0,0,0)$ e critério de parada $\|\mathbf{x}^{(k)} - \mathbf{x}^{(k-1)}\|_\infty < 10^{-5}$. As questões 1 a 4 foram feitas à mão e as questões 5 a 7 no Colab. A entrega em PDF, com fotos da resolução manual e prints do código, está em [`entrega-gauss-seidel.pdf`](entrega-gauss-seidel.pdf).

| *k* | *x* | *y* | *z* | erro |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 0.000000 | 0.000000 | 0.000000 | — |
| 1 | 0.600000 | 2.054545 | −0.914545 | 2.054545 |
| 2 | 0.988364 | 2.006711 | −0.997002 | 0.388364 |
| 3 | 1.000071 | 2.000279 | −0.999986 | 0.011708 |
| 4 | 1.000025 | 2.000004 | −1.000005 | 0.000276 |
| 5 | 1.000001 | 2.000000 | −1.000000 | 0.000024 |
| 6 | 1.000000 | 2.000000 | −1.000000 | 0.000001 |

**Convergiu em 6 iterações para (x, y, z) = (1, 2, −1).** A matriz é diagonalmente dominante, o que garante a convergência.

<img src="img/aproximacoes.png" width="49%" alt="Aproximações"> <img src="img/erro-entre-iteracoes.png" width="49%" alt="Erro entre iterações">

---
<sub>[← Sistemas lineares](../05-sistemas-lineares/README.md) · [🏠 Início](../../README.md) · [Próxima: Interpolação polinomial →](../07-interpolacao-polinomial/README.md)</sub>
