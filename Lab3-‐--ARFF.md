Relatório: Análise de Aprendizado Indutivo

# 1. Introdução

Este relatório apresenta a análise de aprendizado indutivo utilizando três conjuntos de dados em formato ARFF. Foram utilizados os arquivos fornecidos (CriterioProvas.arff e bank.arff), além de um novo arquivo criado baseado no exemplo da Partida de Tênis.

# 2. Análise dos Dados

## 2.1 CriterioProvas.arff

O arquivo apresentou problemas no carregamento: a coluna de saída (resultado) continha apenas valores ausentes (NaN).

Isso impossibilitou a criação de uma árvore de decisão.

Necessário corrigir o arquivo original para prosseguir com a análise.

## 2.2 Bank.arff

Foi necessária uma correção nos espaços inconsistentes na coluna de meses.

Após o processamento, a árvore de decisão foi treinada com uma divisão de 80% treino e 20% teste.

Matriz de confusão:

[[741,  66]
[ 50,  48]]

Métricas do modelo:

Precisão geral: 87%

A classe 1 (subscribed) teve baixo desempenho (42% precisão e 49% recall), indicando desbalanceamento.

## 2.3 Partida de Tênis (Novo ARFF)

Criado um novo conjunto de dados baseado na decisão de jogar tênis, considerando clima, temperatura, umidade e vento.

O arquivo partida_tenis.arff foi gerado corretamente para futuros experimentos.

# 3. Conclusão

O dataset CriterioProvas.arff apresentou problemas e requer correção.

O dataset bank.arff teve bons resultados, mas com desbalanceamento de classes.

O novo dataset partida_tenis.arff foi gerado com sucesso e pode ser utilizado para novas análises