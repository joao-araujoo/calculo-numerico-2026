<div align="center">

# Atividade · Interpolação polinomial (Lagrange)

![entrega](https://img.shields.io/badge/entrega-11%2F11%2F2026-0e7c86)
![dupla](https://img.shields.io/badge/dupla-Jo%C3%A3o%20%2B%20Rafael-7aa2ff)
![tema](https://img.shields.io/badge/tema-interpola%C3%A7%C3%A3o-c2410c)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/07-interpolacao-polinomial/interpolacao-polinomial.ipynb)

</div>

Respostas à atividade explanatória da professora ([enunciado na aula 11](../../01-aulas/11_2026-11-11_atividade-explanatoria-interpolacao.ipynb)), com as 11 seções resolvidas:

- O polinômio que passa por (−2, 9), (−1, 4), (0, 1) e (1, 0) é $P(x) = x^2 - 2x + 1 = (x-1)^2$. O termo em $x^3$ que aparece no código é da ordem de 10⁻¹⁶, só arredondamento.
- **GeoGebra** e **WolframAlpha** deram o mesmo resultado do Python: P(−1,5) = 6,25 e P(0,5) = 0,25.
- Para os dados de medição, a interpolação dá P(1,5) ≈ 2,3125. Somando 0,5 a uma única medição, a estimativa vai para 2,59375 e a curva muda **em quase todo o intervalo**.
- Fenômeno de Runge: com 15 nós igualmente espaçados o polinômio passa por todos os pontos, mas oscila muito perto das pontas.

<table>
<tr>
<td width="33%"><img src="img/curva-interpoladora.png" alt="Curva interpoladora"><br><sub>Interpolação x extrapolação</sub></td>
<td width="33%"><img src="img/efeito-de-alterar-um-dado.png" alt="Alterar um dado"><br><sub>Efeito de alterar uma medição</sub></td>
<td width="33%"><img src="img/fenomeno-de-runge.png" alt="Fenômeno de Runge"><br><sub>Nós igualmente espaçados (Runge)</sub></td>
</tr>
</table>

---
<sub>[← Gauss–Seidel](../06-gauss-seidel/README.md) · [🏠 Início](../../README.md) · [Próxima: Erros de interpolação →](../08-erros-de-interpolacao/README.md)</sub>
