# Otimização de Portfólio com modelo MAD - Mean Absolute Deviation

**Trabalho desenvolvido para a disciplina de Otimização Linear da Universidade de São Paulo (USP).**

Este repositório contém a implementação do **Modelo MAD (Mean Absolute Deviation - Desvio Absoluto Médio)** para otimização da alocação de ativos em um portfólio de ações da B3. O objetivo do projeto é demonstrar a aplicação prática da Programação Linear para maximizar o retorno esperado de uma carteira de investimentos, mantendo o risco (medido pelo desvio absoluto médio) sob controle.

---

## Objetivo e Metodologia

O modelo busca a alocação ótima de capital entre quatro ativos da bolsa brasileira, exigindo um retorno mínimo ($\mu_0$) e minimizando a dispersão dos retornos (risco). O algoritmo utilizado para a resolução do problema de otimização foi o **Simplex Dual Revisado (HiGHS-DS)**, implementado através da biblioteca `scipy`.

* **Ativos Selecionados:** Itaú (ITUB3), Ambev (ABEV3), Lojas Renner (LREN3) e Localiza (RENT3).
* **Período de Treino:** Janeiro a Setembro de 2025.
* **Período de Validação (Out-of-sample):** Outubro de 2025.
* **Retorno Mínimo Exigido ($\mu_0$):** Testado para 2% e 3%.

> **Obs:** > Para fins educacionais e para testar a escalabilidade do algoritmo Simplex nesta disciplina, assumimos a independência dos retornos e geramos 6.561 cenários estocásticos via produto cartesiano ($9^4$). Em um cenário de mercado real, a abordagem ideal utilizaria a série temporal alinhada diretamente para preservar a estrutura de correlação cruzada e covariância entre os ativos.

---

## Resultados

O modelo foi comparado contra um *Portfólio Ingênuo* (alocação *naive* de 25% do capital em cada ativo). Simulando um investimento inicial de R$ 100.000,00 e exigindo um retorno mínimo de 2%:

| Portfólio | Alocação | Valor Final (Outubro/2025) |
| :--- | :--- | :--- |
| **Ingênuo (25% cada)** | ITUB: 25%, ABEV: 25%, LREN: 25%, RENT: 25% | R$ 101.147,50 |
| **Otimizado (MAD)** | ITUB: 39.8%, ABEV: 40.0%, LREN: 8.4%, RENT: 11.6% | **R$ 102.389,10** |

**Conclusão:** O portfólio otimizado gerou um ganho adicional (Alpha) de **R$ 1.242,00 (1,24%)** no período de validação em relação à estratégia de pesos iguais, demonstrando a eficácia técnica da otimização linear na composição da carteira.

---
## Observação para rodar o notebook
Os dados utilizados são as cotações históricas da B3. Devido ao tamanho dos arquivos originais (630+ MB), eles não estão no repositório. Para rodar este código, vá ao site oficial da B3 [https://www.b3.com.br/pt_br/market-data-e-indices/servicos-de-dados/market-data/historico/mercado-a-vista/cotacoes-historicas/], baixe os arquivos e coloque-os na pasta data/raw/"

---

## Estrutura do Repositório

```text
├── data/
│   ├── raw/                 Dados brutos da B3 (não inclusos devido ao tamanho)
├── notebooks/
│   └── portfolio_MAD.ipynb  Notebook principal com a mineração de dados e otimização
├── .gitignore               
├── README.md                
└── requirements.txt         