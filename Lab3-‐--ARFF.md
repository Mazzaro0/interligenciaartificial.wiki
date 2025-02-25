# Relatório: Análise de Aprendizado Indutivo

# Introdução

Este relatório apresenta a análise de aprendizado indutivo utilizando três conjuntos de dados no formato ARFF. Foram utilizados os arquivos fornecidos (CriterioProvas.arff e bank.arff), além de um novo dataset criado baseado no exemplo da Partida de Tênis. O algoritmo empregado na análise foi a Árvore de Decisão (DecisionTreeClassifier), amplamente utilizado em classificação supervisionada.

# Análise dos Dados

## CriterioProvas.arff

O dataset apresentou problemas no carregamento: a coluna de saída (resultado) continha apenas valores ausentes (NaN).

Isso impossibilitou o treinamento do modelo de classificação.

Para prosseguir com a análise, seria necessário revisar e corrigir o arquivo original.

## Bank.arff

Foi necessária a correção de inconsistências nos valores nominais, especialmente na formatação dos meses.

Após o pré-processamento, o modelo de Árvore de Decisão foi treinado com uma divisão de 80% treino e 20% teste.

### Matriz de confusão:
