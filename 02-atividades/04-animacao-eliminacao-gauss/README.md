<div align="center">

# Animação da eliminação de Gauss

![entrega](https://img.shields.io/badge/entrega-30%2F09%2F2026-0e7c86)
![dupla](https://img.shields.io/badge/dupla-Jo%C3%A3o%20%2B%20Rafael-7aa2ff)
![tema](https://img.shields.io/badge/tema-sistemas%20lineares-c2410c)

<img src="eliminacao_gauss.gif" width="70%" alt="Animação da eliminação de Gauss">

</div>

Animação passo a passo da eliminação de Gauss no sistema

$$\begin{cases} 2x + y - z = 8 \\ -3x - y + 2z = -11 \\ -2x + y + 2z = -3 \end{cases} \quad\Longrightarrow\quad x = 2,\; y = 3,\; z = -1$$

As contas usam frações exatas (`fractions.Fraction`), então nenhum quadro tem erro de arredondamento. As cores marcam o **pivô** (amarelo), o **elemento a eliminar** (vermelho), a **linha nova** (verde) e as **variáveis resolvidas** na substituição regressiva (azul).

```bash
pip install matplotlib pillow
python animacao_gauss.py   # gera eliminacao_gauss.gif
```

---
<sub>[← Atividade III](../03-metodos-para-raizes/README.md) · [🏠 Início](../../README.md) · [Próxima: Sistemas lineares →](../05-sistemas-lineares/README.md)</sub>
