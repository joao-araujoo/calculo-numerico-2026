<p align="center">
  <img src="assets/banner.svg" alt="Cálculo Numérico 2026 · Unifesp ICT · Profa. Dra. Raquel Jahara Lobosco · João Pedro Araujo Costa" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-22%20notebooks-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Google%20Colab-abrir%20direto-F9AB00?logo=googlecolab&logoColor=white" alt="Colab">
  <img src="https://img.shields.io/badge/NumPy-%E2%9C%93-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-%E2%9C%93-11557c" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Unifesp-ICT%20S%C3%A3o%20Jos%C3%A9%20dos%20Campos-0e7c86" alt="Unifesp">
</p>

<p align="center">
  <b>Todo o material computacional da disciplina de Cálculo Numérico em um só lugar:</b><br>
  aulas do Colab, atividades, stencil de Python e literatura, organizados em ordem cronológica.
</p>

---

## 📌 Sobre este repositório

Este repositório é a entrega **"GitHub organizado com Minha literatura matemática"** da disciplina **Cálculo Numérico** (Unifesp, Instituto de Ciência e Tecnologia, 2º semestre de 2026, **turma noturno**), ministrada pela **Profa. Dra. Raquel Jahara Lobosco**.

| O que foi pedido | Onde está |
|---|---|
| ✅ Todas as atividades computacionais | [`02-atividades/`](02-atividades): 8 atividades, uma pasta para cada |
| ✅ Todas as aulas do Colab | [`01-aulas/`](01-aulas): 14 notebooks de aula, numerados por data |
| ✅ Stencil de Python | [`00-stencil-python/`](00-stencil-python): o PDF entregue e um notebook que executa cada comando |
| ✅ Tópico da literatura | [`03-literatura/`](03-literatura): *O Último Número*, de Augusto dos Anjos (PDF) |
| ✅ Descritivo do GitHub | este README |

<table align="center">
<tr>
<td align="center"><h3>14</h3>aulas do Colab</td>
<td align="center"><h3>8</h3>atividades</td>
<td align="center"><h3>22</h3>notebooks</td>
<td align="center"><h3>5</h3>animações</td>
<td align="center"><h3>1</h3>poema</td>
</tr>
</table>

## 🧭 Sumário

1. [Linha do tempo](#-linha-do-tempo)
2. [Galeria](#-galeria)
3. [Atividades](#-atividades)
4. [Aulas do Colab](#-aulas-do-colab)
5. [Stencil de Python](#-stencil-de-python)
6. [Minha literatura matemática](#-minha-literatura-matemática)
7. [Estrutura do repositório](#-estrutura-do-repositório)
8. [Como executar](#-como-executar)
9. [Créditos](#-créditos)

## 📅 Linha do tempo

```mermaid
timeline
    title Cálculo Numérico 2026 · turma noturno
    section Agosto
        Erros e representação : 19/08 Stencil de Python : 19/08 Erros computacionais : 24/08 Cancelamento numérico : 26/08 Atividade I : 31/08 Bases numéricas
    section Setembro
        Zeros de funções : 07/09 Atividade II · overflow : 09/09 TVI e bisseção : 14/09 Ponto fixo : 23/09 Newton e secantes : 28/09 Atividade III · raízes
    section Setembro e outubro
        Sistemas lineares : 30/09 Gauss e LU + animação : 05/10 Atividade de sistemas lineares : 19/10 Gauss–Seidel
    section Novembro
        Interpolação e integração : 04/11 SOR : 09/11 Cholesky : 11/11 Lagrange + atividade : 16/11 Splines : 18/11 Erros de interpolação : 23/11 Integração numérica
    section Dezembro
        Entrega final : 09/12 GitHub organizado + literatura
```

## 🎬 Galeria

Todas as animações abaixo foram geradas por código nas atividades.

<table>
<tr>
<td align="center" width="33%"><img src="02-atividades/03-metodos-para-raizes/bissecao_f1.gif" alt="Bisseção"><br><sub><b>Bisseção</b> em x² − 2 · Atividade III</sub></td>
<td align="center" width="33%"><img src="02-atividades/03-metodos-para-raizes/newton_f2.gif" alt="Newton"><br><sub><b>Newton</b> em x³ − x − 2 · Atividade III</sub></td>
<td align="center" width="33%"><img src="02-atividades/03-metodos-para-raizes/secante_f3.gif" alt="Secante"><br><sub><b>Secante</b> em e⁻ˣ − x · Atividade III</sub></td>
</tr>
<tr>
<td align="center" colspan="2"><img src="02-atividades/04-animacao-eliminacao-gauss/eliminacao_gauss.gif" alt="Eliminação de Gauss" width="90%"><br><sub><b>Eliminação de Gauss</b> passo a passo, com frações exatas</sub></td>
<td align="center"><img src="02-atividades/01-erros-truncamento-arredondamento/nanocateter.gif" alt="Nanocateter"><br><sub><b>Nanocateter</b> · Atividade I</sub></td>
</tr>
</table>

## 📚 Atividades

Cada pasta tem o notebook, as figuras e um README curto com os resultados. O botão do Colab abre o notebook direto deste repositório.

| # | Data | Atividade | O que tem dentro | Feita | Abrir |
|:-:|:-:|---|---|:-:|:-:|
| 01 | 26/08 → 31/08 | [**Erros de truncamento e arredondamento**](02-atividades/01-erros-truncamento-arredondamento) | erros absoluto, relativo e percentual · pressão arterial · Hagen–Poiseuille · nanocateter · `float32` x `float64` · quadro de resultados + GIF | dupla | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/01-erros-truncamento-arredondamento/atividade-I.ipynb) |
| 02 | 07/09 | [**Estabilidade numérica e overflow**](02-atividades/02-estabilidade-e-overflow) | difusão entre placas · critério r = νΔt/Δy² ≤ 0,5 · overflow no passo 121 (`float32`) e 917 (`float64`) · refinamento de malha | dupla | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/02-estabilidade-e-overflow/atividade-II.ipynb) |
| 03 | 28/09 | [**Bisseção, Newton e secante**](02-atividades/03-metodos-para-raizes) | 4 funções × 3 métodos · critério de parada duplo · detecção de falhas · tabela + 3 animações | dupla | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/03-metodos-para-raizes/atividade-III.ipynb) |
| 04 | 30/09 | [**Animação da eliminação de Gauss**](02-atividades/04-animacao-eliminacao-gauss) | script Python que gera o GIF do escalonamento com `fractions.Fraction` | dupla | [`.py`](02-atividades/04-animacao-eliminacao-gauss/animacao_gauss.py) |
| 05 | 05/10 | [**Sistemas lineares**](02-atividades/05-sistemas-lineares) | forma matricial · Gauss à mão e em Python · número de soluções · balanço térmico ($T_1 = T_2 = T_3 = 5$) | dupla | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/05-sistemas-lineares/sistemas-lineares.ipynb) |
| 06 | 19/10 | [**Método de Gauss–Seidel**](02-atividades/06-gauss-seidel) | resolução à mão + código · 6 iterações até (1, 2, −1) · tabela e gráficos · PDF da entrega | individual | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/06-gauss-seidel/gauss-seidel.ipynb) |
| 07 | 11/11 | [**Interpolação polinomial (Lagrange)**](02-atividades/07-interpolacao-polinomial) | $P(x) = (x-1)^2$ · GeoGebra e WolframAlpha · interpolar x extrapolar · fenômeno de Runge | dupla | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/07-interpolacao-polinomial/interpolacao-polinomial.ipynb) |
| 08 | 18/11 | [**Erros em métodos de interpolação**](02-atividades/08-erros-de-interpolacao) | barra aquecida · Lagrange x splines · nós de Chebyshev · custo · sensores com ruído | dupla | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/02-atividades/08-erros-de-interpolacao/erros-de-interpolacao.ipynb) |

<details>
<summary><b>Destaques de cada atividade</b> (clique para abrir)</summary>
<br>

<table>
<tr>
<td width="50%"><img src="02-atividades/01-erros-truncamento-arredondamento/quadro_resultados.png" alt="Quadro de resultados"><br><sub><b>Atividade I</b> · quadro único de resultados</sub></td>
<td width="50%"><img src="02-atividades/02-estabilidade-e-overflow/img/crescimento-da-velocidade-overflow.png" alt="Overflow"><br><sub><b>Atividade II</b> · as soluções instáveis crescem até o overflow</sub></td>
</tr>
<tr>
<td width="50%"><img src="02-atividades/06-gauss-seidel/img/erro-entre-iteracoes.png" alt="Gauss-Seidel"><br><sub><b>Gauss–Seidel</b> · erro entre iterações em escala log</sub></td>
<td width="50%"><img src="02-atividades/07-interpolacao-polinomial/img/fenomeno-de-runge.png" alt="Runge"><br><sub><b>Interpolação</b> · fenômeno de Runge</sub></td>
</tr>
<tr>
<td colspan="2"><img src="02-atividades/08-erros-de-interpolacao/img/erro-vs-numero-de-nos.png" alt="Erro x número de nós"><br><sub><b>Erros de interpolação</b> · erro máximo, RMSE e tempo em função do número de nós</sub></td>
</tr>
</table>

</details>

> **Avaliações presenciais.** Os testes e as atividades impressas foram feitos em papel, em sala, e não têm material digital para colocar aqui.

## 🎓 Aulas do Colab

Notebooks usados em aula, publicados pela professora em [rjlobosco/unifesp](https://github.com/rjlobosco/unifesp). Eles foram renomeados com número e data para ficarem em ordem cronológica. A data é a de publicação, que coincide com o dia da aula.

| # | Data | Aula | Abrir |
|:-:|:-:|---|:-:|
| 01 | 19/08 | [Introdução ao Cálculo Numérico e erros computacionais](01-aulas/01_2026-08-19_introducao-e-erros-computacionais.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/01_2026-08-19_introducao-e-erros-computacionais.ipynb) |
| 02 | 24/08 | [Erros computacionais: cancelamento e propagação](01-aulas/02_2026-08-24_cancelamento-e-propagacao-de-erros.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/02_2026-08-24_cancelamento-e-propagacao-de-erros.ipynb) |
| 03 | 31/08 | [Bases numéricas e representação computacional](01-aulas/03_2026-08-31_bases-numericas.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/03_2026-08-31_bases-numericas.ipynb) |
| 04 | 09/09 | [Teorema do Valor Intermediário, Bolzano e bisseção (GeoGebra)](01-aulas/04_2026-09-09_tvi-bolzano-e-bissecao.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/04_2026-09-09_tvi-bolzano-e-bissecao.ipynb) |
| 05 | 14/09 | [Iteração de ponto fixo e método babilônico](01-aulas/05_2026-09-14_ponto-fixo-e-metodo-babilonico.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/05_2026-09-14_ponto-fixo-e-metodo-babilonico.ipynb) |
| 06 | 23/09 | [Método de Newton e método das secantes](01-aulas/06_2026-09-23_newton-e-secantes.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/06_2026-09-23_newton-e-secantes.ipynb) |
| 07 | 30/09 | [Sistemas lineares: eliminação de Gauss e decomposição LU](01-aulas/07_2026-09-30_sistemas-lineares-gauss-e-lu.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/07_2026-09-30_sistemas-lineares-gauss-e-lu.ipynb) |
| 08 | 04/11 | [Método SOR](01-aulas/08_2026-11-04_metodo-sor.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/08_2026-11-04_metodo-sor.ipynb) |
| 09 | 09/11 | [Decomposição de Cholesky](01-aulas/09_2026-11-09_decomposicao-de-cholesky.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/09_2026-11-09_decomposicao-de-cholesky.ipynb) |
| 10 | 11/11 | [Interpolação polinomial de Lagrange](01-aulas/10_2026-11-11_interpolacao-de-lagrange.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/10_2026-11-11_interpolacao-de-lagrange.ipynb) |
| 11 | 11/11 | [Atividade explanatória: interpolação polinomial](01-aulas/11_2026-11-11_atividade-explanatoria-interpolacao.ipynb) · enunciado da atividade 07 | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/11_2026-11-11_atividade-explanatoria-interpolacao.ipynb) |
| 12 | 16/11 | [Diferenças divididas de Newton e splines cúbicas](01-aulas/12_2026-11-16_diferencas-divididas-e-splines.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/12_2026-11-16_diferencas-divididas-e-splines.ipynb) |
| 13 | 18/11 | [Tarefa investigativa: erros em interpolação](01-aulas/13_2026-11-18_tarefa-erros-de-interpolacao.ipynb) · enunciado da atividade 08 | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/13_2026-11-18_tarefa-erros-de-interpolacao.ipynb) |
| 14 | 23/11 | [Integração numérica: ponto médio, trapézios, Simpson e Richardson](01-aulas/14_2026-11-23_integracao-numerica.ipynb) | [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/01-aulas/14_2026-11-23_integracao-numerica.ipynb) |

<sub>O repositório da professora tem duas cópias idênticas do notebook de ponto fixo (`Aula_5` e `Aula_7`), e aqui ficou só uma.</sub>

## 🐍 Stencil de Python

Folha-resumo **"Comandos Básicos em Python"**, entregue em **19/08/2026**. Ela reúne, em uma tabela, os comandos usados na disciplina: básico, operadores, estruturas de controle, listas, funções, gráficos, `math`, NumPy, álgebra linear, erros e aproximações e trechos dos métodos numéricos.

| Arquivo | |
|---|---|
| 📄 [`comandos-basicos-em-python.pdf`](00-stencil-python/comandos-basicos-em-python.pdf) | o stencil entregue |
| 📓 [`stencil-na-pratica.ipynb`](00-stencil-python/stencil-na-pratica.ipynb) [<img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab">](https://colab.research.google.com/github/joao-araujoo/calculo-numerico-2026/blob/main/00-stencil-python/stencil-na-pratica.ipynb) | executa cada linha do stencil, seção por seção, e fecha com bisseção, Newton, trapézio e diferenças finitas em $x^2 - 2$ |

## 📜 Minha literatura matemática

<table>
<tr>
<td width="55%">

**O Último Número**
*Augusto dos Anjos*

Hora da minha morte. Hirta, ao meu lado,<br>
A Idéia estertorava-se... No fundo<br>
Do meu entendimento moribundo<br>
Jazia o Último Número cansado.

Era de vê-lo, imóvel, resignado,<br>
Tragicamente de si mesmo oriundo,<br>
Fora da sucessão, estranho ao mundo,<br>
Com o reflexo fúnebre do Incriado:

Bradei: — Que fazes ainda no meu crânio?<br>
E o Último Número, atro e subterrâneo,<br>
Parecia dizer-me: "É tarde, amigo!

Pois que a minha ontogênica Grandeza<br>
Nunca vibrou em tua língua presa,<br>
Não te abandono mais! Morro contigo!"

</td>
<td width="45%" align="center">

📄 **[Abrir o PDF do poema](03-literatura/o-ultimo-numero-augusto-dos-anjos.pdf)**

<sub>Augusto dos Anjos, <i>Eu e outras poesias</i>.<br>Obra em domínio público.</sub>

</td>
</tr>
</table>

## 📁 Estrutura do repositório

```text
calculo-numerico-2026/
├── 00-stencil-python/
│   ├── comandos-basicos-em-python.pdf
│   └── stencil-na-pratica.ipynb
├── 01-aulas/                                  14 notebooks: NN_AAAA-MM-DD_tema.ipynb
├── 02-atividades/
│   ├── 01-erros-truncamento-arredondamento/   notebook · enunciado · quadro · GIF
│   ├── 02-estabilidade-e-overflow/
│   ├── 03-metodos-para-raizes/                notebook · 3 GIFs · tabela CSV
│   ├── 04-animacao-eliminacao-gauss/          script · GIF
│   ├── 05-sistemas-lineares/
│   ├── 06-gauss-seidel/                       notebook · PDF da entrega
│   ├── 07-interpolacao-polinomial/
│   └── 08-erros-de-interpolacao/
├── 03-literatura/
│   └── o-ultimo-numero-augusto-dos-anjos.pdf
├── assets/banner.svg
└── requirements.txt
```

## 🚀 Como executar

**No navegador:** clique em qualquer botão <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Colab" height="16"> deste README.

**Localmente:**

```bash
git clone https://github.com/joao-araujoo/calculo-numerico-2026.git
cd calculo-numerico-2026
pip install -r requirements.txt
jupyter notebook
```

## 🤝 Créditos

- **Aluno:** João Pedro Araujo Costa · Unifesp ICT · turma noturno
- **Professora:** Profa. Dra. Raquel Jahara Lobosco. Os notebooks de [`01-aulas/`](01-aulas) são material de aula dela ([rjlobosco/unifesp](https://github.com/rjlobosco/unifesp)).
- **Dupla nas atividades:** Rafael Augusto Guimarães da Silva ([@rafael-guimaraes](https://github.com/rafael-guimaraes)). A atividade de Gauss–Seidel foi individual.
- **Histórico das entregas:** os links enviados no Classroom durante o semestre apontam para o repositório da dupla, [joao-araujoo/calculo-numerico](https://github.com/joao-araujoo/calculo-numerico), que continua igual. Este repositório reúne e organiza o mesmo material.
- **Literatura:** *O Último Número*, de Augusto dos Anjos (1884–1914), em *Eu e outras poesias*.
