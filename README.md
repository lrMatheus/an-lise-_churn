
# Análise da taxa de Churn

## Descrição do Projeto

Este projeto tem como objetivo realizar uma Análise Exploratória de Dados (EDA) para identificar os principais fatores relacionados ao cancelamento de clientes (Churn) em uma instituição bancária.

Durante a análise foram investigadas características demográficas, financeiras e comportamentais dos clientes, buscando compreender quais perfis apresentam maior propensão ao encerramento da conta.

Ao final da EDA foi desenvolvida uma segmentação de clientes em Baixo, Médio e Alto risco de churn, utilizando regras baseadas nos padrões identificados durante a análise.

## Objetivo

Analisar o comportamento dos clientes de uma  banco para identificar quais fatores estão mais associados ao churn, ou seja, à saída de clientes da base.

Para isso, a análise busca:

- Qual é a taxa geral de churn;
- Quais características são mais comuns entre clientes que saíram;
- ser o churn varia entre França, Alemanha e Espanha;
- Clientes ativos cancelam menos;
- identificar segmentos de clientes com maior risco.


### Qualidade dos Dados

A base apresentou boa qualidade geral, sem valores nulos nas variáveis essenciais para a análise.

## Tecnologias Utilizadas

- Python
- Pandas
- Jupyter Notebook

## Principais Etapas da Análise

- Avaliação da qualidade e consistência dos dados;
- Análise do churn por país, idade, gênero, saldo, score de crédito, atividade e quantidade de produtos;
- Análise geográfica do perfil dos clientes;
- Avaliação da relação entre as características dos clientes e o churn;
- Segmentação dos clientes em níveis de risco (baixo, médio e alto);
- Identificação dos principais insights e conclusões do estudo.

## Principais Insights

- Taxa geral de churn de 20,37%.

- Alemanha apresentou a maior taxa de cancelamento.

- Clientes inativos possuem uma taxa de churn significativamente maior.

- Clientes com apenas um produto apresentaram maior propensão ao churn.

- O risco de churn aumenta conforme a idade.

- O tempo de relacionamento apresentou baixa influência.

- A segmentação de risco conseguiu diferenciar clientes com baixa, média e alta probabilidade de cancelamento.

## Conclusão

A análise permitiu identificar os principais fatores associados ao churn dos clientes. Inicialmente, foi avaliada a taxa geral de cancelamento e, em seguida, foram analisadas variáveis demográficas, comportamentais e financeiras para compreender quais características estavam mais presentes entre os clientes que deixaram o banco.

Ao longo da análise, observou-se que variáveis como idade, quantidade de produtos, gênero e atividade do cliente apresentaram maior relação com o churn, enquanto outras, como o score de crédito e o tempo de relacionamento, demonstraram pouca influência. Com base nesses resultados, foi construída uma segmentação por nível de risco utilizando regras derivadas da própria EDA.

Os resultados mostraram que essa segmentação foi capaz de diferenciar clientes com diferentes níveis de propensão ao churn, indicando que os padrões identificados durante a análise são consistentes. Esses insights podem auxiliar na definição de estratégias de retenção e servirão como base para a próxima etapa do projeto, que consistirá no desenvolvimento de um modelo de Machine Learning para previsão de churn.

## Como Executar

### Instalação

```bash
pip install pandas matplotlib jupyter
```

### Executar o Projeto

```bash
jupyter notebook database.ipynb
```
