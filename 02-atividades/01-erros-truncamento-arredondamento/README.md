<div align="center">

# Atividade I · Erros de truncamento e arredondamento

![entrega](https://img.shields.io/badge/entrega-26%2F08%20%E2%86%92%20vers%C3%A3o%20final%2031%2F08%2F2026-0e7c86)
![dupla](https://img.shields.io/badge/dupla-Jo%C3%A3o%20%2B%20Rafael-7aa2ff)
![tema](https://img.shields.io/badge/tema-erros%20computacionais-c2410c)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/01-erros-truncamento-arredondamento/atividade-I.ipynb)

<img src="quadro_resultados.png" width="85%" alt="Quadro único de resultados da Atividade I">

</div>

## O que foi pedido

Investigar como **truncar** e **arredondar** um número afeta resultados em situações reais, medindo erro absoluto, relativo e percentual, e chegar até a escala nanométrica, onde a precisão da máquina (`float32` x `float64`) passa a importar. O enunciado está em [`enunciado-atividade-I.pdf`](enunciado-atividade-I.pdf).

## Como resolvemos

| Parte | Conteúdo | Quem fez |
|:-:|---|:-:|
| **A** | Truncamento x arredondamento de 3,14159265, 98,76543 e 0,00498765 com *n* = 0…4 casas | Rafael |
| **B** | Medidas de pressão arterial: efeito de truncar/arredondar na **média** e na **variabilidade** | Rafael |
| **C** | Vazão em tubo fino (Hagen–Poiseuille, $Q = \dfrac{\pi r^4 \Delta p}{8 \mu L}$): precisão e sensibilidade ao raio | **João** |
| **D.1** | Nanocateter (*r* = 50 nm): erro geométrico | **João** |
| **D.2** | Precisão computacional: `float32` x `float64` e cancelamento catastrófico | Rafael |
| **D.3** | Fenômeno físico: razão superfície/volume ∝ 1/*r* | **João** |
| **E** | Quadro único de resultados (`quadro_resultados.png`, 1920 × 1200) | **João** |
| GIF | Animação do nanocateter gerada por código (51 quadros) | Rafael |

As funções de erro, a discussão dos gráficos e a conclusão foram feitas pelos dois.

## Resultados principais

- **Arredondar nunca é pior que truncar** com o mesmo número de casas: o arredondamento erra no máximo meia unidade da última casa.
- Na pressão arterial, arredondar para inteiros quase não mexe na média (erro de **0,017 %**), mas **destrói a variabilidade**. Uma estatística sobrevive à aproximação e a outra não.
- Como $Q \propto r^4$, o erro do raio é amplificado: $\dfrac{\Delta Q}{Q} \approx 4\dfrac{\Delta r}{r}$. No nanocateter, Δ*r* = 5 nm em 50 nm gerou **46,4 %** de erro na vazão.
- As expressões δ₁ (diferença direta) e δ₂ (forma algébrica) são iguais no papel, mas em `float32` δ₁ sofre **cancelamento catastrófico** quando Δ*r*/*r* fica perto do ε da máquina (1,19·10⁻⁷).

<table>
<tr>
<td width="50%"><img src="img/erro-absoluto-vs-casas-decimais.png" alt="Erro absoluto x casas decimais"><br><sub>Parte A · erro absoluto em escala log</sub></td>
<td width="50%"><img src="img/vazao-vs-raio.png" alt="Vazão em função do raio"><br><sub>Parte C · vazão Q em função do raio</sub></td>
</tr>
<tr>
<td width="50%"><img src="img/perda-de-significancia-float32-float64.png" alt="Perda de significância"><br><sub>Parte D.2 · perda de significância float32 x float64</sub></td>
<td width="50%"><img src="nanocateter.gif" alt="Animação do nanocateter"><br><sub>GIF do nanocateter gerado por código</sub></td>
</tr>
</table>

## Arquivos

| Arquivo | Descrição |
|---|---|
| [`atividade-I.ipynb`](atividade-I.ipynb) | Notebook completo (código, gráficos e discussão) |
| [`enunciado-atividade-I.pdf`](enunciado-atividade-I.pdf) | Enunciado da professora |
| [`quadro_resultados.png`](quadro_resultados.png) | Quadro único de resultados (Parte E) |
| [`nanocateter.gif`](nanocateter.gif) | Animação gerada pelo notebook |
| [`img/`](img) | Gráficos extraídos do notebook para este README |

---
<sub>[🏠 Início](../../README.md) · [Próxima: Atividade II →](../02-estabilidade-e-overflow/README.md)</sub>
