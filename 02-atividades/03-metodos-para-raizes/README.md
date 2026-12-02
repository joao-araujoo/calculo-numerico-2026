<div align="center">

# Atividade III · Métodos da bisseção, de Newton e da secante

![data](https://img.shields.io/badge/data-28%2F09%2F2026-0e7c86)
![dupla](https://img.shields.io/badge/dupla-Jo%C3%A3o%20%2B%20Rafael-7aa2ff)
![tema](https://img.shields.io/badge/tema-zeros%20de%20fun%C3%A7%C3%B5es-c2410c)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/03-metodos-para-raizes/atividade-III.ipynb)

<img src="bissecao_f1.gif" width="32%" alt="Bisseção"> <img src="newton_f2.gif" width="32%" alt="Newton"> <img src="secante_f3.gif" width="32%" alt="Secante">

</div>

Cada método foi implementado numa função independente e aplicado a quatro funções: $f_1 = x^2-2$, $f_2 = x^3-x-2$, $f_3 = e^{-x}-x$ e $f_4 = x^3-2x+2$. A tolerância é 10⁻⁶ e o limite é 100 iterações. A aproximação só é aceita quando $|x_{k+1}-x_k| <$ tol **e** $|f(x_{k+1})| <$ tol. As falhas tratadas são $f(a)f(b)>0$, $f'(x_k)\approx 0$, $f(x_k)-f(x_{k-1})\approx 0$ e a falta de convergência.

| Função | Bisseção | Newton | Secante | Raiz |
|---|:-:|:-:|:-:|:-:|
| $x^2-2$ | 21 it. | 4 it. | 6 it. | 1.41421356 |
| $x^3-x-2$ | 22 it. | 3 it. | 7 it. | 1.52137971 |
| $e^{-x}-x$ | 20 it. | 3 it. | 5 it. | 0.56714329 |
| $x^3-2x+2$ | 21 it. | 4 it. | 7 it. | −1.76929235 |

**Todos os 12 casos convergiram.** A bisseção é garantida, mas é a mais lenta. Newton foi o mais rápido, com convergência quadrática. A secante fica no meio (ordem ≈ 1,618) e não precisa da derivada. Com $x_0 = 0$ em $f_4$, Newton entra no ciclo 0 → 1 → 0 e não converge, o que mostra a importância do ponto inicial.

| Arquivo | Descrição |
|---|---|
| [`atividade-III.ipynb`](atividade-III.ipynb) | Notebook com implementação, testes, tabela e animações |
| [`tabela_resultados.csv`](tabela_resultados.csv) | Tabela gerada pelo notebook |
| `*.gif` | Animações geradas pelo notebook (bisseção, Newton e secante) |

O relatório da dupla também foi montado no [Mathcha](https://www.mathcha.io/editor/Kzz9piWBUm3TopWrPvcYDonvpfZY9vK1i444WD2). O notebook deste repositório foi reexecutado a partir do Colab original da dupla e reproduz os mesmos números.

---
<sub>[← Atividade II](../02-estabilidade-e-overflow/README.md) · [🏠 Início](../../README.md) · [Próxima: Animação de Gauss →](../04-animacao-eliminacao-gauss/README.md)</sub>
