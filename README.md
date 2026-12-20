# Renda Fixa com Python: Modelagem de Crédito e Gestão de Risco

E-book interativo e exercícios práticos de **renda fixa aplicada ao setor bancário e ao mercado financeiro**, com Python. O material parte da matemática financeira (juros, taxas, precificação de títulos), passa por coleta de dados e NLP das atas do COPOM, e chega a risco de crédito, VaR, *stress test*, modelos preditivos e dashboards, sempre com exemplos didáticos e metodologias ágeis (Scrum, Kanban e XP) aplicadas a projetos de dados.

> **Aviso:** conteúdo educacional. Valores, taxas e cenários dos exemplos são ilustrativos e não constituem recomendação de investimento.

## Conteúdo do repositório

```
Documentos/
└── Exercicios_renda_fixa_e_variavel.ipynb   # notebook com os códigos e exercícios
└── renda-fixa-completo.html                 # e-book interativo (abrir no navegador)
├── README.md

```

> O notebook é **compartilhado** com o repositório de Renda Variável e tem duas partes. Neste repositório, use a **Parte 1: Renda Fixa**. A Parte 2 (Renda Variável) pertence ao repositório complementar (https://colab.research.google.com/drive/1_Xo4jA1FPHimTtn55uAiQcEodQ0Gbaig).


## Links de outros repositórios similares

| Recurso | Link |
| :--- | :--- |
| **Analista de Mercado (Indicadores)** | Aplicativo ([streamlit.app](https://github.com/anicetoestevam/ANALISTA-MERCADO)) |
| **Renda Variável** | Renda Variável com Python ([GitHub](https://github.com/anicetoestevam/RENDA-VARIAVEL-PYTHON)) |
| **Finanças Quantitativas** | Fórmulas e aplicações ([GitHub](https://github.com/anicetoestevam/FINANCAS-QUANTITATIVAS))|


---

## O que o e-book cobre

| Cap. | Tema | Código no notebook |
|---|---|---|
| 01 | Matemática financeira e precificação de títulos (marcação a mercado, duration, convexidade) | Cap. 1: `TituloPrefixado` |
| 02 | Arquitetura de dados, CRISP-DM e nuvem (AWS S3, Glue, Athena) e API SGS do BACEN | Cap. 2: `coletar_serie_bacen` |
| 03 | NLP: sentimento hawkish/dovish do COPOM | Cap. 3: `analisar_sentimento` |
| 04 | Risco de crédito, spreads, CDS e modelos de default | Cap. 4: `calcular_spread_bps`, `calcular_premio_cds` |
| 05 | Gestão de risco: VaR, duration e *stress tests* (backtesting e validação regulatória) | Cap. 5: `var_historico`, `stress_test` |
| 06 | Data storytelling e metodologias ágeis (Scrum, Kanban, XP) e dashboard com Dash | Cap. 6: layout Dash |
| 07 | Modelos avançados: ARIMA (Selic), Random Forest (default) e estatística de texto | Cap. 7.1, 7.2 e 7.3 |
| Ap. A | Aprendizado visual (13 diagramas) | n/a |
| Ap. B | 10 exercícios práticos com solução | Apêndice: Exercícios 1 a 10 |

O e-book traz ainda referências bibliográficas e índice remissivo.

## Como usar

### 1. Ler o e-book

Abra `renda-fixa-completo.html` em qualquer navegador moderno. Para ler direto pelo GitHub, ative o **GitHub Pages** nas configurações do repositório (Settings → Pages) e acesse a página publicada.

### 2. Rodar os exercícios

**Opção A: Google Colab (sem instalar nada).** No Colab, vá em *Arquivo → Abrir notebook → GitHub*, cole o endereço do repositório e abra o notebook. As células já instalam o que precisam com `!pip`.

**Opção B: local.** Requer Python 3.12 ou superior (a célula do Exercício 3 usa barra invertida dentro de uma f-string, o que só é aceito a partir do 3.12).

```bash
python -m venv .venv
source .venv/bin/activate        # no Windows: .venv\Scripts\activate
pip install numpy pandas requests scikit-learn statsmodels dash plotly jupyter
jupyter notebook exercicios_renda_fixa_e_variavel.ipynb
```

Execute as células **em ordem**: o Exercício 2 depende da variável `df_selic`, criada no Cap. 2.

Verificado com Python 3.12, pandas 3.0, NumPy 2.5 e scikit-learn 1.9.

## Resultados esperados (Parte 1)

| Célula | Resultado |
|---|---|
| Cap. 1: PU de título prefixado | PU a 13%: R$ 947,61. PU a 12%: R$ 964,60 |
| Cap. 2: Selic meta (BACEN) | Requer internet. Mostra as primeiras linhas da série 432 em 2023 |
| Cap. 3: sentimento | `Hawkish` |
| Cap. 4: spread e CDS | Spread de 250 bps (imprime `250.00000000000009`) e prêmio CDS de 1,20% |
| Cap. 5: risco | VaR 95% de 1,48% e valor pós-estresse de R$ 910.000,00 |
| Cap. 6: Dash | Mensagem de layout criado |
| Cap. 7.2: Random Forest | Acurácia de 85,50% (ver observação 4) |
| Cap. 7.3: estatística de texto | `{'total': 17, 'unicos': 17, 'riqueza': 1.0}` |

| Exercício | Tema | Resultado |
|---|---|---|
| 1 | Precificação | R$ 964,60 |
| 2 | Coleta BACEN | Última Selic da série (requer internet) |
| 3 | Tokenização | `['pressões', 'persistentes']` |
| 4 | Spread | 500,0 bps |
| 5 | *Stress test* | R$ 400.000,00 |
| 6 | Fórmula de Fisher | 8,57% |
| 7 | LTN × NTN-B (IR de 15%) | LTN R$ 1.216,24 e NTN-B R$ 1.202,95 |
| 8 | Perda esperada (PD × LGD × EAD) | R$ 67.500,00 |
| 9 | VaR histórico 95% | 1,67% |
| 10 | Dashboard Dash | Mensagem de layout criado |

## Observações e problemas conhecidos

1. **ARIMA (Cap. 7.1) e `freq='M'`.** No pandas 3.0, `pd.date_range(..., freq='M')` gera erro (`'M' is no longer supported`). Troque por `freq='ME'`. No pandas 2.2 o código roda, com aviso de depreciação.
2. **Coleta do BACEN (Cap. 2).** Depende de internet e da API do BACEN. Se falhar, a célula quebra e o Exercício 2 também. Vale acrescentar `timeout=30` e `raise_for_status()` à requisição.
3. **Spread.** A subtração de ponto flutuante gera `250.00000000000009`. Use `round(..., 2)` para exibir 250,0.
4. **Random Forest (Cap. 7.2) usa dados sintéticos aleatórios.** O default (15%) é independente das variáveis, então a acurácia de 85,50% apenas reproduz a proporção de bons pagadores (um modelo que sempre prevê "não paga" acertaria o mesmo). O objetivo é didático. Em crédito real, avalie com AUC, KS e *recall* da classe default, e separe treino e teste no tempo.
5. **`TituloPrefixado` não é a LTN.** A classe faz o valor de resgate crescer pela taxa contratada (como um CDB prefixado). Na LTN o valor de face é fixo em R$ 1.000 e é a taxa de mercado que determina o preço.
6. **Dicionário de sentimento (Cap. 3).** Palavras no plural (como "persistentes") não casam com a lista; o `Hawkish` vem só de "elevação". Para uso real, aplique *stemming* ou lematização.
7. **Dash (Cap. 6).** A célula apenas monta o layout, sem iniciar o servidor. Para visualizar, execute `app.run()` (versões recentes do Dash) ou `app.run_server()` (versões antigas).
8. **Exercício 10** só imprime uma mensagem; não há cálculo a conferir.

## Dependências externas do e-book

O HTML precisa de internet para exibir os **13 diagramas do Apêndice A**, carregados do Google Drive. Se o compartilhamento do Drive for removido ou restrito, as imagens deixam de aparecer. Para tornar o e-book autônomo, baixe as imagens para uma pasta `imagens/` e troque os endereços no HTML. O e-book também referencia um notebook no Google Colab e um servidor local do Dash (`127.0.0.1:8050`).

## Referências principais

- LOPEZ DE PRADO, M. *Advances in Financial Machine Learning*. Wiley, 2018.
- FABOZZI, F. J. *Fixed Income Securities*. 3. ed. Wiley, 2012.
- HULL, J. C. *Options, Futures, and Other Derivatives*. 10. ed. Pearson, 2018.
- Banco Central do Brasil. *Sistema Gerenciador de Séries Temporais (SGS)*: <https://dadosabertos.bcb.gov.br>
- Tesouro Nacional. *Manual de Títulos Públicos Federais*: <https://www.tesouro.gov.br>
- Comitê de Basileia. *Basel III: A global regulatory framework*. BIS, 2011.
- Materiais da XPE.

A lista completa está no capítulo de referências do e-book.


## 📜 Licença e Atribuição

Material desenvolvido a partir de bibliografias, sendo destinado exclusivamente para fins educacionais e de capacitação profissional.

---
