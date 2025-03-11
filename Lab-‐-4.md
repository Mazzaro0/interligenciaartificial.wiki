# **📌 Sistema Fuzzy para Cálculo da Obesidade**

# **📖 Introdução**

Este projeto tem como objetivo construir um sistema baseado em lógica fuzzy para calcular o nível de obesidade de uma pessoa. O sistema usa três variáveis de entrada:

* IMC (Índice de Massa Corporal)
* Atividade Física (baixa, moderada, alta)
* Tempo de Exercício (pouco, moderado, muito)

A saída do sistema indica o nível de obesidade: leve, moderada ou grave.

Também foram testadas diferentes funções de pertinência (triangular, trapezoidal e gaussiana) e analisada a sensibilidade do modelo às variações dos valores de entrada.

# **🔧 Desenvolvimento**

🛠 **Tecnologias utilizadas**
* Python
* Biblioteca skfuzzy

🔹 **Etapas do projeto**
1️⃣ Definição das variáveis fuzzy

* IMC, Atividade Física e Tempo de Exercício como entrada
* Nível de Obesidade como saída

2️⃣ Criação das funções de pertinência

* Teste com diferentes funções: triangular, gaussiana e trapezoidal

3️⃣ Criação das regras fuzzy

* Exemplo: "Se IMC é alto e atividade física é baixa, então obesidade é grave."

4️⃣ Inferência e Defuzzificação

* Método Mamdani
* Defuzzificação pelo centróide

# **📊 Análise dos Resultados**
Os testes mostraram que o sistema responde bem às mudanças das entradas:
✔️ IMC alto e pouca atividade física → obesidade grave
✔️ IMC médio e atividade moderada → obesidade moderada
✔️ IMC baixo e atividade alta → obesidade leve

A escolha da função de pertinência afeta os resultados:
* Triangular → mudanças mais bruscas
* Gaussiana → transições mais suaves

🖼️ Gráficos do sistema fuzzy

![](https://github.com/Mazzaro0/interligenciaartificial/blob/5bcc1edd838a17c96b064ada2b34d37f0ea5a3c9/graficos.png)

# **💡 Experiência e Aplicações**

Este projeto me ajudou a entender melhor como funciona a lógica fuzzy. No início, ajustar as funções e definir regras foi um pouco difícil, mas depois ficou mais intuitivo.

**📌 Outras aplicações da lógica fuzzy:**
* Controle de tráfego: ajustar automaticamente o tempo dos semáforos com base na densidade do trânsito.
* Sistemas de climatização: ajustar a temperatura do ar-condicionado conforme o conforto térmico do ambiente.

✅ Conclusão
A lógica fuzzy é uma ferramenta poderosa para lidar com problemas onde há incerteza. Neste projeto, conseguimos criar um sistema capaz de estimar a obesidade com base em múltiplas variáveis.