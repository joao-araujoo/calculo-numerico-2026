<div align="center">

# Atividade II · Estabilidade numérica e overflow

![entrega](https://img.shields.io/badge/entrega-07%2F09%2F2026-0e7c86)
![dupla](https://img.shields.io/badge/dupla-Jo%C3%A3o%20%2B%20Rafael-7aa2ff)
![tema](https://img.shields.io/badge/tema-float32%20x%20float64-c2410c)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/02-estabilidade-e-overflow/atividade-II.ipynb)

</div>

## O que foi pedido

Simular a **difusão de velocidade** de um fluido entre duas placas paralelas (*H* = 0,01 m, ν = 10⁻⁴ m²/s, placa inferior a *U* = 1 m/s) com um esquema explícito, partindo da função `simular` dada pela professora, e investigar quando a simulação **explode** e quando aparece **overflow**.

O parâmetro que decide tudo é

$$r = \frac{\nu\,\Delta t}{\Delta y^2}$$

e o esquema explícito só é estável se **r ≤ 0,5**.

## Como resolvemos

1. **Verificação da estabilidade**: com 21 pontos, Δ*t* = 0,001 s dá *r* = 0,4 (estável) e Δ*t* = 0,002 s dá *r* = 0,8 (instável).
2. **Detecção de overflow**: quatro combinações (`float32`/`float64` × dois Δ*t*) com `np.errstate(over="raise")`.
3. **Interpretação física**: a velocidade tem que ficar entre 0 e 1 m/s; passar disso já é sinal de erro, antes de qualquer `inf`.
4. **Capacidade de representação**: `float32` ≈ 3,4·10³⁸ e `float64` ≈ 1,8·10³⁰⁸.
5. **Refinamento da malha**: de 21 para 41 pontos.
6. **Perfil estacionário**: comparação com $u_{est}(y) = U\,(1 - y/H)$.

## Resultados principais

| Caso | *r* | Resultado |
|---|:-:|---|
| 21 pontos, Δ*t* = 0,001 s | 0,4 | 2000 passos sem problemas (`float32` e `float64`) |
| 21 pontos, Δ*t* = 0,002 s, `float32` | 0,8 | **overflow no passo 121** |
| 21 pontos, Δ*t* = 0,002 s, `float64` | 0,8 | **overflow no passo 917** |
| 41 pontos, Δ*t* = 0,001 s | 1,6 | instável: o passo que funcionava deixa de funcionar |
| 41 pontos, Δ*t* = 0,00025 s | 0,4 | estável de novo |

- **Trocar `float32` por `float64` não corrige a instabilidade.** Só adia o overflow, porque *r* não depende do tipo numérico.
- O **overflow é consequência, não causa**: a solução já tinha perdido o sentido físico muito antes de virar `inf`.
- Refinar a malha pela metade divide Δ*y*² por 4. Se Δ*t* não diminuir junto, *r* quadruplica.
- No caso estável, depois de 2 s o erro máximo em relação ao perfil estacionário foi da ordem de **10⁻⁹ m/s**.

<table>
<tr>
<td width="50%"><img src="img/crescimento-da-velocidade-overflow.png" alt="Crescimento da velocidade"><br><sub>Maior velocidade (log₁₀) em cada caso: as curvas instáveis explodem</sub></td>
<td width="50%"><img src="img/refinamento-da-malha.png" alt="Refinamento da malha"><br><sub>Refinar a malha sem reduzir Δt destrói a estabilidade</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="img/perfil-estacionario.png" width="60%" alt="Perfil estacionário"><br><sub>Perfil numérico x solução estacionária u = U(1 − y/H)</sub></td>
</tr>
</table>

> **Síntese:** refinar a malha → diminuir Δy → diminuir o Δt máximo → se Δt não mudar, r aumenta → instabilidade → velocidade sem sentido físico → overflow.

## Arquivos

| Arquivo | Descrição |
|---|---|
| [`atividade-II.ipynb`](atividade-II.ipynb) | Notebook completo com as 7 seções e a conclusão |
| [`img/`](img) | Gráficos extraídos do notebook |

---
<sub>[← Atividade I](../01-erros-truncamento-arredondamento/README.md) · [🏠 Início](../../README.md) · [Próxima: Atividade III →](../03-metodos-para-raizes/README.md)</sub>
