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

![](https://github.com/Mazzaro0/interligenciaartificial/blob/c8ac4432ea648a420c7317a09fc29e69ee18ce60/matriz.png)

### Árvore de Decisão:

![](https://github.com/Mazzaro0/interligenciaartificial/blob/c8ac4432ea648a420c7317a09fc29e69ee18ce60/arvorebank.png)

### Desempenho do modelo:

- Acurácia geral: 87%
- Classe 0 (não subscribed): Alta precisão e recall.
- Classe 1 (subscribed): Desempenho inferior (42% precisão, 49% recall), sugerindo desbalanceamento nas classes.

## Partida de Tênis (Novo ARFF)

Criado um dataset baseado na decisão de jogar tênis, considerando atributos como clima, temperatura, umidade e vento.

O arquivo partida_tenis.arff foi gerado corretamente e pode ser utilizado para novos testes com modelos de aprendizado supervisionado.

## Matriz de confusão:

![](https://github.com/Mazzaro0/interligenciaartificial/blob/c0348689d724af3263b48a305acf6c0ca904a263/matriztenis.png)

### Árvore de Decisão:

![](https://github.com/Mazzaro0/interligenciaartificial/blob/c8ac4432ea648a420c7317a09fc29e69ee18ce60/arvoretenis.png)

# Conclusão

- O dataset CriterioProvas.arff apresentou problemas estruturais que impedem a modelagem, necessitando revisão.

- O dataset bank.arff teve bons resultados, mas o modelo apresentou dificuldades na classificação da classe minoritária, evidenciando um problema de desbalanceamento.

- O novo dataset partida_tenis.arff foi criado com sucesso e pode ser explorado em futuras análises de aprendizado indutivo.