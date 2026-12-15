# analise-obesidade
# MVP — Análise de dados e boas práticas

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alexandrevalerioflorido-beep/mvp-analise-obesidade/blob/main/MVP_Analise_Obesidade_Completo%20%283%29.ipynb)

**Objetivo:** explorar os dados e investigar associações entre características pessoais, hábitos e níveis de obesidade.

## Dataset

Foi utilizado o conjunto [Estimation of Obesity Levels Based on Eating Habits and Physical Condition](https://archive.ics.uci.edu/dataset/544/estimation%20of%20obesity%20levels%20based%20on%20eating%20habits%20and%20physical%20condition), do UCI Machine Learning Repository.

- 2.111 registros e 17 colunas.
- Variável-alvo: `NObeyesdad`, com sete classes.
- A documentação do UCI informa que 77% dos registros foram gerados sinteticamente com SMOTE.
- [Arquivo CSV usado no notebook](ObesityDataSet_raw_and_data_sinthetic.csv).

O notebook carrega o CSV diretamente deste repositório para facilitar a reprodução no Colab.

## Como executar

1. Clique em **Abrir no Google Colab**.
2. No Colab, conecte-se ao ambiente de execução.
3. Selecione **Ambiente de execução → Executar tudo**.

O notebook importa o CSV pelo link público do GitHub. As principais bibliotecas utilizadas são pandas, NumPy, Matplotlib, Seaborn, SciPy e scikit-learn.

## Etapas da análise

- Inspeção da estrutura, tipos, ausências, duplicidades, faixas e possíveis valores extremos.
- Análise descritiva e visualizações.
- Análise de associações com Spearman, qui-quadrado, V de Cramér e Kruskal–Wallis.
- Comparação de decisões sobre duplicatas, valores extremos e escalonamento.
- Avaliação complementar com regressão logística e validação agrupada por perfis idênticos.

## Principais resultados

- `Gender` e histórico familiar apresentaram os maiores V de Cramér entre as variáveis categóricas: 0,558 e 0,543.
- `FAF` apresentou associação negativa fraca com a classe de obesidade (ρ = −0,180).
- A maior associação numérica foi observada para `Weight` (ρ = 0,921). Como peso e altura participam do cálculo do IMC usado para definir a classe, essa associação é estrutural.
- Na execução registrada no notebook, o modelo obteve macro-F1 de 0,5820 e acurácia de 0,6137 no conjunto de teste.

## Limitações

Os resultados descrevem associações e não demonstram causalidade. Os dados incluem respostas autorrelatadas e uma proporção elevada de registros sintéticos. A classe foi definida com base no IMC; por isso, peso e altura foram excluídos da classificação comportamental. O desempenho do modelo é exploratório e precisa ser avaliado em dados reais independentes antes de qualquer aplicação prática.

## Referências

- UCI Machine Learning Repository. [Dataset](https://doi.org/10.24432/C5H31Z). Licença CC BY 4.0.
- Mendoza Palechor, F.; De la Hoz Manotas, A. [Artigo sobre o conjunto de dados](https://doi.org/10.1016/j.dib.2019.104344).
- Chawla, N. V. et al. [SMOTE: Synthetic Minority Over-sampling Technique](https://doi.org/10.1613/jair.953).
