<div align="center">

# Atividade · Sistemas lineares e implementação numérica

![entrega](https://img.shields.io/badge/entrega-05%2F10%2F2026-0e7c86)
![dupla](https://img.shields.io/badge/dupla-Jo%C3%A3o%20%2B%20Rafael-7aa2ff)
![tema](https://img.shields.io/badge/tema-elimina%C3%A7%C3%A3o%20de%20Gauss-c2410c)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/05-sistemas-lineares/sistemas-lineares.ipynb)

</div>

| # | Questão | Resultado |
|:-:|---|---|
| 1 | Escrever sistemas na forma matricial $A\mathbf{x} = \mathbf{b}$ | matrizes e vetores montados |
| 2 | Eliminação de Gauss à mão (matriz aumentada) | $x = 2,\ y = 3,\ z = -1$ |
| 3 | Número de soluções: sistemas possível determinado, possível indeterminado e impossível | classificação justificada pelo escalonamento |
| 4 | `gauss_sem_pivoteamento(A, b)` em Python | mesma solução de `numpy.linalg.solve` ✔ |
| 5 | Modelo de balanço térmico $\begin{bmatrix}4&-1&0\\-1&4&-1\\0&-1&3\end{bmatrix}T = \begin{bmatrix}15\\10\\10\end{bmatrix}$ | $T_1 = T_2 = T_3 = 5$, conferido com $A\cdot T = b$ |

O notebook [`sistemas-lineares.ipynb`](sistemas-lineares.ipynb) traz as resoluções em LaTeX e o código executado.

---
<sub>[← Animação de Gauss](../04-animacao-eliminacao-gauss/README.md) · [🏠 Início](../../README.md) · [Próxima: Gauss–Seidel →](../06-gauss-seidel/README.md)</sub>
